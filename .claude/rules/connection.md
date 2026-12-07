---
paths:
  - "custom_components/stagg_ekg_plus/__init__.py"
  - "custom_components/stagg_ekg_plus/coordinator.py"
  - "custom_components/stagg_ekg_plus/entity.py"
  - "custom_components/stagg_ekg_plus/const.py"
  - "custom_components/stagg_ekg_plus/config_flow.py"
  - "custom_components/stagg_ekg_plus/binary_sensor.py"
  - "custom_components/stagg_ekg_plus/manifest.json"
---

# Connection and reachability

## Reconnect

- Reconnection is driven by the bluetooth advertisement callback
  (`async_register_callback`) for instant reconnect, plus an exponential backoff
  retry loop (`async_call_later`) so an idle kettle that stopped advertising is
  still recovered. When no current advertisement is cached the coordinator falls
  back to the last known BLEDevice (`async_last_service_info`) for a directed
  connect. `update_interval=None` (no polling).
- On every successful connect the coordinator records `time.monotonic()`; on
  disconnect it logs how long the link was held (`_format_duration`) at INFO.

## Connection mode (user option)

- Set via the Configure dialog (options flow, `StaggOptionsFlow`). Option key
  `CONF_CONNECTION_MODE` in `entry.options`; values `on_demand` (default) or
  `persistent`. Changing it triggers `_async_update_listener` ->
  `async_reload(entry_id)`, so the coordinator is rebuilt with the new mode.
- A single predicate `StaggCoordinator._wants_connection()` gates all
  connection-holding behavior (advertisement auto-connect, backoff reconnect,
  keep-alive). Persistent: always True. On-demand: True only while
  `self.data.power` (kettle on).
- **Keep-alive watchdog** (`KEEP_ALIVE_TIMEOUT`, 20s): every state change rearms
  it via `_reset_keepalive`. When it fires it rearms again if
  `StaggClient.last_rx` (the last notification) is under 20s old, because an
  idle kettle repeats an unchanged state that never reaches `_handle_state`.
  Otherwise the link is treated as stale
  (`_stale_disconnect = True`) and dropped (`_client.disconnect()`), which routes
  through `_on_disconnect` -> `_schedule_reconnect`. Runs whenever
  `_wants_connection()` and connected.
- **On-demand idle disconnect** (`ON_DEMAND_DISCONNECT_DELAY`, 10s): when the
  kettle reports power off, `_schedule_idle_disconnect(reset=False)` arms a
  one-shot timer (reset=False so the kettle's periodic off-state frames do not
  keep pushing it out). `_idle_disconnect_fired` disconnects; `_on_disconnect`
  gates reconnect SOLELY on `_wants_connection()` (kettle off -> no reconnect),
  which also fixes the race where the timer fires just as the kettle comes on.
  Commands and `_ensure_connected` schedule it as a fallback; a resulting
  power-on state cancels it. `_schedule_idle_disconnect(delay=...)` takes a
  custom delay so a probe uses the shorter `PROBE_DISCONNECT_DELAY`.
- **Background poll (on-demand only, optional)**: option key `CONF_POLL_INTERVAL`
  in `entry.options` (string seconds; `POLL_INTERVAL_OPTIONS` = Off/60/120/300,
  default `0` = Off). While on-demand AND disconnected AND `not
  _wants_connection()` (kettle believed off), `_schedule_poll` arms
  `_poll_timer_fired` every interval. `_async_probe` sets `_probing = True` and
  calls `_ensure_connected`; connect failures log at debug (expected for an off
  kettle). On a successful connect the normal `_handle_state` path decides: power
  on clears `_probing` and keeps the link (becomes a live session); power off
  arms the idle disconnect with `PROBE_DISCONNECT_DELAY` (5s) instead of 10s.
  `PROBE_DISCONNECT_DELAY` also bounds the wait for the first state frame on a
  kettle that turns out to be on, so it stays comfortably above the ~1s cadence.
  `_on_disconnect` reschedules the poll (and clears `_probing`) on an intentional
  drop; `_ensure_connected` cancels the poll timer on connect. Lets HA catch a
  physical power-on (advert carries no state) without persistent mode. No effect
  in persistent mode.
- Entity availability: `coordinator.available` = `is_connected` in persistent
  mode, and always True in on-demand. On demand, entities show the last-known
  state, or unknown before the first frame. A command then connects or raises
  `not_reachable`. With `data is not None` instead, HA rejected every tap after
  a restart and never called the integration (2026-11-08 outage). `entity.py` uses
  `super().available and self.coordinator.available`. `_on_disconnect` and a
  successful connect call `async_update_listeners()`, so a persistent-mode
  drop or reconnect shows up without waiting for a state change.

## Reachable sensor

- `StaggCoordinator.reachable`: None after setup, True while connected or
  recently heard, False after `REACHABLE_TIMEOUT` (300s) with neither.
  `_set_reachable` logs one WARNING on each change to False and one INFO on
  recovery. `StaggReachableSensor` (connectivity, diagnostic) shows it and stays
  available in every mode.
- `_check_reachable` runs every minute. It reads the time of the last
  advertisement HA stored (`async_last_service_info(...).time`) and the end of
  the last connection (`_last_seen`). HA calls the advertisement callback only
  when the data changes, so the callback alone cannot show the kettle is alive.
- Only advertisements stamped after `_started` count. At startup HA restores its
  Bluetooth cache with the startup time, so a dead kettle would otherwise look
  alive. All reachability times use `bluetooth.MONOTONIC_TIME`, HA's clock.
- An idle kettle on the base advertised about 11 times a second, with a largest
  gap of 8s during a poll connect (2026-11-09, local adapter). The 300s window
  is far above that.
- On demand, a `BleakError` or `TimeoutError` from the first connect in
  `async_start` logs one WARNING and setup continues. HA logs a failed setup
  only at INFO and creates no entities. Persistent mode still raises.
- `manifest.json` `loggers` lists only `bleak_retry_connector`. With `bleak`
  listed, Enable debug logging wrote 34,958 BlueZ RSSI lines in 5 minutes
  (2026-11-09).
