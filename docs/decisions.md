# Decisions

Newest first.

| Date | Decision | Reason |
| --- | --- | --- |
| 2026-12-06 | Station becomes the hub in astro mode: GNSS, Sony BLE geotagging, shutter jack, X-sync input, laptop link | takes weight and power off the camera and the star tracker |
| 2026-12-06 | Laptop interfaces: ASCOM Alpaca, INDI via standard drivers, NMEA, serial shutter, SQM-LE/LU emulation | works with existing astro software without custom drivers |
| 2026-12-06 | Passive X-sync foot on the camera instead of an active module in astro mode | a few grams, no battery |
| 2026-12-06 | Separate station, paired with camera-multigps | zenith-facing sensors must stay still and away from camera heat and noise |
| 2026-12-06 | Same platform as the shoe module (ESP32-S3, charger, firmware base) | design and maintain once |
| 2026-12-06 | TSL237 for SQM, not TSL2591 | same detector family as reference meters |
| 2026-12-06 | Licences: CERN-OHL-S-2.0 (hardware, docs), Apache-2.0 (firmware) | same as the shoe module |
