> Branch `main`: generated from [`docs/troubleshooting.md`](https://github.com/KinDR007/VictronMPPT-ESPHOME/blob/main/docs/troubleshooting.md), changes made here are overwritten. [Documentation site](https://kindr007.github.io/VictronMPPT-ESPHOME/troubleshooting/)

# Troubleshooting

<details><summary>No values are published</summary>

- Check that **GND** and the device's **TX** are connected, and that TX goes to the ESP's `rx_pin`.
- Check `baud_rate: 19200`.
- Flash the [debug configuration](main-examples-debug). If no lines are logged, the problem is the wiring or the pin; if lines are logged, check the entity keys in your configuration.

</details>

<details><summary>`Dropping block due to checksum mismatch` in the log</summary>

The received block was corrupted and has been discarded. Typical causes are a 5 V signal on a 3.3 V input, noise on a long or unshielded cable or a missing GND. Use a level shifter or an [isolated connection](main-wiring#isolated-connection-recommended). As a last resort set [`validate_checksum: false`](main-configuration#checksum-validation).

</details>

<details><summary>Some entities stay `unknown`</summary>

Every device type sends only a subset of the fields. Flash the [debug configuration](main-examples-debug) to see which fields your device sends, and compare them with the VE.Direct labels on the [Entities](main-entities) page.

</details>

<details><summary>Values update too often</summary>

Use the hub option [`throttle`](main-configuration#throttle) to publish whole blocks less often, or the ESPHome [sensor filters](https://esphome.io/components/sensor/#sensor-filters) for single entities.

</details>

<details><summary>Can I power the ESP from the VE.Direct port?</summary>

No. The power pin of the VE.Direct port is limited to 10 mA on average, see the [wiring page](main-wiring).

</details>

## Reporting an issue

If this component doesn't work out of the box for your device please flash the `debug-esp8266-example.yaml` and create an [issue](https://github.com/KinDR007/VictronMPPT-ESPHOME/issues) providing the full ESPHome log.

```bash
esphome run debug-esp8266-example.yaml
```
