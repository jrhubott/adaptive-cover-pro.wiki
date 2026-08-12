# Adaptive Cover Pro

Home Assistant custom integration that controls vertical blinds, horizontal awnings, and venetian (tilt) blinds based on sun position, filtering direct sunlight while maximizing natural light, with climate-aware operation.

> Builds on the template sensor from the HA community forum post [Automatic Blinds](https://community.home-assistant.io/t/automatic-blinds-sunscreen-control-based-on-sun-platform/).

---

## Start here

| | |
|-|-|
| 📰 **What's new** | [Recent features across the integration and card](Whats-New) · [Full feature list](Features) |
| 🚀 **New install** | [Installation](Installation) → [First-Time Setup](First-Time-Setup) → [Cover Types](Cover-Types) |
| 🏢 **Multiple covers?** | Create a [Building Profile](Building-Profile) first — configure shared sensors once, link all covers to it · [Cover Groups](Configuration-Cover-Groups) · [Copy Settings to Other Covers](Copy-Settings-to-Other-Covers) |
| 🔄 **Migrating** | [From Custom Repository](Migrating-from-Custom-Repository) · [From Adaptive Cover](Migrating-from-Adaptive-Cover) |
| 🧠 **Understand the logic** | [How It Decides](How-It-Decides) · [Basic Mode](Basic-Mode) · [Climate Mode](Climate-Mode) · [Enhanced Geometric Accuracy](Enhanced-Geometric-Accuracy) |
| 📐 **Cover type config** | [Vertical](Configuration-Vertical) · [Horizontal](Configuration-Horizontal) · [Oscillating Awning](Configuration-Oscillating-Awning) · [Roof / Skylight Window](Configuration-Roof-Window) · [Tilt](Configuration-Tilt) · [Louvered Roof](Configuration-Louvered-Roof) · [Sliding Curtain](Configuration-Sliding-Curtain) · [Day/Night Shade](Configuration-Day-Night-Shade) · [Dual Panel](Configuration-Dual-Panel) · [Venetian (Dual-Axis)](Venetian-Blinds) |
| ⚙️ **Configure** | [Sun Tracking](Configuration-Sun-Tracking) · [Position](Configuration-Position) · [Position Matching](Configuration-Position-Matching) · [Travel Time Calibration](Travel-Time-Calibration) · [Glare Zones](Configuration-Glare-Zones) · [Blindspot](Configuration-Blindspot) · [Summary Screen](Configuration-Summary-Screen) · [Debug & Diagnostics](Configuration-Debug-Diagnostics) |
| 🚦 **Overrides & automation** | [Automation](Configuration-Automation) · [Manual Override](Manual-Override) · [Command Queue](Command-Queue) · [Custom Position](Configuration-Custom-Position) · [Force Override](Configuration-Force-Override) · [Weather Safety](Configuration-Weather-Safety) · [Climate](Configuration-Climate) · [Templated Thresholds](Templated-Thresholds) · [Template Self-References](Template-Self-References) |
| 🔌 **Entities & services** | [Entities](Entities) · [Proxy Cover Entity](Proxy-Cover-Entity) · [Runtime Services](Runtime-Configuration-Services) · [Position Verification](Position-Verification) · [My Position Support (Somfy RTS)](My-Position-Support-Somfy-RTS) |
| 🎨 **Dashboard** | [Dashboard Cards](Dashboard-Cards) · [Panel Card](Panel-Card) · [Tile Card](Tile-Card) · [Sky Compass Card](Sky-Compass-Card) · [Decision Strip Card](Decision-Strip-Card) · [Solar Chart Card](Solar-Chart-Card) · [History Card](History-Card) |
| 🔧 **Advanced use cases** | [Overview](Advanced-Use-Cases) · [Dynamic Temperature Thresholds](Advanced-Use-Cases-Dynamic-Temperature-Thresholds) · [Dynamic Tracking Window](Advanced-Use-Cases-Dynamic-Tracking-Window) · [Bedroom Sleep Mode](Advanced-Use-Cases-Bedroom-Sleep-Mode) · [Handling Variable Cloud Cover](Advanced-Use-Cases-Cloudy-Days) · [Indoor Lux Sensor Behind the Cover](Advanced-Use-Cases-Coupled-Indoor-Lux) · [Venetian Tilt-Only on Overcast Days](Advanced-Use-Cases-Venetian-Tilt-Only) · [Forecast-Based Shading](Advanced-Use-Cases-Forecast-Based-Shading) · [Custom Position When Sun in FOV](Advanced-Use-Cases-Sun-In-FOV-Custom-Position) · [Suppress Closing While a Door Is Open](Advanced-Use-Cases-Door-Open-Lockout-Suppression) |
| 🛠️ **Something wrong?** | [Troubleshooting](Troubleshooting) · [Troubleshooting Findings](Troubleshooting-Findings) · [Diagnostic Sensors](Diagnostic-Sensors) · [Hardware Compatibility](Hardware-Compatibility) · [Known Limitations](Known-Limitations) · [Tips and Tricks](Tips-and-Tricks) |
| 🧪 **Testing & simulation** | [Testing the Algorithms](Testing-the-Algorithms) · [Simulation Notebook](Simulation-Notebook) |
| 📚 **Reference** | [References](References) · [Credits](Credits) · [Solar Math Review](Solar-Math-Review) |
| 👩‍💻 **For developers** | [Overview](For-Developers) · [Setup](Developer-Setup) · [Scripts](Developer-Scripts) · [Workflow](Developer-Workflow) · [Testing](Developer-Testing) · [Release Process](Developer-Release-Process) · [Code Standards](Developer-Code-Standards) · [Debugging](Developer-Debugging) · [Architecture](Developer-Architecture) · [Triage Rules](Developer-Triage-Rules) · [AI-Assisted Development](AI-Assisted-Development) |

## Highlights

- **Ten physical cover types**: vertical blinds, horizontal awnings, tilt, venetian (dual-axis), oscillating awning, roof window, louvered roof, sliding curtain, day/night shade, dual panel — plus the virtual building-profile and cover-group entry types
- **Basic & Climate modes**: geometric sun tracking + a temperature-aware strategy for winter / summer / intermediate
- **Priority override pipeline**: custom-position safety slot → weather → manual → custom position → motion → cloud suppression → climate → glare zones → solar → default
- **Safety overrides**: custom-position safety slots (rain/wind/fire), weather safety, manual override that pauses on physical/app/voice moves
- **Always-on diagnostics**: decision trace, sun position, position verification; debug mode without YAML
- **16 runtime services**: change any setting from automations without opening the Options UI
- **Enhanced geometric accuracy**: angle-dependent safety margins, optional window depth and sill height

Full feature list → **[Features](Features)**.

## Upstream

Inspired by and originally forked from **[Adaptive Cover](https://github.com/basbruss/adaptive-cover)** by **[Bas Brussee (@basbruss)](https://github.com/basbruss)**, whose ideation and base implementation sparked this project. Adaptive Cover Pro has since grown into a substantially different codebase with a new architecture and feature set, but the original vision deserves real credit.

Original forum post that inspired both projects: **[Automatic Blinds](https://community.home-assistant.io/t/automatic-blinds-sunscreen-control-based-on-sun-platform/)**.
