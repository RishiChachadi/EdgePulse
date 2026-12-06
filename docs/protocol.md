# EdgePulse telemetry protocol

## Version 1 (v0.6 firmware milestone)

Packet length: 12 bytes. Multibyte numeric values use little-endian byte order.

| Offset (zero-based) | Size | Field | Encoding |
| --- | ---: | --- | --- |
| 0 | 1 | Marker | 0xA5 |
| 1 | 1 | Protocol version | 0x01 |
| 2–3 | 2 | Sequence | Unsigned 16-bit |
| 4–5 | 2 | Temperature | Signed 16-bit, Celsius × 10 |
| 6–7 | 2 | Humidity | Unsigned 16-bit, percent × 10 |
| 8–9 | 2 | Light | Unsigned 16-bit raw reading |
| 10 | 1 | Flags | Bit 0: sensor valid; bit 1: warning |
| 11 | 1 | Checksum | XOR of bytes 0 through 10 |

Divide the decoded temperature and humidity integers by 10 to recover the original units. Temperature must be interpreted as signed to preserve negative values. Light is a raw sensor reading, not a calibrated lux value.

## Receiver validation

1. Check packet length before accessing fields.
2. Check the marker and supported protocol version.
3. Recompute the XOR checksum and compare it with byte 11.
4. Decode fields with the correct signedness and byte order.
5. Validate sensor values and status flags before accepting readings.

The checksum is intended to catch some accidental corruption; it is neither a cryptographic integrity check nor authentication.

## Sequence tracking

The sequence counter wraps after 65535. For successive packets from the same device within the same uninterrupted session, calculate the unsigned modular difference:

```text
delta = (current - previous) mod 65536
```

A difference of zero indicates a repeated sequence value; one indicates normal progression. A larger forward difference can indicate missed packets, but reordered messages and device restarts must be handled separately. Track sequence state per device and reset it when a new device session is established. The current packet does not include a boot/session ID.

MQTT QoS and application-level sequence validation serve different purposes. Delivery guarantees do not eliminate the need for duplicate handling or application-specific validation.

## Scope

This reference is based on the prior v0.6 development session. Confirm the layout and any newer flags against the original source before treating it as a stable interface.
