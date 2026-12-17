# Home Assistant Voice PE (HA Bedroom / 20F83B09E3D0)

## Identity
- Device: Nabu Casa Home Assistant Voice PE
- MAC/ID (from filename): `20:F8:3B:09:E3:D0` (suffix `20f83b09e3d0`)
- ESPHome name: `ha-bedroom` (name_add_mac_suffix: false)
- Friendly name: `HA Bedroom`
- Config: `home-assistant-voice-20f83b09e3d0.yaml`

## Onboard / configured components
- Based on Nabu Casa Home Assistant Voice PE package: `github://esphome/home-assistant-voice-pe/home-assistant-voice.yaml@26.9.0`.
- Bluetooth proxy enabled (`active: true`, `connection_slots: 3`).
- Status/connectivity binary sensor.
- WiFi / ESPHome API (encrypted) / OTA (credentials via `!secret`).

## Variants / notes
- Existing device uses a location-based hostname/friendly name (`ha-bedroom` / "HA Bedroom") rather than the MAC-based naming convention; filename includes the device ID suffix.
- No known hardware faults documented.
