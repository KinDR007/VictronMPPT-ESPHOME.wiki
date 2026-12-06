> Branch `dev`: generated from [`docs/examples/smartsolar-mppt-hex.md`](https://github.com/KinDR007/VictronMPPT-ESPHOME/blob/dev/docs/examples/smartsolar-mppt-hex.md), changes made here are overwritten. [Documentation site](https://kindr007.github.io/VictronMPPT-ESPHOME/dev/examples/smartsolar-mppt-hex/)

# Solar charger, HEX-mode

SmartSolar MPPT with Text-mode values plus registers and settings over [HEX-mode](dev-hex-mode).

## What it shows

- Text-mode values next to HEX-mode (`protocol: hex`)
- Register sensors from presets
- Device state as text, updated by asynchronous messages only
- "No input power" bit of the off reason as binary sensor
- Charge current and voltages (number), charger mode and load output mode (select), adaptive absorption (switch)
- Buttons that start and stop a manual equalisation
- `min_write_interval` for settings stored in the device flash
- [Web interface](dev-web-ui) with the files from `web/` (`js_include`, `css_include`) and the device family in `comment`

The TX line must be connected, see [Wiring](dev-hex-mode#wiring). All controls of this device: [HEX presets](dev-hex-presets#mppt).

The charge voltages are accepted only with battery type **User defined** (`battery_type` 255).

## Configuration

**ESP32 (recommended)**


Source: [`smartsolar-mppt-esp32-example-hex.yaml`](https://github.com/KinDR007/VictronMPPT-ESPHOME/blob/main/smartsolar-mppt-esp32-example-hex.yaml)

```yaml
# SmartSolar MPPT with VE.Direct HEX-mode: Text-mode values plus settings.
# HEX-mode needs the TX line: connect the ESP TX to the VE.Direct RX pin.
# ESP32 is recommended for HEX-mode, see docs/installation.md#requirements.
# All presets of this device: docs/hex-presets.md#mppt
substitutions:
  name: victron-mppt-hex
  external_components_source: github://KinDR007/VictronMPPT-ESPHOME@main

esphome:
  name: ${name}
  friendly_name: ${name}
  comment: "victron:mppt"  # device family for the web interface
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
    device_family: mppt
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
    panel_voltage:
      name: "Panel voltage"
    panel_power:
      name: "Panel power"
    yield_today:
      name: "Yield today"
  # Registers not sent in Text-mode
  - platform: victron
    victron_id: victron0
    preset: charger_internal_temperature
    name: "Charger temperature"

text_sensor:
  - platform: victron
    victron_id: victron0
    preset: device_state
    name: "Device state"
    update_interval: never  # updated by asynchronous messages

binary_sensor:
  - platform: victron
    victron_id: victron0
    preset: device_off_reason
    name: "No input power"
    bitmask: 0x00000001

number:
  # Charge settings. Voltages need battery type "User defined".
  - platform: victron
    victron_id: victron0
    preset: battery_maximum_current
    name: "Max charge current"
    max_value: 15  # rated current of your charger
    entity_category: config
  - platform: victron
    victron_id: victron0
    preset: battery_absorption_voltage
    name: "Absorption voltage"
    min_value: 10
    max_value: 15  # 12 V battery
    entity_category: config
  - platform: victron
    victron_id: victron0
    preset: battery_float_voltage
    name: "Float voltage"
    min_value: 10
    max_value: 15  # 12 V battery
    entity_category: config

select:
  - platform: victron
    victron_id: victron0
    preset: device_mode
    name: "Charger mode"
  # Models with a load output (10, 15, 20 A)
  - platform: victron
    victron_id: victron0
    preset: load_output_control
    name: "Load output mode"
    entity_category: config

switch:
  - platform: victron
    victron_id: victron0
    preset: adaptive_mode
    name: "Adaptive absorption"
    entity_category: config

button:
  # Models with manual equalisation
  - platform: victron
    victron_id: victron0
    preset: remote_command
    name: "Start equalisation"
    value: 1
  - platform: victron
    victron_id: victron0
    preset: remote_command
    name: "Stop equalisation"
    value: 2
```

**ESP8266**


A smaller configuration for an existing ESP8266, see [Requirements](dev-installation#requirements) for its limits. It also shows a register without preset and a `switch` with custom values.

Source: [`smartsolar-mppt-esp8266-example-hex.yaml`](https://github.com/KinDR007/VictronMPPT-ESPHOME/blob/main/smartsolar-mppt-esp8266-example-hex.yaml)

```yaml
# SmartSolar MPPT with VE.Direct HEX-mode: Text-mode values plus settings.
# HEX-mode needs the TX line: connect the ESP TX to the VE.Direct RX pin.
# See docs/hex-mode.md and the VE.Direct pinout in docs/wiring.md.
substitutions:
  name: victron-mppt-hex
  external_components_source: github://KinDR007/VictronMPPT-ESPHOME@main

esphome:
  name: ${name}
  friendly_name: ${name}
  project:
    name: "KinDR007.VictronMPPT-ESPHOME"
    version: 2.0.0

esp8266:
  board: d1_mini

external_components:
  - source: ${external_components_source}
    refresh: 0s

wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password
  min_auth_mode: WPA2

ota:
  platform: esphome

logger:
  baud_rate: 0
  esp8266_store_log_strings_in_flash: false

api:

uart:
  id: uart_0
  tx_pin: D8  # Connect to the RX pin of the VE.Direct port
  rx_pin: D7  # Connect to the TX pin of the VE.Direct port
  baud_rate: 19200
  rx_buffer_size: 256

victron:
  uart_id: uart_0
  id: victron0
  throttle: 10s
  protocol: hex
  hex:
    device_family: mppt
    update_interval: 30s
    # Settings stored in the device flash are written at most once a minute
    min_write_interval: 60s

sensor:
  # Text-mode values, as without HEX-mode
  - platform: victron
    victron_id: victron0
    battery_voltage:
      name: "Battery voltage"
    panel_power:
      name: "Panel power"
  # Registers not sent in Text-mode
  - platform: victron
    victron_id: victron0
    preset: charger_internal_temperature
    name: "Charger temperature"
  - platform: victron
    victron_id: victron0
    preset: battery_absorption_voltage
    name: "Absorption voltage"
    update_interval: 5min
  # A register without preset
  - platform: victron
    victron_id: victron0
    register: 0xEDDF
    type: un16
    scale: 0.1
    unit_of_measurement: A
    name: "Charger maximum current"
    update_interval: 1h

text_sensor:
  - platform: victron
    victron_id: victron0
    preset: device_state
    name: "Device state"
    update_interval: never  # updated by asynchronous messages

binary_sensor:
  - platform: victron
    victron_id: victron0
    preset: device_off_reason
    bitmask: 0x00000001
    name: "No input power"

number:
  - platform: victron
    victron_id: victron0
    preset: battery_maximum_current
    name: "Max charge current"
    max_value: 15

select:
  - platform: victron
    victron_id: victron0
    preset: device_mode
    name: "Charger mode"

switch:
  - platform: victron
    victron_id: victron0
    preset: load_output_control
    on_value: 4  # always on
    off_value: 0  # always off
    name: "Load output"

button:
  - platform: victron
    victron_id: victron0
    register: 0x0200
    type: un8
    value: 1
    name: "Charger on"
```

## Run it

```bash
esphome run smartsolar-mppt-esp32-example-hex.yaml
```

See [Build & flash](dev-build-and-flash) for details and the [secrets](dev-installation#secrets) the example needs.
