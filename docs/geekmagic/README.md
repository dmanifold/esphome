# GeekMagic

Documentation for GeekMagic devices in this ESPHome install.

## Official online docs / presence (main location)

- GeekMagic site/store: https://geekmagic.com/ (product pages; no centralized public datasheet index found)
- Example product page (SmallTV / weather clock line): https://geekmagic.com/products/geekmagic-smalltv
- Manuals.plus user manuals (third-party hosting, useful reference): https://manuals.plus/ (search “GeekMagic Smalltv”)

> Note: GeekMagic model naming varies by seller/listing (“SmallTV”, “SmallTV Pro”, “SmallTV Ultra”, “Smart Weather Clock”). The docs here describe the **actual hardware/config used in this install** and avoid guessing a marketing name beyond what’s evidenced.

## GitHub repos (relevant / community)

- GeekMagicClock official firmware repo (SmallTV): https://github.com/GeekMagicClock/smalltv
- Community ESPHome config for GeekMagic SmallTV: https://github.com/ViToni/esphome-geekmagic-smalltv
- Community firmware (ESP8266): https://github.com/iodn/geekmagic-tv-esp8266
- Community HA integration/docs reference: https://github.com/adrienbrault/geekmagic-hacs

## Local docs

- Devices: [`devices/`](devices/)
- Datasheets: [`datasheets/`](datasheets/)

## Devices in this install

| Device (as configured) | Board/MCU | ESPHome config | Notes |
|---|---|---|---|
| GeekMagic SmallTV (244CAB6CB028) | ESP8266 ESP-12E (ESP8266EX) | `esphome/geekmagic-smalltv-244cab6cb028.yaml` | 1.54" 240x240 ST7789V |
| GeekMagic SmallTV (5002917A3014) | ESP8266 ESP-12E (ESP8266EX) | `esphome/geekmagic-smalltv-5002917a3014.yaml` | 1.54" 240x240 ST7789V |
