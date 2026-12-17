# Device: M5Stack Atom Matrix (10061C0B007C)

Installed **M5Stack Atom Matrix** device (Atom series core).

- M5Stack device: Atom Matrix v1 (SKU C008-B) — https://docs.m5stack.com/en/core/Atom-Matrix
- Device-family reference: [`atom-matrix.md`](atom-matrix.md)
- ESPHome config: `esphome/atom-matrix-10061c0b007c.yaml`
- `esphome.name`: `atom-matrix-10061c0b007c` (unchanged)
- Friendly name: `M5Stack Atom Matrix (10061C0B007C)` (unchanged)

## Device / board composition (M5Stack verbiage)
- **Device**: Atom Matrix v1 (5x5 WS2812C-2020 RGB LED matrix, programmable button, IR).
- **Board/SoC running the device**: ESP32-PICO-D4 (4MB flash, no PSRAM). Datasheet: [`../datasheets/ESP32-PICO-D4_Datasheet.pdf`](../datasheets/ESP32-PICO-D4_Datasheet.pdf).
- **On-board IMU (device revision identifier)**: MPU6886 6-axis (I2C 0x68) — v1. Datasheet: [`../datasheets/MPU6886_Datasheet.pdf`](../datasheets/MPU6886_Datasheet.pdf).
- Internal I2C bus: SDA GPIO25 / SCL GPIO21 (`imu_bus`, shared with attachments).

## Install identity
- MAC (eFuse, hardware ID): `10:06:1C:0B:00:7C`
- IP (observed): `10.0.1.121` (WiFi SSID MacGyver)

## Config structure
- Uses shared packages (no inline credentials; `!secret` refs in common blocks):
  - `common/blocks/connectivity.yaml`
  - `common/blocks/diagnostics.yaml`
  - `common/blocks/boards/atom-matrix.yaml`
  - `common/features/atom-matrix/leds.yaml`
  - `common/features/atom-matrix/button.yaml`
- Voice Pyramid attachment feature (`common/features/atom-matrix/voice-pyramid.yaml`) was tested then removed (reverted to basic). See [`../attachments/voice-pyramid.md`](../attachments/voice-pyramid.md).
