# M5Stack Atom Matrix (device family)

- Official docs (M5Stack): 
  - Atom Matrix v1 (SKU C008-B): https://docs.m5stack.com/en/core/Atom-Matrix
  - Atom Matrix v1.1 (SKU C008-B-V11): https://docs.m5stack.com/en/core/Atom-Matrix_v1.1
- Local PDFs: [`../datasheets/Atom-Matrix.pdf`](../datasheets/Atom-Matrix.pdf), [`../datasheets/Atom-Matrix_v1.1.pdf`](../datasheets/Atom-Matrix_v1.1.pdf)

## M5Stack terminology / composition

**Atom Matrix** is an M5Stack **Atom series device** (core). It is a compact development device with an on-board ESP32 module/SoC, 5x5 RGB LED matrix, button, IR, IMU, and Grove/Pin headers for expansion. Attachments/bases (e.g. Voice Pyramid) can be connected to the Atom.

### Board / SoC (runs the device)
- **ESP32-PICO-D4** (Espressif) — dual-core Xtensa LX6, Wi-Fi, 4MB flash integrated in the PICO package. No PSRAM.
- Datasheet (local): [`../datasheets/ESP32-PICO-D4_Datasheet.pdf`](../datasheets/ESP32-PICO-D4_Datasheet.pdf) (if downloaded).

### Device revisions (same Atom Matrix form factor, different IMU)
| Device | IMU (on-board sensor) | Notes |
|---|---|---|
| Atom Matrix v1 (C008-B) | **MPU6886** 6-axis (I2C 0x68) | Original revision. |
| Atom Matrix v1.1 (C008-B-V11) | **BMI270** 6-axis (I2C 0x68) | IMU revision change; otherwise same device class/pinout. |

IMU datasheets: [`../datasheets/MPU6886_Datasheet.pdf`](../datasheets/MPU6886_Datasheet.pdf) (if downloaded), [`../datasheets/BMI270_Datasheet.pdf`](../datasheets/BMI270_Datasheet.pdf).

### On-board peripherals (device)
- 5x5 RGB LED matrix: WS2812C-2020 on **GPIO27**.
- Programmable button: **GPIO39** (active low). IR TX: **GPIO12**.
- Internal I2C bus: **SDA GPIO25 / SCL GPIO21** (IMU and external attachments share this bus).
- Grove PORT.CUSTOM (HY2.0-4P): GND, 5V, G26 (yellow), G32 (white).
- Exposed GPIOs: G19, G21, G22, G23, G25, G33 (+ Grove G26/G32). 6-pin header: 3V3, G22/MOSI, G19/SCL, G23/MISO, G33/SDA, GND.

## ESPHome notes (this install)
- Board package: `esphome/common/blocks/boards/atom-matrix.yaml` (`esp32dev` / `m5stack-atom`, `imu_bus` SDA25/SCL21; IMU v1/v1.1 probe).
- Features: `esphome/common/features/atom-matrix/leds.yaml`, `button.yaml`.
- Attachments: see [`../attachments/voice-pyramid.md`](../attachments/voice-pyramid.md) (Voice Pyramid base, experimental).

## Installed devices
- [`atom-matrix-10061c0b007c.md`](atom-matrix-10061c0b007c.md) — v1 / MPU6886
- [`atom-matrix-f8b3b7187318.md`](atom-matrix-f8b3b7187318.md) — v1.1 / BMI270
