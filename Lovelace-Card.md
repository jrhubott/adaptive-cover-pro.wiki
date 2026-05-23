# Lovelace Card

The **[Adaptive Cover Pro Card](https://github.com/jrhubott/adaptive-cover-pro-card)** is a companion Lovelace card that turns one instance of this integration into a single glanceable dashboard tile, showing *what* the integration is doing, *why* it decided that, and giving you inline controls to override it.

It reads the integration's existing entities via websocket and calls the integration's existing services. **Zero integration-side changes required**: the card is a pure frontend consumer and works against any Adaptive Cover Pro version ≥ v2.14.0.

---

## Cards in this bundle

The same JS file registers **two** custom elements in the Lovelace picker:

| Card | Type | Use when |
|------|------|----------|
| **Adaptive Cover Pro** | `custom:adaptive-cover-pro-card` | You want the full dashboard tile for a single ACP instance: all sections below. |
| **Adaptive Cover Pro — Sky Compass** | `custom:adaptive-cover-pro-sky-compass-card` | You want only the polar sun/FOV compass, optionally overlaying multiple ACP instances on one plot. See the dedicated [Sky Compass Card](Sky-Compass-Card) page. |

The rest of this page documents the full card.

---

## What it shows

| Section | Contents |
|---|---|
| **Header strip** | Instance name · cover-type icon (blind / awning / tilt) · inline toggles for Integration Enabled and Automatic Control |
| **Sky compass** | SVG polar plot: window FOV wedge, blind-spot wedge, sun dot tracked live, cardinal labels; azimuth / elevation / gamma statline |
| **Sun today** | 24-hour elevation-vs-time curve with the in-FOV window shaded, horizon line, current-time cursor, live sun dot |
| **Decision strip** | All 10 pipeline handlers in priority order with matched / skipped state, the winning handler highlighted with its proposed position |
| **Cover positions** | Per-cover live-vs-target bars with mismatch indicator; click the track to set a position |
| **Overrides** | Manual-override countdown, force-override sensor count, motion-timeout status, one-click Reset Manual Override button |
| **Climate panel** | Auto-hidden unless climate mode is configured. Strategy (summer / winter / intermediate), active temperature, indoor / outdoor chips, condition chips (presence, sunny, lux, irradiance) |

The visual editor (dashboard picker → form) exposes a dropdown of your Adaptive Cover Pro config entries, a checkbox per section, and a compact-mode toggle. You never have to write the YAML by hand.

---

## Sky Compass

The Sky Compass is a polar (top-down) plot of the sky above your home. North is at the top, cardinal directions are labelled. The outer ring is the horizon; moving toward the center means higher elevation (zenith is the exact center). The sun is plotted by its azimuth (which way to look) and elevation (how high up), so the dot's distance from the center tells you how high the sun is right now.

![Sky Compass](https://raw.githubusercontent.com/jrhubott/adaptive-cover-pro-card/main/images/sky-compass.png)

### What each element means

| Element | Description |
|---|---|
| **Gold/orange wedge** | Your window's field of view: the arc of sky the window actually faces. Bounded by the window's normal azimuth ± its left and right FOV angles. Any sun that falls inside this wedge can shine directly through the glass. |
| **Hatched red wedge** | Blind-spot zone (if configured). The integration cannot block glare here regardless of cover position. |
| **Blue arrow** | Window normal: the direction perpendicular to the glass, pointing outward. The arrow's azimuth is shown in the stats line as **Window**. |
| **Gold dot** | The sun, when it is above the horizon **and** inside the window FOV (direct sun shining through). |
| **Grey dot** | The sun when it is outside the FOV or below the horizon. |
| **Dashed arc** | Today's full solar path from sunrise to sunset. The arc traces where the sun travels across the sky during daylight hours so you can see at a glance when it will enter or leave your window's FOV. |
| **Gold dot on the arc (edge)** | Sunrise direction: where the sun rises above the horizon today. |
| **Grey dot on the arc (edge)** | Sunset direction: where the sun drops below the horizon today. |
| **Blue inner wedge fill** | Cover closure indicator: a filled wedge inside the FOV using the card's primary color. Its radius represents how closed the cover currently is: a fully closed cover (0 % open) fills the wedge all the way to the outer FOV ring; a fully open cover (100 % open) shows no fill. The value tracked is the integration's calculated **target position**, not the instantaneous physical position. |
| **Moon dot** *(optional)* | When **Show moon on compass** is enabled, the moon's current position is plotted as a small circle using the same azimuth/elevation projection as the sun. The circle shows the moon's current phase as a crescent: a dim outline only at new moon, a filled half-circle at first/last quarter, and a fully filled circle at full moon. The moon dot is only shown when the moon is above the horizon. |

### Compass orientation (`north_offset`)

By default North is at the top of the compass (12 o'clock). If your floor plan or wall map uses a different reference orientation, set `north_offset` to a positive number of degrees to rotate the compass clockwise:

| Value | Result |
|---|---|
| `0` (default) | North at top |
| `90` | East at top |
| `180` | South at top |
| `270` | West at top |

All compass layers rotate together: the sun dot, window FOV wedge, blind-spot wedge, window-normal arrow, sun path, and N/E/S/W labels all shift by the same amount. The **Azi**, **Window**, and **Elev** values in the stats line always show true azimuth (unaffected by the rotation) so your numbers stay meaningful.

```yaml
north_offset: 90   # East at the top
```

The visual editor exposes this as a **Compass north offset (°)** field in both the main card and the standalone Sky Compass card.

### Stats line

Below the compass (when stats are enabled) a row of four values updates live:

| Label | Meaning |
|---|---|
| **Azi** | Current sun azimuth in degrees (0 = North, 90 = East, 180 = South, 270 = West) |
| **Elev** | Current sun elevation in degrees above the horizon (negative = below horizon) |
| **∠** | Gamma: the horizontal angle between the sun and the window normal. 0° means the sun is directly in front of the window; ±90° means it is at the very edge of any possible FOV. |
| **Window** | The azimuth the window faces (the direction the blue arrow points) |
| **Phase** *(optional)* | When moon overlay is enabled, the moon's current phase name (e.g. "Waxing Crescent") and illuminated fraction percentage are appended to the stats line. |

### Reading the compass

- **Sun inside the wedge, gold dot** → direct sun is hitting the glass right now; the integration will deploy the cover unless something else overrides it.
- **Sun outside the wedge, grey dot** → no direct sun through this window at the moment.
- **Dot near the outer ring** → sun is low in the sky (morning, evening, or winter).
- **Dot near the center** → sun is high overhead (midday or summer).
- **Arc entering/exiting the wedge** → the times the arc crosses the wedge boundary are roughly when the sun will start and stop hitting the window during the day.

---

## Installation

### HACS (recommended)

1. In HACS, open the **⋮** menu → **Custom repositories**.
2. Add `https://github.com/jrhubott/adaptive-cover-pro-card` with category **Lovelace**.
3. Search for **Adaptive Cover Pro Card**, download, and refresh your browser.
4. The card registers itself in the Lovelace picker as **Adaptive Cover Pro**.

### Manual

Place the latest release asset into your Home Assistant `www/community/` directory:

```bash
mkdir -p config/www/community/adaptive-cover-pro-card
wget -O config/www/community/adaptive-cover-pro-card/adaptive-cover-pro-card.js \
  https://github.com/jrhubott/adaptive-cover-pro-card/releases/latest/download/adaptive-cover-pro-card.js
```

Register the resource in **Settings → Dashboards → ⋮ → Resources**:

```yaml
url: /local/community/adaptive-cover-pro-card/adaptive-cover-pro-card.js?v=1.0.0
type: module
```

Bump the `?v=` query string every time you update: Home Assistant caches Lovelace modules aggressively and a hard refresh alone does not invalidate them.

### After any install or upgrade

The browser often serves the old card version from its local cache even after HACS has delivered the new file. Two steps clear it reliably:

1. **Reload Lovelace resources in HA.** Open **Developer Tools → Actions**, pick **`lovelace.reload_resources`**, and press **Perform action**. This updates the internal version stamp HA uses for the JS file without needing a restart, and it works in both storage-mode and YAML-mode setups. (The Settings UI also exposes a Reload resources menu, but only on YAML-mode dashboards, which is why most installs won't see it. Restarting Home Assistant has the same effect.)
2. **Hard-refresh the browser tab.** Press **Ctrl + Shift + R** (Windows / Linux) or **Cmd + Shift + R** (Mac), or hold **Shift** and click the browser's reload button. A plain reload (F5 / Cmd + R) reuses the cached file and is not enough.

If the old version is still showing after both steps, open browser developer tools (**F12**), go to the **Application** tab → **Storage** → **Clear site data**, then reload.

---

## Configuration

Drop the card onto a dashboard and the visual editor walks you through it. Or edit YAML directly:

```yaml
type: custom:adaptive-cover-pro-card
entry_id: YOUR_CONFIG_ENTRY_ID           # Settings → Devices & Services → click the ACP instance → URL bar
show_sections:                           # optional; defaults to all six
  - sky
  - elevation
  - decision
  - covers
  - overrides
  - climate
compact: false                           # optional
show_compass_stats: true                 # optional; hide the Azi/Elev/∠/Window stats line
show_compass_legend: true                # optional; hide the color key below the compass
show_moon: false                         # optional; overlay moon position and phase on the sky compass
north_offset: 0                          # optional; rotate compass clockwise (degrees). 90 = East at top
hide_inactive_handlers: false            # optional; show only the winning decision-strip handler
show_decision_summary: true              # optional; render a plain-English "why this position?" line above the decision strip
show_version: false                      # optional; show the card version at the bottom
```

### Plain-English decision summary

When `show_decision_summary` is on (the default), the decision strip prefixes its row grid with a one-line sentence that walks the matched handlers in priority order so the winner reads last. For example:

> Solar Tracking 100% → Custom Position #1 60% floor → Manual Override 60%

Each segment names the handler, the position it would have produced, and — for custom-position slots that are floor-constrained right now — a trailing `floor`. When a slot's bound binary sensor has a friendly name (and the integration is v2.22.1 or later), the slot label uses that name instead of `#N`, so a slot bound to `binary_sensor.table_extension` reads as **Custom Position · Table extension** rather than **Custom Position #1**.

If no handler matched (rare — usually means the integration is still warming up), the line falls back to the trace's raw `reason` text. Set `show_decision_summary: false` to hide the line entirely if you find it noisy on small dashboards.

### Finding your `entry_id`

Open **Settings → Devices & Services**, click the Adaptive Cover Pro instance you want to show, and the URL in your browser's address bar ends in `config_entry=…`. That value is your `entry_id`. The visual editor lists them all in a dropdown, so you typically don't need to look this up manually.

---

## Compatibility

- **Home Assistant:** 2024.5.0+
- **Adaptive Cover Pro:** v2.14.0+ (any release on this Wiki)

The card uses the `unique_id` of each ACP entity (via Home Assistant's entity registry) to identify sensors, so renames of entity IDs, devices, or friendly names do not break it.

---

## Reporting issues

Card issues → <https://github.com/jrhubott/adaptive-cover-pro-card/issues>
Integration issues → <https://github.com/jrhubott/adaptive-cover-pro/issues>

When filing a card issue, a browser devtools console screenshot is almost always the fastest path to a fix; the card logs its version and detailed diagnostics on every render.

---

## Screenshot

![Card preview](https://raw.githubusercontent.com/jrhubott/adaptive-cover-pro-card/main/images/card-preview.png)
