# 🔋 Smart Voltronic – Home Assistant Add-on

Monitor and control your **Voltronic / Axpert inverters** directly from Home Assistant — with automatic MQTT discovery, adaptive command learning, three connection methods and optional Premium dashboards.

🇫🇷 [Documentation française](smart-voltronic/README_FR.md)

## ☕ Support development

Smart Voltronic is an open-source project developed during free time.

If you find it useful you can support development and unlock Premium features:

<a href="https://ko-fi.com/tapion69">
  <img src="smart-voltronic/docs/images/kofi-button.png" width="300" alt="Support Smart Voltronic on Ko-fi">
</a>

![Home Assistant](https://img.shields.io/badge/Home%20Assistant-Addon-blue)
![Voltronic](https://img.shields.io/badge/Inverter-Voltronic-compatible-orange)
![MQTT](https://img.shields.io/badge/MQTT-Auto%20Discovery-green)
![ESP32](https://img.shields.io/badge/ESP32--S3-Wi--Fi-0078D4)
![Premium](https://img.shields.io/badge/Premium-Available-gold)

## 💬 Community & support

Join the **Simply Home Energy** community for help, feedback, feature requests and installation examples: [Discord](https://discord.gg/nwVmvxYJa5).

Report bugs or compatibility issues on [GitHub Issues](https://github.com/jean-luc1203/voltronic-rs232-addon/issues).

---

## 🚀 What’s new

- **ESP32-S3 Wi-Fi support** alongside direct Serial and TCP/IP Gateway connections.
- Up to three inverters, with independent connection settings and an option to disable unused slots.
- Priority handling and ordered processing of parameter changes, with readback verification where supported.
- Improved communication diagnostics and ESP32 deferred-command handling.
- Responsive Premium HTML dashboards and Voltronic Doctor.

> [!IMPORTANT]
> ESP32 support and the Voltronic 0.3.10 firmware are in field validation. The Windows flasher is available as a beta. Check the actual inverter state after configuration changes; do not rely on an unverified write for a critical automation.

## 🔌 Choose your connection method

| Hardware | Connection | Installation guides |
| --- | --- | --- |
| <img src="smart-voltronic/docs/images/usb-rs232-adapter.png" width="135" alt="USB RS232 adapter"> | **Serial — USB / RS232**<br>Direct connection to Home Assistant, ideal when the inverter is nearby. | [🇬🇧 English](smart-voltronic/docs/tutorials/INSTALLATION_SERIAL_EN.md) · [🇫🇷 Français](smart-voltronic/docs/tutorials/INSTALLATION_SERIAL_FR.md) |
| <img src="smart-voltronic/docs/images/gateway.jpg" width="135" alt="RS232 network gateway"> | **Gateway — TCP/IP**<br>Connection via an RS232 network gateway (Elfin, USR…). | [🇬🇧 English](smart-voltronic/docs/tutorials/INSTALLATION_GATEWAY_EN.md) · [🇫🇷 Français](smart-voltronic/docs/tutorials/INSTALLATION_GATEWAY_FR.md) |
| <img src="smart-voltronic/docs/images/esp32-s3-board.jpg" width="135" alt="ESP32-S3 board"> | **ESP32-S3 — Wi-Fi**<br>Independent gateway running the dedicated Voltronic firmware. | [🇬🇧 English](smart-voltronic/docs/tutorials/INSTALLATION_ESP32_EN.md) · [🇫🇷 Français](smart-voltronic/docs/tutorials/INSTALLATION_ESP32_FR.md) |

You can mix connection methods across the three inverter slots. Existing Serial or Gateway users do not need an ESP32.

### 📥 Windows flasher — ESP32-S3

**[Download SmartEnergyFlasher.exe — Voltronic 0.3.10 Dual OTA beta](https://github.com/tapion69/smart-energy-android/releases/download/flasher-voltronic-v0.3.10/SmartEnergyFlasher.exe)** · [Release notes](https://github.com/tapion69/smart-energy-android/releases/tag/flasher-voltronic-v0.3.10)

The Voltronic firmware is **already precompiled and embedded in the flasher**. No separate `.bin` file, Arduino IDE, Python or ESP-IDF installation is required. Use the ESP32 guide for wiring, first flash and updates.

Android and a VPN gateway are not required for local Home Assistant operation.

## 🏠 Install in Home Assistant

[![Add repository to Home Assistant](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fjean-luc1203%2Fvoltronic-rs232-addon)

Open the add-on store, add this repository if needed, and install **Voltronic - Axpert rs232 wired management**. A working MQTT broker and its credentials are required. Follow the dedicated guide above for your chosen transport.

Supported add-on architectures: AMD64 and AArch64.

---

## 🖥️ Smart Energy dashboards

### 🏠 Premium HTML dashboard — Smart Energy House

A complete overview of solar production, batteries, grid and household consumption.

![Smart Energy House Dashboard](smart-voltronic/docs/images/dashboard%20house.png)

### ⚡ Premium HTML dashboard — Global Flow

Real-time visualization of energy flows, power distribution and historical data.

![Global Flow Dashboard](smart-voltronic/docs/images/dashboard%20flux.png)

Use `dashboard_output` to select Lovelace (`lovelace`), HTML (`html`), both (`both`) or disable generation (`disabled`). Premium HTML dashboards are responsive on desktop, tablet and mobile, support English and French, and integrate with Smart Energy modules.

### 📸 Home Assistant screenshots

| Device information | Inverter settings |
| --- | --- |
| ![Device](smart-voltronic/docs/images/dashboard-overview.png) | ![Settings](smart-voltronic/docs/images/inverter-settings.png) |
| **Power monitoring** | **Solar production** |
| ![Power](smart-voltronic/docs/images/inverter-power.png) | ![PV](smart-voltronic/docs/images/inverter-pv.png) |

## ✨ Core features

| Monitoring | Control & compatibility |
| --- | --- |
| PV, battery, grid and load power | Output and charging priorities |
| Voltage, current, SOC and temperature | Battery type, charging voltages and current limits |
| Energy counters, alarms and operating status | Automatic command learning and readback verification |
| Automatic MQTT discovery | Modern, legacy and two-choice priority modes |
| Communication diagnostics | Up to three independently configured inverters |

MQTT entities are created automatically in Home Assistant: sensors, numbers, selects, switches and binary sensors. No manual YAML is required to create these entities.

Available measurements, settings and refresh rates depend on the inverter, firmware and transport. ESP32 writes are disabled by default and only supported settings can be changed. Unsupported or unconfirmed commands must not be treated as successful.

### 🧠 Automatic command learning

Smart Voltronic adapts to supported inverter commands and builds compatibility profiles.

- **Modern mode (`modern`)**: recommended for recent firmware.
- **Legacy mode (`legacy_usb_sub_sbu`)**: use only when older models require this compatibility.
- **Two-choice priority**: enable only for models limited to two output priority modes.

ESP32 write compatibility may differ from native Serial/Gateway.

### 🩺 Voltronic Doctor (Premium)

The optional communication dashboard helps diagnose link activity, timeouts, command/response statistics, night sleep and queue status. Enable `dashboard_diag_communication` in the add-on settings.

## ⭐ Free vs Premium

**Smart Voltronic remains fully functional without Premium.** Native inverter values are always preferred; Premium adds calculated values where supported.

| Feature | Free | Premium |
| --- | --- | --- |
| Daily PV / load energy | ✅ | ✅ |
| Monthly / yearly PV and load | Native values, if available | Calculated fallback where missing |
| Daily battery charge / discharge | ✅ | ✅ |
| Monthly / yearly battery energy | — | ✅ |
| Daily grid energy | If provided by inverter | If provided by inverter |
| Monthly / yearly grid energy | Native values, if available | Fallback when sufficient grid data exists |
| Battery / inverter health indicators | — | ✅ |
| Daily solar / battery / grid distribution (%) | — | ✅ |
| Advanced Premium dashboards and diagnostics | — | ✅ |

Grid energy cannot be reliably estimated without adequate inverter grid data. Health indicators are informational only.

### 🔑 Activate Premium

1. In Home Assistant, open **Settings → Devices & Services → MQTT → Smart Voltronic System**.
2. Locate the **Install ID** sensor.
3. Purchase Premium via [Ko-fi](https://ko-fi.com/tapion69) and provide your Install ID.
4. Enter the received key in the add-on configuration:

   ```yaml
   premium_key: YOUR_PREMIUM_KEY
   ```

5. Restart the add-on.

### 🎨 Custom Lovelace cards (optional)

For the full visual Lovelace dashboard, manually install `mini-graph-card`, `apexcharts-card` and `card-mod` via HACS, then enable:

```yaml
dashboard_custom_cards_installed: true
```

If these cards are not installed, leave `dashboard_custom_cards_installed: false` to use the native Home Assistant fallback dashboard. Manual installation avoids resource and frontend cache issues caused by automatic installation. HTML dashboards do not require these Lovelace cards.

## 🔧 Compatibility

Voltronic / Axpert protocol families: VM, MKS, MAX, MAX II, MAX IV and compatible clones. Support varies by model and firmware; the presence of a family name is not a guarantee of every command or sensor.

[Parameter documentation](smart-voltronic/PARAMETERS.md) · [Changelog](smart-voltronic/CHANGELOG.md)

## ❤️ Contribute

Testing, compatibility reports, documentation improvements and contributions are welcome. Future development includes other inverter brands, standalone tools and further diagnostics and Premium extensions.

If Smart Voltronic helps you, star the repository, share your feedback or support development on [Ko-fi](https://ko-fi.com/tapion69).

**🔋 Smart inverter control directly inside Home Assistant.**
