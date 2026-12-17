# M5Stack

M5Stack documentation for devices in this ESPHome install. Wording follows M5Stack product terminology where possible (“device”, “core/controller”, “module”, “unit”, “attachment/base”, “extension”).

## Official online docs (main location)

- Product docs (M5Stack Docs): https://docs.m5stack.com/en/products
- Core/Device docs index: https://docs.m5stack.com/en/core
- Tab5: https://docs.m5stack.com/en/core/Tab5
- Atom Matrix v1: https://docs.m5stack.com/en/core/Atom-Matrix
- Atom Matrix v1.1: https://docs.m5stack.com/en/core/Atom-Matrix_v1.1
- AtomS3R: https://docs.m5stack.com/en/core/AtomS3R
- Voice Pyramid (attachment/base): https://docs.m5stack.com/en/atom/Voice_Pyramid
- Voice Pyramid ESPHome component (M5Stack): https://docs.m5stack.com/en/homeassistant/components/audio/voice_pyramid
- AtomS3R + Voice Pyramid HA app (reference, different host device): https://docs.m5stack.com/en/homeassistant/applications/voice_assistant/atoms3r_voice_pyramid
- M5Stack store: https://shop.m5stack.com
- M5Stack GitHub org: https://github.com/m5stack

## GitHub repos (relevant)

- M5Stack hardware/design files: https://github.com/m5stack/M5_Hardware
- Tab5 user demo (ESP-IDF): https://github.com/m5stack/M5Tab5-UserDemo
- M5Unified library: https://github.com/m5stack/M5Unified
- M5GFX library: https://github.com/m5stack/M5GFX
- M5Stack ESPHome YAML/components (used by Voice Pyramid): https://github.com/m5stack/esphome-yaml
- M5Stack ESPHome fork (Voice Pyramid branch, used by experiment): https://github.com/m5stack/esphome/tree/feat-voice-pyramid

## Local docs

- Devices: [`devices/`](devices/)
- Attachments: [`attachments/`](attachments/)
- Datasheets / schematics / PDFs: [`datasheets/`](datasheets/)

## Devices in this install

| Device (M5Stack name) | Board/SoC (runs the device) | ESPHome config | Notes |
|---|---|---|---|
| Tab5 (SKU C145/K145) | ESP32-P4NRW32 main controller + ESP32-C6-MINI-1U wireless module | `esphome/m5stack-tab5-30eda0eadcc0.yaml` | 5" touch device; see `devices/tab5.md` |
| Atom Matrix v1 (SKU C008-B) | ESP32-PICO-D4 | `esphome/atom-matrix-10061c0b007c.yaml` | Installed unit; see device record |
| Atom Matrix v1.1 (SKU C008-B-V11) | ESP32-PICO-D4 | `esphome/atom-matrix-f8b3b7187318.yaml` | Installed unit; see device record |
| AtomS3-Lite (SKU C124) | ESP32-S3FN8 | `esphome/atoms3-lite-<mac12lower>.yaml` (when onboarded) | USB/JTAG; see `devices/atoms3-lite.md` |

## Reference devices (not installed)

| Device (M5Stack name) | Board/SoC (runs the device) | Notes |
|---|---|---|
| AtomS3R (SKU C126/C126-V1B) | ESP32-S3-PICO-1-N8R8 | Reference doc only (no ESPHome config in this install). See `devices/atoms3r.md`.
