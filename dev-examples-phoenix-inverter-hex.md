> Branch `dev`: generated from [`docs/examples/phoenix-inverter-hex.md`](https://github.com/KinDR007/VictronMPPT-ESPHOME/blob/dev/docs/examples/phoenix-inverter-hex.md), changes made here are overwritten. [Documentation site](https://kindr007.github.io/VictronMPPT-ESPHOME/dev/examples/phoenix-inverter-hex/)

# Phoenix Inverter, HEX-mode

Phoenix Inverter with Text-mode values plus settings over [HEX-mode](dev-hex-mode).

## What it shows

- Text-mode values next to HEX-mode (`protocol: hex`)
- `keepalive` below 24 s, so an inverter with hibernation keeps answering
- Inverter mode and relay mode (select), relay (switch)
- A write-only setting (low battery shutdown) with explicit limits
- A button that saves the settings (`nvm_command` 1)
- [Web interface](dev-web-ui) with the files from `web/` (`js_include`, `css_include`) and the device family in `comment`

The TX line must be connected, see [Wiring](dev-hex-mode#wiring). All controls of this device: [HEX presets](dev-hex-presets#inverter).

> **Save the settings**
>
>
> The inverter keeps changed settings only after a save. Press **Save settings** after changing them, otherwise they are lost on the next restart. Most settings are write-only: the entity shows the last written value and is unknown after the ESP restarts.

## Configuration

Source: [`phoenix-inverter-esp32-example-hex.yaml`](https://github.com/KinDR007/VictronMPPT-ESPHOME/blob/main/phoenix-inverter-esp32-example-hex.yaml)

```yaml
# Phoenix Inverter with VE.Direct HEX-mode: Text-mode values plus settings.
# HEX-mode needs the TX line: connect the ESP TX to the VE.Direct RX pin.
# ESP32 is recommended for HEX-mode, see docs/installation.md#requirements.
# All presets of this device: docs/hex-presets.md#inverter
substitutions:
  name: victron-inverter-hex
  external_components_source: github://KinDR007/VictronMPPT-ESPHOME@main

esphome:
  name: ${name}
  friendly_name: ${name}
  comment: "victron:inverter"  # device family for the web interface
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
    device_family: inverter
    update_interval: 60s
    # Settings stored in the device flash are written at most once a minute
    min_write_interval: 60s
    # Below 24 s, otherwise an inverter with hibernation stops answering
    keepalive: 20s

sensor:
  # Text-mode values, as without HEX-mode
  - platform: victron
    victron_id: victron0
    battery_voltage:
      name: "Battery voltage"
    ac_out_voltage:
      name: "AC out voltage"
    ac_out_current:
      name: "AC out current"
    ac_out_apparent_power:
      name: "AC out apparent power"
  # Registers not sent in Text-mode
  - platform: victron
    victron_id: victron0
    preset: history_energy
    name: "Lifetime energy"
    update_interval: 10min

text_sensor:
  - platform: victron
    victron_id: victron0
    preset: device_state
    name: "Device state"

select:
  - platform: victron
    victron_id: victron0
    preset: device_mode
    name: "Inverter mode"
  - platform: victron
    victron_id: victron0
    preset: relay_mode
    name: "Relay mode"
    entity_category: config

switch:
  # Takes effect only with relay mode "Remote"
  - platform: victron
    victron_id: victron0
    preset: relay_control
    name: "Relay"

number:
  # Write-only settings: the inverter does not report them back
  - platform: victron
    victron_id: victron0
    preset: shutdown_low_voltage_set
    name: "Low battery shutdown"
    min_value: 9.3
    max_value: 11.8  # 12 V model, see voltage_range_min/max
    entity_category: config

button:
  # Changed settings are lost on restart until saved
  - platform: victron
    victron_id: victron0
    preset: nvm_command
    name: "Save settings"
    value: 1
    entity_category: config
```

## Run it

```bash
esphome run phoenix-inverter-esp32-example-hex.yaml
```

See [Build & flash](dev-build-and-flash) for details and the [secrets](dev-installation#secrets) the example needs.
