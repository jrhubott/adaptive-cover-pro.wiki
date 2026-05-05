# Adaptive Cover Pro

Home Assistant custom integration that controls vertical blinds, horizontal awnings, and venetian (tilt) blinds based on sun position — filtering direct sunlight while maximizing natural light, with climate-aware operation.

> Builds on the template sensor from the HA community forum post [Automatic Blinds](https://community.home-assistant.io/t/automatic-blinds-sunscreen-control-based-on-sun-platform/).

---

## Start here

| | |
|-|-|
| 🚀 **New install** | [Installation](Installation) → [First-Time Setup](First-Time-Setup) → [Cover Types](Cover-Types) |
| 🧠 **Understand the logic** | [How It Decides](How-It-Decides) · [Basic Mode](Basic-Mode) · [Climate Mode](Climate-Mode) |
| ⚙️ **Configure** | [Sun Tracking](Configuration-Sun-Tracking) · [Glare Zones](Configuration-Glare-Zones) · [Weather Safety](Configuration-Weather-Safety) · [Climate](Configuration-Climate) |
| 🔌 **Entities & automation** | [Entities](Entities) · [Runtime Services](Runtime-Configuration-Services) · [Position Verification](Position-Verification) |
| 🎨 **Dashboard** | [Lovelace Card](Lovelace-Card) — companion Lovelace card showing sun ↔ FOV geometry, the full pipeline decision, and live cover positions with inline overrides |
| 🛠️ **Something wrong?** | [Troubleshooting](Troubleshooting) · [Known Limitations](Known-Limitations) |

## Highlights

- **Three cover types** — vertical blinds, horizontal awnings, venetian (tilt)
- **Basic & Climate modes** — geometric sun tracking + a temperature-aware strategy for winter / summer / intermediate
- **10-handler override pipeline** — force override → weather → manual → custom position → motion → cloud suppression → climate → glare zones → solar → default
- **Safety overrides** — force override (rain/wind/fire), weather safety, manual override that pauses on physical/app/voice moves
- **Always-on diagnostics** — decision trace, sun position, position verification; debug mode without YAML
- **15 runtime services** (v2.18.0+) — change any setting from automations without opening the Options UI
- **Enhanced geometric accuracy** — angle-dependent safety margins, optional window depth and sill height

Full feature list → **[Features](Features)**.

## Upstream

Adaptive Cover Pro is a fork of **[Adaptive Cover](https://github.com/basbruss/adaptive-cover)** by **[Bas Brussee (@basbruss)](https://github.com/basbruss)**. The core functionality and architecture are his work — please visit the upstream project and consider supporting him. See **[Credits](Credits)** for details.
