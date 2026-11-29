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

Join the Simply Home Energy community for help, feedback, feature requests and installation examples: [Discord](https://discord.gg/nwVmvxYJa5). Report technical issues on [GitHub](https://github.com/jean-luc1203/voltronic-rs232-addon/issues).

---

## 🚀 What’s new

- **ESP32-S3 Wi-Fi support** alongside direct Serial and TCP/IP Gateway connections.
- Up to three inverters, with independent connection settings and an option to disable unused slots.
- Priority handling and ordered processing of parameter changes, with readback verification where supported.
- Improved communication diagnostics and ESP32 deferred-command handling.
- Responsive Premium HTML dashboards and Voltronic Doctor.

> ESP32 support and the Voltronic 0.3.10 firmware are in field validation. The Windows flasher is available as a beta. Check the actual inverter state after configuration changes; do not rely on an unverified write for a critical automation.

## 🔌 Choose your connection method

| Connection | Best for | Installation guides |
| --- | --- | --- |
| **Serial — USB / RS232** | Inverter close to the Home Assistant host | [🇬🇧 English](smart-voltronic/docs/tutorials/INSTALLATION_SERIAL_EN.md) · [🇫🇷 Français](smart-voltronic/docs/tutorials/INSTALLATION_SERIAL_FR.md) |
| **Gateway — TCP/IP** | Remote inverter using an RS232 network gateway (Elfin, USR…) | [🇬🇧 English](smart-voltronic/docs/tutorials/INSTALLATION_GATEWAY_EN.md) · [🇫🇷 Français](smart-voltronic/docs/tutorials/INSTALLATION_GATEWAY_FR.md) |
| **ESP32-S3 — Wi-Fi** | Independent Wi-Fi reader with dedicated Voltronic firmware | [🇬🇧 English](smart-voltronic/docs/tutorials/INSTALLATION_ESP32_EN.md) · [🇫🇷 Français](smart-voltronic/docs/tutorials/INSTALLATION_ESP32_FR.md) |

You can mix connection methods across the three inverter slots. Existing Serial or Gateway users do not need an ESP32.

### 📥 Windows flasher — ESP32-S3

**[Download SmartEnergyFlasher.exe — Voltronic 0.3.10 Dual OTA beta](https://github.com/tapion69/smart-energy-android/releases/download/flasher-voltronic-v0.3.10/SmartEnergyFlasher.exe)** · [Release notes](https://github.com/tapion69/smart-energy-android/releases/tag/flasher-voltronic-v0.3.10)

The Voltronic firmware is **already precompiled and embedded in the flasher**. No separate `.bin` file, Arduino IDE, Python or ESP-IDF installation is required. Use the ESP32 guide for wiring, first flash and updates. Android and a VPN gateway are not required for local Home Assistant operation.

## 🏠 Install in Home Assistant

[![Add repository to Home Assistant](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fjean-luc1203%2Fvoltronic-rs232-addon)

Open the add-on store, add this repository if needed, and install **Voltronic - Axpert rs232 wired management**. A working MQTT broker and its credentials are required. Follow the dedicated guide above for your chosen transport. Supported add-on architectures: AMD64 and AArch64.

---

## 🖥️ Smart Energy dashboards

### 🏠 Premium HTML — House dashboard

A complete overview of solar production, batteries, grid and household consumption.

![Smart Energy House Dashboard](smart-voltronic/docs/images/dashboard%20house.png)

### ⚡ Premium HTML — Global Flow dashboard

Real-time visualization of energy flows, power distribution and historical data.

![Global Flow Dashboard](smart-voltronic/docs/images/dashboard%20flux.png)

Choose Lovelace, HTML, both or disabled in `dashboard_output`. Premium HTML dashboards are responsive on desktop, tablet and mobile, support English and French, and integrate with Smart Energy modules.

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

Available measurements, settings and refresh rates depend on the inverter, firmware and transport. ESP32 writes are disabled by default and only supported settings can be changed. Unsupported or unconfirmed commands must not be treated as successful.

### 🧠 Automatic command learning

Smart Voltronic adapts to supported inverter commands and builds compatibility profiles. Use `modern` for recent firmware, `legacy_usb_sub_sbu` only when needed, and the two-choice priority option only for models that offer two output priorities. ESP32 write compatibility may differ from native Serial/Gateway.

### 🩺 Voltronic Doctor (Premium)

The optional communication dashboard helps diagnose link activity, timeouts, command/response statistics, night sleep and queue status. Enable `dashboard_diag_communication` in the add-on settings.

## ⭐ Free vs Premium

The add-on remains fully functional without Premium. Native inverter values are always preferred; Premium adds calculated values where supported.

| Feature | Free | Premium |
| --- | --- | --- |
| Daily PV / load energy | ✓ | ✓ |
| Monthly / yearly PV and load | Native values, if available | Calculated fallback where missing |
| Daily battery charge / discharge | ✓ | ✓ |
| Monthly / yearly battery energy | — | ✓ |
| Daily grid energy | If provided by inverter | If provided by inverter |
| Monthly / yearly grid energy | Native values, if available | Fallback when sufficient grid data exists |
| Battery / inverter health indicators | — | ✓ |
| Daily solar / battery / grid distribution | — | ✓ |
| Advanced Premium dashboards and diagnostics | — | ✓ |

Grid energy cannot be reliably estimated without adequate inverter grid data. Health indicators are informational only.

### 🔑 Activate Premium

Find **Install ID** in **Settings → Devices & Services → MQTT → Smart Voltronic System**. Purchase Premium via [Ko-fi](https://ko-fi.com/tapion69), provide the Install ID, enter the received key in `premium_key`, then restart the add-on.

For enhanced Lovelace visuals, install `mini-graph-card`, `apexcharts-card` and `card-mod` via HACS, then set `dashboard_custom_cards_installed: true`. Otherwise leave it disabled to use the native Home Assistant fallback. Manual HACS installation avoids automatic resource and frontend cache problems. HTML dashboards do not require these Lovelace cards.

## 🔧 Compatibility

Voltronic / Axpert protocol families: VM, MKS, MAX, MAX II, MAX IV and compatible clones. Support varies by model and firmware; the presence of a family name is not a guarantee of every command or sensor. See [parameter documentation](smart-voltronic/PARAMETERS.md) and [changelog](smart-voltronic/CHANGELOG.md).

## ❤️ Contribute

Testing, compatibility reports, documentation improvements and contributions are welcome. Future development includes other inverter brands, standalone tools and further diagnostics and Premium extensions.

If Smart Voltronic helps you, star the repository, share your feedback or support development on [Ko-fi](https://ko-fi.com/tapion69).

**Smart inverter control directly inside Home Assistant.**
