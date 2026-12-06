# Concept v0.2

The station is the hub of the system when a laptop is used. It sits on a tripod leg, faces the zenith, measures the sky and weather, drives dew heaters and takes over every camera-side job of the camera-multigps shoe module, so the camera carries only cables.

## Operating modes

| Mode | Camera side | Station role |
| --- | --- | --- |
| Field, no laptop | camera-multigps on the shoe (own battery) | optional: sends sky data to the shoe module |
| Astro, with laptop | cables only; optional passive X-sync foot | hub: GNSS, Sony BLE geotagging, trigger, exposure log, sky data, heaters, laptop link |

The camera accepts location from one device only. In field mode the shoe module links location; in astro mode the station does. The firmware checks this: the station does not start a camera BLE link while a shoe module is connected to it.

## Requirements

| Requirement | Target |
| --- | --- |
| Placement | tripod-leg clamp or 1/4" thread, sensors facing the zenith, within ~2 m of the camera |
| Power | USB-C 5 V from a power bank or the laptop; small LiPo to ride through power-bank swaps |
| Run time | whole night on a 10 000 mAh power bank, heaters at moderate duty |
| Laptop link | USB-C (NMEA, serial shutter, console) and Wi-Fi (ASCOM Alpaca); INDI through standard drivers |
| Camera links | Sony BLE location; 2.5 mm shutter jack; X-sync input jack |
| Update rate | sky and weather every 10 s; GNSS 1 Hz; lightning events immediately |
| Environment | −20 to +40 °C, dew-proof optical windows |

## Hardware

| Block | Part | Notes |
| --- | --- | --- |
| MCU | ESP32-S3-MINI-1-N8 | same as camera-multigps; BLE + Wi-Fi + USB OTG |
| GNSS | u-blox MAX-M10S + external active patch antenna on the lid (or SAM-M10Q) | external antenna sits on top, away from heaters |
| Sky brightness | ams TSL237 + Hoya CM-500 (or similar) IR-cut + ~20° FWHM lens | temperature-compensated; calibrated against a reference meter |
| Sky temperature | Melexis MLX90614, narrow-FOV variant | Ge or HDPE window |
| Ambient T / RH | Sensirion SHT45 | ventilated radiation shield |
| Pressure | Bosch BMP390 | weather trend |
| Lightning | ams AS3935 + coil antenna | away from switching regulators |
| Heaters | 2 × logic-level MOSFET, PWM, USB-A outputs ~1 A each | optional DS18B20 probes on the straps |
| Shutter output | 2 × optocoupler, 2.5 mm TRS jack | same cables as camera-multigps (Sony Multi/Micro USB, Canon E3, Canon N3) |
| X-sync input | optocoupler, 2.5 mm jack | cable to the passive shoe foot |
| Power | USB-C sink, power path + LiPo charger, 3V3 regulator | heaters fed directly from 5 V |
| UI | button, status LED with astro mode | |

```
USB-C 5 V ─► power path + LiPo ─► 3V3 ─► ESP32-S3-MINI-1 ◄─UART─ MAX-M10S ◄─ patch antenna
   │                                       │ I²C: SHT45, BMP390, MLX90614, AS3935
   ├─► heater MOSFETs ─► 2 × USB-A          │ PCNT: TSL237
   │                                       │ jack: shutter/focus out, X-sync in
   └── USB data to laptop ◄────────────────┘ BLE: Sony camera, shoe module · Wi-Fi: Alpaca
```

## Passive X-sync foot

A plastic ISO 518 foot with only the centre contact and a thin cable to the station's X-sync jack. A few grams, no battery, no electronics. It gives each exposure an exact GNSS timestamp. The camera short-circuits the contact to ground during the exposure, so the station only needs a pull-up and an optocoupler.

## Firmware

Shared with camera-multigps (same modules, built for two boards): GNSS driver and GPX log, Sony and Canon BLE location drivers, cable trigger and intervalometer, exposure log, geotag merge script. Station-only modules: sensors and SQM computation, heater control, Alpaca server, SQM-LE/LU emulation, NMEA and serial-shutter emulation over USB. See [astro-software-integration.md](astro-software-integration.md).

## Open questions

- ESP-NOW vs BLE for the station ↔ shoe module link.
- Calibration reference for SQM (borrowed SQM-L or photometry from images).
- Heater power: 5 V straps only, or a 12 V output via USB-PD.
- Whether one ESP32-S3 can run BLE camera link, Wi-Fi Alpaca and USB device at the same time without timing problems (test early).
