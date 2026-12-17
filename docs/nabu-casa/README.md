# Nabu Casa / Home Assistant

Documentation for Nabu Casa / Home Assistant hardware in this ESPHome install. Wording follows Nabu Casa / Home Assistant product terminology (“Home Assistant Voice Preview Edition”, “device”).

## Official online docs (main location)

- Home Assistant Voice Preview Edition (product): https://www.home-assistant.io/voice-pe/
- Voice PE documentation / support hub: https://voice-pe.home-assistant.io/
- Voice PE resources (datasheet, schematic, enclosure, PCB, firmware source): https://voice-pe.home-assistant.io/resources/
- Nabu Casa support: https://support.nabucasa.com/

## GitHub repos (relevant)

- Voice PE hardware/firmware source (Nabu Casa): https://github.com/NabuCasa/home-assistant-voice-pe
- Voice PE ESPHome firmware config package (ESPHome): https://github.com/esphome/home-assistant-voice-pe
- Nabu Casa support docs source: https://github.com/NabuCasa/support

## Local docs

- Devices: [`devices/`](devices/)
- Datasheets / schematics: [`datasheets/`](datasheets/)

## Devices in this install

| Device (product name) | Runs / firmware | ESPHome config | Notes |
|---|---|---|---|
| Home Assistant Voice Preview Edition | ESPHome package `github://esphome/home-assistant-voice-pe/home-assistant-voice.yaml@26.9.0` (ESP32-S3 + XMOS audio) | `esphome/home-assistant-voice-20f83b09b40f.yaml` | “HA Sofa” |
| Home Assistant Voice Preview Edition | same | `esphome/home-assistant-voice-20f83b09e3d0.yaml` | “HA Bedroom” |
