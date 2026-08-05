## Setup

Adaptive Cover Pro supports six cover types — **Vertical** (roller blinds / shades / shutters / curtains), **Horizontal** (awnings), **Oscillating Awning** (drop-arm), **Roof Window** (skylight), **Tilt** (slatted blinds), and **Venetian** (dual-axis position + tilt) — plus a virtual **Building Profile** entry that shares sun/shade data across covers. Creating an instance starts with a name and cover type, then asks how much you want to configure now — **Quick Setup** gets you running in a handful of screens, **Full Setup** walks the complete pipeline.

### Before you create your first cover — Building Profile

If you have **more than one cover** in the same building, take two minutes to create a **Building Profile** first.

A Building Profile holds the sensors that are shared across every cover in the building: the weather entity, outdoor lux/irradiance sensor, rain and wind sensors, outside-temperature sensor, and custom sunrise/sunset time entities. You configure them once on the profile, then link each cover to it. Every linked cover inherits those sensors automatically — change a sensor on the profile and all linked covers update instantly with no manual re-sync.

Without a profile you would enter the same handful of entity IDs on every cover, and re-enter them every time a sensor changes.

**To create a profile:** go to **Settings → Devices & Services → Adaptive Cover Pro → Add entry** and choose **Create a Building Profile**. Give it a name, fill in the shared sensors, save — the whole flow is a single screen. Then come back here and create your covers; each one will have a **Building Profile** step where you pick the profile you just created.

> **Only one cover?** Skip this — a profile is not needed for a single cover.

See [Building Profile](Building-Profile) for the full reference.

You can find your window's compass bearing with the [Open Street Map Compass](https://osmcompass.com/) tool.

### Create New Cover — name and type

The first screen names the instance:

- **Name** — leave blank and the integration fills it in: device name (preferred), then entity friendly name with an "Adaptive" prefix.

You pick the cover type from a dropdown on the first screen (before selecting the cover entity); there is no automatic `device_class` detection.

### Quick vs Full setup

Right after naming, a **Setup Mode** screen offers two paths:

- **Quick Setup — Window basics + sun tracking only** (recommended for first-time setup). Five screens: covers & device, geometry, sun tracking, position settings, then the summary. Everything else takes its default and can be tuned later.
- **Full Setup — All options including climate, overrides, and automation.** The same start, then every layer of the pipeline in order before the summary.

Whichever you pick, nothing is locked in — every screen is reachable afterward from the instance's **Configure** menu, organised by the same four layers below.

### The four-layer setup

Both paths follow the same staged model. Each layer answers one question about the cover:

**Layer 1 — "What am I?" (physical setup).** The unchanging facts about the window and cover.

- **Covers & Device** — the HA cover entity (or entities) this instance controls, and an optional link to a physical device so the helper sensors / switches / buttons appear under it. Multiple covers can share one instance; they use the same settings and move independently.
- **Cover Geometry** — window/awning dimensions plus the window's azimuth (compass bearing), sun acceptance angle, and shaded distance (moved here in #778), all used to calculate how far to lower or extend the cover. See the per-type [Cover Types](Cover-Types) pages.
- **Sun Tracking** — the sun-elevation limits (min/max) and whether a blind spot applies. Azimuth, sun acceptance angle, and shaded distance now live on the Cover Geometry step. See [Sun Tracking](Configuration-Sun-Tracking).
- **Blind Spot** (Full only, when enabled) — angular ranges where an obstacle (tree, roof overhang) blocks the sun. See [Blindspot](Configuration-Blindspot). *Quick setup skips this screen.*

**Layer 2 — "Where can I go / how do I behave?"**

- **Position Settings** — the default resting position, min/max limits, and sunset behaviour. See [Position](Configuration-Position). *Quick setup ends here and jumps to the summary.*
- **Behaviour (Timing & Thresholds)** (Full only) — sunset/sunrise timing offsets, position-match tolerance, the daytime gate, and inverse-state. Target positions all live on Position Settings, not here.
- **Position Calibration** (Full only, when enabled) — maps calculated positions to the values actually sent to a non-standard cover.

**Layer 3 — "How do I decide?" (the override handlers, highest priority first).** Full setup walks these in pipeline-priority order:

- **Weather Override** (90) — retract on wind / rain / severe weather. See [Weather Safety](Configuration-Weather-Safety).
- **Manual Override** (80) — pause automatic control when you move the cover yourself.
- **Custom Positions** (1–100 per slot) — sensor/template triggers that drive specific positions. See [Custom Position](Configuration-Custom-Position).
- **Occupancy Detection** (75) — occupancy-based control with a timeout, driven by binary sensors and media players.
- **Light Sensors & Cloud Suppression** (60) — skip sun tracking in low light / heavy cloud.
- **Temperature & Climate Mode** (50) — seasonal heating/cooling strategy. See [Climate Mode](Climate-Mode).
- **Glare Zones** (45, when supported and enabled) — protect specific floor areas from direct sun. See [Glare Zones](Configuration-Glare-Zones).

How these compete is explained in [How It Decides](How-It-Decides). The **Configure** menu adds a *🔀 Handler Priorities* screen here to re-order the chain (see [Custom Position → Reordering the built-in handlers](Configuration-Custom-Position#reordering-the-built-in-handlers)); it isn't part of first-time setup.

**Layer 4 — "How do I move?" (global motion constraints).**

- **Movement & Schedule** — delta-position / delta-time gates, movement minimisation, and the operational time window. Applied after the pipeline picks a position, regardless of which handler won. See [Automation](Configuration-Automation).

### Choosing the cover type

On the first screen you pick the cover type from a dropdown of all six physical types (Vertical, Horizontal, Oscillating Awning, Roof Window, Tilt, Venetian); Building Profile is a separate top-level menu choice. The type is chosen up front — you select the actual cover entity on a later step. There is no automatic `device_class` detection.

### After setup

Everything you didn't touch keeps its default and can be tuned at any time from the instance's **Configure** menu — organised by the same four layers above. See the sidebar's [Configuration](Configuration-Sun-Tracking) pages for field-level detail.

### Migration from older versions

Adaptive Cover Pro migrates older config entries automatically on first load after an upgrade — no manual reconfiguration is needed and no option keys are renamed. The migrations convert dimensions from centimetres to metres, seed defaults for upgrading installs (My-preset entities, position matching, weather override), set a Default Position on instances created without one, and fold the legacy force-override config into custom-position slot 5.

One of those does move covers. An instance created without a Default Position was falling back to 0%, which parks the cover fully closed, and it now gets its cover type's open position instead. A blind that has been sitting closed will open to 100% the next time no other rule matches. Awnings see no change in practice: their default is 0% either way, and on an awning 0% means retracted.

### Example summary

After Screen 2, a read-only summary describes the resulting configuration in plain English before the entry is created. The same summary is available later from the integration's **Configure** menu under **Configuration Summary**.

```
Your Cover
Vertical Blind controlling cover.living_room_blind
2.1m tall window, blocking sun 0.5m from the glass

How It Decides
☀️ Tracks the sun (azimuth 180°, ±90°/90° sun acceptance angle) and calculates position
   to block direct sunlight.
🕒 from 07:30 until 20:00. After end time/sunset → 0%.
🌙 Default (no rule matches) → 100%

Position Limits
Range: 0%–100% · Default: 100% · Min change: 2% · Min interval: 2 min

Decision Priority (highest wins, ✅ active ❌ not configured)
❌Weather(90) → ❌Manual(80) → ❌Motion(75) → ❌Cloud(60)
→ ❌Climate(50) → ❌Glare(45) → ✅Solar(40) → ✅Default(0)
```
