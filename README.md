# astro-sky-station

A tripod-mounted hub for astrophotography. It measures sky and weather conditions, drives dew heaters, and in **astro mode** takes over the jobs of the [camera-multigps](https://github.com/roxtaz/camera-multigps) shoe module: GNSS position and time, Sony Bluetooth geotagging, shutter cable and exposure log. The camera then carries no electronics, only cables, which keeps weight and power off the camera and the star tracker.

It talks to astronomy software on a laptop through standard interfaces: ASCOM Alpaca, INDI, NMEA and a serial shutter cable.

> Status: **concept** (v0.2). See [docs/concept.md](docs/concept.md) and [docs/astro-software-integration.md](docs/astro-software-integration.md).
>
> 🇷🇴 Pe scurt, în română: [docs/README.ro.md](docs/README.ro.md)

> **Testing scope:** the station is tested only together with the three cameras of the camera-multigps project (Sony α7 III, Canon EOS 5D Mark III, Canon EOS 650D) and with the author's own equipment. Other setups are untested.

## Operating modes

| Mode | On the camera | On the tripod |
| --- | --- | --- |
| **Field** (no laptop) | camera-multigps shoe module, on its own battery | station optional (sky data, heaters) |
| **Astro** (with laptop) | cables only; optional passive X-sync foot (a few grams) | station does GNSS, geotagging, trigger, exposure log, sky data, heaters |

## Functions

| Function | How | Status |
| --- | --- | --- |
| Sky brightness, mag/arcsec² (SQM) | TSL237 + IR-cut filter + ~20° lens; also speaks the Unihedron SQM-LE/LU protocol | concept |
| Cloud cover | MLX90614 sky − ambient temperature | concept |
| Temperature, humidity, dew point, pressure | SHT45 + BMP390 | concept |
| Storm warning, distance to lightning | AS3935 | concept |
| Dew heaters, 2 channels | PWM MOSFETs, 5 V USB straps | concept |
| GNSS position + UTC + 1 PPS | u-blox GNSS module | concept |
| Live geotagging for Sony bodies | Sony BLE location service, from the tripod leg | concept |
| Shutter and Bulb by cable | 2.5 mm jack, optocouplers; same cables as camera-multigps | concept |
| Exposure log with GNSS time | X-sync input from a passive shoe foot | concept |
| Laptop link | USB-C (NMEA, serial shutter, console) and Wi-Fi (ASCOM Alpaca) | concept |

## Repository layout

```
docs/        concept, astro software integration, link protocol, decisions
hardware/    KiCad project
firmware/    ESP-IDF firmware (shares modules with camera-multigps)
enclosure/   station enclosure, optical windows, passive X-sync foot
```

## License

- Hardware (`hardware/`, `enclosure/`) and documentation: [CERN-OHL-S-2.0](LICENSE-HARDWARE)
- Firmware and software: [Apache-2.0](LICENSE)

SQM is a trademark of Unihedron. ASCOM and Alpaca are trademarks of the ASCOM Initiative. This project is not affiliated with Unihedron, the ASCOM Initiative, Sony or Canon.
