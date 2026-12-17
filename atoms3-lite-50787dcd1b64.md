# M5Stack AtomS3-Lite (50787DCD1B64)

## Identity
- **Device:** M5Stack AtomS3-Lite (SKU C124)
- **Board/SoC:** ESP32-S3FN8 (Xtensa LX7 dual-core, 240 MHz), Wi-Fi/BLE 5, 8MB flash, no PSRAM
- **MAC (eFuse):** 50:78:7D:CD:1B:64
- **ESPHome name (hostname):** `atoms3-lite-50787dcd1b64`
- **Friendly name:** `M5Stack AtomS3-Lite (50787DCD1B64)`
- **ESPHome YAML:** `atoms3-lite-50787dcd1b64.yaml`
- **ESPHome state:** onboarded via USB (`/dev/ttyACM2`), then OTA to 10.0.1.134 (2026-12-17)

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

## Known issues / faults
- None known at onboarding. ESPHome build emitted an RMT memory warning (RGB LED + IR TX share ESP32-S3 RMT blocks); verify IR/RGB work in practice and adjust `rmt_symbols`/setup priority if needed.
