# Astronomy software integration

The station uses interfaces that astronomy programs already support, so no program-specific drivers are needed.

## Interfaces

| Interface | Transport | Used by |
| --- | --- | --- |
| ASCOM Alpaca | Wi-Fi (HTTP, UDP discovery) | NINA, SharpCap, ASCOM clients; cross-platform |
| INDI | through standard INDI drivers (gpsd, SQM, weather via Alpaca bridge) | KStars/Ekos on Linux and macOS |
| NMEA 0183 + 1 PPS | USB CDC serial | anything that reads a GPS: location and time for the laptop |
| Serial shutter (DTR/RTS) | USB CDC serial | Bulb exposures for Canon DSLRs in NINA, APT, BackyardEOS |
| Unihedron SQM-LE/LU protocol | USB CDC serial or TCP | existing SQM drivers and logging tools |

## Mapping of functions

| Function | Exposed as |
| --- | --- |
| Sky brightness, sky quality | Alpaca ObservingConditions `SkyBrightness`, `SkyQuality`; SQM-LE/LU emulation |
| Sky temperature, cloud cover | ObservingConditions `SkyTemperature`, `CloudCover` |
| Temperature, humidity, dew point, pressure | ObservingConditions `Temperature`, `Humidity`, `DewPoint`, `Pressure` |
| Rain | ObservingConditions `RainRate` (0 / >0) |
| Safe / unsafe (rain, clouds over threshold, lightning closer than set distance) | Alpaca SafetyMonitor `IsSafe` |
| Dew heaters | Alpaca Switch: 2 channels, on/off and power 0–100 % |
| Site position and time | NMEA over USB; laptop time sync from NMEA + 1 PPS |
| Bulb shutter | serial shutter on USB; or the station's own intervalometer |
| Exposure log | downloaded after the session (USB or Wi-Fi), applied with the geotag-merge script |
| Lightning distance and count | Alpaca Switch read-only channels and the station's web page |

## Typical astro-mode setup

```
laptop ── USB ──► camera            (camera control by the astro program)
laptop ── USB ──► station           (NMEA, serial shutter, console)
laptop ~~ Wi-Fi ~~ station          (Alpaca: ObservingConditions, SafetyMonitor, Switch)
station ~~ BLE ~~ Sony camera       (live geotagging)
station ── 2.5 mm ──► camera        (shutter / Bulb, if not done over the camera's USB)
station ── 2.5 mm ── passive foot   (X-sync exposure log)
station ── USB-A ──► dew straps
```

## Notes

- The camera has one USB port: when the astro program controls it, the station triggers only by cable.
- Canon DSLRs get coordinates in FITS/XISF headers from the astro program; RAW files get them from the exposure log.
- NINA runs on Windows only; on macOS use KStars/Ekos (INDI) or Alpaca clients.
