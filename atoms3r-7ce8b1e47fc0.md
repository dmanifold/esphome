# M5Stack AtomS3R (7CE8B1E47FC0)

## Identity
- Device: M5Stack AtomS3R (ESP32-S3-PICO-1-N8R8)
- MAC: `7C:E8:B1:E4:7F:C0`
- ESPHome name: `atoms3r-7ce8b1e47fc0`
- Friendly name: `M5Stack AtomS3R (7CE8B1E47FC0)`
- Config: `atoms3r-7ce8b1e47fc0.yaml`

## Notes
- Brought up from scratch (flashed as `atoms3r-temp`, then renamed to MAC-based name). This unit was previously on the network as `living-room-pyramid`.

## Onboard / configured components
- 0.85" 128x128 LCD (ST7735) over SPI (`mipi_spi`, CUSTOM init) — shows status screen (WiFi/IP/MAC/time) when "Display Color" is OFF; shows a solid color when "Display Color" is ON.
- LP5562 backlight controller (I2C `bsp_bus`, GPIO45 SDA / GPIO0 SCL, addr `0x30`) — exposed as "LCD Backlight".
- BMI270 IMU (I2C addr `0x68`) detected at bring-up; not configured as ESPHome entities.
- User button (GPIO41, inverted) — exposed to Home Assistant.
- WiFi / ESPHome API (encrypted) / OTA / logger / fallback AP (credentials via `!secret`).

## Variants / display notes
- Display panel works with the ST7735 CUSTOM init sequence (M5Stack reference). The built-in GC9107 preset and GC9107 path were tested and produced a blank screen on this unit.
- No known hardware faults documented.
