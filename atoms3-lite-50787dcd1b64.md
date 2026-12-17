# M5Stack AtomS3-Lite (50787DCD1B64)

## Identity
- **Device:** M5Stack AtomS3-Lite (SKU C124)
- **Board/SoC:** ESP32-S3FN8 (Xtensa LX7 dual-core, 240 MHz), Wi-Fi/BLE 5, 8MB flash, no PSRAM
- **MAC (eFuse):** 50:78:7D:CD:1B:64
- **ESPHome name (hostname):** `atoms3-lite-50787dcd1b64`
- **Friendly name:** `M5Stack AtomS3-Lite (50787DCD1B64)`
- **ESPHome YAML:** `atoms3-lite-50787dcd1b64.yaml`
- **ESPHome state:** onboarded via USB (`/dev/ttyACM2`), then OTA to 10.0.1.134 (2026-12-17). Baseline kept (non-voice).

## Onboard components (configured)
- **Connectivity/diagnostics:** Wi-Fi (secrets), API (encrypted, secret), OTA (password, secret), fallback AP + captive portal, logger (DEBUG), status, uptime, Wi-Fi signal, heap free, MAC/IP/SSID text sensors, restart/safe mode buttons, debug.
- **Board block:** `common/blocks/boards/atoms3-lite.yaml` (esp32-s3-devkitc-1 / esp32s3, 8MB flash, no PSRAM).
- **Button:** GPIO41, active-low with pull-up, 10 ms delayed_off (`common/features/atoms3-lite/button.yaml`).
- **RGB status LED:** GPIO35, WS2812C-2020, 1 LED, GRB (`common/features/atoms3-lite/status-led.yaml`).
- **IR transmitter:** GPIO4, 50% carrier duty (`common/features/atoms3-lite/ir-transmitter.yaml`).
- **Grove PORT.CUSTOM (not configured):** G1/G2/5V/GND available for expansion.
- **Bottom expansion (not configured):** GPIO5/6/7/8/38/39.

## Changes performed (onboarding, 2026-12-17)
1. Identified hardware on USB: `/dev/ttyACM2` (`USB JTAG/serial debug unit`, ESP32-S3, board `m5stack-atoms3-lite`).
2. Created baseline ESPHome config/blocks/features (`atoms3-lite-temp.yaml`, `common/blocks/boards/atoms3-lite.yaml`, `common/features/atoms3-lite/{button,status-led,ir-transmitter}.yaml`) using `!secret` refs; validated.
3. Flashed temp config over USB (`esphome run/install` via Device Builder) to obtain eFuse MAC from upload output: `50:78:7D:CD:1B:64`.
4. Renamed to final identity (`atoms3-lite-50787dcd1b64`) and set friendly name `M5Stack AtomS3-Lite (50787DCD1B64)` (hash-guarded config update).
5. OTA-installed final config (10.0.1.134); device came online in ESPHome/HA with expected entities.
6. Added docs (device-family + per-unit + schematic source record/index updates). Downloaded schematic PDF saved locally (gitignored) with source URL recorded.
7. No secrets inlined/committed. Temp config was renamed (not duplicated).

## Voice Pyramid attempt (undone, 2026-12-17)
- **Request:** add same Voice Pyramid features as the two AtomS3R units after device was plugged into a Voice Pyramid base.
- **Attempted:** drafted `common/features/atoms3-lite/voice-pyramid.yaml` (AtomS3R voice-pyramid pattern adapted for no display/LP5562) and prepared device YAML diff to include it.
- **Blocker:** ESPHome validation failed — `esp_audio_stack` / `esp_aec` require PSRAM (`This option requires component psram`). AtomS3-Lite is ESP32-S3FN8 (8MB flash, **no PSRAM**); AtomS3R has 8MB octal PSRAM.
- **Undo/result:** no device YAML was applied, no OTA/flash performed, draft `common/features/atoms3-lite/voice-pyramid.yaml` removed. Device remains on working non-voice baseline. **Decision:** keep AtomS3-Lite on non-voice baseline; use an AtomS3R for full Voice Pyramid voice features.

## Hardware/config variants / notes
- No PSRAM. ESP32-S3 native USB/JTAG used for flashing.
- Original firmware was replaced during onboarding (back up not taken; device was treated as new/stock bring-up).
- Physically can sit on a Voice Pyramid base, but AtomS3R voice stack is not PSRAM-compatible (see above).

## Known issues / faults
- Voice Pyramid AtomS3R feature-parity not supported on AtomS3-Lite due to missing PSRAM (see "Voice Pyramid attempt" above).
- ESPHome build emitted an RMT memory warning (RGB LED + IR TX share ESP32-S3 RMT blocks); verify IR/RGB work in practice and adjust `rmt_symbols`/setup priority if needed.
