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

## Hardware/config variants / notes
- No PSRAM. ESP32-S3 native USB/JTAG used for flashing.
- Original firmware was replaced during onboarding (back up not taken; device was treated as new/stock bring-up).
- Device was physically plugged into a M5Stack Voice Pyramid base after onboarding (OTA-capable).

## Known issues / faults
- **Voice Pyramid (AtomS3R feature-parity) not supported on AtomS3-Lite (2026-12-17):** attempted to add the same Voice Pyramid stack as the two AtomS3R units (`common/features/atoms3r/voice-pyramid.yaml` pattern: `esp_audio_stack` + `esp_aec` + sendspin/mixer/resampler/media pipeline, Pyramid touch/RGB/amp/codec). ESPHome validation failed: `esp_audio_stack` / `esp_aec` require PSRAM (`This option requires component psram`). AtomS3-Lite (ESP32-S3FN8, 8MB flash, **no PSRAM**) cannot run this stack; AtomS3R has 8MB octal PSRAM. The broken draft was not applied/flashed and was removed. **Decision:** keep AtomS3-Lite on non-voice baseline; use an AtomS3R for Voice Pyramid.
- ESPHome build emitted an RMT memory warning (RGB LED + IR TX share ESP32-S3 RMT blocks); verify IR/RGB work in practice and adjust `rmt_symbols`/setup priority if needed.
