# Dashboard — PC Application

This directory contains the desktop-side application for receiving and visualizing Fuseboard Monitor telemetry from the STM32F303K8.

## Responsibilities

- Open a serial/virtual COM connection to the MCU.
- Parse incoming telemetry frames and validate required fields.
- Display current, voltage, power, and fuse state for each monitored channel.
- Plot live readings with timestamps and preserve session history.
- Show communication errors, sensor faults, and stale data clearly.
- Export collected measurements for later analysis (for example, CSV).

## Proposed technology

- Python 3
- `pyserial` for UART/USB serial communication
- Streamlit and Plotly, or another GUI/charting library selected after prototyping

The final dashboard framework has not yet been fixed.

## Initial development path

1. Create a Python virtual environment locally (`.venv/`, excluded from Git).
2. Write a simple serial reader that prints complete received messages.
3. Add a **demo mode** with simulated measurements so the app can be developed without the board.
4. Implement parsing and validation against the documented telemetry protocol.
5. Add a live view, time-series plots, and session export.
6. Test behavior during missing or malformed frames and serial disconnection.

## Data contract

Define the message format with the firmware team in [`../docs/`](../docs/README.md): framing, sequence number, timestamp, channel ID, units, validity flags, and checksums (if applicable). Do not assume all channels update simultaneously or that missing readings represent zero current.

## Suggested future files

- `serial_reader.py` — serial port and framing logic.
- `protocol.py` — message parser and validation.
- `app.py` — user interface.
- `requirements.txt` — reproducible dependencies.

Create these files when implementation begins; the names are suggestions rather than existing artifacts.
