> Branch `dev`: generated from [`docs/examples/bluesmart-charger.md`](https://github.com/KinDR007/VictronMPPT-ESPHOME/blob/dev/docs/examples/bluesmart-charger.md), changes made here are overwritten. [Documentation site](https://kindr007.github.io/VictronMPPT-ESPHOME/dev/examples/bluesmart-charger/)

# Blue Smart Charger

Blue Smart IP65 and IP22 chargers.

## What it shows

- Battery voltage and current
- Charging mode and error as numbers and text
- Device type, 24-bit firmware version, hardware revision and serial number

## Configuration

Source: [`bluesmart-charger-esp32-example.yaml`](https://github.com/KinDR007/VictronMPPT-ESPHOME/blob/main/bluesmart-charger-esp32-example.yaml) · [`bluesmart-charger-esp8266-example.yaml`](https://github.com/KinDR007/VictronMPPT-ESPHOME/blob/main/bluesmart-charger-esp8266-example.yaml)

**ESP32**


```yaml
substitutions:
  name: bluesmart-charger
  external_components_source: github://KinDR007/VictronMPPT-ESPHOME@main

esphome:
  name: ${name}
  friendly_name: ${name}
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
  min_auth_mode: WPA2

ota:
  platform: esphome

logger:
  baud_rate: 0

# If you use Home Assistant please remove this `mqtt` section and uncomment the `api` component!
# The native API has many advantages over MQTT: https://esphome.io/components/api.html#advantages-over-mqtt
mqtt:
  broker: !secret mqtt_host
  username: !secret mqtt_username
  password: !secret mqtt_password
  id: mqtt_client

# api:

uart:
  id: uart_0
  tx_pin: GPIO16  # Text-mode: not connected. HEX-mode: to VE.Direct RX
  rx_pin: GPIO17  # Connect this GPIO and GND to the charger
  baud_rate: 19200
  rx_buffer_size: 256

victron:
  uart_id: uart_0
  id: victron0
  throttle: 10s

sensor:
  - platform: victron
    victron_id: victron0
    battery_voltage:
      name: "output voltage"
    battery_current:
      name: "current"
    error_code:
      name: "error code"
    charging_mode_id:
      name: "mode id"

text_sensor:
  - platform: victron
    victron_id: victron0
    device_type:
      name: "device type"
    firmware_version_24bit:
      name: "firmware version"
    serial_number:
      name: "serial number"
    hardware_revision:
      name: "hardware number"
    error:
      name: "error"
    charging_mode:
      name: "charging mode"
```

**ESP8266**


```yaml
substitutions:
  name: bluesmart-charger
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

# If you use Home Assistant please remove this `mqtt` section and uncomment the `api` component!
# The native API has many advantages over MQTT: https://esphome.io/components/api.html#advantages-over-mqtt
mqtt:
  broker: !secret mqtt_host
  username: !secret mqtt_username
  password: !secret mqtt_password
  id: mqtt_client

# api:

uart:
  id: uart_0
  tx_pin: D8  # Text-mode: not connected. HEX-mode: to VE.Direct RX
  rx_pin: D7  # Connect this GPIO and GND to the MPPT charger
  baud_rate: 19200
  rx_buffer_size: 256

victron:
  uart_id: uart_0
  id: victron0
  throttle: 10s

sensor:
  - platform: victron
    victron_id: victron0
    battery_voltage:
      name: "output voltage"
    battery_current:
      name: "current"
    error_code:
      name: "error code"
    charging_mode_id:
      name: "mode id"

text_sensor:
  - platform: victron
    victron_id: victron0
    device_type:
      name: "device type"
    firmware_version_24bit:
      name: "firmware version"
    serial_number:
      name: "serial number"
    hardware_revision:
      name: "hardware number"
    error:
      name: "error"
    charging_mode:
      name: "charging mode"
```


## HEX-mode

[HEX-mode](dev-hex-mode) presets for Blue Smart chargers are derived from related products and not verified on a device. Start with read-only entities and check the values against VictronConnect before you add settings:

```yaml
victron:
  id: victron0
  uart_id: uart_0
  protocol: hex
  hex:
    device_family: charger

sensor:
  - platform: victron
    victron_id: victron0
    preset: battery_absorption_voltage
    name: "Absorption voltage"

number:
  - platform: victron
    victron_id: victron0
    preset: battery_maximum_current
    name: "Max charge current"
    max_value: 8  # A, the rating of your charger
```

All charger presets: [HEX presets](dev-hex-presets#charger).

## Run it

```bash
esphome run bluesmart-charger-esp32-example.yaml
```

See [Build & flash](dev-build-and-flash) for details and the [secrets](dev-installation#secrets) the example needs.
