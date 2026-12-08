# `rs101` branch: a working Balboa RS101 install

This branch is a snapshot of one real, working install. It is based on upstream commit
`c469a61`. Keep it as a reference config. It is not meant to be merged.

The general findings went upstream separately:
- `status_bits` option and `raw_status` diagnostics (PR);
- RS101 notes and the ESP32 "scope" diagnostic method in `docs/` (PR);
- card extras (PR);
- the RS101 field report (issue).

## Hardware

| Part | Details |
|---|---|
| Controller | Balboa **RS101**, board label `RS101CER1B`, date code `20160512` (VS series, 230 V) |
| Topside panel | 4-button VL-style panel: Warm, Cool, Light, Jets; RJ45 to the controller |
| Pump | one 2-speed pump (low speed doubles as circulation) |
| Heater | ~2.4 kW element |
| ESP32 | generic 38-pin ESP32 DevKit (ESP32-WROOM-32) |
| Extras | 2 × DS18B20 (water and air) on GPIO4; smart relay with energy meter on the tub supply |
| Firmware | ESPHome 2026.11.2, `esp-idf` |

Wiring: Data/Clock go through 2.2 kΩ / 4.7 kΩ dividers and 220 Ω to GPIO34/35. The buttons
use PC817 optocouplers with 220 Ω on GPIO25 (Warm), 26 (Cool), 27 (Light) and 32 (Jets).
The ESP32 shares ground with RJ45 wire 4.

## What is different from upstream `c469a61`

`esp32-spa/inputs/` (see `git diff c469a61 -- esp32-spa`):
- **`lamp` binary sensor**: the light is on p4 bit 0. Upstream treated that bit as a checksum
  and dropped every frame while the light was on. The p4 checksum is disabled.
- **`raw_status` text sensor** (diagnostic): the status bits of p1 and p4, published when a new
  combination stays stable. Frames that fail the checksum are included.
- **6 h automatic COOL press disabled** (`auto_refresh_enabled = false`). The firmware reads
  the set point once after boot instead (see the `interval:` block in the YAML).

`rs101/esp32-spa-rs101.yaml`, the ESPHome config:
- status bits renamed for the RS101:

  | Entity | Source |
  |---|---|
  | `Spa Heater Status` | component type `light` (p4 bit 1) |
  | `Spa Circulation Status` | type `heater` (p1 bit 2, pump at any speed) |
  | `Spa Light Status` | type `lamp` (p4 bit 0) |
- `Spa High/Low Temperature` numbers in °C, range 25–40;
- `Set Spa High` / `Set Spa Low` buttons drive the set point with a press-and-verify loop;
- error code `OK` instead of an empty state;
- DS18B20 water and air probes, Wi-Fi signal, uptime.

Secrets are referenced with `!secret spa_api_key`, `spa_ota_password`, `spa_ap_password`,
`wifi_ssid` and `wifi_password`.

## Home Assistant

`rs101/home-assistant/spa_schedule.yaml` is a package for a two-tariff schedule:

| Time | Action |
|---|---|
| 23:01 | heat to **High** (Comfort, 40 °C), check the set point, notify on failure |
| 06:55 | lower to **Low** (Economy, 34 °C). On failure: cut power via the relay and notify |
| 07:00–22:55 | guard: if the set point drifts above Low + 1.5 °C, press Set Low again |
| any time | `input_boolean.spa_day_bath` on = High for the rest of the day |

The tub stays powered all the time. The heater simply does not run on the day tariff,
because the set point is below the water temperature.

## Card

`rs101/spa-control-card.js` is the card as used here. It is based on the upstream card from
before the target-temperature firmware and matches this firmware. Configuration:

```yaml
type: custom:spa-control-card
device_name: esp32-spa
pump_entity: binary_sensor.esp32_spa_spa_circulation_status
water_entity: sensor.esp32_spa_hottub_water_temp   # DS18B20 reference
power_entity: sensor.spa_power_power               # relay energy meter
high_script: script.spa_comfort
low_script: script.spa_economy
high_setting: 40
low_setting: 34
```

It shows the DS18B20 reading above the panel temperature, power top-left and Wi-Fi bars
top-right, with Comfort/Economy preset buttons. Tap a temperature to toggle an inline
history graph. The light and jets buttons light up while those are on.
