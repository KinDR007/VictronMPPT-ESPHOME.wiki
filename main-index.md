> Branch `main`: generated from [`docs/index.md`](https://github.com/KinDR007/VictronMPPT-ESPHOME/blob/main/docs/index.md), changes made here are overwritten. [Documentation site](https://kindr007.github.io/VictronMPPT-ESPHOME/)

---
hide:
  - navigation
  - toc
---

<div class="hero" markdown>

# VictronMPPT-ESPHOME

ESPHome component to monitor a Victron device _(MPPT, SmartShunt, BMV, Phoenix Inverter ... )_ via VE.Direct / UART TTL.

[Get started](main-wiring)
[Examples](main-examples-index)
[GitHub](https://github.com/KinDR007/VictronMPPT-ESPHOME)


- **[Wiring](main-wiring)**: Connect the VE.Direct port to an ESP32 or ESP8266, directly or galvanically isolated.
- **[Installation](main-installation)**: Add the external component to your ESPHome configuration.
- **[Build & flash](main-build-and-flash)**: Compile the firmware and upload it over USB or OTA.
- **[Testing](main-testing)**: Verify the data, debug the UART and emulate a device without hardware.
- **[Examples](main-examples-index)**: Ready-to-use configurations for MPPT, SmartShunt, Phoenix, Orion XS and more.
- **[Entities](main-entities)**: All 71 sensors, binary sensors and text sensors with their VE.Direct labels.


## At a glance

| Feature | Details |
| --- | --- |
| **Interface** | VE.Direct (UART TTL, 19200 baud, read-only) |
| **Boards** | Generic ESP32, ESP8266, BK72xx or RP2040 board |
| **ESPHome** | 2024.6.0 or higher |
| **Devices** | All Victron devices providing a VE.Direct port, see [Supported devices](main-devices) |
| **Integration** | Home Assistant (native API) or MQTT |
| **License** | MIT |
