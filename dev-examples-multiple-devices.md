> Branch `dev`: generated from [`docs/examples/multiple-devices.md`](https://github.com/KinDR007/VictronMPPT-ESPHOME/blob/dev/docs/examples/multiple-devices.md), changes made here are overwritten. [Documentation site](https://kindr007.github.io/VictronMPPT-ESPHOME/dev/examples/multiple-devices/)

# Multiple devices

Two MPPT chargers on one ESP, each on its own UART bus, and an MPPT with a BMV in HEX-mode.

## What it shows

- Two UART buses: `uart_0` on D7, `uart_1` on D5
- Two hubs, `victron0` and `victron1`
- Every entity references its hub with `victron_id`

> **Tip**
>
> The ESP8266 has only one full hardware UART for receiving, the second bus runs as software serial. Use an ESP32 for more than one device: it has additional hardware UARTs and more memory, see [Requirements](dev-installation#requirements).

## Configuration

Source: [`smartsolar-mppt-esp8266-example-multiple-uarts.yaml`](https://github.com/KinDR007/VictronMPPT-ESPHOME/blob/main/smartsolar-mppt-esp8266-example-multiple-uarts.yaml)

```yaml
substitutions:
  name: victron
  device0: victron0
  device1: victron1
  external_components_source: github://KinDR007/VictronMPPT-ESPHOME@main

esphome:
  name: ${name}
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

# If you use Home Assistant please remove this `mqtt` section and uncomment the `api` component!
# The native API has many advantages over MQTT: https://esphome.io/components/api.html#advantages-over-mqtt
mqtt:
  broker: !secret mqtt_host
  username: !secret mqtt_username
  password: !secret mqtt_password
  id: mqtt_client

# api:

uart:
  - id: uart_0
    tx_pin: D8  # Text-mode: not connected. HEX-mode: to VE.Direct RX
    rx_pin: D7  # Connect this GPIO and GND to the first MPPT charger
    baud_rate: 19200
    rx_buffer_size: 256
  - id: uart_1
    tx_pin: D6  # Text-mode: not connected. HEX-mode: to VE.Direct RX
    rx_pin: D5  # Connect this GPIO and GND to the second MPPT charger
    baud_rate: 19200
    rx_buffer_size: 256

victron:
  - id: victron0
    uart_id: uart_0
    throttle: 10s
  - id: victron1
    uart_id: uart_1
    throttle: 10s

sensor:
  - platform: victron
    victron_id: victron0
    max_power_yesterday:
      name: "${device0} max power yesterday"
    panel_voltage:
      name: "${device0} panel voltage"
    panel_power:
      name: "${device0} panel power"
    battery_current:
      name: "${device0} panel current"
    load_current:
      name: "${device0} load current"

  - platform: victron
    victron_id: victron1
    max_power_yesterday:
      name: "${device1} max power yesterday"
    panel_voltage:
      name: "${device1} panel voltage"
    panel_power:
      name: "${device1} panel power"
    battery_current:
      name: "${device1} panel current"
    load_current:
      name: "${device1} load current"

text_sensor:
  - platform: victron
    victron_id: victron0
    charging_mode:
      name: "${device0} charging mode"
    error:
      name: "${device0} error"
    tracking_mode:
      name: "${device0} tracking mode"

  - platform: victron
    victron_id: victron1
    charging_mode:
      name: "${device1} charging mode"
    error:
      name: "${device1} error"
    tracking_mode:
      name: "${device1} tracking mode"
```

## HEX-mode: MPPT and BMV on one ESP

Devices of different families on one ESP with [HEX-mode](dev-hex-mode): each device gets its own UART bus and hub with its own `device_family`. An ESP32 has enough hardware UARTs for both directions of two ports.

> **Isolate each port with its own ADUM1201**
>
> Do not connect the VE.Direct GND of both devices directly to the ESP. The GND of a BMV or SmartShunt is on the battery side of the shunt, the GND of an MPPT on the system side. Joined through the ESP they bypass the shunt: the battery monitor measures wrong values and current can flow through the ESP. Connect every VE.Direct port through its own [ADUM1201](dev-wiring#isolated-connection-recommended), with HEX-mode in both directions (TX and RX).

```yaml
uart:
  - id: uart_mppt
    tx_pin: GPIO17  # to MPPT VE.Direct RX
    rx_pin: GPIO16  # to MPPT VE.Direct TX
    baud_rate: 19200
    rx_buffer_size: 256
  - id: uart_bmv
    tx_pin: GPIO25  # to BMV VE.Direct RX
    rx_pin: GPIO26  # to BMV VE.Direct TX
    baud_rate: 19200
    rx_buffer_size: 256

victron:
  - id: mppt
    uart_id: uart_mppt
    protocol: hex
    hex:
      device_family: mppt
  - id: bmv
    uart_id: uart_bmv
    protocol: hex
    hex:
      device_family: bmv

sensor:
  # Text-mode values
  - platform: victron
    victron_id: mppt
    panel_power:
      name: "MPPT panel power"
  - platform: victron
    victron_id: bmv
    state_of_charge:
      name: "BMV state of charge"
  # Registers
  - platform: victron
    victron_id: mppt
    preset: charger_internal_temperature
    name: "MPPT temperature"
  - platform: victron
    victron_id: bmv
    preset: tail_current
    name: "BMV tail current"

number:
  - platform: victron
    victron_id: mppt
    preset: battery_maximum_current
    name: "MPPT max charge current"
    max_value: 15
  - platform: victron
    victron_id: bmv
    preset: battery_capacity
    name: "BMV battery capacity"
    max_value: 400
```

- Every entity needs `victron_id`. It also selects the preset family: `tail_current` is a different register on an MPPT and on a BMV, the hub `bmv` picks the BMV one.
- The `hex:` options apply per hub, e.g. a longer `update_interval` for the BMV. `min_write_interval` counts per device.
- On an ESP8266 the second bus is software serial, which is less reliable for traffic in both directions.

## Run it

```bash
esphome run smartsolar-mppt-esp8266-example-multiple-uarts.yaml
```

See [Build & flash](dev-build-and-flash) for details and the [secrets](dev-installation#secrets) the example needs.
