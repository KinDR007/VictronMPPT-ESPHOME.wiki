> Branch `dev`: generated from [`docs/examples/index.md`](https://github.com/KinDR007/VictronMPPT-ESPHOME/blob/dev/docs/examples/index.md), changes made here are overwritten. [Documentation site](https://kindr007.github.io/VictronMPPT-ESPHOME/dev/)

# Examples

Every example is a complete configuration from the repository root, validated and partly compiled by the CI on every change. Copy it, adjust the board, pins and `secrets.yaml`, and flash it.

For a new setup use an ESP32: the ESP8266 examples work, but leave little memory for HEX-mode or more devices, see [Requirements](dev-installation#requirements).

- **[Solar charger (MPPT)](dev-examples-smartsolar-mppt)**: SmartSolar and BlueSolar MPPT charge controllers. <small>ESP8266</small>
- **[Solar charger, advanced](dev-examples-smartsolar-mppt-advanced)**: An MPPT configuration with unit conversions, template sensors and diagnostics. <small>ESP8266</small>
- **[Solar charger, HEX-mode](dev-examples-smartsolar-mppt-hex)**: Registers and settings over VE.Direct HEX-mode: charge current and voltages, charger mode, load output, equalisation. <small>ESP32, ESP8266</small>
- **[Multiple devices](dev-examples-multiple-devices)**: Two MPPT chargers on one ESP, each on its own UART bus. <small>ESP8266</small>
- **[Battery monitor (SmartShunt / BMV)](dev-examples-smartshunt)**: SmartShunt and BMV battery monitors. <small>ESP8266</small>
- **[Battery monitor, HEX-mode](dev-examples-smartshunt-hex)**: SmartShunt / BMV-712 settings: capacity, charged voltage, alarms, relay. <small>ESP32</small>
- **[Phoenix Inverter](dev-examples-phoenix-inverter)**: Phoenix inverters with VE.Direct port. <small>ESP8266</small>
- **[Phoenix Inverter, HEX-mode](dev-examples-phoenix-inverter-hex)**: Inverter mode, relay, low battery shutdown and saving the settings. <small>ESP32</small>
- **[Phoenix Charger](dev-examples-phoenix-charger)**: Phoenix Smart chargers with up to three outputs. <small>ESP8266</small>
- **[Blue Smart Charger](dev-examples-bluesmart-charger)**: Blue Smart IP65 and IP22 chargers. <small>ESP32, ESP8266</small>
- **[Blue Smart Charger, HEX-mode](dev-examples-bluesmart-charger-hex)**: Maximum charge current. Presets not verified on a device. <small>ESP32</small>
- **[Orion XS DC-DC](dev-examples-orion-xs)**: Orion XS DC-DC charger. <small>ESP32, ESP8266</small>
- **[Orion XS DC-DC, HEX-mode](dev-examples-orion-xs-hex)**: Charger mode, charger or power supply, charge current, engine detection. <small>ESP32</small>
- **[Multi RS Solar](dev-examples-multi-rs)**: Multi RS Solar inverter/charger with integrated MPPT. <small>ESP8266</small>
- **[Debug](dev-examples-debug)**: Logs the raw VE.Direct traffic. Use it when a device does not work out of the box. <small>ESP32, ESP8266</small>
