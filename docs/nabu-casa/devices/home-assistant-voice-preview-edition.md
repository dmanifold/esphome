# Home Assistant Voice Preview Edition (device)

- Product page: https://www.home-assistant.io/voice-pe/
- Official documentation: https://voice-pe.home-assistant.io/
- Resources (datasheet/schematic/PCB/firmware source): https://voice-pe.home-assistant.io/resources/
- Firmware source (Nabu Casa): https://github.com/NabuCasa/home-assistant-voice-pe
- ESPHome firmware package (used by this install): https://github.com/esphome/home-assistant-voice-pe (`home-assistant-voice.yaml`)
- Local datasheet: [`../datasheets/Home_Assistant_Voice_PE_Datasheet.pdf`](../datasheets/Home_Assistant_Voice_PE_Datasheet.pdf)
- Local schematic (from Nabu Casa repo): [`../datasheets/Home_Assistant_Voice_PE_Schematic.pdf`](../datasheets/Home_Assistant_Voice_PE_Schematic.pdf)

## Device vs board/SoC (composition)

**Home Assistant Voice Preview Edition** is the Nabu Casa **device** (voice assistant built for Home Assistant). It is not just an ESP32 board; it combines an ESP32-S3 MCU with a dedicated XMOS audio processor and audio/LED/UI hardware.

- **Main MCU (runs ESPHome firmware):** ESP32-S3 (Espressif). ESP32-S3 datasheet (local copy in M5Stack datasheets folder for reference): [`../../m5stack/datasheets/ESP32-S3_Datasheet.pdf`](../../m5stack/datasheets/ESP32-S3_Datasheet.pdf). (See official datasheet/schematic for exact variant used on the device.)
- **Audio processor:** XMOS XU316 (handles audio processing / mic pipeline; see official schematic/datasheet).
- **Audio/input/output hardware (device):** dual microphones, speaker amplifier / 3.5 mm stereo output jack, hardware mute switch, rotary dial (volume/LED color), LED ring, USB-C (data/power). (See official docs for full BOM/details.)
- **Wireless:** Wi-Fi / Bluetooth (ESP32-S3). ESPHome config in this install also enables `bluetooth_proxy`.

> For authoritative electrical/part details, defer to the official datasheet and schematic (linked above / local copies).

## Installed devices (this install)

Both use the same Nabu Casa ESPHome package (`@26.9.0`) with local name/secrets:

| Install name | ESPHome config | `esphome.name` | Friendly name | Package |
|---|---|---|---|---|
| HA Sofa | `esphome/home-assistant-voice-20f83b09b40f.yaml` | `ha-sofa` | HA Sofa | `github://esphome/home-assistant-voice-pe/home-assistant-voice.yaml@26.9.0` |
| HA Bedroom | `esphome/home-assistant-voice-20f83b09e3d0.yaml` | `ha-bedroom` | HA Bedroom | `github://esphome/home-assistant-voice-pe/home-assistant-voice.yaml@26.9.0` |

Notes: secrets/API keys use `!secret` references; no credentials stored in docs.
