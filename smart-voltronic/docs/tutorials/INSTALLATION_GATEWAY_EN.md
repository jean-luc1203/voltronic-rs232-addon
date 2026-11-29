# 🌐 Gateway installation — TCP/IP

[← Back to README](../../../README.md) · [Français](INSTALLATION_GATEWAY_FR.md)

A transparent RS232/TCP gateway connects a remote inverter over the local network. Compatible gateway examples: Elfin EE10A and EW10A. No ESP32 or flasher is required.

## Common RS232 hardware and wiring

Use the Voltronic COM cable appropriate for your model. An RJ45 connector does not mean Ethernet: verify the pinout before connecting. Disconnect the communication cable and adapter power before changing wiring. Do not open the inverter.

### RJ45 communication cable

![RJ45 cable](../images/cable-rj45-inside.jpg)

### RJ45 / DB9 adapter

![DB9 adapter](../images/cable-rj45-db9.jpg)

### RJ45 / DB9 pinout

![Pinout](../images/cable-rj45-db9-pinout.jpg)

The diagram is an example: verify compatibility with your inverter and adapter.

## Network gateway

![Network gateway](../images/gateway.jpg)

```text
Inverter COM → compatible RS232 cable → TCP/IP gateway → local network → Home Assistant
```

## Gateway configuration

In the gateway's own configuration interface, set:

| Setting | Reference value |
| --- | --- |
| Interface | RS232 |
| Baud rate | 2400 baud |
| Data bits | 8 |
| Parity | None |
| Stop bits | 1 |
| Flow control | None |
| Network mode | TCP Server |
| TCP port | 8899 (or your configured port) |
| Protocol | Transparent, no extra encapsulation |

Connect the gateway to the local network, note its IP address and preferably reserve it using DHCP. Home Assistant must be able to reach that address and port. Do not forward the TCP port to the internet.

## Home Assistant configuration

Install Smart Voltronic and configure the MQTT broker, port, username and password. Select `gateway` for the relevant inverter. Example:

```yaml
inv1_link: gateway
inv1_gateway_host: "192.168.1.40"
inv1_gateway_port: 8899
```

Replace the example address and port with your actual values. Use `inv2_*` or `inv3_*` for other inverters and `disabled` for unused slots. Keep other settings unchanged.

## Verification and troubleshooting

- Save and restart the add-on. Check the logs and MQTT data in Home Assistant.
- If TCP fails, check the address, port, TCP Server mode, network and firewall. From a Windows PC on the same network: `Test-NetConnection 192.168.1.40 -Port 8899` (use your actual address and port). An open port does not prove that RS232 communication works.
- If TCP connects but no readings arrive, check cable pinout, wiring, serial settings, transparent mode and whether another client is active. Try direct Serial if necessary.
- Before relying on critical automations, test a non-critical setting, verify actual readback and restore its original value.

Other connections: [Serial](INSTALLATION_SERIAL_EN.md) · [ESP32-S3](INSTALLATION_ESP32_EN.md).
