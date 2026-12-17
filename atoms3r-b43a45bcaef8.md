# M5Stack AtomS3R (B43A45BCAEF8)

## Identity
- Device: M5Stack AtomS3R (ESP32-S3-PICO-1-N8R8) on M5Stack Voice Pyramid base
- MAC: `B4:3A:45:BC:AE:F8`
- ESPHome name: `atoms3r-b43a45bcaef8`
- Friendly name: `M5Stack AtomS3R (B43A45BCAEF8)`
- Config: `atoms3r-b43a45bcaef8.yaml`

## Notes
- Brought up from scratch (flashed as `atoms3r-temp`, then renamed to MAC-based name).
- Voice Pyramid base attached and configured (M5Stack AtomS3R Voice Pyramid satellite reference).

## Onboard / configured components
- 0.85" 128x128 LCD (ST7735) over SPI (`mipi_spi`, CUSTOM init) — M5 AtomS3R voice UI animations (idle/listening/thinking/replying/error/loading/timer).
- LP5562 backlight controller (I2C `bsp_bus`, GPIO45 SDA / GPIO0 SCL, addr `0x30`) — exposed as "LCD Backlight".
- BMI270 IMU (I2C addr `0x68`) present on AtomS3R hardware; not configured as ESPHome entities.
- User button (GPIO41, inverted) — exposed to Home Assistant; short press stops timer ringing.
- Voice Pyramid (ext I2C GPIO38/39): STM32 touch/RGB controller (`0x1A`, 4 touch inputs + swipe + 2 RGB strips), SI5351 clock (`0x60`, 6.144MHz MCLK), ES7210 ADC (`0x40`), ES8311 DAC (`0x18`), AW87559 amp (`0x5B`), Pi4IOE5V6408 GPIO expander (`0x43`).
- Voice: `esp_audio_stack` + `esp_aec` (fd_low_cost), microWakeWord (okay_nabu / hey_jarvis / stop), ESPHome voice assistant to Home Assistant, wake/timer/error sounds, sendspin + media player (HTTP/FLAC/Sendspin).
- WiFi / ESPHome API (encrypted) / OTA / logger / fallback AP (credentials via `!secret`).

## Variants / display notes
- Display panel works with the ST7735 CUSTOM init sequence (M5Stack reference). The built-in GC9107 preset and GC9107 path were tested and produced a blank screen on this unit.
- **Known fault:** display has physical/liquid damage (`B43A45BCAEF8` has a faulty display due to liquid damage). Display output may be unreliable/defective because of this damage; voice/touch/RGB/audio functions are configured independently.
