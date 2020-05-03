We are currently working on upgrades to the underlying FSK modem which will provide a more robust and flexible telemetry system.
As part of these changes, it will now be possible to use either 16 or 32 byte packets (though not at the same time!). This page documents the proposed telemetry format structure.

## Existing Format (22 bytes)

|Byte No. |Data Type|Size (bytes)|Description|
|---|---|---|---|
|0| uint8 |1| Payload ID (0-255) |
|1| uint16 | 2 | Sequence Number |
|3| uint8 | 1 | Time-of-day (Hours) | 
|4| uint8 | 1 | Time-of-day (Minutes) | 
|5| uint8 | 1 | Time-of-day (Seconds) |
|6| float | 4 | Latitude |
|10| float | 4 | Longitude |
|14 | uint16 | 2 | Altitude (m) |
|16 | uint8 | 1 | Speed (kts) |
|17 | uint8 | 1 | Satellites | 
|18 | int8 | 1 | Temperature (deg C) |
|19 | uint8 | 1 | Battery Voltage |
|20 | uint16 | 2 | CRC16-CCITT Checksum |

## Proposed 16-byte Format

## Proposed 32 byte format (Fixed portion)