# ESPHome device documentation

Documentation for devices configured in `/homeassistant/esphome`, organized by **brand**. Each brand folder has a `README.md` with official online docs and GitHub repos.

## Brands

- [`m5stack/`](m5stack/README.md) — M5Stack devices, boards/modules, attachments (Atom Matrix, Tab5, Voice Pyramid).
- [`nabu-casa/`](nabu-casa/README.md) — Nabu Casa / Home Assistant devices (Home Assistant Voice Preview Edition).
- [`geekmagic/`](geekmagic/README.md) — GeekMagic devices (SmallTV).

## Structure

- `<brand>/README.md` — brand overview, official docs, GitHub repos.
- `<brand>/devices/` — per-device records (installed units) and device-family notes. Distinguishes the **device** from the **board/SoC/module** it runs and from **attachments**.
- `<brand>/attachments/` — add-on/attachment modules (not the host device).
- `<brand>/datasheets/` — local datasheets/schematics/PDFs (when downloadable).

> Note: credentials/secrets are not stored in docs; ESPHome configs use `!secret` references.
