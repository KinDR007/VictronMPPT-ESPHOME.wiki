> Branch `dev`: generated from [`docs/examples/smartshunt-hex.md`](https://github.com/KinDR007/VictronMPPT-ESPHOME/blob/dev/docs/examples/smartshunt-hex.md), changes made here are overwritten. [Documentation site](https://kindr007.github.io/VictronMPPT-ESPHOME/dev/examples/smartshunt-hex/)

# Battery monitor, HEX-mode

SmartShunt or BMV-712 with Text-mode values plus settings over [HEX-mode](dev-hex-mode).

## What it shows

- Text-mode values next to HEX-mode (`protocol: hex`)
- A register sensor that is not sent in Text-mode (current in high resolution)
- Battery settings as numbers: capacity, charged voltage, tail current, discharge floor, alarm level
- Relay mode (select), relay and alarm buzzer (switch)
- Settings as `entity_category: config`, so Home Assistant shows them apart from the measurements
- [Web interface](dev-web-ui) with the files from `web/` (`js_include`, `css_include`) and the device family in `comment`

The TX line must be connected, see [Wiring](dev-hex-mode#wiring). All controls of this device: [HEX presets](dev-hex-presets#bmv).

> **Commands**
>
>
> The commands `synchronize`, `zero_current`, `clear_history` and `restore_defaults` exist as presets, but the Victron document does not give the value to write and they are not tested on a device. They are left out of the example.

## Configuration

Source: [`smartshunt-esp32-example-hex.yaml`](https://github.com/KinDR007/VictronMPPT-ESPHOME/blob/main/smartshunt-esp32-example-hex.yaml)

```yaml
# SmartShunt / BMV-712 with VE.Direct HEX-mode: Text-mode values plus settings.
# HEX-mode needs the TX line: connect the ESP TX to the VE.Direct RX pin.
# ESP32 is recommended for HEX-mode, see docs/installation.md#requirements.
# All presets of this device: docs/hex-presets.md#bmv
substitutions:
  name: victron-smartshunt-hex
  external_components_source: github://KinDR007/VictronMPPT-ESPHOME@main

esphome:
  name: ${name}
  friendly_name: ${name}
  comment: "victron:bmv"  # device family for the web interface
  project:
    name: "KinDR007.VictronMPPT-ESPHOME"
    version: 2.0.0

esp32:
  board: esp32dev
  framework:
    type: esp-idf

external_components:
  - source: ${external_components_source}
    refresh: 0s

wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password

ota:
  platform: esphome

logger:
  baud_rate: 0

api:

# Web interface, see docs/web-ui.md. Copy web/victron-ui.js and web/victron-ui.css
# from the repository next to this file and drop the "web/" in the paths.
web_server:
  port: 80
  version: 3
  js_url: ""
  js_include: web/victron-ui.js
  css_include: web/victron-ui.css

uart:
  id: uart_0
  tx_pin: GPIO16  # Connect to the RX pin of the VE.Direct port
  rx_pin: GPIO17  # Connect to the TX pin of the VE.Direct port
  baud_rate: 19200
  rx_buffer_size: 256

victron:
  uart_id: uart_0
  id: victron0
  throttle: 10s
  protocol: hex
  hex:
    device_family: bmv
    update_interval: 60s
    # Settings stored in the device flash are written at most once a minute
    min_write_interval: 60s

sensor:
  # Text-mode values, as without HEX-mode
  - platform: victron
    victron_id: victron0
    battery_voltage:
      name: "Battery voltage"
    battery_current:
      name: "Battery current"
    state_of_charge:
      name: "State of charge"
    time_to_go:
      name: "Time to go"
  # Registers not sent in Text-mode
  - platform: victron
    victron_id: victron0
    preset: current_high_resolution
    name: "Battery current (high resolution)"

number:
  # Battery settings
  - platform: victron
    victron_id: victron0
    preset: battery_capacity
    name: "Battery capacity"
    entity_category: config
  - platform: victron
    victron_id: victron0
    preset: charged_voltage
    name: "Charged voltage"
    entity_category: config
  - platform: victron
    victron_id: victron0
    preset: tail_current
    name: "Tail current"
    entity_category: config
  - platform: victron
    victron_id: victron0
    preset: discharge_floor
    name: "Discharge floor"
    entity_category: config
  # Alarm level, 0 disables the alarm
  - platform: victron
    victron_id: victron0
    preset: alarm_low_soc
    name: "Alarm low SOC"
    entity_category: config

select:
  - platform: victron
    victron_id: victron0
    preset: relay_mode
    name: "Relay mode"
    entity_category: config

switch:
  # Takes effect only with relay mode "Remote"
  - platform: victron
    victron_id: victron0
    preset: relay_state_control
    name: "Relay"
  - platform: victron
    victron_id: victron0
    preset: alarm_buzzer
    name: "Alarm buzzer"
    entity_category: config
```

## Run it

```bash
esphome run smartshunt-esp32-example-hex.yaml
```

See [Build & flash](dev-build-and-flash) for details and the [secrets](dev-installation#secrets) the example needs.
