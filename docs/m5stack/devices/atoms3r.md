# M5Stack AtomS3R (device family)

- Official doc (M5Stack): https://docs.m5stack.com/en/core/AtomS3R
- SKU: C126 / C126-V1B
- Local product PDF: [`../datasheets/AtomS3R.pdf`](../datasheets/AtomS3R.pdf)
- Schematics: [`../datasheets/AtomS3R_Schematics.pdf`](../datasheets/AtomS3R_Schematics.pdf)
- Model size: [`../datasheets/AtomS3R_Model_Size.pdf`](../datasheets/AtomS3R_Model_Size.pdf)
- Structure files (M5Stack GitHub): https://github.com/m5stack/M5_Hardware/tree/master/Products/C126_AtomS3R/Structures

> Not an installed device in this ESPHome config; documented here as a reference (relevant to Voice Pyramid / AtomS3R ecosystem).

## Description (M5Stack)

**AtomS3R** is a highly integrated IoT programmable controller based on the **ESP32-S3**. It embeds an **ESP32-S3-PICO-1-N8R8** SoC with integrated Wi-Fi, 8MB on-chip **Flash**, and 8MB **PSRAM**. It features a 0.85-inch color **IPS display** with a programmable button beneath it, an internal 5V-to-3.3V power circuit, and a built-in six-axis **BMI270** attitude sensor. A **USB Type-C** connector is provided for power supply and firmware downloading, along with a **HY2.0-4P** expansion port; six **GPIO** and power pins on the bottom make expansion easy. Compared with previous products, the **3D antenna** of **AtomS3R** has been enhanced, providing better performance and higher stability. With dimensions of just **24.0 x 24.0 x 12.9mm**, it is suitable for a variety of embedded smart-device applications.

## Composition (device vs board/SoC vs peripherals)

- **Device:** M5Stack AtomS3R (Atom series programmable controller).
- **Board/SoC running the device:** **ESP32-S3-PICO-1-N8R8** (Espressif) — Xtensa® 32-bit LX7 dual-core, 240MHz, integrated Wi-Fi, 8MB Flash, 8MB Octal PSRAM. Datasheet: [`../datasheets/ESP32-S3-PICO-1_Datasheet.pdf`](../datasheets/ESP32-S3-PICO-1_Datasheet.pdf) (ESP32-S3 general: [`../datasheets/ESP32-S3_Datasheet.pdf`](../datasheets/ESP32-S3_Datasheet.pdf)).
- **On-board peripherals:** 0.85" IPS TFT (128x128, ST7735 driver; 500Hz PWM backlight recommended), programmable button, BMI270 6-axis attitude sensor (I2C 0x68), IR emitter, LP5562 RGB driver, USB Type-C, HY2.0-4P expansion port, bottom GPIO/power pins.

## Features (M5Stack)

- Integrated ESP32-S3-PICO-1-N8R8 SoC
- Six-axis attitude sensor (BMI270)
- 8MB Flash and 8MB PSRAM
- Supports infrared transmission control
- Programmable button
- 0.85-inch LCD display
- Expandable pins and interfaces

## Includes

- 1 x AtomS3R

## Applications

- Motion detection and attitude sensing
- Smart-device control
- IoT applications

## Specifications

| Specification | Parameter |
| --- | --- |
| SoC | ESP32-S3-PICO-1-N8R8 @ Xtensa® 32-bit LX7 dual-core processor, clock frequency 240MHz |
| USB | USB OTG, USB Serial/JTAG |
| Flash | 8MB |
| PSRAM | 8MB Octal |
| Wi-Fi | 2.4 GHz Wi-Fi |
| TFT Driver | ST7735 |
| Color IPS Resolution | 128 x 128 |
| 6-Axis Attitude Sensor (BMI270) | Accuracy: 0.05% (acceleration), 0.05°/s (angular velocity) I2C address: 0x68 |
| Infrared | IR emission distance at ∠180°: 12.46m (unobstructed) |
| Sleep Current | GPIO-5V supply: DC 5V@11.63uA Grove-5V supply: DC 5V@10.75uA USB-5V supply: DC 5V@92.50uA (including PD resistor loss) |
| Bottom GPIO | G5 / G6 / G7 / G8 / G38 / G39 |
| Product Size | 24.0 x 24.0 x 12.9mm |
| Product Weight | 6.6g |
| Package Size | 85.0 x 65.0 x 15.5mm |
| Gross Weight | 12.5g |

## Learn / notes (M5Stack)

### Download mode
Connect the device to a computer via a USB Type-C data cable. Press and hold the reset button until the internal green LED lights up, then release it. The green LED turns off, indicating that the device has entered download mode.

