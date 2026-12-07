# AGENTS.md

Guidance for AI coding agents working in this repository.

## What this project is

A native Home Assistant **custom integration** (HACS-installable) for the
**Fellow Stagg EKG+** electric kettle. It controls the kettle directly over
Bluetooth LE using Home Assistant's built-in Bluetooth stack (local adapter or
ESPHome Bluetooth proxy). There is **no separate server/bridge/add-on** - this
replaces the older Homebridge plugin + Pi BLE server approach.

Domain: `stagg_ekg_plus`. Target: Home Assistant 2026.x (Python 3.13+).

## Repository layout

```
custom_components/stagg_ekg_plus/
  __init__.py        # setup/unload; entry.runtime_data = StaggCoordinator; options update listener reloads entry
  manifest.json      # BT matchers (service 1820 + local_name FELLOW*), iot_class local_push
  const.py           # DOMAIN, MANUFACTURER, MODEL, connection-mode + poll + timer constants
  api.py             # PURE protocol codec + StaggClient. NO Home Assistant imports.
  coordinator.py     # StaggCoordinator: BLE conn + reconnect + keep-alive + on-demand + optional poll
  config_flow.py     # Bluetooth auto-discovery + manual user step + options flow (connection mode + poll interval)
  entity.py          # StaggEntity base (device info, availability)
  climate.py         # target temp + heat/off; follows kettle F/C unit
  switch.py          # power
  sensor.py          # current temp (None when off), target temp, auto-off timer, rssi (diag, opt-in)
  binary_sensor.py   # holding (0x06), on-base (0x08), hold-enabled (0x01, opt-in), reachable (diag)
  strings.json, translations/en.json
  brand/             # bundled icon.png + logo.png + dark_logo.png (HA 2026.3+ local brand images)
hacs.json
tools/scan.py        # standalone BLE scanner to find the kettle
tools/probe.py       # standalone connect/auth/notify decoder (calibration)
.claude/rules/       # area guidance, loaded by path (see below)
.claude/skills/      # procedures (release)
```

## Area guidance

Read the matching file before you edit that area. Claude Code loads each one
when it reads a file under its `paths:`.

- `.claude/rules/protocol.md`: BLE protocol facts verified on real hardware.
  Covers `api.py`, `tools/` and `tests/test_api.py`.
- `.claude/rules/connection.md`: reconnect, connection mode, keep-alive, idle
  disconnect, background poll, entity availability and the Reachable sensor.
  Covers `coordinator.py`, `entity.py`, `const.py`, `config_flow.py`,
  `binary_sensor.py`, `__init__.py` and `manifest.json`.
- `.claude/skills/release/SKILL.md`: how to cut a release.
- `README.md` holds the entity table, known limitations, the `0x04` and `0x06`
  frame notes and the credits.

## Key architectural rules

- **`api.py` must stay free of Home Assistant imports.** It is the protocol
  codec and is exercised both by `tools/probe.py` (standalone) and by the HA
  coordinator. Keep all HA-specific logic in `coordinator.py` and the platforms.
- The coordinator injects an HA-managed connection: it calls
  `bleak_retry_connector.establish_connection(...)` then `StaggClient.start(client)`.
  `StaggClient.connect()` is the standalone-only convenience path.
- State is push-based: notifications -> `coordinator.async_set_updated_data(state)`.

## Build / test commands

```bash
# one-time
python3 -m venv .venv && .venv/bin/pip install bleak pytest

# syntax check everything
.venv/bin/python -m py_compile custom_components/stagg_ekg_plus/*.py tools/*.py

# unit tests (pure protocol codec; no Home Assistant needed)
.venv/bin/python -m pytest tests/test_api.py -q

# full suite incl. HA config/options flow tests (heavier; pulls in HA + the
# bluetooth/usb component deps via pytest-homeassistant-custom-component)
.venv/bin/pip install -r requirements_test.txt
.venv/bin/python -m pytest tests/ -q

# find the kettle (Linux shows MAC; macOS shows a per-host UUID)
.venv/bin/python tools/scan.py

# read-only decode (calibration); add --power on/off --temp N to write
.venv/bin/python tools/probe.py --duration 25
```

`tests/test_config_flow.py` covers the config + options flows via
pytest-homeassistant-custom-component; `tests/conftest.py` stubs the bluetooth
manager's D-Bus system-history load so the `bluetooth` dependency sets up in CI/
on macOS. CI runs everything via `.github/workflows/validate.yml` (the `tests`
job installs `requirements_test.txt`).

## Conventions

- US English spelling; plain ASCII only in source files (no em-dashes, smart
  quotes, or non-ASCII glyphs). Use `--`, `'`, `"`, `^2`, `x`.
- Follow current HA integration patterns (mirror `yalexs_ble`):
  `type StaggConfigEntry = ConfigEntry[StaggCoordinator]`, `entry.runtime_data`,
  `AddConfigEntryEntitiesCallback`, frozen kw_only entity descriptions,
  `dr.CONNECTION_BLUETOOTH` for device connections.
- Do not reintroduce a separate server/add-on; keep the single-integration design.
