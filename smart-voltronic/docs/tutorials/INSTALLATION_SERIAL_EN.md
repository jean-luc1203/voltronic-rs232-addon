# 🔌 Serial installation — USB / RS232

[← Back to README](../../../README.md) · [Français](INSTALLATION_SERIAL_FR.md)

Direct Serial is recommended when the inverter is close to the Home Assistant host. No ESP32 or flasher is required.

## Common RS232 hardware and wiring

Use the Voltronic COM cable appropriate for your model. An RJ45 connector does not mean Ethernet: verify the pinout before connecting. Disconnect the communication cable and adapter power before changing wiring. Do not open the inverter.

### RJ45 communication cable

![RJ45 cable](../images/cable-rj45-inside.jpg)

### RJ45 / DB9 adapter

![DB9 adapter](../images/cable-rj45-db9.jpg)

### RJ45 / DB9 pinout

![Pinout](../images/cable-rj45-db9-pinout.jpg)

The diagram is an example: verify compatibility with your inverter and adapter.

## USB / RS232 adapter

Use a true RS232 adapter (for example FTDI or PL2303), not a USB-TTL adapter.

![USB RS232 adapter](../images/usb-rs232-adapter.png)

```text
Inverter COM → compatible RJ45/DB9 cable → USB RS232 → Home Assistant
```

## Home Assistant configuration

1. Install Smart Voltronic and configure the MQTT broker, port, username and password.
2. Plug the USB adapter into the Home Assistant host.
3. Under **Settings → System → Hardware**, display the hardware list and find the adapter's `/dev/serial/by-id/…` path.
4. In the add-on configuration, select `serial` and enter the actual serial path. Example:

```yaml
inv1_link: serial
inv1_serial_port: /dev/serial/by-id/usb-FTDI_EXAMPLE
```

Replace the example with your adapter path. For other slots, use `inv2_*` and `inv3_*`. Select `disabled` for unused slots. Keep existing settings for other inverters.

The reference protocol uses 2400 baud, 8 data bits, no parity, 1 stop bit and no flow control. Check model compatibility.

## Verification and troubleshooting

- Save and restart the add-on. Check its logs.
- Check MQTT discovery and measurements in Home Assistant. Do not use two readers on the same inverter COM port simultaneously.
- If no data is received, check the USB path, cable, pinout, chipset, add-on access to the port and MQTT credentials. Close other software using the port.
- If some readings or commands are missing, check model and firmware compatibility. Use legacy or two-choice mode only when required.
- Before relying on critical automations, test a non-critical setting, verify actual readback and restore its original value.

Other connections: [Gateway](INSTALLATION_GATEWAY_EN.md) · [ESP32-S3](INSTALLATION_ESP32_EN.md).
