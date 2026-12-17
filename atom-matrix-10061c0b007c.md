# M5Stack Atom Matrix (10061C0B007C)

## Identity
- Device: M5Stack Atom Matrix (ESP32-PICO-D4)
- MAC (from filename): `10:06:1C:0B:00:7C`
- ESPHome name: `atom-matrix-10061c0b007c`
- Friendly name: `M5Stack Atom Matrix (10061C0B007C)`
- Config: `atom-matrix-10061c0b007c.yaml`

## Onboard / configured components
- 5x5 WS2812C-2020 RGB LED matrix on GPIO27 (LED/effects feature).
- IMU on I2C (SDA GPIO25 / SCL GPIO21, addr 0x68) with boot probe: reports "Atom Matrix v1 (MPU6886)" or "Atom Matrix v1.1 (BMI270)" as a diagnostic "Board" sensor.
- Front button (exposed to Home Assistant; no on-device behavior).
- WiFi / ESPHome API (encrypted) / OTA / logger / fallback AP (credentials via `!secret`).

## Variants / notes
- Config header notes v1 hardware (MPU6886); actual revision is detected at boot by the IMU probe.
- No known hardware faults documented.