### LCD backlight control
The recommended PWM signal frequency for the LCD backlight driver is 500Hz. Using a frequency that is too high may cause abnormal brightness adjustment behavior.

### IMU 3-axis orientation
See official doc page for the IMU 3-axis orientation diagram.

## Pin map

### RGB & BMI270 & IR & BUTTON

| ESP32-S3-PICO-1-N8R8 | G0 | G45 | G47 | G41 |
| --- | --- | --- | --- | --- |
| LP5562 (RGB Driver) | SYS_SCL | SYS_SDA |  |  |
| BMI270 (0x68) | SYS_SCL | SYS_SDA |  |  |
| IR |  |  | IR_LED_DRV |  |
| BUTTON |  |  |  | USER_BUT |

### SCREEN

| ESP32-S3-PICO-1-N8R8 | LP5562_W | G48 | G42 | G21 | G15 | G14 |
| --- | --- | --- | --- | --- | --- | --- |
| 0.85-inch IPS | LCD_BL | DISP_RST | DISP_RS | SPI_MOSI | SPI_SCK | DISP_CS |

### HY2.0-4P

| HY2.0-4P | Black | Red | Yellow | White |
| --- | --- | --- | --- | --- |
| PORT.CUSTOM | GND | 5V | G2 | G1 |

## Schematics / model size

- Schematics PDF: [`../datasheets/AtomS3R_Schematics.pdf`](../datasheets/AtomS3R_Schematics.pdf)
- Model size PDF: [`../datasheets/AtomS3R_Model_Size.pdf`](../datasheets/AtomS3R_Model_Size.pdf)
- Structure files: https://github.com/m5stack/M5_Hardware/tree/master/Products/C126_AtomS3R/Structures

## Datasheets

- ESP32-S3-PICO-1-N8R8: [`../datasheets/ESP32-S3-PICO-1_Datasheet.pdf`](../datasheets/ESP32-S3-PICO-1_Datasheet.pdf)
- ESP32-S3 (general): [`../datasheets/ESP32-S3_Datasheet.pdf`](../datasheets/ESP32-S3_Datasheet.pdf)
- BMI270: [`../datasheets/BMI270_Datasheet.pdf`](../datasheets/BMI270_Datasheet.pdf)

## Software / tutorials (M5Stack)

- Arduino IDE: https://docs.m5stack.com/en/arduino/m5atoms3r/program
- UiFlow2: https://docs.m5stack.com/en/uiflow2/atoms3r/program
- PocketJS reference firmware: https://github.com/pocket-nexus/m5stack-firmware
- Home Assistant (AtomS3R + Atomic Voice Base voice assistant): https://docs.m5stack.com/en/homeassistant/applications/voice_assistant/atoms3r_atomic_voice_base
- Arduino library (M5AtomS3): https://github.com/m5stack/M5AtomS3
- ESP-IDF factory firmware (atoms3r): https://github.com/m5stack/M5AtomS3-UserDemo/tree/atoms3r
- UiFlow2 docs: https://uiflow-micropython.readthedocs.io/en/latest/controllers/atoms3r.html

## Version / variant notes

| Release Date | Product Changes |
| --- | --- |
| 2026.12.14 | Released AtomS3R v1B (SKU:C126-V1B), removed the BMM150 three-axis geomagnetic sensor |
| 2025.05.14 | Screen driver IC model changed from GC9107 to ST7735 |
| 2025.09.19 | Initial release |

| Product Compare | AtomS3R (C126) | AtomS3R v1B (C126-V1B) | AtomS3 (C123) |
| --- | --- | --- | --- |
| SoC | ESP32-S3-PICO-1-N8R8 | ESP32-S3-PICO-1-N8R8 | ESP32-S3FN8 |
| Memory | 8MB Flash + 8MB PSRAM | 8MB Flash + 8MB PSRAM | 8MB Flash |
| Sensor | BMI270 + BMM150 | BMI270 | MPU6886 |
| Antenna | Enhanced 3D Antenna | Enhanced 3D Antenna | Standard 3D Antenna |

- BMM150 datasheet (relevant to C126, removed in v1B): [`../datasheets/BMM150_Datasheet.pdf`](../datasheets/BMM150_Datasheet.pdf)

## Relevance to this install

- Referenced by Voice Pyramid HA app docs as the host device for the M5Stack Voice Pyramid voice-assistant reference (`AtomS3R + Voice Pyramid`). See [`../attachments/voice-pyramid.md`](../attachments/voice-pyramid.md).
- No AtomS3R ESPHome config exists in this install.
