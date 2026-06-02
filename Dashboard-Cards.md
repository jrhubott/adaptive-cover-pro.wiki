# Dashboard Cards

The **[Adaptive Cover Pro Card](https://github.com/jrhubott/adaptive-cover-pro-card)** is a set of companion Dashboard cards that turns one instance of this integration into a single glanceable dashboard tile, showing *what* the integration is doing, *why* it decided that, and giving you inline controls to override it.

It reads the integration's existing entities via websocket and calls the integration's existing services. **Zero integration-side changes required**: the card is a pure frontend consumer and works against any Adaptive Cover Pro version ≥ v2.14.0.

---

## Cards in this bundle

The same JS file registers **three** custom elements in the Lovelace picker:

| Card | Type | Use when |
|------|------|----------|
| **Adaptive Cover Pro** | `custom:adaptive-cover-pro-card` | You want the full dashboard panel for a single ACP instance: all sections below. |
| **Adaptive Cover Pro — Tile** | `custom:adaptive-cover-pro-tile-card` | You want a compact chip-style row for dense dashboards with many ACP instances: icon + name + position + ↑■↓ + one contextual badge. See the [Tile card](#tile-card) section below. |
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
2. Add `https://github.com/jrhubott/adaptive-cover-pro-card` with category **Dashboard**.
3. Search for **Adaptive Cover Pro Card**, download, and refresh your browser.
4. The cards register in the Card picker as **Adaptive Cover Pro - XXX**.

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
```

> Since **v2.1.0** the card version is shown automatically in the visual editor footer; the old `show_version` option was removed.

### Plain-English decision summary

When `show_decision_summary` is on (the default), the decision strip prefixes its row grid with a one-line sentence that walks the matched handlers in priority order so the winner reads last. For example:

> Solar Tracking 100% → Custom Position #1 60% floor → Manual Override 60%

Each segment names the handler, the position it would have produced, and — for custom-position slots that are floor-constrained right now — a trailing `floor`. When a slot's bound binary sensor has a friendly name (and the integration is v2.22.1 or later), the slot label uses that name instead of `#N`, so a slot bound to `binary_sensor.table_extension` reads as **Custom Position · Table extension** rather than **Custom Position #1**.

If no handler matched (rare — usually means the integration is still warming up), the line falls back to the trace's raw `reason` text. Set `show_decision_summary: false` to hide the line entirely if you find it noisy on small dashboards.

### Tile card

The tile card (`custom:adaptive-cover-pro-tile-card`) is a single-row chip optimised for dense dashboards where you might have eight or more ACP instances side-by-side. It strips the full panel down to the bits you read at a glance.

![Tile card across four automation states](https://raw.githubusercontent.com/jrhubott/adaptive-cover-pro-card/main/images/tile-gallery.png)

*The same `custom:adaptive-cover-pro-tile-card` in four states. The badge on the right follows the live decision: **Auto** (automatic control, no specific handler), **Solar tracking** (with the target inline), **Manual** (override with expiry time and a `↺` to resume), and **Motion** (motion handler holding the cover). Force, weather, glare, climate, cloud, and custom-position slots get their own badges too.*

**Visual editor.** Drop the card onto a dashboard and the visual editor opens automatically — you don't have to touch YAML. The form is built on Home Assistant's standard `ha-form`, so the entry picker, icon picker, cover picker, and tap / hold / double-tap action editors are the same controls you see on built-in cards.

```yaml
type: custom:adaptive-cover-pro-tile-card
entry_id: YOUR_CONFIG_ENTRY_ID           # required; pick from the visual editor dropdown
name: Living room                        # optional; override the discovered title
icon: mdi:blinds-horizontal              # optional; override the auto-resolved cover icon
cover: cover.living_room                 # optional; explicit cover entity when the entry manages several
show_position: true                      # optional; defaults to true
show_decision_summary: false             # optional; render the plain-English summary under the title
show_controls: true                      # optional; defaults to true. Hide the ↑■▼ row when false
show_badge: true                         # optional; defaults to true. Master toggle for the contextual badge
badges:                                  # optional; per-kind toggles, each defaults to true (see "Per-badge toggles")
  cloud: false                           #   hide just the Cloudy badge, etc.
tap_action:                              # optional; full HA ActionConfig — default opens the ACP more-info dialog
  action: more-info
hold_action:                             # optional
  action: call-service
  service: cover.open_cover
  service_data:
    entity_id: cover.living_room
double_tap_action:                       # optional
  action: toggle
```

**Action fields.** `tap_action`, `hold_action`, and `double_tap_action` accept the standard Home Assistant `ActionConfig` shape: `more-info`, `navigate`, `url`, `call-service`, `toggle`, or `none`. The visual editor exposes each one through the same `ui_action` selector you see elsewhere in HA. When `tap_action` is unset, tapping the tile opens the ACP-specific more-info dialog (the historical default).

For backwards compatibility, the legacy short-form values `tap_action: dialog` and `tap_action: none` are still accepted — `setConfig` normalizes them to the new object form (`dialog` becomes the default, `none` becomes `{action: 'none'}`).

**Per-badge toggles (v2.1.0).** `show_badge` is the master switch. Within it, each badge kind can be hidden individually under the `badges:` map — every key defaults to `true` (shown):

| `badges:` key | Badge |
|---|---|
| `auto` | Auto |
| `solar` | Solar tracking |
| `cloud` | Cloudy |
| `weather` | Sun protection |
| `force` | Force |
| `manual` | Manual |
| `custom_position` | Custom · … |
| `motion` | Motion |
| `climate` | Climate |
| `glare_zone` | Glare |

```yaml
badges:
  cloud: false      # hide just the Cloudy badge
  motion: false     # hide just the Motion badge
```

In the visual editor these are grouped under a collapsible **Badges** section.

**Compact mode (hide chrome).** Combine `show_controls: false`, `show_badge: false`, and `show_position: false` to reduce the tile to just an icon + name + optional summary — handy when you're stacking many instances in a narrow column and only need the headline.

**What the badge means.** Each tile carries exactly one contextual badge, derived from the integration's pipeline winner:

| Badge | When it shows |
|---|---|
| `Auto` (green) | Default operation, no override is constraining the cover. |
| `Manual · HH:MM` (orange) | Manual override is active. HH:MM is the local-time clock at which the override expires. |
| `Force` (red) | A force-override sensor is asserting position. |
| `Sun protection` (red) | The weather safety handler is keeping the cover closed against wind / rain / heat. |
| `Glare` (red) | A glare-zone is currently being shielded. |
| `Climate` (teal) | The climate handler is in control (e.g. winter open-when-cold-and-sunny). |
| `Cloudy` (blue) | Cloud-suppression is active, defaulting the cover during low-irradiance periods. |
| `Custom · Table extension · 60% floor` (purple) | A custom-position slot is constraining the cover. The friendly name comes from the slot's bound binary sensor (integration v2.22.1+); falls back to `Custom #N · 60%`. `floor` appears only when the configured floor is actively raising the position above the autonomous calculation right now. |
| `Solar tracking` (green) | Solar tracking is the active handler. |
| `Motion` (yellow) | Motion-timeout is holding position. |

**Resume from the badge (v2.1.0).** The standalone **Resume** pill was removed. While a manual override is active, the badge itself becomes tappable and shows a ↺ icon; tapping it presses the integration's `Reset Manual Override` button — same effect as **Resume Auto** in the more-info dialog. The badge sits right-aligned inline on the state line, so the tile stays two rows tall whether or not a badge is showing. When the Motion-idle badge is suppressed, the tile falls back to the **Auto** badge rather than going blank (unless **Auto** is also disabled).

**Tap to open more info.** With `tap_action` unset, tapping anywhere on the tile body (everywhere except the ↑■↓ buttons and the tappable badge) opens the ACP more-info dialog with the full diagnostic surface. Configure `tap_action` to route to anything else: `{action: more-info}` opens HA's native more-info on the resolved cover, `{action: navigate, navigation_path: /lovelace/blinds}` jumps to another view, and `{action: none}` makes the tile inert. `hold_action` and `double_tap_action` work the same way and run independently of `tap_action`.

### More-info dialog

![More-info dialog](https://raw.githubusercontent.com/jrhubott/adaptive-cover-pro-card/main/images/more-info-dialog.png)

*The dialog opened on a tile that's currently under manual override. Header shows the **Manual** badge, the target row reads the override's held position, the forecast strip plots today's projected curve, the controls block toggles Automatic / Motion and the Resume Auto pill, and Advanced is expanded to show the sky compass, pipeline trace, and overrides.*

Tapping a tile (or anywhere on the panel card's chrome) opens an ACP-specific dialog rendered by the card itself — HA's built-in more-info dialog is entity-bound and can't carry the ACP context the diagnostic surface needs. The dialog stacks:

- **Header** — cover icon, instance title, and **all** currently matched handlers as badges (priority-ordered so the winner reads on the right). A ✕ button closes; clicking the backdrop outside the dialog body does the same.
- **Plain-English decision summary** — the same `Solar Tracking 100% → Custom Position #1 60% floor → Manual Override 60%` sentence the decision strip uses inline.
- **Target position** — the integration's computed target, with a divergence indicator when the physical position lags (the existing position-mismatch indicator).
- **Cover bars** — one row per managed cover with the live-vs-target track and click-to-set, identical to the panel card's `covers` section.
- **Today's forecast** *(when the integration exposes the `position_forecast` sensor)* — an SVG strip plotting the projected solar position for the next 12 hours with vertical markers for sunrise, sunset, and FOV entry/exit events. See [Forecast strip](#forecast-strip) below.
- **Resume Auto** — visible whenever the integration's `Reset Manual Override` button is discovered. One tap clears any active override and returns the cover to its autonomous decision.
- **Advanced** *(collapsible)* — expands to the full decision strip, overrides panel, and climate panel from the panel card, plus per-slot custom-position controls when the integration provides them. See [Custom-position slot controls](#custom-position-slot-controls) below.

### Custom-position slot controls

When the integration is v2.22.1 or newer, the dialog's **Advanced** section gains a per-slot row for each configured custom-position slot, driven by the new `custom_position_slots` snapshot attribute on the decision-trace sensor. Each row shows:

- The slot label — bound-sensor friendly name when set, falling back to `#N`.
- The configured slot position.
- A purple `floor` chip when the slot's `min_mode` is currently constraining the cover above the autonomous calculation.
- An `On` / `Off` toggle. Tapping it calls `adaptive_cover_pro.set_custom_position` with `{slot: N, enabled: <new>}`, which writes a new `custom_position_enabled_<N>` config option and triggers a coordinator reload so the next pipeline tick reflects the change. Disabling a slot leaves its `sensor`, `position`, `priority`, and `min_mode` configuration intact — re-enabling it returns the slot to its prior behaviour without re-entry.

Slot *editing* (position, min-mode, sensor binding) still lives in the integration's options flow — the dialog is a read + enable surface, not a configuration editor.

### Forecast strip

The forecast strip plots today's expected position over the next 12 hours in 15-minute increments, using the integration's `sensor.<entry>_position_forecast` diagnostic sensor. It answers *"where will this cover sit through the rest of the day if nothing changes"* — useful at a glance when you're deciding whether to schedule something around expected sun coverage.

Vertical markers call out boundary events on the timeline:

| Marker | Meaning |
|---|---|
| Gold | **Sunrise** — astronomical sunrise time today. |
| Orange | **Sunset** — astronomical sunset time today. |
| Green | **Sun enters FOV** — the time the sun first becomes "directly visible" through this window's configured field of view. |
| Grey | **Sun exits FOV** — the matching exit time, when direct-sun tracking stops applying. |

The forecast only projects **solar tracking** forward — manual overrides, motion, weather safety, and custom positions depend on inherently real-time inputs (someone touches the cover, a sensor flips) and would mislead a forecast if naively held at their current state. Read the strip as "what the integration would do today if nobody touches anything and no safety conditions fire" — that's the realistic upper bound.

The strip is hidden when the integration is older than the forecast-sensor release, when the entry has no forecast data yet (first refresh after restart), or on geometries the integration can't forecast cleanly (polar regions during midnight sun / polar night fall back to sentinel times).

### Finding your `entry_id`

Open **Settings → Devices & Services**, click the Adaptive Cover Pro instance you want to show, and the URL in your browser's address bar ends in `config_entry=…`. That value is your `entry_id`. The visual editor lists them all in a dropdown, so you typically don't need to look this up manually.

---

## Compatibility

- **Home Assistant:** 2024.5.0+
- **Adaptive Cover Pro:** v2.14.0+ (any release on this Wiki)

The card uses the `unique_id` of each ACP entity (via Home Assistant's entity registry) to identify sensors, so renames of entity IDs, devices, or friendly names do not break it.

### Works with "Only engage manual override from ACP commands"

The integration's **"Only engage manual override from Adaptive Cover Pro commands"** option (Automation → Manual Override, v2.23.0+) restricts manual-override engagement to commands routed through ACP itself. The card is fully compatible: every command it sends — click-to-set on the cover bars, position sliders in the more-info dialog, the Resume Auto pill, the custom-position slot toggles, and the integration's switches and buttons — goes through the ACP proxy entity or an `adaptive_cover_pro.*` service. With the option on, all card-driven actions continue to engage manual override exactly as before, while position changes from outside ACP (other automations, the default HA cover card, physical/RF remotes) are ignored. See [Tips and Tricks → ACP-only manual override](Tips-and-Tricks#acp-only-manual-override).

---

## Reporting issues

Card issues → <https://github.com/jrhubott/adaptive-cover-pro-card/issues>
Integration issues → <https://github.com/jrhubott/adaptive-cover-pro/issues>

When filing a card issue, a browser devtools console screenshot is almost always the fastest path to a fix; the card logs its version and detailed diagnostics on every render.

---

## Screenshot

![Card preview](https://raw.githubusercontent.com/jrhubott/adaptive-cover-pro-card/main/images/card-preview.png)
