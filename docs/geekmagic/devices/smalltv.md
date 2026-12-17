# GeekMagic SmallTV (device, as configured in this install)

- Brand site: https://geekmagic.com/
- Official firmware repo (GeekMagicClock): https://github.com/GeekMagicClock/smalltv
- Community ESPHome reference: https://github.com/ViToni/esphome-geekmagic-smalltv
- ESPHome configs (this install):
  - `esphome/geekmagic-smalltv-244cab6cb028.yaml` (MAC 24:4C:AB:6C:B0:28, friendly name “GeekMagic SmallTV (244CAB6CB028)”)
  - `esphome/geekmagic-smalltv-5002917a3014.yaml` (MAC 50:02:91:7A:30:14, friendly name “GeekMagic SmallTV (5002917A3014)”)

## Device vs board/MCU (composition)

**GeekMagic SmallTV** (name used in this install/config) is a small Wi-Fi desktop display/clock **device**. The running board/module is an ESP8266-based ESP-12E.

- **Device:** compact desk display (“small TV” / weather clock form factor). 1.54" 240x240 TFT display, USB-powered.
- **Board/module / MCU running the device:** ESP8266 **ESP-12E** module (Espressif ESP8266EX SoC). No PSRAM. Datasheet: [`../datasheets/ESP8266EX_Datasheet.pdf`](../datasheets/ESP8266EX_Datasheet.pdf).
- **Display (on-board):** 1.54" 240x240 **ST7789V** SPI TFT (configured `model: ST7789V`, 240x240). Datasheet: [`../datasheets/ST7789V_Datasheet.pdf`](../datasheets/ST7789V_Datasheet.pdf).
- **Backlight:** PWM on GPIO5 (inverted, `ledc`), monochromatic.

## ESPHome config structure (this install)
- `common/blocks/connectivity.yaml`, `common/blocks/diagnostics.yaml`, `common/blocks/web-server.yaml`, `common/blocks/factory-reset.yaml`
- `common/blocks/boards/geekmagic-smalltv.yaml` (chip/SPI/board)
- `common/features/geekmagic-smalltv/display.yaml` (display/fonts/pages/backlight)

## Installed devices
| Config | MAC | Friendly name |
|---|---|---|
| `geekmagic-smalltv-244cab6cb028.yaml` | 24:4C:AB:6C:B0:28 | GeekMagic SmallTV (244CAB6CB028) |
| `geekmagic-smalltv-5002917a3014.yaml` | 50:02:91:7A:30:14 | GeekMagic SmallTV (5002917A3014) |

Notes: credentials use `!secret` references; no secrets stored in docs.
