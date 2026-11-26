# Documentation

This directory contains engineering documentation for Fuseboard Monitor so that both developers can trace design choices and reproduce hardware/software tests.

## What belongs here?

- **Architecture:** block diagram, data flow, and division of responsibilities between the MCU and the PC.
- **Hardware:** approved schematics or links to them, exact device part numbers, board revision, datasheets, and pin assignments.
- **Measurement channels:** load name, supply rail, fuse designation, INA part number, I2C address or ADC channel, shunt resistance, measurement range, and calibration values.
- **Telemetry protocol:** message framing, field definitions, units, timestamps, sequence numbers, and error reporting.
- **Timing and performance:** sampling frequencies, conversion times, frame sizes, UART baud rate, observed latency, and data loss.
- **Verification:** test setups, acceptance criteria, and decisions supported by measurements.

## Suggested documents

- `architecture.md` — complete system overview.
- `pinout.md` — MCU and board connections, including SWD and the PC serial link.
- `sensor-map.md` — one row per physical measurement channel.
- `uart-protocol.md` — agreed telemetry contract between firmware and dashboard.
- `bringup.md` — reproducible initial hardware setup and test instructions.
- `decisions.md` — important design choices and rationale.

These files do not need to exist until you have information to document.

## Source of truth

The previous Fuseboard PDR identifies protected power outputs, but **the number of fuses does not by itself determine the number of sensors**. Confirm the final monitoring PCB design, sensor placement, and revision before treating a channel map as final.

Record the version/date of every schematic and datasheet used. Keep obsolete design decisions marked as superseded instead of silently deleting their history.
