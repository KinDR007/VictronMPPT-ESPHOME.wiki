> Branch `dev`: generated from [`docs/examples/bluesmart-charger-hex.md`](https://github.com/KinDR007/VictronMPPT-ESPHOME/blob/dev/docs/examples/bluesmart-charger-hex.md), changes made here are overwritten. [Documentation site](https://kindr007.github.io/VictronMPPT-ESPHOME/dev/examples/bluesmart-charger-hex/)

# Blue Smart Charger, HEX-mode

Blue Smart IP22 / IP65 charger with Text-mode values plus settings over [HEX-mode](dev-hex-mode).

## What it shows

- Text-mode values next to HEX-mode (`protocol: hex`)
- A register sensor read once an hour
- Maximum charge current (number)
- [Web interface](dev-web-ui) with the files from `web/` (`js_include`, `css_include`) and the device family in `comment`

The TX line must be connected, see [Wiring](dev-hex-mode#wiring). All controls of this device: [HEX presets](dev-hex-presets#charger).

> **Not verified**
>
>
> The charger presets are derived from other Victron documents and frames of a real IP22, there is no HEX document for these chargers. Check every setting on the device before you rely on it.

## Configuration

Source: [`bluesmart-charger-esp32-example-hex.yaml`](https://github.com/KinDR007/VictronMPPT-ESPHOME/blob/main/bluesmart-charger-esp32-example-hex.yaml)

```yaml
# Blue Smart IP22 charger with VE.Direct HEX-mode: Text-mode values plus settings.
# HEX-mode needs the TX line: connect the ESP TX to the VE.Direct RX pin.
# ESP32 is recommended for HEX-mode, see docs/installation.md#requirements.
# The charger presets are not verified on a device: check each setting.
# All presets of this device: docs/hex-presets.md#charger
substitutions:
  name: victron-bluesmart-hex
  external_components_source: github://KinDR007/VictronMPPT-ESPHOME@main

esphome:
  name: ${name}
  friendly_name: ${name}
  comment: "victron:charger"  # device family for the web interface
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
    device_family: charger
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
  # Registers not sent in Text-mode
  - platform: victron
    victron_id: victron0
    preset: charger_maximum_current
    name: "Charger maximum current"
    update_interval: 1h

text_sensor:
  - platform: victron
    victron_id: victron0
    preset: device_state
    name: "Device state"

number:
  - platform: victron
    victron_id: victron0
    preset: battery_maximum_current
    name: "Max charge current"
    max_value: 8  # rated current of your charger
    entity_category: config
```

## Run it

```bash
esphome run bluesmart-charger-esp32-example-hex.yaml
```

See [Build & flash](dev-build-and-flash) for details and the [secrets](dev-installation#secrets) the example needs.
