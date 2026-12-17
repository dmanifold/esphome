# M5Stack Tab5 (device)

- Official doc: https://docs.m5stack.com/en/core/Tab5
- Local product PDF: [`../datasheets/Tab5.pdf`](../datasheets/Tab5.pdf)
- Block diagram: [`../datasheets/Tab5_Overall_Design_Block_Diagram.pdf`](../datasheets/Tab5_Overall_Design_Block_Diagram.pdf)
- Schematics: [`../datasheets/Tab5_Schematics.pdf`](../datasheets/Tab5_Schematics.pdf)
- ESPHome config (this install): `esphome/m5stack-tab5-30eda0eadcc0.yaml` (`esphome.name: m5stack-tab5`, friendly name “M5Stack Tab5”)

## M5Stack terminology / composition (device vs board vs module vs attachment)

**Tab5** is the M5Stack **device** (portable smart-IoT terminal development device). It is not just a bare board; it runs on a main controller SoC and a separate wireless module, plus integrated peripherals.

### Main controller (board/SoC running the device)
- **ESP32-P4NRW32** (Espressif) — RISC-V 32-bit dual-core 400MHz + LP single-core 40MHz (per M5Stack doc). 16MB Flash, 32MB PSRAM.
- Datasheet (local): [`../datasheets/ESP32-P4_Datasheet.pdf`](../datasheets/ESP32-P4_Datasheet.pdf)

### Wireless module (separate module, SDIO2 to ESP32-P4)
- **ESP32-C6-MINI-1U** — Wi-Fi 6 (2.4 GHz) / Thread / Zigbee. Antenna system switches between built-in 3D antenna and external MMCX antenna ports.
- Datasheet (local): [`../datasheets/ESP32-C6_Datasheet.pdf`](../datasheets/ESP32-C6_Datasheet.pdf)

### Integrated peripherals / ICs (part of the Tab5 device)
- Display: 5" IPS TFT 1280x720 (MIPI-DSI), touch/display driver ST7123 / ILI9881C+GT911 / ST7121 (version-dependent; see M5Stack doc). Datasheets: [`../datasheets/ST7123_Spec.pdf`](../datasheets/ST7123_Spec.pdf), [`../datasheets/ST7123_Interface_Protocol.pdf`](../datasheets/ST7123_Interface_Protocol.pdf)
- Camera: SC2356 2MP (1600x1200), MIPI-CSI.
- Audio: ES8388 codec + ES7210 AEC front-end, dual-mic, speaker (NS4150B amp) + 3.5mm jack. Datasheets: [`../datasheets/ES8388_Datasheet.pdf`](../datasheets/ES8388_Datasheet.pdf), [`../datasheets/ES7210_Datasheet.pdf`](../datasheets/ES7210_Datasheet.pdf), [`../datasheets/NS4150B_Datasheet.pdf`](../datasheets/NS4150B_Datasheet.pdf)
- Motion sensor: BMI270 6-axis (accel+gyro, interrupt wake-up). [`../datasheets/BMI270_Datasheet.pdf`](../datasheets/BMI270_Datasheet.pdf)
- RTC: RX8130CE (timed interrupt wake-up). [`../datasheets/RX8130CE_Datasheet.pdf`](../datasheets/RX8130CE_Datasheet.pdf), [`../datasheets/RX8130CE_Register_Manual.pdf`](../datasheets/RX8130CE_Register_Manual.pdf)
- Power: MP4560 buck-boost, IP2326 charge management, INA226 real-time monitoring. [`../datasheets/IP2326_Datasheet.pdf`](../datasheets/IP2326_Datasheet.pdf), [`../datasheets/INA226_Datasheet.pdf`](../datasheets/INA226_Datasheet.pdf)
- I/O expanders: PI4IOE5V6408 (x2, I2C). USB-A host, USB-C (USB 2.0 OTG/power), RS-485 (SIT3088), microSD, HY2.0-4P (PORT.A), M5-Bus, Ext 2.54-6P, Stamp pads.
- Battery (Kit SKU K145): removable NP-F550 Li-ion 7.4V@2000mAh. Report: [`../datasheets/Tab5_NP-F550_Battery_Report.zip`](../datasheets/Tab5_NP-F550_Battery_Report.zip)
- Other: STAMP-PAD (GPIO2/3/4/6/7/8/9) for Cat-M / NB-IoT / LoRa / ZigBee modules (M5Stack extension).

## Notes for this install
- ESPHome config uses Tab5-specific common blocks/features (`common/blocks/connectivity-tab5.yaml`, `common/blocks/boards/m5stack-tab5.yaml`, `common/features/m5stack-tab5/*`).
- Tab5 known constraints from prior decisions: needs `esp32: engineering_sample: true` for rev v1.3 silicon in this install’s config context; display orientation/rotation is device-specific (see AGENTS.local / decision notes).
- Datasheets sourced from M5Stack doc links (official M5Stack OSS mirrors).
