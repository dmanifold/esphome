# M5Stack AtomS3-Lite (SKU C124)

## Identity
- **Device (M5Stack name):** AtomS3-Lite (SKU: C124)
- **Board/SoC (runs the device):** ESP32-S3FN8 (Xtensa LX7 dual-core, up to 240 MHz), integrated Wi-Fi (2.4 GHz 802.11 b/g/n) + BLE 5
- **Flash / PSRAM:** 8MB SPI flash; **no PSRAM** (Lite model)
- **Power:** 5V via USB-C; SY8089 5V->3.3V regulator (3.3V logic domain)
- **Size / weight:** 24.0 x 24.0 x 9.5 mm, 5.3 g
- **Official docs:** https://docs.m5stack.com/en/core/AtomS3-Lite
- **Schematic (local):** [`../datasheets/AtomS3-Lite_Schematics.pdf`](../datasheets/AtomS3-Lite_Schematics.pdf) (source: https://m5stack-doc.oss-cn-shenzhen.aliyuncs.com/471/Sch_M5_AtomS3_v1.0.pdf)

## Onboard peripherals / pin map (from M5Stack docs)
| Function | GPIO / note |
|---|---|
| RGB status LED | GPIO35, WS2812C-2020 (addressable RGB) |
| User button | GPIO41, active-low (use pull-up) |
| IR transmitter | GPIO4 |
| HY2.0-4P Grove (PORT.CUSTOM) | GND / 5V / G2 (yellow) / G1 (white) |
| Bottom expansion header | GPIO5, GPIO6, GPIO7, GPIO8, GPIO38, GPIO39 (+ power/ground) |
| USB | USB-C (native USB/JTAG/serial download) |

Notes: Grove 5V is a power pin, not 5V-tolerant GPIO. GPIO1/2 are general PORT.CUSTOM signals (I2C/UART/GPIO depending on firmware). Do not confuse with original ATOM Lite (ESP32-PICO-D4, different pins).

## ESPHome in this install
- **Common board block:** `esphome/common/blocks/boards/atoms3-lite.yaml`
- **Common features:** `esphome/common/features/atoms3-lite/` (`button.yaml`, `status-led.yaml`, `ir-transmitter.yaml`)
- **Installed units:**
  - `atoms3-lite-50787dcd1b64` — MAC 50:78:7D:CD:1B:64, config `esphome/atoms3-lite-50787dcd1b64.yaml`, per-unit doc `esphome/atoms3-lite-50787dcd1b64.md` (onboarded 2026-12-17).

## Known issues / notes
- **Voice Pyramid (AtomS3R feature-parity) not supported (2026-12-17):** attempted to add same Voice Pyramid features as AtomS3R units. ESPHome validation failed (`This option requires component psram`) because AtomS3-Lite (ESP32-S3FN8, 8MB flash, no PSRAM) cannot run the AtomS3R `esp_audio_stack`/`esp_aec` PSRAM-dependent stack. Draft was not applied/flashed and was removed; device kept on working non-voice baseline. Use an AtomS3R + Voice Pyramid for full voice features.
