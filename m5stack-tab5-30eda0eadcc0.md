# M5Stack Tab5 (30EDA0EADCC0)

## Identity
- Device: M5Stack Tab5
- MAC/ID (from filename): `30:ED:A0:EA:DC:C0` (suffix `30eda0eadcc0`)
- ESPHome name: `m5stack-tab5`
- Friendly name: `M5Stack Tab5`
- Config: `m5stack-tab5-30eda0eadcc0.yaml`

## Onboard / configured components
- ESP32-P4 main SoC + ESP32-C6 co-processor (Wi-Fi/SDIO) (per config header/board package).
- ST7123 display with backlight/fonts/LVGL UI (display + ui features).
- PI4IOE5V6408 I/O expanders (board package).
- ST25R3916 NFC reader on Grove PORT.A (nfc feature).
- Power/sleep controls; Home Assistant-fed sensors (features).
- WiFi / ESPHome API (encrypted) / OTA (credentials via `!secret`).

## Variants / notes
- Existing device uses hostname `m5stack-tab5` (not MAC-based) while filename includes a MAC-like suffix; keep as-is unless explicitly requested (renaming breaks HA entity IDs).
- No known hardware faults documented.
