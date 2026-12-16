# Creality Space Pi → ESPHome

[Українською](README.uk.md)

An ESP32 sits on the ribbon cable between the display and the control board of a
**Creality Space Pi** filament dryer. It reads everything the display shows and presses the
four buttons, so the dryer can be controlled from a browser, Home Assistant or any HTTP client.
The stock electronics and firmware stay untouched.

Based on [fenihx/Creality-Pi-Space-ESPHome](https://github.com/fenihx/Creality-Pi-Space-ESPHome) (MIT).
The display-reading component, the PCB and the wiring are fenihx's work; the protocol was first
decoded by [Ermakov/CrealitySpacePiAutomation](https://github.com/Ermakov/CrealitySpacePiAutomation).

## What is different from the original

- **Target temperature** (45–70 °C, 1 °C steps) is set separately from the material.
- **Pause during a power outage.** If the dryer runs from a power station, the ESP remembers the
  remaining time, material and temperature in flash, turns the dryer off, and resumes when mains
  power is back. The dryer only takes whole hours, so the ESP stops it at the exact minute.
- **Resume Now / Pause Now / Cancel Outage Resume** buttons, and a **Simulate Outage** switch for testing.
- **"Off" is reported after 1.5 s** instead of 3 s.
- Setting the drying time no longer waits an extra 10 s after the temperature.
- Pins and Home Assistant entities are in one `substitutions` block; passwords are in `secrets.yaml`.
- Builds with ESPHome 2026.10 (`material_select.state` replaced with `current_option()`).

## Tested on

Creality Space Pi, model DB-03 (220 V, 45–70 °C), ESP32-WROOM-32U, ESPHome 2026.10.
fenihx lists the Space Pi Plus as supported too; I have not tried it.
**Space Pi V2 / V2 Plus are untested** and may use a different display protocol.

My own board is hand-wired and uses other GPIOs. This exact config, with the default pins below
(the same as in fenihx's original), compiles but has not been run on a dryer.

Not verified yet: the exact stop at the very end of a resumed run.

## Hardware

> ⚠️ There is mains voltage inside the dryer. Unplug it before opening. You do this at your own risk.

- a classic ESP32 board (`esp32dev`)
- a BSS138 logic level shifter (5 V ↔ 3.3 V)
- 4 × P-channel MOSFET IRLML6402, one per button
- 2 × 1 kΩ resistors on SDA and SCL
- IDC-10 connectors and a 10-wire ribbon cable

The wiring diagram, Gerber files and 3D models are in the
[original repository](https://github.com/fenihx/Creality-Pi-Space-ESPHome).

| IDC-10 pin | Signal | Default GPIO |
|---|---|---|
| 1 | +5 V | – |
| 2 | GND | GND |
| 3 | SDA | 21 |
| 4 | SCL | 22 |
| 7 | Power | 16 |
| 8 | Down | 27 |
| 9 | Up | 17 |
| 10 | Set | 25 |

Wired differently? Change the pins in `substitutions` at the top of `space-pi.yaml`.
Check pins 1 and 2 with a multimeter first: there must be 5 V between them. A mirrored connector
swaps every pair, including +5 V and GND, and can damage the ESP32 or the dryer.

## Install

1. Copy `secrets.example.yaml` to `secrets.yaml` and fill it in.
2. Connect the ESP32 over USB and flash it:
   ```bash
   esphome run space-pi.yaml
   ```
3. Open `http://creality-space-pi.local` and compare temperature, humidity and material with the display.
4. Optional: add the device to Home Assistant (ESPHome integration).

The web page has no password. Keep the ESP in a trusted network, or add `auth:` under `web_server:`.

## Outage pause

Put two Home Assistant sensors of your power station or UPS into `grid_frequency_entity` (Hz) and
`grid_input_power_entity` (W). Mains is considered present above 40 Hz or 10 W. Without these
sensors the automatic pause stays inactive and nothing else changes.

Good to know:

- **Pause Now** is meant for an outage. If mains is present, the dryer resumes by itself within
  about 10 seconds. Without the sensors it stays paused until you press **Resume Now**.
- Do not combine the pause with **Auto Power On**: it turns the paused dryer back on.
- **Cancel Script and Stop** presses the power button, so it turns on a dryer that is off.

## HTTP examples

```bash
curl http://creality-space-pi.local/sensor/Humidity
curl -X POST -d '' "http://creality-space-pi.local/button/Start%20Script/press"
```

## License

MIT, see [LICENSE](LICENSE).
