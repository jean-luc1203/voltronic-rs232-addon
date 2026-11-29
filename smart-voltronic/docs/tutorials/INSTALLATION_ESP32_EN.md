# Smart Voltronic ESP32-S3 installation guide

[← Back to README](../../../README.md) · [Français](INSTALLATION_ESP32_FR.md)

> **Beta — installation on a new ESP32-S3.** The Voltronic 0.3.10 Dual OTA Windows flasher includes the precompiled firmware and is available on GitHub. Physical board validation is still required before general rollout.

## 1. Requirements

One ESP32-S3 N16R8 (16 MB flash, 8 MB PSRAM) per inverter; a 3.3 V-compatible MAX3232 RS232/TTL converter; four suitable jumper wires; a model-specific Voltronic RS232 COM cable (often DB9/RJ45, not Ethernet); a USB data cable and suitable 5 V USB supply; a Windows PC and a 2.4 GHz Wi-Fi network. Android and VPN are not required for local Home Assistant operation. Do not expose the ESP HTTP port to the internet.

### Main hardware components

| ESP32-S3 N16R8 | MAX3232 RS232 / 3.3 V TTL converter |
| --- | --- |
| ![ESP32-S3 N16R8 board](../images/esp32-s3-board.jpg) | ![MAX3232 converter](../images/max3232-rs232-ttl.jpg) |

Use a MAX3232 module compatible with a 3.3 V supply and TTL signals. A conventional 5 V MAX232 is not suitable for this setup.

## 2. Wiring

### Complete wiring diagram

![ESP32-S3 to MAX3232 DB9 to Voltronic RJ45 COM wiring](../images/shema.png)

The diagram has French labels; the English wiring table below gives the same connections. In this setup, DB9 is on the MAX3232 side and RJ45 is on the inverter COM side. This is a conceptual illustration, not a physical board pinout: locate GPIOs using the labels on your actual ESP32. Signal directions are **GPIO17 TX → MAX3232 RX** and **MAX3232 TX → GPIO16 RX**. The RS232 cable is bidirectional.

> **Warning:** never connect RS232 directly to ESP32 GPIO pins. The MAX3232 converter is essential. The RJ45 COM port is not an Ethernet port.

```text
Home Assistant <-- 2.4 GHz Wi-Fi --> ESP32-S3
                                     | 3.3 V TTL UART
                                     v
                                   MAX3232
                                     | RS232 (compatible COM cable)
                                     v
                                   Inverter
```

Disconnect bridge power and the COM cable before wiring. Do not open the inverter or touch its power wiring.

| ESP32-S3 | MAX3232 TTL side |
|---|---|
| 3V3 | VCC (3.3 V compatible) |
| GND | GND |
| GPIO17 TX | RX |
| GPIO16 RX | TX |

Connect the RS232 side to the inverter COM port using the correct cable for the model. Check TX/RX and the exact DB9/RJ45 pinout; never connect RS232 levels directly to GPIO. UART: 2400 baud, 8 data bits, no parity, 1 stop bit, no flow control.

### Voltronic communication cable (repository examples)

| RJ45 COM cable | RJ45 / DB9 adapter |
| --- | --- |
| ![RJ45 cable](../images/cable-rj45-inside.jpg) | ![DB9 adapter](../images/cable-rj45-db9.jpg) |

![Example RJ45 / DB9 pinout](../images/cable-rj45-db9-pinout.jpg)

These illustrations show the RS232 cable, not an Ethernet cable. Check the pinout of your model and MAX3232 adapter. The USB-RS232 adapter shown in the Serial guide is not required for ESP32.

## 3. Download and use the Windows flasher

