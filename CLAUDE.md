# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A single-file Python 3 (3.13) daemon (`miflora-mqtt-daemon.py`) that polls Xiaomi Mi Flora BLE plant sensors and publishes readings to an MQTT broker, or prints them as JSON, in one of several "reporting methods" (Home Assistant discovery, Homie, mqtt-smarthome, Gladys, ThingsBoard, Wiren Board, plain mqtt-json, stdout json).

## Commands

There is no build step, no test suite, and no linter configured. Dependencies are pinned in `requirements.txt` and target Python 3.13. There is no bluepy dependency any more: it failed to build on 3.13, so BLE access goes through `btlewrap`'s `GatttoolBackend`.

- Syntax check: `python3 -m py_compile miflora-mqtt-daemon.py`
- Run once (non-daemon behaviour is set in config, default is daemon mode): `python3 miflora-mqtt-daemon.py --config_dir <dir containing config.ini>`
- Docker build and run: `docker build -t miflora-mqtt-daemon .` then `docker run -it -v $(pwd):/config miflora-mqtt-daemon` (the image's CMD passes `--config_dir /config`)
- Sensor discovery, on Linux only: `sudo hcitool lescan`

Runtime needs Linux with BlueZ, because `GatttoolBackend` shells out to the `gatttool` binary. On macOS the script will not be able to reach any sensor (it logs `gatttool not found`), so only the config, MQTT and announcement paths can be exercised there. A local `mosquitto` broker is useful for that. A real run needs a Mi Flora sensor in range and an MQTT broker.

`config.ini` is not tracked. Copy `config.ini.dist` to `config.ini` to run it locally, and never commit a real `config.ini`, since it holds broker credentials.

## Architecture

The whole program is one top-level script with no functions for the main flow and no `main()`. Execution runs top to bottom at import time, so it cannot be imported for unit testing. Keep that in mind before proposing test harnesses.

Flow, in file order:

1. **Config loading.** `--config_dir` (default: the script's directory) is read through `ConfigParser`. Several settings can be overridden by environment variables: `MQTT_HOSTNAME`, `MQTT_PORT`, `MQTT_USERNAME`, `MQTT_PASSWORD`. Note that `MQTT_USERNAME` takes precedence even when the config value is empty.
2. **Reporting mode.** `reporting_method` selects a mode. It drives the default `base_topic` and the connection setup. Adding or changing a mode means touching the same `if/elif` chains in several places: the default topic block, the MQTT client setup, the discovery announcement block, and the publish loop. Keep them consistent.
3. **MQTT connection.** One `paho` client is created for most modes. `mqtt-homie` is the exception: it creates one client per sensor, each with its own Homie `$state` last-will. `thingsboard-json` uses per-sensor username authentication on every publish, via `username_pw_set` and `reconnect`, and does not start the network loop.
4. **Sensor initialisation.** Each `name@location = MAC` entry becomes an entry in the `flores` OrderedDict, holding a `MiFloraPoller` and metadata. Sensors with firmware below 3.1.9 are flagged. A failed initial connection is logged but does not stop startup.
5. **Discovery announcement.** This runs once per mode. For Home Assistant it publishes one retained config topic per sensor per parameter, using the `parameters` OrderedDict at the top of the file as the source of units and device classes.
6. **Poll loop.** For each sensor, the loop does up to 2 attempts at `fill_cache()` and `parameter_value()`. Each attempt is wrapped in the same tuple of exceptions (`IOError`, `BluetoothBackendException`, `BTLEException`, `RuntimeError`, `BrokenPipeError`). Results are published per mode, then the loop sleeps for `period` seconds. With `enabled = false` it runs one pass and exits.
7. **Systemd integration.** `sdnotify` sends `READY=1` and `STATUS=` updates. `template.service` is `Type=notify`, so these messages matter. Keep them intact when changing the startup or loop code.

Exit behaviour to be aware of: a failed MQTT `on_connect` calls `os._exit(1)` from the paho thread, not `sys.exit`.

## Other files

- `Dockerfile` copies only `miflora-mqtt-daemon.py` and `requirements.txt` into a two-stage image. Adding a new runtime file means updating the Dockerfile too.
- `template.service` assumes the code lives at `/opt/miflora-mqtt-daemon` and runs as the `daemon` user.
- `README.md` documents the reporting methods and integration examples (openHAB, ThingsBoard, Wiren Board). Update it when a mode's topics or payload change.
