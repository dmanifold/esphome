# Voice Pyramid (M5Stack, A167) — attachment/base (not the host device)

This is an M5Stack **attachment/base** for the Atom series.

- **Atom Matrix (installed):** reusable ESPHome feature package exists at `esphome/common/features/atom-matrix/voice-pyramid.yaml` (not included by default Atom Matrix configs).
- **AtomS3R (installed, 2 units):** configured via `esphome/common/features/atoms3r/voice-pyramid.yaml` (tailored from M5Stack `atoms3r-voice-pyramid-satellite` reference) and included by `atoms3r-7ce8b1e47fc0.yaml` / `atoms3r-b43a45bcaef8.yaml`.

- **AtomS3-Lite (installed, 1 unit, 50787DCD1B64):** physically can sit on the Voice Pyramid base, but the AtomS3R feature-parity ESPHome stack is **not supported** on AtomS3-Lite.
  - **Attempt (2026-12-17):** drafted AtomS3-Lite voice-pyramid feature (based on `common/features/atoms3r/voice-pyramid.yaml`, no display/LP5562) and prepared device YAML include swap.
  - **Validation failure:** ESPHome reported `This option requires component psram` for `esp_audio_stack` / `esp_aec`.
  - **Cause:** AtomS3-Lite is ESP32-S3FN8 (8MB flash, **no PSRAM**); AtomS3R stack depends on PSRAM-backed audio stack/AEC.
  - **Undo:** no config applied to device, no OTA/flash, draft removed. Device left on working non-voice baseline.
  - **Decision:** keep AtomS3-Lite on non-voice baseline; use AtomS3R for full Voice Pyramid voice features.

## Sources (M5Stack official)
- Product page: https://docs.m5stack.com/en/atom/Voice_Pyramid
- ESPHome component reference (M5Stack): https://docs.m5stack.com/en/homeassistant/components/audio/voice_pyramid
- HA voice assistant app (AtomS3R reference, **different host device than Atom Matrix**): https://docs.m5stack.com/en/homeassistant/applications/voice_assistant/atoms3r_voice_pyramid
- M5Stack ESPHome YAML repo (components/examples): https://github.com/m5stack/esphome-yaml
- M5Stack ESPHome fork (Voice Pyramid branch): https://github.com/m5stack/esphome/tree/feat-voice-pyramid
- Local PDFs: [`../datasheets/Voice_Pyramid_ESPHome_Component.pdf`](../datasheets/Voice_Pyramid_ESPHome_Component.pdf), [`../datasheets/AtomS3R_Voice_Pyramid_HA_App.pdf`](../datasheets/AtomS3R_Voice_Pyramid_HA_App.pdf) (AtomS3R reference). (Voice Pyramid product PDF was not available at the expected OSS path; 404 at time of download.)

## Hardware (from M5Stack docs)
- STM32G030F6P6: dual capacitive touch-slider zones + RGB indicator LEDs (I2C 0x1A).
- ES8311 audio codec (I2C 0x18), ES7210 mic ADC with AEC (I2C 0x40).
- SI5351 programmable clock generator / MCLK source (I2C 0x60).
- AW87559 Class-D speaker amplifier (I2C 0x5B).
- I2S bus: SCLK/LRCK/DOUT/DIN routed to Atom bus; SI5351 CLK1 feeds ES8311/ES7210 MCLK.
- Grove HY2.0-4P expansion (I2C). Power via Voice Pyramid USB-C / HY2.0-4P (not Atom side).

Pin map (M5Stack Voice Pyramid doc):
| Voice Pyramid | SCL | SDA | I2S_SCLK | I2S_LRCK | I2S_DOUT | I2S_DIN |
|---|---|---|---|---|---|---|
| SI5351 (0x60) | SCL | SDA | | | | |
| ES8311 (0x18) | SCL | SDA | SCLK | LRCK | | DSDIN |
| ES7210 (0x40) | SCL | SDA | SCLK | LRCK | ASDOUT | |
| STM32G030F6P6 (0x1A) | SCL | SDA | | | | |
| AW87559 (0x5B) | SCL | SDA | | | | |

## ESPHome mapping attempted (Atom Matrix host + Voice Pyramid attachment)
- M5Stack reference VA config targets **AtomS3R** device (ESP32-S3 + PSRAM, `esp_audio_stack`/AEC/sendspin). Atom Matrix is a different host device (ESP32-PICO-D4, no PSRAM), so the attempt used an **ESP32-safe native ESPHome voice assistant** (Atom-Echo-style) with M5Stack Voice Pyramid hardware components.
- M5Stack components used: `pyramidrgb`, `pyramidtouch` (`github://m5stack/esphome-yaml@main`); `si5351`, `aw87559` (`github://m5stack/esphome@feat-voice-pyramid`). Native ESPHome: `es8311`, `es7210`, `i2s_audio`, `microphone`, `speaker`, `voice_assistant`, `micro_wake_word` (`okay_nabu`).
- I2C (reused Atom Matrix `imu_bus`): SDA GPIO25 / SCL GPIO21.
- Inferred I2S (Atom-ESP32 bus; confirm on hardware): BCLK GPIO19, LRCLK/WS GPIO33, DIN(mic) GPIO23, DOUT(spk) GPIO22.
- SI5351: CLK1 = 6.144MHz (MCLK for ES8311/ES7210).

## Issue observed (2026-12-16) — config issue, not a confirmed Matrix/Pyramid hardware limit
- Both devices compiled and OTA-flashed successfully with the voice-pyramid feature, and came back online.
- I2C devices were all detected on `imu_bus` (0x18 ES8311, 0x1A STM32 touch/RGB, 0x40 ES7210, 0x5B AW87559, 0x60 SI5351, plus 0x68 IMU). SI5351 reported `CLK1: 6.144000 MHz`. Pyramid RGB/touch entities worked.
- **Wake word selects were `unavailable` in HA.** Cause (config): `micro_wake_word` was never started on boot — it was only started in `voice_assistant.on_end`/`on_error`, while `voice_assistant` used `use_wake_word: false` + `micro_wake_word: mww`. So the wake-word engine never became ready after boot.
- Not a proven hardware limitation of the Matrix or Pyramid: I2C/audio peripherals enumerated and initialized. However:
  - Mic/speaker I2S pin mapping (GPIO19/33/23/22) was **inferred** (AtomS3R reference differs) and needs on-hardware audio verification.
  - Atom Matrix is ESP32-PICO-D4 (no PSRAM); `micro_wake_word` (TFLite) is memory-tight on ESP32-no-PSRAM (a constraint to watch), but this was not the observed failure.
- Action taken: device configs reverted to basic (voice_pyramid include removed). The feature package file was **kept** for future rework.

## Rework checklist (before re-enabling)
- Start `micro_wake_word` on boot (and handle start/stop around VA runs) so the wake-word entity becomes available.
- Confirm I2S pin mapping on the physical Atom-Matrix + Voice-Pyramid stack.
- Verify mic capture and speaker playback on hardware; confirm SI5351 MCLK path is correct for the component schema in use.
- Watch heap/RAM on ESP32 (no PSRAM).
