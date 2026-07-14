# Tile Card

`custom:adaptive-cover-pro-tile-card`

The tile card is a single-row chip optimised for dense dashboards where you might have eight or more ACP instances side-by-side. It strips the full panel down to the bits you read at a glance: icon, name, position, an `↑■↓` control row, and one contextual badge that follows the live decision.

It is one of the five cards in the [Adaptive Cover Pro Card](Dashboard-Cards) bundle. Installing the bundle registers all five; see [Dashboard Cards → Installation](Dashboard-Cards#installation).

![Tile card across four automation states](https://raw.githubusercontent.com/jrhubott/adaptive-cover-pro-card/main/images/tile-gallery.png)

*The same `custom:adaptive-cover-pro-tile-card` in four states. The badge on the right follows the live decision: **Auto** (automatic control, no specific handler), **Solar tracking** (with the target inline), **Manual** (override with expiry time and a `↺` to resume), and **Occupancy** (occupancy handler holding the cover). Force, weather, glare, climate, cloud, and custom-position slots get their own badges too.*

---

## Configuration

Drop the card onto a dashboard and the visual editor opens automatically — you don't have to touch YAML. The form is built on Home Assistant's standard `ha-form`, so the entry picker, icon picker, cover picker, and tap / hold / double-tap action editors are the same controls you see on built-in cards.

```yaml
type: custom:adaptive-cover-pro-tile-card
entry_id: YOUR_CONFIG_ENTRY_ID           # required; pick from the visual editor dropdown
name: Living room                        # optional; override the discovered title
icon: mdi:blinds-horizontal              # optional; override the auto-resolved cover icon
cover: cover.living_room                 # optional; explicit cover entity when the entry manages several
show_position: true                      # optional; defaults to true
show_state: true                         # optional; defaults to true. Localized state ("Open"/"Opening"/"Unavailable") alongside position
show_decision_summary: false             # optional; render the plain-English summary under the title
show_controls: true                      # optional; defaults to true. Hide the ↑■▼ row when false
show_badge: true                         # optional; defaults to true. Master toggle for the contextual badge
show_position_bar: true                  # optional; defaults to true. Target-vs-actual position bar on the chrome row
show_solar_calc: true                    # optional; defaults to true. Solar Calculation trace in the dialog's Advanced section
show_tilt: true                          # optional; defaults to true. Inline slat-angle bar for venetian covers (self-hides without a tilt sensor)
state_color: true                        # optional; defaults to true. Color the cover icon by state, like stock HA cards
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

### Action fields

`tap_action`, `hold_action`, and `double_tap_action` accept the standard Home Assistant `ActionConfig` shape: `more-info`, `navigate`, `url`, `call-service`, `toggle`, or `none`. The visual editor exposes each one through the same `ui_action` selector you see elsewhere in HA. When `tap_action` is unset, tapping the tile opens the ACP-specific more-info dialog (the historical default).

For backwards compatibility, the legacy short-form values `tap_action: dialog` and `tap_action: none` are still accepted — `setConfig` normalizes them to the new object form (`dialog` becomes the default, `none` becomes `{action: 'none'}`).

### Cover icon and color (v2.13.0)

The tile's icon now resolves the way Home Assistant's own cards do: blinds, shades, garage doors, curtains, and the other cover device classes each get the icon HA would pick natively — with distinct open, partial, and closed glyphs — instead of one fixed icon for every cover. An explicit `icon` attribute on the underlying cover entity, or the card's own `icon:` config field, still overrides it. The `↑■↓` buttons follow suit: awnings, curtains, doors, and gates — whose travel is horizontal rather than vertical — get expand/collapse arrows instead of up/down.

Icon color now follows state, tinting the same way HA's own cover cards do: open, opening, and closing read in your theme's active cover color, closed dims to the inactive tier, and an offline cover switches to the unavailable color. Set `state_color: false` to turn this off and render the icon uncolored, as it was before v2.13.0.

### State text: Opening, Closing, Unavailable (v2.13.0)

The tile's second line combines the cover's localized state and its position — "Open · 42%", for example. A cover mid-move now reads Opening or Closing there, including covers that report motion but never publish a live position — the integration flags these with a short-lived transit direction so the tile has something to show besides a stale number. When the underlying cover entity goes offline, the tile shows Unavailable and dims to match Home Assistant's own unavailable-entity styling, instead of a blank or stale reading. Turn the state text off on its own with `show_state: false`; position keeps showing independently, controlled by `show_position`.

### Position display prefers `linear_position` (v2.13.0)

When the integration exposes a cover's `linear_position` attribute — its position before axis interpolation is applied — the tile shows that value instead of the plain `position` value, falling back to `position` when `linear_position` is absent (an older integration build, or interpolation not configured for that axis). The [Panel Card](Panel-Card)'s cover bars and the more-info dialog read the same preference, so the number stays consistent across every surface.

### Detailed layout matches HA's native tile (v2.13.0)

The tile's layout — icon placement, spacing, and the `↑■↓` control row — now follows the same structure as Home Assistant's own tile card instead of a card-specific arrangement. The chrome row underneath (the Auto/winner badge plus the target-vs-actual position bar) shares space more predictably too: the position bar now shrinks to make room for a badge instead of overflowing the tile. Toggle the bar on its own with `show_position_bar: false`.

### Per-badge toggles (v2.1.0)

`show_badge` is the master switch. Within it, each badge kind can be hidden individually under the `badges:` map — every key defaults to `true` (shown):

| `badges:` key | Badge |
|---|---|
| `auto` | Auto |
| `solar` | Solar tracking |
| `cloud` | Cloudy |
| `weather` | Sun protection |
| `force` | Force |
| `manual` | Manual |
| `custom_position` | Custom · … |
| `motion` | Occupancy |
| `climate` | Climate |
| `glare_zone` | Glare |

```yaml
badges:
  cloud: false      # hide just the Cloudy badge
  motion: false     # hide just the Occupancy badge
```

In the visual editor these are grouped under a collapsible **Badges** section.

### Compact mode (hide chrome)

Combine `show_controls: false`, `show_badge: false`, and `show_position: false` to reduce the tile to just an icon + name + optional summary — handy when you're stacking many instances in a narrow column and only need the headline.

When you do keep the controls, the tile measures its own width (a CSS container query, not the viewport) and drops the `↑■↓` control row onto its own line below a narrow threshold. This keeps the icons and labels from truncating when the card lands in a narrow Sections column, where viewport-based breakpoints can't see the actual column width.

---

### Tilt bar (venetian)

For venetian covers — where the slats tilt independently of the carriage — the tile renders an inline `TILT %` mini-bar beneath the position. It reads the cover's live `current_tilt_position` and commands the slat angle through the integration's `set_tilt` service; click or drag to set the angle.

The bar only appears when the integration exposes a tilt sensor (`sensor.<instance>_cover_tilt`) for that instance — single-axis blinds and awnings never see it. Set `show_tilt: false` to suppress it even on a venetian cover (for example, when the dialog already gives you the larger tilt control and you want the tile minimal). The same dual-axis control appears as a stacked Tilt row in the [panel cover bar](Panel-Card#cover-positions) and the more-info dialog.

---

## Cover Group tile

Point `entry_id` at a [Cover Group](Configuration-Cover-Groups) entry (introduced in integration v2.28.0) instead of an ordinary cover entry and the tile switches to a different layout entirely — a group has no `↑■↓` controls, no pipeline winner to badge, and no more-info dialog to open, since it drives other covers rather than being one itself:

- The group's title, its aggregate state (open / closed / mixed) and average position across members.
- A "N/M" badge counting how many of the group's members the group is currently driving, versus the full member roster.
- A scene `<select>` (Auto, All Open, All Closed, Privacy) and a lock toggle, both wired straight to the group's entities.

None of the tile card's `show_position`, `show_controls`, `show_badge`, `badges`, or tilt options apply to a group entry — the group tile ignores them. See [Panel Card → Cover Group entries](Panel-Card#cover-group-entries) for the fuller group view (member roster, automation toggle, clear-overrides button) the full panel card renders for the same entry.

---

## What the badge means

Each tile carries exactly one contextual badge, derived from the integration's pipeline winner:

| Badge | When it shows |
|---|---|
| `Auto` (green) | Default operation, no override is constraining the cover. |
| `Manual · HH:MM` (orange) | Manual override is active. HH:MM is the local-time clock at which the override expires. |
| `Force` (red) | *Legacy value.* Force Override was merged into a priority-100 safety Custom Position slot (#563), which now surfaces as the `Custom` badge — so this badge effectively never fires on current releases. |
| `Sun protection` (red) | The weather safety handler is keeping the cover closed against wind / rain / heat. |
| `Glare` (red) | A glare-zone is currently being shielded. |
| `Climate` (teal) | The climate handler is in control (e.g. winter open-when-cold-and-sunny). |
| `Cloudy` (blue) | Cloud-suppression is active, defaulting the cover during low-irradiance periods. |
| `Custom · Table extension · 60% floor` (purple) | A custom-position slot is constraining the cover. The friendly name comes from the slot's bound binary sensor (integration v2.22.1+); falls back to `Custom #N · 60%`. `floor` appears only when the configured floor is actively raising the position above the autonomous calculation right now. |
| `Solar tracking` (green) | Solar tracking is the active handler. |
| `Occupancy` (yellow) | Occupancy-timeout is holding position. |

### Resume from the badge (v2.1.0)

The standalone **Resume** pill was removed. While a manual override is active, the badge itself becomes tappable and shows a ↺ icon; tapping it presses the integration's `Reset Manual Override` button — same effect as **Resume Auto** in the more-info dialog. The badge sits right-aligned inline on the state line, so the tile stays two rows tall whether or not a badge is showing. When the Occupancy-idle badge is suppressed, the tile falls back to the **Auto** badge rather than going blank (unless **Auto** is also disabled).

### Tap to open more info

With `tap_action` unset, tapping anywhere on the tile body (everywhere except the ↑■↓ buttons and the tappable badge) opens the ACP more-info dialog with the full diagnostic surface — the sky compass, pipeline trace, cover bars, forecast strip, and overrides. The dialog's **Advanced** section also carries the **[Solar Calculation](Panel-Card#solar-calculation-section)** trace (the integration's `solar_calculation` sensor); it's on by default and hidden with `show_solar_calc: false`, and it self-hides when the integration doesn't expose the sensor. See [Panel Card → More-info dialog](Panel-Card#more-info-dialog) for everything the dialog carries.

Configure `tap_action` to route to anything else: `{action: more-info}` opens HA's native more-info on the resolved cover, `{action: navigate, navigation_path: /dashboard/blinds}` jumps to another view, and `{action: none}` makes the tile inert. `hold_action` and `double_tap_action` work the same way and run independently of `tap_action`.

---

## Finding your `entry_id`

Open **Settings → Devices & Services**, click the Adaptive Cover Pro instance you want to show, and the URL ends in `config_entry=…`. That value is your `entry_id`. The visual editor lists them all in a dropdown, so you typically don't need to look this up manually.

---

## Reporting issues

Card issues → <https://github.com/jrhubott/adaptive-cover-pro-card/issues>
Integration issues → <https://github.com/jrhubott/adaptive-cover-pro/issues>

When filing a card issue, a browser devtools console screenshot is almost always the fastest path to a fix; the card logs its version and detailed diagnostics on every render.
