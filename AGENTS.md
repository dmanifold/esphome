# ESPHome instructions

These instructions apply when working with ESPHome in this Home Assistant
installation (configs under `/homeassistant/esphome/`, flashing, validation,
device bring-up). They supplement `/homeassistant/AGENTS.local.md` and
`/homeassistant/AGENTS.md`; the safety and approval rules there always take
precedence.

**Rule:** any ESPHome-related instruction or procedure added in the future must be
written to this file (`/homeassistant/esphome/AGENTS.md`), not to
`/homeassistant/AGENTS.local.md` or `/homeassistant/AGENTS.md`.

## ESPHome

- The device being programmed is usually plugged into the Home Assistant server
  on serial port `/dev/ttyACM2`.
- Always verify that the device connected to the port is the one that corresponds
  to the YAML configuration file being updated before compiling or uploading.
- You are authorised to compile and upload changes when the device is connected
  to the Home Assistant server's port and matches the config being written.

## ESPHome: configuring a device from scratch

Standing procedure when asked to configure a new or unknown ESPHome device
(including "do the same" for a swapped unit). Follow it rather than
re-deriving the steps.

1. Identify the hardware
   - `esphome_serial list_ports` — the port is usually `/dev/ttyACM2`, but may
     be `/dev/ttyUSB0` (often described as "M5stack").
   - `esphome_serial detect --port <port>` — confirm chip family/variant matches
     the board and YAML you intend to flash.

2. Name from product + MAC
   - ESPHome hostnames are limited to 31 characters, so use
     `<model>-<mac12hex>` (e.g. `atom-matrix-f8b3b7187318`); drop the vendor
     prefix if the full name overflows.
   - Friendly name: `<Manufacturer Product> (<MAC upper-case, no colons>)`.
   - ESP32 chips have no separate serial number — the eFuse MAC is the hardware
     ID Home Assistant uses as `unique_id`.

3. Obtain the MAC before final naming
   - If it already runs ESPHome, read `wifi: Local MAC` from the logs.
   - Stock or third-party firmware usually does not expose it: create the
     temporary config (step 4), flash over USB, and read the `MAC:` line from
     the esptool upload output.

4. Create the baseline config (connectivity + logging only)
   - `esphome_config_create` with: `esp32` board, `logger` DEBUG at 115200,
     `api` encryption using `!secret esphome_api_encryption_key`, `ota` using
     `!secret esphome_ota_password`, `wifi` from secrets plus a fallback AP,
     `captive_portal`, `debug`, and text/sensors for version, MAC, IP, SSID,
     device info, uptime, WiFi signal and heap.
   - Validate with `esphome_config_validate` before flashing.
   - Keep all credentials as `!secret` references; never inline them.

5. Flash, then rename to the final identity
   - USB first: `esphome_serial install`. The 460800 baud attempt may fail and
     auto-retry at 115200 — that is normal and the flash is still verified.
   - Read the MAC (step 3), then `esphome_device_lifecycle rename` to
     `<model>-<mac12hex>` (config-only; `esphome: name` follows automatically).
   - Set `friendly_name` with the MAC via `esphome_config_update`, passing
     `expected_sha256`.
   - OTA the final name: `esphome_firmware install` with the device IP (from the
     serial log or `esphome_troubleshoot connectivity`).

6. Add it to Home Assistant
   - `hab integration flow list`; abort any stale discovery for the old or
     temporary name.
   - Confirm the new discovery with
     `hab integration flow step <flow_id> --data '{}'`.
   - Verify via `integration_entities('esphome')` or states filtered by the new
     slug (MAC/IP/SSID/uptime) and that Device Builder shows the final config
     with the device `state: loaded`.

7. Leave no loose ends
   - The temporary config is renamed, never duplicated; confirm only the final
     YAML remains.
   - Back up any pre-existing firmware/config worth keeping before overwriting
     stock firmware.

## ESPHome naming convention

- **Hostname / `esphome.name`**: `<model-slug>-<mac12lower>` (lowercase product/model slug + 12 lowercase hex MAC chars, no colons). Must be <= 31 characters (ESPHome limit); drop the vendor prefix only if needed to fit. The MAC is the stable hardware ID (eFuse / HA unique_id).
- **YAML filename**: `<model-slug>-<mac12lower>.yaml` (MAC-based, like the Atom Matrix/GeekMagic files), regardless of the device hostname or friendly name.
- **Friendly name**: `<Manufacturer Product> (<MAC12UPPER>)`.
- **Device file structure**: identity + substitutions + `packages:` only; reusable code in `common/blocks/` (building blocks: connectivity/diagnostics/board/web/factory-reset) and `common/features/` (behaviour), keyed by hardware/feature. Credentials stay as `!secret` references.

**Existing devices:** only change the YAML filename to match this convention. Do **not** change `esphome.name` / hostname / `friendly_name` for existing devices (renaming them changes HA entity IDs and breaks references) unless explicitly requested.

## ESPHome common files (`/homeassistant/esphome/common/`)

Shared config is split into **building blocks** (plumbing) and **features** (behaviour). Device YAMLs keep only identity + substitutions + `packages:` includes.

- `common/blocks/connectivity.yaml` — logger, API (encrypted, `!secret`), OTA (password, `!secret`), WiFi + fallback AP (`${fallback_ap_ssid}`), captive portal.
- `common/blocks/diagnostics.yaml` — status binary sensor, debug, safe_mode, Restart/Safe Mode buttons, uptime/WiFi signal/heap sensors, MAC/IP/SSID text sensors.
- `common/blocks/web-server.yaml` — local web server (port 80). Optional.
- `common/blocks/factory-reset.yaml` — factory reset button. Optional (wipes stored state).
- `common/blocks/boards/<model>.yaml` — board/chip/bus definition + board identity sensor (e.g. `atom-matrix.yaml`, `geekmagic-smalltv.yaml`).
- `common/features/<model>/<feature>.yaml` — device behaviour (e.g. `atom-matrix/leds.yaml`, `atom-matrix/button.yaml`, `geekmagic-smalltv/display.yaml`).

Notes: keep credentials as `!secret` references; `esphome: on_boot` cannot be merged from multiple packages (keep a single `on_boot` in the owning feature/board file).

## Device documentation (per device)

- Every device YAML (`<device>.yaml`) must have a same-named Markdown file next to it (`<device>.md`).
- Keep the `.md` factual (no manual replication): identity (MAC/name/friendly/config), onboard/connected components and how they are configured, hardware/config variants, and known issues/faults.
- **Maintenance rule:** whenever we find out more about a device or its hardware/configuration/connected peripherals/issues, update its `.md` in the same change.

## Reference

- Device/board/attachment docs and local datasheets: `/homeassistant/esphome/docs/` (brand-organized; see `docs/README.md`).
- **Use local docs first:** before searching online for ESPHome/device/board/attachment/datasheet information, check `/homeassistant/esphome/docs/` (and existing local YAML/common package configs) first. Search online only when local docs are missing or insufficient; prefer official vendor/manufacturer sources (e.g. M5Stack docs, Nabu Casa, Espressif).
- **Downloaded docs (local only, not committed):** when downloading original vendor/manufacturer documentation for future reference, save it under `docs/<brand>/datasheets/` and **do not commit** it. Add the original source URL and a local link to `docs/downloaded-docs-sources.md`.
