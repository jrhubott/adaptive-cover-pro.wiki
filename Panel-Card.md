# Panel Card

`custom:adaptive-cover-pro-card`

The panel card is the full dashboard surface for a single Adaptive Cover Pro instance. It shows *what* the integration is doing right now, *why* it decided that, and gives you inline controls to override it: the sky compass, the decision pipeline, per-cover position bars, override countdowns, and — when climate mode is configured — the climate panel, all in one tile.

It is one of the five cards in the [Adaptive Cover Pro Card](Dashboard-Cards) bundle. Installing the bundle registers all five; see [Dashboard Cards → Installation](Dashboard-Cards#installation).

![Card preview](https://raw.githubusercontent.com/jrhubott/adaptive-cover-pro-card/main/images/card-preview.png)

---

## What it shows

| Section | Contents |
|---|---|
| **Header strip** | Instance name · cover-type icon (blind / awning / tilt) · inline toggles for Integration Enabled and Automatic Control |
| **Sky compass** | SVG polar plot: window FOV wedge, blind-spot wedge, sun dot tracked live, cardinal labels; azimuth / elevation / gamma statline |
| **Sun today** | 24-hour elevation-vs-time curve with the in-FOV window shaded, horizon line, current-time cursor, live sun dot |
| **Decision strip** | All 10 pipeline handlers in priority order with matched / skipped state, the winning handler highlighted with its proposed position; when the integration is throttling, a live countdown banner shows the seconds until the next adjustment is allowed |
| **Cover positions** | Per-cover live-vs-target bars with mismatch indicator; during a manual override, the target label distinguishes the solar would-be position from a held position, and the target marker is clamped so it does not overflow at the rail extremes; click the track to set a position. Venetian covers add a stacked **Tilt** row showing the live slat angle (with the tilt target in the header) — reads `current_tilt_position` and commands the angle via the integration's `set_axes` service; the row self-hides unless the cover exposes a secondary axis. On integrations that expose `cover_discovery` (v2.28.0+), the axis list — including any future secondary axis beyond tilt — comes straight from that payload instead of a hardcoded tilt check; older integrations fall back to the original tilt-only detection |
| **Overrides** | Manual-override countdown, motion-timeout status, one-click Reset Manual Override button |
| **Climate panel** | Auto-hidden unless climate mode is configured. Strategy (summer / winter / intermediate), active temperature, configured indoor / outdoor temperature thresholds, condition chips (presence, sunny, lux, irradiance), and — when climate control is idle — the reason it isn't currently acting |
| **Solar calculation** *(opt-in)* | The integration's `solar_calculation` diagnostic sensor rendered as an inputs → intermediate geometry → output trace, broken out per cover type (blind, awning, tilt). Shows a curated set of fields by default with a "show all" toggle, a status chip, and a no-solar-target fallback. Off by default; add `solar` to `show_sections`. Self-hides when the integration doesn't expose the sensor |

The visual editor (dashboard picker → form) exposes a dropdown of your Adaptive Cover Pro config entries, a checkbox per section, and a compact-mode toggle. You never have to write the YAML by hand.

> Everything in the table above describes a single cover entry. Point `entry_id` at a [Cover Group](Configuration-Cover-Groups) entry instead and the panel renders a different view entirely — see [Cover Group entries](Panel-Card#cover-group-entries) below.

---

## Cover Group entries

A [Cover Group](Configuration-Cover-Groups) entry has no window, no sun geometry, and no pipeline of its own — it orchestrates other covers. When `entry_id` resolves to a group, the panel drops every section in the table above (sky compass, elevation chart, decision strip, cover bars, overrides, climate) and renders a dedicated group view instead:

- **Aggregate readout** — the group's overall state (open / closed / mixed) and its average position across members.
- **Scene picker** — a `<select>` for the group's four scenes (Auto, All Open, All Closed, Privacy); choosing one calls the integration's scene-select entity.
- **Lock and automation toggles** — lock engages the group's priority-100 safety intent across every member; automation bulk-enables or disables member automation.
- **Clear overrides** — a single button that clears manual overrides on every member, when the integration exposes it.
- **Climate on/off** *(opt-in, v2.20.0)* — turns [climate mode](Climate-Mode) on or off across every member at once. See below; unlike the controls above it is hidden by default.
- **Member roster** — one row per member with its live friendly name and position bar, and a **Group** badge on any member the group is currently driving (from the group's Who Won sensor). A member the group isn't currently driving shows its position with no badge.

Cover Group entries were introduced in integration v2.28.0 — an older integration has no group entry type to point the card at in the first place. See [Cover Groups](Configuration-Cover-Groups) for how groups, scenes, and arbitration work on the integration side.

### Climate on/off (v2.20.0)

```yaml
show_climate: true    # default FALSE
```

A press enables or disables climate mode on every member of the group at once. It is hidden unless you ask for it, because that is a change to every member with nothing in the group's readout afterwards to show it happened. Enable it in the visual editor as **Show climate toggle (Cover Groups)**, or in YAML as above.

This is the panel card's **only** per-control option for the group row. The scene picker, lock, automation and clear-overrides controls above have no toggles here and are always shown — if you need to hide one of those, the [tile card](Tile-Card#full-control-surface-v2150) gates all of them individually.

Like the automation toggle, it is coloured by what the members are actually doing — green when all of them use climate, amber when they disagree, grey when none do, with the count named in its tooltip. Toggling climate on an individual cover elsewhere moves it. See [the tile card's notes](Tile-Card#climate-onoff-for-the-whole-group-v2200) for the full breakdown.

Requires integration **v2026.8.0** or newer; on an older build the button never appears.

---

## Sky compass

The Sky Compass is a polar (top-down) plot of the sky above your home. North is at the top, cardinal directions are labelled. The outer ring is the horizon; moving toward the center means higher elevation (zenith is the exact center). The sun is plotted by its azimuth (which way to look) and elevation (how high up), so the dot's distance from the center tells you how high the sun is right now.

> The standalone [Sky Compass Card](Sky-Compass-Card) renders this same compass on its own and can overlay several ACP instances on one plot.

![Sky Compass](https://raw.githubusercontent.com/jrhubott/adaptive-cover-pro-card/main/images/sky-compass.png)

### What each element means

| Element | Description |
|---|---|
| **Gold/orange wedge** | Your window's sun acceptance angle: the arc of sky the window actually faces. Bounded by the window's normal azimuth ± its left and right FOV angles. Any sun that falls inside this wedge can shine directly through the glass. |
| **Hatched red wedge** | Blind-spot zone (if configured). The integration cannot block glare here regardless of cover position. |
| **Blue arrow** | Window normal: the direction perpendicular to the glass, pointing outward. The arrow's azimuth is shown in the stats line as **Window**. |
| **Gold dot** | The sun, when it is above the horizon **and** inside the window FOV (direct sun shining through). |
| **Grey dot** | The sun when it is outside the FOV or below the horizon. |
| **Dashed arc** | Today's full solar path from sunrise to sunset. The arc traces where the sun travels across the sky during daylight hours so you can see at a glance when it will enter or leave your window's FOV. |
| **Gold dot on the arc (edge)** | Sunrise direction: where the sun rises above the horizon today. |
| **Grey dot on the arc (edge)** | Sunset direction: where the sun drops below the horizon today. |
| **Blue inner wedge fill** | Cover closure indicator: a filled wedge inside the FOV using the card's primary color. Its radius represents how closed the cover currently is: a fully closed cover (0 % open) fills the wedge all the way to the outer FOV ring; a fully open cover (100 % open) shows no fill. The value tracked is the integration's calculated **target position**. When the actual cover position diverges from the target (e.g. during manual override or slow settling), a second legend row below the first shows the actual position so you can see both at once. |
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

The visual editor exposes this as a **Compass north offset (°)** field in both this card and the standalone Sky Compass card.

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

## Configuration

Drop the card onto a dashboard and the visual editor walks you through it. Or edit YAML directly:

```yaml
type: custom:adaptive-cover-pro-card
entry_id: YOUR_CONFIG_ENTRY_ID           # Settings → Devices & Services → click the ACP instance → URL bar
show_sections:                           # optional; defaults to all except solar
  - sky
  - elevation
  - decision
  - covers
  - overrides
  - climate
  - solar                                # opt-in; solar_calculation diagnostic trace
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

### Solar calculation section

Add `solar` to `show_sections` to render the integration's `solar_calculation` diagnostic sensor as a section. It lays out the solar math the integration ran to pick a target — the **inputs** (sun geometry, window geometry), the **intermediate** values it derived, and the final **output** position — broken out per cover type (blind, awning, tilt, including the venetian dual-axis). By default it shows a curated subset of the most useful fields with a **show all** toggle to expand to the full set, plus a status chip and a fallback line when there's no active solar target.

The section is opt-in (not in the default section set) and self-hides when the integration doesn't expose the `solar_calculation` sensor, so adding it is safe on older integration builds. The same trace is also available in the [more-info dialog's Advanced section](Panel-Card#more-info-dialog) and on the [Tile card](Tile-Card) via `show_solar_calc`.

---

## More-info dialog

![More-info dialog](https://raw.githubusercontent.com/jrhubott/adaptive-cover-pro-card/main/images/more-info-dialog.png)

*The dialog opened on a tile that's currently under manual override. Header shows the **Manual** badge, the target row reads the override's held position, the forecast strip plots today's projected curve, the controls block toggles Automatic / Motion and the Resume Auto pill, and Advanced is expanded to show the sky compass, pipeline trace, and overrides.*

Tapping a [Tile card](Tile-Card), the panel card's **header** (the cover icon and instance title), or any **cover name** in the panel's COVERS section opens an ACP-specific dialog rendered by the card itself — HA's built-in more-info dialog is entity-bound and can't carry the ACP context the diagnostic surface needs. Only those targets open the dialog: a cover's position track keeps its click-to-set behavior, and the header pills (Enabled / Auto) keep their own toggle. The dialog stacks:

- **Header** — cover icon, instance title, and **all** currently matched handlers as badges (priority-ordered so the winner reads on the right). A ✕ button closes; clicking the backdrop outside the dialog body does the same.
- **Plain-English decision summary** — the same `Solar Tracking 100% → Custom Position #1 60% floor → Manual Override 60%` sentence the decision strip uses inline.
- **Target position** — the integration's computed target, with a divergence indicator when the physical position lags (the existing position-mismatch indicator).
- **Cover bars** — one row per managed cover with the live-vs-target track and click-to-set, identical to the panel card's `covers` section.
- **Today's forecast** *(when the integration exposes the `position_forecast` sensor)* — an SVG strip plotting the projected solar position for the next 12 hours with vertical markers for sunrise, sunset, and FOV entry/exit events. See [Forecast strip](Panel-Card#forecast-strip) below.
- **Resume Auto** — visible while a manual override is active (and the integration's `Reset Manual Override` button is discovered). One tap clears the override and returns the cover to its autonomous decision. A custom-position slot winning the pipeline on its own — normal automatic behavior with nothing to resume from — no longer shows the pill.
- **Advanced** *(collapsible)* — expands to the full decision strip, overrides panel, and climate panel from the panel card, plus per-slot custom-position controls when the integration provides them. See [Custom-position slot controls](Panel-Card#custom-position-slot-controls) below.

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
| Green | **Sun enters FOV** — the time the sun first becomes "directly visible" through this window's configured sun acceptance angle. |
| Grey | **Sun exits FOV** — the matching exit time, when direct-sun tracking stops applying. |

The forecast only projects **solar tracking** forward — manual overrides, motion, weather safety, and custom positions depend on inherently real-time inputs (someone touches the cover, a sensor flips) and would mislead a forecast if naively held at their current state. Read the strip as "what the integration would do today if nobody touches anything and no safety conditions fire" — that's the realistic upper bound.

The strip is hidden when the integration is older than the forecast-sensor release, when the entry has no forecast data yet (first refresh after restart), or on geometries the integration can't forecast cleanly (polar regions during midnight sun / polar night fall back to sentinel times).

### Actual vs. forecast overlay

Opening the more-info dialog also fetches each managed cover's recorded `current_position` history for today from Home Assistant's recorder, averages it across covers when a cover entry manages more than one, and draws it on the forecast strip as a solid line next to the projected curve — a legend below the strip labels which is which. It's the only source of *actual* position over time the card has: the integration's live position sensor is a point-in-time snapshot, and the forecast itself is a recomputed projection, so neither one shows what actually happened earlier today. A cover that lagged the forecast — a manual override, a stuck motor, a slow settle — shows up directly on the strip instead of being inferred from `decision_trace`.

The overlay needs Home Assistant's recorder enabled for the managed cover entities (on by default on most installs) and history retained for today. Without it, or on a fresh restart with no history yet, the strip just shows the forecast line as before — there's no separate toggle to turn the overlay off.

**From v2.17.0 the forecast track draws on top of the actual curve.** SVG paints in document order and the actual-conditions stroke is the thicker of the two, so drawing it last covered the forecast completely wherever the two agreed — which is most of an ordinary day. It read as a missing forecast line rather than as two lines matching. With the order reversed, agreement shows as a coloured core inside a wider casing, and divergence still shows two separate lines.

### Secondary-axis (tilt) forecast track

For a multi-axis cover — a venetian with a tilt axis — the forecast strip draws a second, dashed line tracking the projected slat angle alongside the primary position curve, drawn from the same `position_forecast` sensor when the integration includes the secondary axis's projected value in each sample. Hovering the strip appends the axis's projected percentage to the existing time/position/handler label. Single-axis covers, and older integrations whose forecast samples don't carry a secondary value, render exactly as before — no second line appears.

---

## Finding your `entry_id`

Open **Settings → Devices & Services**, click the Adaptive Cover Pro instance you want to show, and the URL in your browser's address bar ends in `config_entry=…`. That value is your `entry_id`. The visual editor lists them all in a dropdown, so you typically don't need to look this up manually.

---

## Reporting issues

Card issues → <https://github.com/jrhubott/adaptive-cover-pro-card/issues>
Integration issues → <https://github.com/jrhubott/adaptive-cover-pro/issues>

When filing a card issue, a browser devtools console screenshot is almost always the fastest path to a fix; the card logs its version and detailed diagnostics on every render.
