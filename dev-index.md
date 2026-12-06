> Branch `dev`: generated from [`docs/index.md`](https://github.com/KinDR007/VictronMPPT-ESPHOME/blob/dev/docs/index.md), changes made here are overwritten. [Documentation site](https://kindr007.github.io/VictronMPPT-ESPHOME/dev/)

---
hide:
  - navigation
  - toc
---

<div class="hero" markdown>

# VictronMPPT-ESPHOME

ESPHome component to monitor a Victron device _(MPPT, SmartShunt, BMV, Phoenix Inverter ... )_ via VE.Direct / UART TTL, and to change its settings over VE.Direct HEX-mode.

[Get started](dev-wiring)
[Examples](dev-examples-index)
[GitHub](https://github.com/KinDR007/VictronMPPT-ESPHOME)


- **[Wiring](dev-wiring)**: Connect the VE.Direct port to an ESP32 or ESP8266, directly or galvanically isolated.
- **[Installation](dev-installation)**: Add the external component to your ESPHome configuration.
- **[Build & flash](dev-build-and-flash)**: Compile the firmware and upload it over USB or OTA.
- **[Testing](dev-testing)**: Verify the data, debug the UART and emulate a device without hardware.
- **[Examples](dev-examples-index)**: Ready-to-use configurations for MPPT, SmartShunt, Phoenix, Orion XS and more.
- **[HEX-mode (settings)](dev-hex-mode)**: Read any register and change settings such as the charge current or the charger mode from Home Assistant.
- **[Entities](dev-entities)**: All 71 sensors, binary sensors and text sensors with their VE.Direct labels.


## At a glance

| Feature | Details |
| --- | --- |
| **Interface** | VE.Direct (UART TTL, 19200 baud): Text-mode read-only, HEX-mode read and write |
| **Web interface** | Optional [page for the ESPHome web server](dev-web-ui) with device picture, charts and settings, 8.4 kB, works offline |
| **Boards** | ESP32 recommended; ESP8266, BK72xx or RP2040 work as well, see [Requirements](dev-installation#requirements) |
| **ESPHome** | 2024.6.0 or higher |
| **Devices** | All Victron devices providing a VE.Direct port, see [Supported devices](dev-devices) |
| **Integration** | Home Assistant (native API) or MQTT |
| **License** | MIT |
