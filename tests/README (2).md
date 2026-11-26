# Tests and Verification

This directory is for automated software tests, representative telemetry data, and repeatable laboratory verification procedures.

## Test categories

- **Telemetry parsing:** valid frames, truncated frames, corrupt data, missing fields, and unexpected channel IDs.
- **Numerical conversions:** raw sensor readings to mA/mV/mW, signed values, calibration constants, and overflow handling.
- **Fault handling:** unresponsive sensor, disconnected serial port, stale measurements, and reboot/reconnection.
- **Performance:** actual sampling interval, conversion timing, UART utilization, frame loss, and end-to-end latency.
- **Hardware:** compare readings against a reference instrument under known, current-limited loads.

## Recommended first tests

1. Make sample telemetry records for one or two channels.
2. Test the desktop parser without a physical board.
3. Add unit tests for conversion helpers and invalid frames.
4. Record one measured hardware experiment with setup details, expected values, and actual results.
5. Repeat tests after changing MCU timing, channel count, or protocol format.

## Suggested future files

- `test_protocol.py` — parsing and validation tests.
- `sample_telemetry.jsonl` — input frames for demo/testing.
- `test_report.md` — hardware test conditions and measurements.

The file names are examples; add them as the tests are implemented.

## Lab safety

For initial bench testing, use a current-limited supply and low-current loads. Do not pass high automotive currents through a solderless breadboard. Confirm common-ground and USB isolation considerations before connecting a PC to vehicle power electronics.
