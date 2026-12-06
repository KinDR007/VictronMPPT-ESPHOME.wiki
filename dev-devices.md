> Branch `dev`: generated from [`docs/devices.md`](https://github.com/KinDR007/VictronMPPT-ESPHOME/blob/dev/docs/devices.md), changes made here are overwritten. [Documentation site](https://kindr007.github.io/VictronMPPT-ESPHOME/dev/devices/)

# Supported devices

All Victron devices providing a VE.Direct port are supported. The devices below have been tested.

- **[MPPT solar chargers](dev-examples-smartsolar-mppt)**: - SmartSolar MPPT 75/10 rev2 (0xA074) - SmartSolar MPPT 75/15 - SmartSolar MPPT 100/15 - SmartSolar MPPT 100/20 - BlueSolar MPPT 100/30 - SmartSolar MPPT 150/35 - SmartSolar MPPT 150/45 - SmartSolar MPPT 150/60 - SmartSolar MPPT 150/70 rev3 (0xA06C) - SmartSolar MPPT VE.Can 150/100 rev2 (Using VE.Direct port) - SmartSolar MPPT 250/70
- **[Battery monitors](dev-examples-smartshunt)**: - SmartShunt 500A/50mV - BMV-600 - BMV-700 - BMV-710 - BMV-712 Smart (0xA381)
- **[Inverters](dev-examples-phoenix-inverter)**: - Phoenix Inverter 12/500 - Multi RS Solar 48V 6000VA 230V (0xA442)
- **[AC chargers](dev-examples-bluesmart-charger)**: - Blue Smart IP65 Charger 12|25 - Blue Smart IP22 Charger 24|8 (0xA332)
- **[DC-DC converters](dev-examples-orion-xs)**: - Orion XS 12|12


## HEX-mode

[HEX-mode](dev-hex-mode) works with every device that answers VE.Direct HEX requests. Presets exist for these product families, see [HEX presets](dev-hex-presets):

| Family | Devices | Presets from |
| --- | --- | --- |
| `mppt` | SmartSolar / BlueSolar MPPT | Victron BlueSolar HEX protocol document |
| `bmv` | BMV-70x, BMV-712, SmartShunt | Victron BMV-7xx HEX protocol document |
| `inverter` | Phoenix Inverter | Victron Phoenix Inverter HEX protocol document |
| `orion` | Orion XS | Victron Orion XS HEX protocol document |
| `charger` | Blue Smart IP22 / IP65 chargers | derived, not verified on a device |

Devices without a family (Multi RS, Phoenix Smart chargers) can use register entities with `register:` and `type:` from the Victron documents. HEX-mode has not been verified on the devices above yet; please report your results.

Your device works but is not listed? Open an [issue](https://github.com/KinDR007/VictronMPPT-ESPHOME/issues) or a pull request to add it.
