## [2.1.1] - 2026-12-20

### New Features and Improvements

- Added a learning reset button for each inverter, directly from Home Assistant.
- Added the ability to select which dashboards are automatically generated from the add-on configuration.
- Enhanced add-on reliability with the Home Assistant watchdog, enabling automatic restart when a failure is detected.
- Updated French and English translations.

# 🚀 Smart Voltronic 2.1.0 — A New Era Begins!

A major update bringing new connectivity options, improved reliability and the beginning of a larger Smart Energy ecosystem.

## 📡 New ESP32-S3 Wi-Fi Support

- Three connection methods: **Serial, Gateway and ESP32-S3**.
- Independent configuration for up to three inverters.
- Dedicated Voltronic firmware with monitoring and parameter management.
- Windows flasher with **precompiled firmware already included**.
- Dual OTA support for future firmware updates.

[📥 Download the Windows Flasher](https://github.com/tapion69/smart-energy-android/releases/download/flasher-voltronic-v0.3.10/SmartEnergyFlasher.exe)

Existing Serial and Gateway installations remain supported.

## ⚡ Major Reliability Improvements

- Priority handling of parameter changes over polling.
- FIFO command management for more reliable automations.
- Improved command learning and verification.
- Persistent ESP32 command queue: 5 transactions per inverter, valid for up to 60 minutes.
- Improved Voltronic Doctor with ESP32 communication diagnostics.
- New option to disable unused inverters.

## 📚 Redesigned Documentation

- Completely redesigned English and French documentation.
- Dedicated illustrated installation guides for Serial, Gateway and ESP32-S3.
- Updated configuration translations.

## 📱 Coming Soon — Smart Energy Android

**Your energy system, directly in your pocket!**

Our upcoming Android application will bring together:

- Voltronic inverter and JK BMS monitoring.
- Real-time energy dashboards.
- Inverter parameter management.
- Local Wi-Fi and remote VPN access.
- Automatic device discovery.
- OTA firmware updates.
- Operation with or without Home Assistant.

The application is currently under development and validation. Stay tuned!

## ⚠️ Important

ESP32 support is currently in beta. Back up your installation before updating and verify your critical automations after installation.

## ❤️ Thank You!

Thank you to everyone supporting, testing and contributing to Smart Voltronic.

[☕ Support development on Ko-fi](https://ko-fi.com/tapion69) · [💬 Join our Discord community](https://discord.gg/nwVmvxYJa5)

**Three connection methods. One intelligent integration. A whole new ecosystem on the horizon.**

**The future of Smart Energy starts here! 🚀**

## 2.0.9
- bug fix 

## 2.0.8

- Fixed an issue that prevented the add-on from building during new installations.
- Updated the Node.js and npm installation to avoid version conflicts with the Alpine repositories.

# 🚀 Smart Voltronic 2.0.7

## Update

- Upgraded to **Node-RED 5.0.7**
- Upgraded to **Node.js 24**
- Updated the add-on runtime environment
- Improved compatibility with recent Home Assistant versions

## Startup improvements

- New inverter startup request sequence
- Commands are now sent progressively for better reliability
- Improved initialization for both Serial and TCP connections
- More reliable retrieval of important inverter information
- Improved inverter profile detection and command learning

## Stability

- Improved overall communication stability
- Reduced startup timeout risks
- Removed obsolete TCP startup logic
- Various stability improvements and fixes

# 🚀 Smart Voltronic 2.0.6
## Important Stability Update

This version brings major improvements to TCP gateway communication and more reliable diagnostics.

### 🔌 Gateway Communication
- Restructured TCP communication for improved stability.
- Reduced unexpected disconnections and reconnects.
- Improved per-inverter gateway handling.
- Improved Serial / TCP transport management.

### 🩺 Diagnostics
- Improved Communication Health.
- Clearer diagnostics for connections, errors and queues.
- Improved Voltronic Doctor.
- Better Night Freeze and diagnostic counter handling.

### ✅ Recommended Update
This update is especially recommended for users using TCP gateways.

## 2.0.5

### 🚀 Major diagnostics and dashboard update

This release brings a major improvement to inverter communication monitoring and introduces a brand-new Premium dashboard dedicated to diagnostics.

### 🩺 New Premium dashboard: Voltronic Doctor

- Added the new **Voltronic Doctor** dashboard.
- Dedicated communication diagnostics view for each configured inverter.
- Displays communication status, commands, responses, timeouts, queue activity and transport information.
- Supports both **serial** and **TCP/IP Gateway** connections.
- Automatically displays only active inverters.
- Automatic dashboard generation and synchronization with Home Assistant.
- Automatic dashboard removal when disabled or when Premium is not active.
- New add-on option to enable or disable Voltronic Doctor.
- Automatic **English and French** support based on the selected dashboard language.

### 🌙 Improved night shutdown handling

- Added improved handling of inverter night shutdown periods.
- Better distinction between real communication faults and intentional inverter shutdown at night.
- Diagnostic statistics are frozen during night shutdown to avoid false timeout and error accumulation.
- Automatic diagnostic resume when solar production returns.
- Improved communication health reporting during periods without PV production.

### 📡 Communication diagnostics improvements

- Improved tracking of sent commands and received responses.
- Better timeout and communication error monitoring.
- Added detailed command origin statistics:
  - polling
  - Home Assistant commands
  - learning
  - internal commands
- Improved serial and TCP transport monitoring.
- Better tracking of network disconnections and reconnections.
- Improved queue and inflight command monitoring.
- Improved latency and communication quality statistics.

### ☀️ House dashboard

- Added the ability to configure the **next-day solar forecast** entity.
- The forecast entity can now be selected directly from the add-on configuration.
- Improved solar forecast integration in the House dashboard.

### ⚙️ Configuration

- Added a new option to enable the **Voltronic Doctor** dashboard.
- Added a new option to define the next-day solar forecast entity.
- Improved dashboard option handling.
- Integrated Voltronic Doctor into the same automatic generation system as the other Premium dashboards.

### 🔧 General improvements

- Improved inverter communication monitoring stability.
- Reduced false diagnostic errors during night shutdown periods.
- Improved consistency between dashboards and Home Assistant states.
- Improved visibility of communication issues.
- Various reliability and presentation improvements.

## 🔄 2.0.4
- translations bug fix

## 🔄 2.0.3
- bug fix

## 🔄 2.0.2
- bug fix

## ⚡ Smart Voltronic v2.0.1

### 🆕 LOAD2 Support

This version adds support for the **LOAD2 output** on compatible inverters.

### New Features

- 🔌 **LOAD2** ON / OFF control
- 🔋 **Cut-off voltage** setting
- 🔋 **Reactivation voltage** setting
- 📊 **Cut-off SOC** setting
- 📊 **Reactivation SOC** setting
- 🏠 New LOAD2 entities in **Home Assistant**
- 🖥️ LOAD2 controls added to the **Premium Dashboard**
- 🔄 Automatic LOAD2 status update

### 🔧 Improvements

- Improved LOAD2 control reliability
- Automatic value refresh after changes

# 🎉 Version 2.0.0 – Major Update

Version 2.0.0 marks a significant milestone for Smart Voltronic, bringing major compatibility improvements for Voltronic-compatible hybrid inverters while introducing new monitoring capabilities to the Premium House Dashboard.

---

## 🚀 A Major Step Forward for Voltronic-Compatible Inverters

Version 2.0.0 introduces a brand-new technology that automatically enables support for the second MPPT on many Voltronic-compatible hybrid inverters.

Until now, these inverters could only provide information for a single MPPT. Smart Voltronic can now automatically retrieve the missing data, delivering an experience much closer to that of genuine Voltronic devices.

### ✨ Full MPPT2 Support

- Automatic detection of compatible inverters
- No additional configuration required
- MPPT2 voltage monitoring
- MPPT2 current monitoring
- MPPT2 power monitoring
- Fully integrated into Home Assistant
- Seamless operation with the existing Smart Voltronic ecosystem

This major enhancement significantly expands compatibility with a wide range of Voltronic-compatible hybrid inverters available on the market.

---

## 🚰 Water Consumption Monitoring in the House Dashboard

The Premium House Dashboard now includes native water consumption monitoring.

Users can configure their own water meters directly from the **Settings** page and automatically integrate them into the dashboard.

### Features

- Support for up to **3 configurable water meters**
- Custom name for each meter
- Daily consumption
- Monthly consumption
- Yearly consumption
- Total consumption
- Automatic integration into the Premium House Dashboard
- Dedicated **Water** section with configurable entities

---

## 🔧 Improvements

- Expanded compatibility with Voltronic-compatible hybrid inverters.
- Automatic detection of supported hardware.
- Improved House Dashboard integration.
- Enhanced data consistency and overall system reliability.

Thank you to everyone for your feedback and continued support. Your contributions help make Smart Voltronic better with every release!

## v1.8.6 — Dashboard Home Shortcuts Improvements

### Improved Home Dashboard Shortcuts

* Improved the Home dashboard shortcut system for a smoother and more reliable experience.
* Better handling of shortcut display and status updates.
* Enhanced visual support for configured entities, including dynamic visual values where available.
* Improved shortcut behavior across desktop and mobile layouts.
* Optimized mobile shortcut access: additional shortcuts remain easily accessible without overcrowding the interface.
* General stability and usability improvements for Home dashboard navigation.


# Changelog v1.8.5

## ✨ New Premium HTML Dashboards

This release introduces a completely redesigned Premium Dashboard experience with modern, responsive HTML dashboards automatically generated by the add-on.

### 🏠 Smart Energy House Dashboard

The new **House Dashboard** provides a complete overview of your installation in a single page:

- Real-time energy flow visualization
- Solar production monitoring
- Battery status and SOC tracking
- Grid import/export information
- Home consumption overview
- Responsive design for desktop, tablet, and mobile devices
- Automatic integration with supported Smart Energy modules

![Smart Energy House Dashboard](docs/images/dashboard%20house.png)

### ⚡ Global Flow Dashboard

The new **Global Flow Dashboard** offers a detailed view of power flows across your energy system:

- Live power flow visualization
- Dynamic energy routing display
- Battery charge/discharge monitoring
- Solar, load, and grid power analysis
- Enhanced historical charts
- Optimized mobile experience

![Global Flow Dashboard](docs/images/dashboard%20flux.png)

### 🚀 Automatic Dashboard Generation

Premium users now benefit from:

- Automatic dashboard generation
- Automatic dashboard updates
- Multi-language support (English / French)
- Responsive layouts for all screen sizes
- Seamless integration with existing installations

### 🔒 Premium Feature

The new HTML dashboards are available for Premium users and can be generated automatically directly from the add-on configuration.

# Changelog – Smart Voltronic Add-on
---

## 🔄 1.8.4
- bug fix

## 🔄 1.8.1

* Major improvement to energy counter persistence system.
* Added automatic migration for existing user counters.
* Improved protection against counter resets after updates or restarts.
* Enhanced recovery and backup reliability for daily, monthly, yearly, and total values.
* Improved battery charge/discharge counter stability.
* Internal optimizations for long-term energy data reliability.


## 🔄 1.8.0

* Improved energy counter persistence.
* Secured daily, monthly, yearly, and total counters across updates and restarts.
* Added an additional independent backup mechanism.
* Enhanced recovery of values in case of context loss.
* Reduced risk of unexpected counter resets.
* Internal reliability improvements for energy calculations.
* 👉 "First update may reset values for users coming from older versions without persistent storage."


## 🔄 1.7.8
- bug pv today fix

## 🔄 1.7.7
- auto dashboard ( premium ) bug fix

## 🔄 1.7.5
- improved stability

## 🔄 1.7.2

### Improvements
- Improved timezone handling for daily, monthly, and yearly energy counters.
- Added more robust timezone normalization to better support different user configurations.
- Improved timezone propagation between add-on startup and Node-RED runtime.
- Enhanced diagnostics for the timezone effectively used by the system.

### Fixes
- Fixed an issue where some daily counters could reset at the wrong local time depending on timezone.
- Fixed a timezone fallback issue that could cause resets to happen in UTC instead of the configured timezone.
- Fixed a bug where grid contribution could appear as 0% even when grid energy was actually used.
- Fixed inconsistencies between grid energy counters and energy mix percentages.
- Fixed premium statistics persistence that could lose grid presence information after restart.
- Fixed an issue where residual solar production could appear as positive or negative just after midnight.
- Fixed premium energy mix behavior to prevent false solar contribution during nighttime or immediately after the daily reset.

### Premium
- Improved accuracy of energy flow calculations.
- Improved reliability of self-sufficiency and grid dependency indicators.
- Improved premium calculation behavior when switching to a new day.

### Notes
- Recommended update for better daily reset accuracy and more reliable energy calculations.

## 🔄 1.7.1

### Improvements
- Improved timezone management for energy counters and daily resets.
- Better handling of local time detection between add-on configuration and runtime.
- Enhanced reliability of premium energy flow calculations.

### Fixes
- Fixed an issue where some daily counters could reset at the wrong time depending on timezone.
- Fixed timezone fallback behavior that could cause resets to happen on UTC instead of the configured timezone.
- Fixed a bug where grid contribution could be displayed as 0% even when grid energy was actually used.
- Fixed inconsistencies between grid counters and energy repartition percentages.

### Premium
- Improved persistence and accuracy of premium energy flow indicators.

## 🔄 v1.7.0

Premium update + fixes

Added new Premium energy indicators for self-sufficiency and grid dependency
Added several new Premium-only sensors to improve monitoring and dashboard experience
Improved Premium energy and diagnostic calculations
Refined Premium dashboard integration and overall presentation
Fixed various bugs and stability issues

## 🔄 v1.6.9
* Bug fixe

---

## 🔄 v1.6.4
* Bug fixe

---

## 🔄 v1.6.3
* Bug fixe

---

## 1.6.2

- Premium dashboard is now available in English
- New configuration option added to choose the dashboard language
- Users can now switch the Premium dashboard between French and English directly from the add-on configuration
  
---

## Version 1.6.1
Improved compatibility for grid charging current handling.
General reliability improvements for parameter setting on supported inverters.

---

1.6.0 – Automatic dashboard system and card management
⚠️ Breaking change – entity stabilization

Warning: some entities may have changed names in this version.

Entity IDs have been standardized and fixed to ensure stability between installations and to allow reliable automatic dashboard generation.

This change prevents entity renaming issues and ensures the Smart Voltronic dashboard can always be generated correctly.

After updating, Home Assistant may create some new entities. Old entities can be safely removed if no longer used.

Automatic dashboard system

Smart Voltronic can now automatically generate a complete Home Assistant dashboard when the addon starts.

The dashboard structure is now fully automated and requires no manual setup.

Custom card integration

If the following cards are installed:

mini-graph-card
apexcharts-card
card-mod

Smart Voltronic automatically builds an advanced visual dashboard using these cards.

This allows:

Advanced graphs
Better power monitoring visualization
Improved UI clarity
More modern interface
Automatic fallback mode

If custom cards are not installed:

Smart Voltronic automatically generates a dashboard using only native Home Assistant cards.

This ensures:

No broken dashboards
No missing Lovelace resources
No frontend errors
Immediate usability after installation
No manual user actions required

The dashboard remains fully functional with a simpler visual design.

New configuration option

New option added:

dashboard_custom_cards_installed

Allows the addon to know if custom cards are installed and generate the appropriate dashboard.

Goal of this update

Improve dashboard reliability and make Smart Voltronic closer to a true plug & play experience.

---

## Version 1.5.9

## ⭐ Premium features introduction

Version 1.5.9 introduces the **Premium system**, unlocking advanced monitoring features and additional calculated sensors for supported inverters.

Premium enables advanced analytics and automatic fallback calculations when the inverter does not provide some energy values.

---

## 🔋 New Premium energy sensors (fallback calculations)

For inverters that do not expose these values, Smart Voltronic can now calculate:

### Monthly energy:

* PV energy month
* Load energy month
* Grid energy month
* Battery charge energy month
* Battery discharge energy month

### Yearly energy:

* PV energy year
* Load energy year
* Grid energy year
* Battery charge energy year
* Battery discharge energy year

If the inverter already provides these values, native inverter values are always used instead of calculated ones.

---

## ❤️ Battery health indicator

A new **Battery Health** indicator has been added.

This value is estimated based on inverter data and daily operating behaviour.

⚠️ This value is provided for **informational purposes only** and should not be considered as an exact battery diagnostic.

---

## 🩺 Inverter health indicator

A new **Inverter Health** indicator is now available.

This score reflects general inverter operating conditions and behaviour.

⚠️ This value is also provided for **informational purposes only**.

---

## 📊 Daily energy distribution sensors

New daily distribution sensors:

* Solar contribution %
* Battery contribution %
* Grid contribution %

These sensors show how the load was supplied during the day.

---

## 🎨 Premium dashboard

Premium enables an advanced dashboard including:

* Visual energy distribution
* Power history graphs
* Battery and inverter health indicators
* Advanced diagnostics view

---

## ⚙️ Improvements

* Improved fallback energy calculations
* Better calculation stability
* Improved compatibility across inverter models

## Version 1.5.8

### Improvements
- Improved command compatibility across different inverter models
- Better handling of communication differences between inverter generations
- Increased reliability when sending control commands
- General communication stability improvements

### Fixes
- Fixed some commands not being accepted on certain older inverters
- Improved overall command execution consistency

## 🔄 v1.5.7
* Bug fixe

## Changelog v1.5.4

* Added new inverter control switches in Home Assistant:

  * Overload bypass
  * Fault auto restart
  * Over temperature restart

* Improved fault reporting for faster and more reliable status updates in Home Assistant

* Better synchronization between inverter settings and Home Assistant after configuration changes

* Enhanced diagnostic integration for advanced inverter protection settings


## 🔄 v1.5.3
* Bug fixe

## 1.5.2

### Added

* Automatic inverter command learning system to improve compatibility across different Voltronic firmware versions
* New compatibility modes (Modern / Legacy) to adapt behavior depending on inverter model
* Optional 2-choice source priority mode for inverters supporting only two priority options
* Automatic daily energy sensors when the inverter does not provide daily statistics

### Improved

* Better inverter compatibility handling
* Improved parameter synchronization reliability
* More consistent Home Assistant entity behavior
* Improved protection against unsupported settings

### Fixed

* Various compatibility issues with some inverter models
* Minor stability improvements

---

## 1.5.1

### Improvements

* Added **display mode selection (Modern / Legacy)** in the add-on configuration.
* **Modern mode** keeps the standard Home Assistant naming for inverter priorities.
* **Legacy mode** restores the classic inverter terminology (USB / SUB / SBU and CSO / SNU / OSO) for users familiar with the original inverter display.
* Improved compatibility with different Voltronic inverter firmware versions.

### Enhancements

* The add-on now **automatically detects unsupported inverter commands**.
* Commands that are not supported by the inverter will **automatically disable themselves** to prevent repeated errors and unnecessary polling.

### Fixes

* Minor stability improvements.
* Various small fixes and internal optimizations.


## 1.4.9

### Added
- Added support for **24V battery systems**
- New add-on configuration option to select **battery system voltage (24V / 48V)**

### Improved
- Home Assistant voltage parameter ranges now automatically adapt to the selected battery system
  - **24V systems**
    - Bulk: 24–30V
    - Float: 24–30V
    - Return grid voltage: 22–25.5V
    - Re-discharge voltage: 24–29V
    - Under voltage: 20–27V
  - **48V systems**
    - Existing ranges remain unchanged

### Technical
- MQTT Discovery updated to dynamically adjust voltage parameter limits based on battery system voltage
- Added internal configuration handling for battery system detection

## 🔄 v1.4.8
* Bug fixe

## 🔄 v1.4.7

### ✨ New

* Added support for **Elfin Ethernet/WiFi gateways**
* Inverters can now be connected using either **Serial (USB/RS232)** or **Gateway (TCP/IP)**
* New configuration options for each inverter:

  * `serial` connection
  * `gateway` connection (IP + port)

### ⚙️ Improvements

* Automatic TCP configuration for Elfin gateways
* Dynamic transport selection (Serial or TCP) directly from add-on configuration
* Improved startup script to apply network settings automatically
* Better connection handling when switching between Serial and Gateway modes

### 🛠 Internal

* Refactored startup script to dynamically patch TCP nodes
* Improved connection logic to prevent conflicts between Serial and TCP transports


## 🔄 Version 1.4.6
* Bug fixe

## 🔄 Version 1.4.5

### 🌍 Added Timezone Support

* New configurable timezone option in add-on settings
* Dropdown selection for common timezones
* Custom timezone support (IANA format, e.g. `Europe/Athens`)
* Used for accurate daily energy reset calculations
* Fully handled inside the add-on (no Home Assistant configuration required)

### ⚡ New Sensor: Grid Energy Today

* Added `grid_today` energy sensor
* Automatically calculated from `grid_power`
* Daily reset based on configured timezone
* Exposed via MQTT discovery
* Works on all supported inverter models

### 🌐 Translations

* Added English and French translations
* Improved configuration UI labels

### 🛠 Improvements

* Safe timezone handling in run.sh
* Robust daily energy reset logic
* No breaking changes

---

## v1.4.3

### ✨ New features
- MQTT Discovery is now **dynamic based on configured inverters**.
- Entities are created **only for configured serial ports**.
- Prevents Home Assistant from creating unused inverter devices.

### ⚙️ Improvements
- Refactored MQTT Discovery code to a **generic multi-inverter architecture**.
- Removed duplicated discovery logic for inverter 1/2/3.
- Easier maintenance and future feature additions.

### 🚀 Reliability
- Prevents ghost devices and unused entities when only one inverter is connected.
- Ensures Home Assistant device list always matches the real hardware configuration.

## v1.4.2

### ✨ New features
- Added new **Inverter Output Current** sensor (A).
- This sensor estimates the AC output current using inverter power and voltage.

### ℹ️ Notes
- The inverter does **not provide this value directly**.
- The current is **calculated by the add-on** using real-time measurements (Power ÷ Voltage).

## v1.4.1

### 🐞 Fixes
- Fixed sensors resetting to `0` or `unknown` after Home Assistant or add-on restart.
- MQTT state topic is now published with **retain enabled**.

### 🚀 Improvements
- Home Assistant now restores the **last known inverter values instantly** after restart.
- Improved overall reliability and startup behavior.

## v1.4.0

### ✨ New features
- Added new **Global Battery Current** sensor (A).
- The sensor provides a **signed current value**:
  - Positive → battery charging  
  - Negative → battery discharging
- Automatically created via MQTT Discovery (no Home Assistant setup required).

### ⚙️ Improvements
- Improved battery monitoring with clearer charge/discharge visibility.

## v1.3.9

### ✨ New features
- Added **daily battery energy sensors**:
  - Battery charge today (kWh)
  - Battery discharge today (kWh)
- These sensors are now **automatically created** by the add-on (no Home Assistant configuration required).

### ℹ️ Notes
- Daily battery energy values are **calculated by the add-on** from real-time power measurements.
- These values are **not provided directly by the inverter**.
- Automatic reset at midnight (local time).

## v1.3.8

### 🐞 Fixes
- Fixed incorrect handling of **Max Discharging Current** parameter.

### ⚙️ Improvements
- Added **better error handling and logging** to reduce Home Assistant log spam.
- Improved MQTT payload sanitization and command normalization.
- Ensured **inverter parameters (QPIRI / QDOP / diagnostics)** are fetched immediately at startup.

### 🚀 Reliability
- More robust startup sequence to guarantee parameters and diagnostics are available right after boot.

## v1.3.7 – Initial release

🎉 First functional release of the add-on.

### Added

* Add-on is now **operational**
* Serial communication with Voltronic inverters
* MQTT data publishing
* Home Assistant integration (auto-discovery)
* Foundation for multi-inverter support

