# EdgePulse

ESP32-based environmental telemetry prototype exploring embedded firmware, binary communication protocols and MQTT data delivery.

**Status:** v0.6 development milestone. The firmware and Python receiver have been exercised in development; the original source files and test suite have not yet been imported into this repository.

## Overview

EdgePulse collects temperature, humidity and ambient light readings, displays local sensor and diagnostic information, and transmits compact binary telemetry to a Python receiver. The project focuses on the communication and reliability layers of an IoT system rather than a cloud dashboard.

## System architecture

```mermaid
flowchart LR
    S[DHT22 and LDR] --> E[ESP32 sensor task]
    E --> D[OLED and status LEDs]
    E --> P[12-byte packet encoder]
    P --> M[MQTT broker]
    M --> R[Python subscriber and decoder]
    R --> V[Validation and sequence tracking]
```

## Development milestones

- ESP32 sensor interfacing and local OLED display in Wokwi.
- FreeRTOS tasks for sensor acquisition, interface updates and telemetry.
- Fixed-point encoding of readings in a 12-byte little-endian packet.
- XOR checksum, protocol marker, version and sensor status flags.
- Python-side decoding and validation.
- End-to-end binary MQTT publication and subscription demonstrated during development.
- Sequence-number wraparound, duplicate and missing-packet handling explored as reliability exercises.

The earlier development session reported ten passing decoder unit tests. These results have not been independently rerun from this repository.

## Hardware / simulation

| Component | Connection |
| --- | --- |
| DHT22 | GPIO 15 |
| LDR analog input | GPIO 34 |
| OLED display (I2C) | SDA 21, SCL 22 |
| Green LED | GPIO 25 |
| Red LED | GPIO 26 |
| Push button | GPIO 27 |

The project was developed using an ESP32 simulation in Wokwi. Physical hardware operation is not claimed here.

## Telemetry protocol

The v0.6 packet is exactly 12 bytes. It includes a marker, protocol version, sequence number, scaled temperature and humidity, light reading, flags and checksum.

See the [protocol reference](docs/protocol.md) for the field layout and validation considerations.

## Technology

ESP32, Arduino C++, FreeRTOS, Wokwi, MQTT, Python and binary serialization.

## Repository structure

| Directory | Purpose |
| --- | --- |
| [firmware/](firmware/) | ESP32 sketch and supporting firmware |
| [receiver/](receiver/) | Python MQTT subscriber and decoder |
| [simulation/](simulation/) | Wokwi circuit configuration |
| [tests/](tests/) | Automated protocol and receiver tests |
| [docs/](docs/) | Technical documentation |
| [assets/](assets/) | Demonstration screenshots and evidence |

The directories are scaffolded with import instructions; original source and test files are pending.

## Reproducing the project

The original firmware, circuit configuration, Python subscriber and test files must be imported before the project can be built or run from this repository. The documented architecture and protocol are provided as a reference, not a substitute for the original implementation.

Use a private or controlled MQTT broker for real data. The public test broker used during development is intended only for synthetic telemetry.

## Next steps

- Import the original source and Wokwi configuration.
- Add dependency manifests, build instructions and reproducible tests.
- Record a demonstration and verify packet handling on a clean checkout.
- Continue testing reconnect behavior, sequence handling and offline buffering.

