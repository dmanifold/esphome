# GeekMagic SmallTV (244CAB6CB028)

## Identity
- Device: GeekMagic SmallTV (ESP8266 ESP-12E)
- MAC: `24:4C:AB:6C:B0:28` (from config)
- ESPHome name: `geekmagic-smalltv-244cab6cb028`
- Friendly name: `GeekMagic SmallTV (244CAB6CB028)`
- Config: `geekmagic-smalltv-244cab6cb028.yaml`

## Onboard / configured components
- 1.54" 240x240 ST7789V SPI display (hardware SPI) with PWM backlight on GPIO5.
- Local web server (port 80) and factory reset button (optional building blocks).
- WiFi / ESPHome API (encrypted) / OTA / logger / fallback AP (credentials via `!secret`).

## Connected data / behavior
- Display pages: Diagnostics, Clock Only, Weather and Time, Solar Power (per config).
- Uses Home Assistant/Met Office sensor entities as data sources (weather/temperature/precipitation) via substitutions.

## Variants / notes
- No known hardware faults documented.
