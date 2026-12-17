# M5Stack AtomS3R (B43A45BCAEF8)

## Identity
- Device: M5Stack AtomS3R (ESP32-S3-PICO-1-N8R8)
- MAC: `B4:3A:45:BC:AE:F8`
- ESPHome name: `atoms3r-b43a45bcaef8`
- Friendly name: `M5Stack AtomS3R (B43A45BCAEF8)`
- Config: `atoms3r-b43a45bcaef8.yaml`

## Notes
- Brought up from scratch (flashed as `atoms3r-temp`, then renamed to MAC-based name).

## Onboard / configured components
- 0.85" 128x128 LCD (ST7735) over SPI (`mipi_spi`, CUSTOM init) — shows status screen (WiFi/IP/MAC/time) when "Display Color" is OFF; shows a solid color when "Display Color" is ON.
- LP5562 backlight controller (I2C `bsp_bus`, GPIO45 SDA / GPIO0 SCL, addr `0x30`) — exposed as "LCD Backlight".
- BMI270 IMU (I2C addr `0x68`) present on AtomS3R hardware; not configured as ESPHome entities.
- User button (GPIO41, inverted) — exposed to Home Assistant.
- WiFi / ESPHome API (encrypted) / OTA / logger / fallback AP (credentials via `!secret`).

## Variants / display notes
- Display panel works with the ST7735 CUSTOM init sequence (M5Stack reference). The built-in GC9107 preset and GC9107 path were tested and produced a blank screen on this unit.
- **Known fault:** display has physical/liquid damage (`B43A45BCAEF8` has a faulty display due to liquid damage). Display output may be unreliable/defective because of this damage.
