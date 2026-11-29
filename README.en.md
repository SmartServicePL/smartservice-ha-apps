<div align="center">

<img src="smartservice_ha/logo.png" alt="Smart Service" width="250">

# Smart Service for Home Assistant

### Home Assistant without the learning curve.

Your whole home in one simple panel: energy, heating, security and everyday appliances.<br>
Install it with one click and let Smart Service handle the rest.

<br>

[![Add repository to Home Assistant](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FSmartServicePL%2Fsmartservice-ha-apps)

[![Smart Service HA](https://img.shields.io/badge/dynamic/yaml?url=https%3A%2F%2Fraw.githubusercontent.com%2FSmartServicePL%2Fsmartservice-ha-apps%2Fmain%2Fsmartservice_ha%2Fconfig.yaml&query=%24.version&label=Smart%20Service%20HA&color=1f6feb&style=flat-square)](smartservice_ha/CHANGELOG.md)
[![MIGIELS](https://img.shields.io/badge/dynamic/yaml?url=https%3A%2F%2Fraw.githubusercontent.com%2FSmartServicePL%2Fsmartservice-ha-apps%2Fmain%2Fmigiels_ha%2Fconfig.yaml&query=%24.version&label=MIGIELS&color=f97316&style=flat-square)](migiels_ha/CHANGELOG.md)
![Home Assistant](https://img.shields.io/badge/Home%20Assistant-2025.10%2B-41bdf5?style=flat-square&logo=homeassistant&logoColor=white)
![Architecture](https://img.shields.io/badge/arch-aarch64%20%7C%20amd64-555?style=flat-square)

[Polski](README.md) · **English**

</div>

---

## Why Smart Service

<table>
<tr>
<td width="50%" valign="top">

### 🧭 No learning required
A step-by-step wizard guides you. You don't need to know Home Assistant or write automations.

</td>
<td width="50%" valign="top">

### 🏠 Runs locally
Calculations and control run in your own Home Assistant, in your own home.

</td>
</tr>
<tr>
<td valign="top">

### 🛡️ Preview first
Every control automation starts in preview mode. It only controls devices after you deliberately switch it on, one automation at a time.

</td>
<td valign="top">

### 🔁 Always reversible
Turning control off restores a safe state or the state from before. Your own automations come back on their own.

</td>
</tr>
</table>

---

## Apps

<table>
<tr>
<td width="50%" valign="top" align="center">

<img src="smartservice_ha/icon.png" alt="" width="72">

### Smart Service HA

**Your whole home in a simple panel.**<br>
Phone panel, modules, security, integrations and support.

[Changelog (PL)](smartservice_ha/CHANGELOG.md)

</td>
<td width="50%" valign="top" align="center">

<img src="migiels_ha/icon.png" alt="" width="72">

### MIGIELS

**Heating and energy manager.**<br>
Heating, hot water and solar energy, calculated from your home's own data.

[About (PL)](migiels_ha/README.md) · [Changelog (PL)](migiels_ha/CHANGELOG.md)

</td>
</tr>
</table>

### Smart Service HA

| | |
|---|---|
| **Phone panel** | Every household member gets their own quick actions, chosen and ordered by the administrator. |
| **Modules** | Robot vacuums, lighting, washer and dryer. If a robot pauses a cleaning run started by the module (e.g. out of water), Smart Service HA tries to resume it on its own. |
| **Security** | Alarm and Heartbeat: if the home stops responding, the people you choose get an e-mail. |
| **Presence** | The administrator sees whose phone, or the home Wi-Fi, keeps the home in “someone is home” mode. |
| **Notifications** | The title says what happened; a separate line says what to do. |

### MIGIELS

| | |
|---|---|
| **Energy** | Live solar production, consumption, grid and battery. **Renewable surplus for heaters**, 230 V and DC (from the battery bank), including Zero Export and off-grid operation. Heaters use only the current solar surplus. |
| **TRUE Zero Export** | Certainty that no energy reaches the grid: the home is disconnected from the grid by an external disconnector (Deye) or by the switch in the Victron inverter, only on fresh inverter data. Without one, it runs in preview. |
| **Heating** | Heating curve, room demand, TRV valves and Danfoss ECL heat substations. **Heat Autopilot** lowers the temperature only when it pays off and it can reheat on time in the morning. The administrator turns it on after a trial in the home. |
| **Away mode** | Lowers the temperature while you are away and holds off while someone is at home. |
| **Hot water** | Tank temperature, heater operation, time to target and share of renewable energy. |
| **Tariffs and prices** | Dynamic RCE prices from PSE and a catalogue of Polish grid operators' distribution tariffs, downloaded by MIGIELS. |
| **MeteoFusion** | A forecast that combines measurements from your home with forecasts in Home Assistant. |

> Every number in MIGIELS comes from a reading of known quality. Estimates are marked “≈” and missing data is shown as missing.

---

## What's new in 1.15.18

- **One battery plan for the whole day** based on electricity prices: every hour MIGIELS decides whether to charge from the grid in the cheapest zone, hold the energy for the more expensive hours (Deye inverter) or power the home from the battery. The plan is shown on a chart in Forecasts.
- **TRUE Zero Export with a Victron inverter:** MIGIELS disconnects the home from the grid with the inverter's own switch, with no extra relay, only when the battery has enough left for the night and never during quiet hours.
- **TRUE Zero Export with a Deye inverter** works right after you turn it on, with no 14-day wait, and the tile says in one sentence why the home is on the grid or on the battery right now.
- **Charging the battery from the grid from day one:** until MIGIELS learns how accurate the forecasts for your home are, it keeps a larger reserve for the more expensive hours.
- **Diagnostics** tells you what to switch off when the Deye inverter has "Off Grid" mode on, and no longer shows "Boiler not heating" while the boiler is running.

The full changelog is in each app, on the "Changelog" tab.

## Installation

<table>
<tr>
<td valign="top">

1. Click **Add repository to Home Assistant** (button above) or scan the QR code.
2. Home Assistant asks to add the repository. Click **Add**.
3. On **Smart Service HA**, click **Install**, then **Start**.
4. Smart Service HA guides you from there. MIGIELS installs from it with one button.

</td>
<td width="180" align="center" valign="top">

<img src=".github/qr-instalacja.svg" alt="QR code: add the Smart Service repository to Home Assistant" width="160">

<sub>Scan with your phone or visit<br><b>smartservice.net.pl/ha</b></sub>

</td>
</tr>
</table>

<details>
<summary>Manual setup</summary>

**Settings** → **Apps** → **Install app** → **⋮** menu → **Repositories**, then paste:

```
https://github.com/SmartServicePL/smartservice-ha-apps
```

</details>

### Requirements

- Home Assistant OS or Supervised;
- a 64-bit CPU: `aarch64` (e.g. Raspberry Pi 4/5) or `amd64`;
- Home Assistant **2025.10** or newer.

The apps are currently available in Polish.

---

<div align="center">

**[smartservice.net.pl](https://smartservice.net.pl)** · [Customer panel](https://panel.smartservice.net.pl) · [kontakt.smart.service@gmail.com](mailto:kontakt.smart.service@gmail.com)

<sub>Use of this software is subject to the Smart Service terms. © Smart Service Tczew. All rights reserved.</sub>

</div>

