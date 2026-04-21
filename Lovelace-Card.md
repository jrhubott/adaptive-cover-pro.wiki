# Lovelace Card

The **[Adaptive Cover Pro Card](https://github.com/jrhubott/adaptive-cover-pro-card)** is a companion Lovelace card that turns one instance of this integration into a single glanceable dashboard tile — showing *what* the integration is doing, *why* it decided that, and giving you inline controls to override it.

It reads the integration's existing entities via websocket and calls the integration's existing services. **Zero integration-side changes required** — the card is a pure frontend consumer and works against any Adaptive Cover Pro version ≥ v2.14.0.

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

Bump the `?v=` query string every time you update — Home Assistant caches Lovelace modules aggressively and a hard refresh alone does not invalidate them.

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
```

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

When filing a card issue, a browser devtools console screenshot is almost always the fastest path to a fix — the card logs its version and detailed diagnostics on every render.

---

## Screenshot

![Preview](https://raw.githubusercontent.com/jrhubott/adaptive-cover-pro-card/main/images/preview.svg)

(Illustrative SVG; live screenshots land on the card's own README as contributors ship them.)
