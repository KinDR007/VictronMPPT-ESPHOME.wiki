> Branch `dev`: generated from [`docs/examples/orion-xs-hex.md`](https://github.com/KinDR007/VictronMPPT-ESPHOME/blob/dev/docs/examples/orion-xs-hex.md), changes made here are overwritten. [Documentation site](https://kindr007.github.io/VictronMPPT-ESPHOME/dev/examples/orion-xs-hex/)

# Orion XS, HEX-mode

Orion XS DC-DC charger with Text-mode values plus settings over [HEX-mode](dev-hex-mode).

## What it shows

- Text-mode values next to HEX-mode (`protocol: hex`)
- Charger mode and device function charger or power supply (select)
- Maximum charge current and the engine detection voltages (number)
- Adaptive absorption (switch)
- [Web interface](dev-web-ui) with the files from `web/` (`js_include`, `css_include`) and the device family in `comment`

The TX line must be connected, see [Wiring](dev-hex-mode#wiring). All controls of this device: [HEX presets](dev-hex-presets#orion).

## Configuration

Source: [`orion-xs-esp32-example-hex.yaml`](https://github.com/KinDR007/VictronMPPT-ESPHOME/blob/main/orion-xs-esp32-example-hex.yaml)

```yaml
# Orion XS DC-DC charger with VE.Direct HEX-mode: Text-mode values plus settings.
# HEX-mode needs the TX line: connect the ESP TX to the VE.Direct RX pin.
# ESP32 is recommended for HEX-mode, see docs/installation.md#requirements.
# All presets of this device: docs/hex-presets.md#orion
substitutions:
  name: victron-orion-xs-hex
  external_components_source: github://KinDR007/VictronMPPT-ESPHOME@main

esphome:
  name: ${name}
  friendly_name: ${name}
  comment: "victron:orion"  # device family for the web interface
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
    device_family: orion
    update_interval: 60s
    # Settings stored in the device flash are written at most once a minute
    min_write_interval: 60s

sensor:
  # Text-mode values, as without HEX-mode
  - platform: victron
    victron_id: victron0
    battery_voltage:
      name: "Output voltage"
    battery_current:
      name: "Output current"
    dc_input_voltage:
      name: "Input voltage"
    dc_input_power:
      name: "Input power"
  # Registers not sent in Text-mode
  - platform: victron
    victron_id: victron0
    preset: charger_temperature
    name: "Charger temperature"

text_sensor:
  - platform: victron
    victron_id: victron0
    preset: device_state
    name: "Device state"

select:
  - platform: victron
    victron_id: victron0
    preset: device_mode
    name: "Charger mode"
  - platform: victron
    victron_id: victron0
    preset: device_function
    name: "Device function"
    entity_category: config

number:
  - platform: victron
    victron_id: victron0
    preset: battery_maximum_current
    name: "Max charge current"
    max_value: 50
    entity_category: config
  # Engine running detection
  - platform: victron
    victron_id: victron0
    preset: start_voltage
    name: "Start voltage"
    min_value: 8
    max_value: 17  # 12 V input
    entity_category: config
  - platform: victron
    victron_id: victron0
    preset: shutdown_voltage
    name: "Shutdown voltage"
    min_value: 8
    max_value: 17  # 12 V input
    entity_category: config

switch:
  - platform: victron
    victron_id: victron0
    preset: adaptive_mode
    name: "Adaptive absorption"
    entity_category: config
```

## Run it

```bash
esphome run orion-xs-esp32-example-hex.yaml
```

See [Build & flash](dev-build-and-flash) for details and the [secrets](dev-installation#secrets) the example needs.
