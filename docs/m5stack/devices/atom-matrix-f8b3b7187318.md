# Device: M5Stack Atom Matrix (F8B3B7187318)

Installed **M5Stack Atom Matrix** device (Atom series core).

- M5Stack device: Atom Matrix v1.1 (SKU C008-B-V11) — https://docs.m5stack.com/en/core/Atom-Matrix_v1.1
- Device-family reference: [`atom-matrix.md`](atom-matrix.md)
- ESPHome config: `esphome/atom-matrix-f8b3b7187318.yaml`
- `esphome.name`: `atom-matrix-f8b3b7187318` (unchanged)
- Friendly name: `M5Stack Atom Matrix (F8B3B7187318)` (unchanged)

## Device / board composition (M5Stack verbiage)
- **Device**: Atom Matrix v1.1 (5x5 WS2812C-2020 RGB LED matrix, programmable button, IR).
- **Board/SoC running the device**: ESP32-PICO-D4 (4MB flash, no PSRAM). Datasheet: [`../datasheets/ESP32-PICO-D4_Datasheet.pdf`](../datasheets/ESP32-PICO-D4_Datasheet.pdf).
- **On-board IMU (device revision identifier)**: BMI270 6-axis (I2C 0x68) — v1.1. Datasheet: [`../datasheets/BMI270_Datasheet.pdf`](../datasheets/BMI270_Datasheet.pdf).
- Internal I2C bus: SDA GPIO25 / SCL GPIO21 (`imu_bus`, shared with attachments).

## Install identity
- MAC (eFuse, hardware ID): `F8:B3:B7:18:73:18`
- IP (observed): `10.0.1.133` (WiFi SSID MacGyver)

## Config structure
- Uses shared packages (no inline credentials; `!secret` refs in common blocks):
  - `common/blocks/connectivity.yaml`
  - `common/blocks/diagnostics.yaml`
  - `common/blocks/boards/atom-matrix.yaml`
  - `common/features/atom-matrix/leds.yaml`
  - `common/features/atom-matrix/button.yaml`
- Voice Pyramid attachment feature (`common/features/atom-matrix/voice-pyramid.yaml`) was tested then removed (reverted to basic). See [`../attachments/voice-pyramid.md`](../attachments/voice-pyramid.md).
