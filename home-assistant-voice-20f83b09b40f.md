# Home Assistant Voice PE (HA Sofa / 20F83B09B40F)

## Identity
- Device: Nabu Casa Home Assistant Voice PE
- MAC/ID (from filename): `20:F8:3B:09:B4:0F` (suffix `20f83b09b40f`)
- ESPHome name: `ha-sofa` (name_add_mac_suffix: false)
- Friendly name: `HA Sofa`
- Config: `home-assistant-voice-20f83b09b40f.yaml`

## Onboard / configured components
- Based on Nabu Casa Home Assistant Voice PE package: `github://esphome/home-assistant-voice-pe/home-assistant-voice.yaml@26.9.0`.
- Bluetooth proxy enabled (`active: true`, `connection_slots: 3`).
- Status/connectivity binary sensor.
- WiFi / ESPHome API (encrypted) / OTA (credentials via `!secret`).

## Variants / notes
- Existing device uses a location-based hostname/friendly name (`ha-sofa` / "HA Sofa") rather than the MAC-based naming convention; filename includes the device ID suffix.
- No known hardware faults documented.
