---
paths:
  - "custom_components/stagg_ekg_plus/api.py"
  - "tools/**"
  - "tests/test_api.py"
---

# Kettle BLE protocol

These facts are verified against real hardware.

- GATT service `00001820-0000-1000-8000-00805f9b34fb`,
  characteristic `00002a80-...` (write + notify).
- Protocol lineage: shares the Acaia / pyacaia BLE family (the old-style Acaia
  scales use this same char `00002a80` and the same `0xefdd` header; see
  `zweckj/aioacaia`). The Stagg uses a SIMPLIFIED variant: state frames are just
  `efdd <type> <payload>` with NO length byte and NO trailing checksum (Acaia's
  canonical `efdd cmd length payload ck1 ck2` does not apply here). VERIFIED by
  live capture 2026-06-22 (tools/probe.py): each frame arrives as two
  notifications -- a 3-byte header `efdd<type>` then the payload. Payloads are
  tiny (3-4 bytes), values often sent twice. Decoded table: 00 power `010100`;
  01 hold-button `010100`; 02 target `d001d001` (208F,unit); 03 current
  `53015301` (83F,unit); 04 auto-off `00000000` (16-bit LE x2); 05 marker
  `ffffffff`; 06 hold-mode `000000`; 07 reserved `000000`; 08 base `010100`
  (01=on base) plus the oversized auth echo `09640202...` (ignored). So
  separator-split `parse_frames` is correct; do NOT add length-aware parsing
  (it would read a data byte as a length). False-separator risk ~0: every value
  is range-bounded below 0xef (temps cap 0xd4, auto-off max 0x0e10).
- The kettle streams the frames in a fixed cycle: 04 05 03 02 00 01 06 07 08.
  A lost notification puts a header on the next frame's payload (e.g. the
  target read as the current temperature). `_handle_notify` applies a frame
  only when the frame after it is its successor in `_CYCLE`.
- Advertised name: `FELLOW` + last 2 MAC bytes (e.g. `FELLOW46B9`).
- On connect, send the fixed auth frame `INIT_SEQUENCE` before commands work.
- All frames (rx and tx) start with separator `0xefdd`. Notifications arrive
  fragmented mid-frame; buffer across notifications (see `parse_frames`).
- Command frame: `ef dd 0a <seq> <type> <value> <checksum> <type>`
  (type 0x00 power, 0x01 temp; checksum = (seq+value) & 0xff; seq increments).
- Temp frames send `[value, unit]` twice for redundancy. Unit byte:
  `01` = Fahrenheit, `00` = Celsius. Ranges: F 104-212, C 40-100.
- `current_temp` reads 0 C while the kettle is not measuring: `0x20` (32) in
  Fahrenheit, `0x00` in Celsius (verified live 2026-11-05 across a unit switch
  while off). It reads this when powered off OR when powered on but lifted off
  the base. `api.py` decodes it to `current_temp = None` (entities report
  unavailable in both cases). A real 32 C reading stays 32.
- State frame types: 0x00 power, 0x01 hold BUTTON, 0x02 target temp+unit,
  0x03 current temp+unit, 0x04 auto-off countdown (16-bit LE seconds, sent as
  [lo,hi] twice; 3600 = 60 min with the hold slider on, 300 = 5 min without it,
  counts down to 0 then the kettle powers off; 0 when not in a hold window),
  0x05 marker (ffffffff), 0x06 hold MODE (keep-warm), 0x07 reserved (000000),
  0x08 base presence.
  0x05 and 0x07 are verified constant across every EKG+ state (nothing to decode).
- `hold` (0x06) is True once at target and maintaining, including the 5-min
  post-hold window with the slider off. It is False while heating up or off.
  It drives the Holding binary sensor.
- `hold_button` (0x01) is the physical hold slider position. It pulses when the
  element cycles at setpoint, so Hold enabled is disabled by default.
- **0x08 is inverted vs intuition: byte `0x01` = ON BASE, `0x00` = lifted off
  base** (verified by physical lift test). `api.py` exposes `lifted = not byte`.
- The one-time auth echo also arrives as an oversized `0x08` frame; the periodic
  state frame is exactly 3 bytes. `api.py` guards on length.
- No BLE write command for hold or units exists in any reverse-engineering
  reference. Both are physical-only on this kettle.
- Only one BLE connection is allowed at a time. Any old Homebridge/Pi BLE server
  must be stopped before HA (or the probe) can connect.

## Tests

When changing `api.py`, run `tests/test_api.py` (build_*_command must reproduce
captured frames; parse_frames+apply_frame must decode a real capture). The codec
tests load `api.py` standalone by path, so they run without Home Assistant.
