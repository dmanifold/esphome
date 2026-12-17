# Device hardware overview

Factual overview of installed ESPHome devices (power / compute / memory). Sources: local docs in this folder and device configs. No secrets.

## All devices (9 installed)

```mermaid
flowchart TB
  subgraph AM["M5Stack Atom Matrix (2 units)\n10061C0B007C, F8B3B7187318"]
    AM_PWR["Power: 5V (USB-C / Grove)"]
    AM_CPU["Compute: ESP32-PICO-D4\nXtensa LX6 dual-core, Wi-Fi"]
    AM_MEM["Memory: 4MB Flash (integrated in PICO-D4)\nNo PSRAM"]
    AM_NOTE["Peripherals: 5x5 WS2812, IMU (MPU6886 v1 / BMI270 v1.1), button/IR"]
  end

  subgraph A3["M5Stack AtomS3R + Voice Pyramid (2 units)\n7CE8B1E47FC0, B43A45BCAEF8"]
    A3_PWR["Power: 5V USB-C / Grove / Pyramid base"]
    A3_CPU["Compute: ESP32-S3-PICO-1-N8R8\nXtensa LX7 dual-core 240MHz, Wi-Fi/BLE 5"]
    A3_MEM["Memory: 8MB Flash + 8MB Octal PSRAM"]
    A3_NOTE["Peripherals: 128x128 IPS (ST7735), LP5562, BMI270, button\nVoice Pyramid: ES7210+ES8311+SI5351+AW87559, STM32 touch/RGB, speaker/mic"]
  end

  subgraph A3L["M5Stack AtomS3-Lite (1 unit)\n50787DCD1B64"]
    A3L_PWR["Power: 5V USB-C / Grove"]
    A3L_CPU["Compute: ESP32-S3FN8\nXtensa LX7 dual-core 240MHz, Wi-Fi/BLE 5"]
    A3L_MEM["Memory: 8MB Flash, no PSRAM"]
    A3L_NOTE["Peripherals: WS2812C RGB LED (GPIO35), button (GPIO41), IR TX (GPIO4), Grove/bottom GPIO"]
  end

  subgraph GM["GeekMagic SmallTV (2 units)\n244CAB6CB028, 5002917A3014"]
    GM_PWR["Power: 5V USB"]
    GM_CPU["Compute: ESP8266 ESP-12E (ESP8266EX)\n80MHz, Wi-Fi"]
    GM_MEM["Memory: SPI flash on ESP-12E module (see datasheet)\nNo PSRAM"]
    GM_NOTE["Peripherals: 1.54in 240x240 ST7789V, PWM backlight (GPIO5)"]
  end

  subgraph TAB["M5Stack Tab5 (1 unit)\n30EDA0EADCC0 (m5stack-tab5)"]
    TAB_PWR["Power: NP-F550 Li-ion 7.4V 2000mAh (removable)\n+ USB-C / power management (MP4560/IP2326/INA226)"]
    TAB_CPU["Compute: ESP32-P4NRW32 main\nRISC-V dual-core 400MHz + LP 40MHz\n+ ESP32-C6-MINI-1U co-proc (Wi-Fi 6 / Thread / Zigbee, SDIO2)"]
    TAB_MEM["Memory: 16MB Flash + 32MB PSRAM (ESP32-P4)"]
    TAB_NOTE["Peripherals: 5in 1280x720 MIPI-DSI, touch, camera, audio, BMI270, RTC, SD/USB/RS-485"]
  end

  subgraph VPE["Home Assistant Voice Preview Edition (2 units)\nHA Sofa 20f83b09b40f, HA Bedroom 20f83b09e3d0"]
    VPE_PWR["Power: USB-C 5V (see datasheet)"]
    VPE_CPU["Compute: ESP32-S3 MCU (Wi-Fi/BLE, runs ESPHome)\n+ XMOS XU316 audio processor"]
    VPE_MEM["Memory: see official datasheet/schematic"]
    VPE_NOTE["Peripherals: dual mics, speaker/3.5mm out, LED ring, dial, mute switch"]
  end
```

## Notes
- AtomS3R `B43A45BCAEF8` has a known faulty display due to liquid damage (see device `.md`).
- GeekMagic SmallTV flash size is module-dependent; see ESP-12E/ESP8266EX datasheet and device notes.
- For authoritative electrical details, see brand datasheets under `docs/*/datasheets/`.