**[Download SmartEnergyFlasher.exe — Voltronic 0.3.10 Dual OTA beta](https://github.com/tapion69/smart-energy-android/releases/download/flasher-voltronic-v0.3.10/SmartEnergyFlasher.exe)**

[Release notes](https://github.com/tapion69/smart-energy-android/releases/tag/flasher-voltronic-v0.3.10). Do not use the older 0.3.14.2 executable, which bundles Voltronic 0.3.8.

**The new flasher already includes the precompiled Voltronic firmware.** No separate `.bin` file, memory offset, Arduino IDE, Python or ESP-IDF installation is required. The executable contains the firmware, bootloader and dual-OTA partition table needed for FACTORY installation on a new board, ready for future compatible OTA updates.

The flasher also supports JK, VPN and other inverters. Choose Voltronic / Axpert only. Verify the source and SHA-256 if provided. Voltronic USB APP-ONLY is blocked in this new flasher to avoid writing to an incorrect partition.

1. Connect a single ESP32-S3 using a USB data cable. Launch SmartEnergyFlasher.exe and select its COM port.
2. Choose **Onduleurs (Inverters)**, **Voltronic / Axpert**, and check that the board is **ESP32-S3 N16R8**.
3. Choose **Nouvel ESP32-S3 — FACTORY** for a blank device only. FACTORY replaces partitions and configuration data; never use it for routine updates or on a configured device.
4. Enter a device name, 2.4 GHz Wi-Fi SSID, Wi-Fi password, and private 8–32 character printable ASCII access code without spaces (16–32 random characters recommended).
5. Click **Flasher onduleur S3**, confirm and follow the prompts. Wait for successful USB provisioning and reboot (`SEVOLT_OK_REBOOT`); do not disconnect during flashing.
6. If COM is absent, verify the USB data cable, correct board USB connector, driver, and the board manufacturer's BOOT/RESET procedure. For existing documented Voltronic firmware, restart and hold BOOT for about 3 seconds within the first 9 seconds to reopen USB provisioning.
7. Find the ESP's LAN IP in the router and reserve its DHCP address. Keep credentials private.

## 4. Home Assistant setup

Do not connect two active readers to the same inverter COM port. Select the inverter slot and set the following options, keeping the remaining existing settings unchanged:

```yaml
inv1_link: esp32
inv1_esp_host: "192.168.1.100" # example; use actual IP
inv1_esp_port: 18081
inv1_esp_code: "REPLACE_WITH_PRIVATE_CODE"
inv1_esp_write_enabled: false
```

Save and restart the add-on. Use inv2_/inv3_ for other slots; Serial and Gateway can coexist with ESP32 for different inverters. Begin read-only and verify all measurements and communication diagnostics. Only enable writes after firmware and hardware validation. Test a manufacturer-supported non-critical parameter, verify actual readback and restore its original value before testing important automations. Not all parameters are supported by every firmware/model.

## 5. Troubleshooting and updates

- No COM: check data cable, USB connector and driver.
- No Wi-Fi: check 2.4 GHz SSID, credentials and signal.
- ESP reachable but no inverter data: check MAX3232, GND, TX/RX and exact COM pinout.
- HA cannot connect: verify LAN IP, port 18081, access code and network isolation.
- Write rejected: verify firmware support, the add-on write permission and actual readback. Disable writes and revert to the old transport if needed.
- Use Voltronic Doctor if enabled and available. Never publish credentials or raw identity-containing diagnostics.

Optional local PowerShell check:

```powershell
$ip = Read-Host "ESP32 LAN IP"
$code = Read-Host "ESP32 access code"
Invoke-RestMethod -Uri "http://${ip}:18081/api/v1/info" -Headers @{"X-Setup-Code"=$code}
Invoke-RestMethod -Uri "http://${ip}:18081/api/v1/diagnostics" -Headers @{"X-Setup-Code"=$code}
Remove-Variable code
```

For subsequent updates, use the compatible Smart Energy Android OTA mechanism on supported dual-OTA boards, with explicit confirmation. Never flash an OTA application as FACTORY. Never use FACTORY or USB APP-ONLY on configured Voltronic boards. Older single-app layouts may require the **Préparer OTA Voltronic (USB + sauvegarde NVS)** option. Respect all layout and identity checks, never bypass a refusal, and keep the private NVS backup confidential.

## Technical references

[Wiring and firmware](https://github.com/tapion69/smart-energy-android/blob/flasher-vpn-ota-bootstrap-v0.3.14.2/firmware/voltronic-esp32/README.md) · [Flasher documentation](https://github.com/tapion69/smart-energy-android/blob/flasher-vpn-ota-bootstrap-v0.3.14.2/tools/windows-flasher/README.md) · [Firmware 0.3.10 source](https://github.com/tapion69/smart-energy-android/blob/voltronic-v0.3.10/firmware/voltronic-esp32/main/main.c) · [Jean-Luc add-on configuration](https://github.com/jean-luc1203/voltronic-rs232-addon/blob/6051616a6c4925f75e805a89ffdc6ae2f06ef63a/smart-voltronic/config.yaml)

Other connections: [Serial](INSTALLATION_SERIAL_EN.md) · [Gateway](INSTALLATION_GATEWAY_EN.md).
