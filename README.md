# Air Quality Monitoring

C/C++ microcontroller firmware for an undergraduate research device that samples air-quality sensors, timestamps readings, and drives a live display.

## Overview

This PlatformIO/Arduino project runs on an Arduino Nano (`nanoatmega328new`) and periodically reads:

- **Particulate matter:** PMS sensor (PM1.0 / PM2.5 / PM10)
- **CO2:** MH-Z19C sensor (active UART mode)
- **Temperature & humidity:** DHT22
- **Timestamp:** DS3231 RTC

Sensor readings are collected into a shared data structure and prepared for output to a serial-connected display (Nextion/LCD integration in progress).

## Hardware / Pin Mapping

- PMS sensor: software serial on pins `D2` (RX), `D3` (TX)
- MH-Z19C CO2 sensor: software serial on pins `D4` (RX), `D5` (TX)
- DHT22: `D6`
- DS3231 RTC: I2C (`A4` SDA, `A5` SCL)
- Calibration switch: `D12` (active-low, triggers CO2 calibration)

## Build

Requires [PlatformIO](https://platformio.org/).

```bash
pio run
```

To upload to a connected Nano:

```bash
pio run -t upload
```

## Notes

- Includes a small custom MH-Z19C/SC8 CO2 UART driver based on reverse-engineered frame details.
- CO2 calibration uses a configurable reference value (default: 600 ppm) when the calibration pin is grounded.
- The display output routine is currently a placeholder and needs to be completed for the target LCD/Nextion UI.
- Serial debug output can be enabled/disabled via `DEBUG` in `src/main.cpp`.
