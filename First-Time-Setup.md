## Setup

Adaptive Cover Pro supports four cover types: **Vertical** (roller blinds / shades / shutters / curtains), **Horizontal** (awnings), **Venetian** (slatted blinds with tilt), and **Tilt-only**. Creating an instance takes two screens — pick the cover, then answer three measurements.

You can find your window's compass bearing with the [Open Street Map Compass](https://osmcompass.com/) tool.

### Screen 1 — Pick the cover

The first screen is a single field: the HA cover entity Adaptive Cover Pro should manage. Two optional fields ride along:

- **Name** — leave blank and the integration fills it in: device name (preferred), then entity friendly name with an "Adaptive" prefix.
- **Attach helper entities to the cover's device** — defaults **on**. When on, the sensors / switches / buttons the integration creates appear under the cover's device in HA. When off, they live on a standalone "Adaptive Cover Pro" device.

Adaptive Cover Pro detects the cover type from the entity's HA `device_class`:

| `device_class`           | Cover type             |
|--------------------------|------------------------|
| `awning`                 | Horizontal             |
| `shutter` / `curtain` / `shade` | Vertical        |
| `blind`                  | **Asks you** — roller or venetian |
| missing / unknown        | **Asks you** — pick from 4 options |
| `garage` / `gate` / `door` / `damper` | Rejected (unsupported) |

If detection is unambiguous, the flow jumps straight to Screen 2. Otherwise a small disambiguation prompt appears with the four cover types as a single-select.

### Screen 2 — Window basics

Three measurements:

- **Window azimuth** — compass bearing of the window (0=N, 90=E, 180=S, 270=W).
- **Window height** (or **awning length** for awnings) — the primary dimension. Default 2.1 m.
- **Maximum sunlight reach** — how far into the room direct sunlight is allowed. Default 0.5 m.

Awnings see "awning length" instead of "window height" — everything else is the same.

### Beyond the basics

That's the whole creation flow. Everything else — climate mode, motion overrides, weather safety, glare zones, custom positions, sun-tracking field of view, position limits, etc. — lives in the integration's **Configure** menu and can be tuned at any time. See the sidebar's [Configuration](Configuration-Sun-Tracking) pages for the details.

### Migration from older versions

Adaptive Cover Pro automatically migrates older config entries to the v4 layout when you upgrade. The renames are:

| Old option key       | New option key                         |
|----------------------|----------------------------------------|
| `group`              | `covers`                               |
| `set_azimuth`        | `azimuth`                              |
| `enable_min_position` + `enable_max_position` | `apply_limits_during_tracking_only` (merged) |
| `mode` (in options)  | removed (cover type lives in entry data) |
| `sensor_type` (in data) | `cover_type`                        |

You don't need to do anything — the migration runs on first load after the upgrade. Existing instances keep working with no manual reconfiguration.

### Example summary

After Screen 2, a read-only summary describes the resulting configuration in plain English before the entry is created. The same summary is available later from the integration's **Configure** menu under **Configuration Summary**.

```
Your Cover
Vertical Blind controlling cover.living_room_blind
2.1m tall window, blocking sun 0.5m from the glass

How It Decides
☀️ Tracks the sun (azimuth 180°, ±90°/90° field of view) and calculates position
   to block direct sunlight.
🕒 from 07:30 until 20:00. After end time/sunset → 0%.
🌙 Default (no rule matches) → 60%

Position Limits
Range: 0%–100% · Default: 60% · Min change: 2% · Min interval: 2 min

Decision Priority (highest wins, ✅ active ❌ not configured)
❌Force(100) → ❌Weather(90) → ❌Manual(80) → ❌Custom(77) → ❌Motion(75) → ❌Cloud(60)
→ ❌Climate(50) → ❌Glare(45) → ✅Solar(40) → ✅Default(0)
```
