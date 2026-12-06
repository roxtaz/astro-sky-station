# Link protocol to the shoe module (draft)

In field mode the station sends sky data to the shoe module. In astro mode the station works alone and the shoe module is not used.

The station broadcasts a small binary frame; the shoe module stores the latest frame and copies it into each exposure-log entry. Little-endian, versioned.

| Field | Type | Unit / scale |
| --- | --- | --- |
| version | u8 | 1 |
| station_id | u16 | |
| seq | u16 | rolling counter |
| utc_s | u32 | seconds since 1970 (from the shoe module's GNSS time, synced on link) |
| sqm | u16 | mag/arcsec² × 100 (0 = invalid) |
| sky_temp | i16 | °C × 100 |
| ambient_temp | i16 | °C × 100 |
| humidity | u16 | % × 100 |
| dew_point | i16 | °C × 100 |
| pressure | u16 | hPa × 10 |
| lightning_km | u8 | 0 = none, 1–40 = distance, 255 = out of range |
| flags | u8 | bit0 rain, bit1 cloudy, bit2 storm near, bit3 heater on, bit4 low battery |
| heater_duty | u8 × 2 | % per channel |

Rate: every 10 s, plus an immediate frame on lightning or a flag change.
