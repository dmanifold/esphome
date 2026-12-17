# M5Stack Atom Matrix (F8B3B7187318)

## Identity
- Device: M5Stack Atom Matrix (ESP32-PICO-D4)
- MAC (from filename): `F8:B3:B7:18:73:18`
- ESPHome name: `atom-matrix-f8b3b7187318`
- Friendly name: `M5Stack Atom Matrix (F8B3B7187318)`
- Config: `atom-matrix-f8b3b7187318.yaml`

## Onboard / configured components
- 5x5 WS2812C-2020 RGB LED matrix on GPIO27 (LED/effects feature).
- IMU on I2C (SDA GPIO25 / SCL GPIO21, addr 0x68) with boot probe: reports "Atom Matrix v1.1 (BMI270)" or "Atom Matrix v1 (MPU6886)" as a diagnostic "Board" sensor.
- Front button (exposed to Home Assistant; no on-device behavior).
- WiFi / ESPHome API (encrypted) / OTA / logger / fallback AP (credentials via `!secret`).

## Variants / notes
- Config header notes v1.1 hardware (BMI270); actual revision is detected at boot by the IMU probe.
- No known hardware faults documented.
