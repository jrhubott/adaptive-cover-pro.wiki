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
name: Living room                        # optional; override the discovered title. Also accepts a parts array — see "Composite tile names"
icon: mdi:blinds-horizontal              # optional; override the auto-resolved cover icon
cover: cover.living_room                 # optional; explicit cover entity when the entry manages several
covers:                                  # optional; which position rails to render, and in what order (see "One rail per managed cover")
  - cover.day_shade
  - cover.night_shade
controls_cover: cover.night_shade        # optional; point the ↑■▼ buttons at one cover when the entry manages several
controls_axis: position                  # optional; defaults to position. Which discovered axis the ↑■▼ buttons drive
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
icon_tap_action:                         # optional; defaults to none. Any other action gives the glyph its own tap target AND draws HA's tinted icon shape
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

### Both service-call spellings work (v2.19.1)

Home Assistant renamed the service-call action vocabulary in HA 2024.8 — `call-service` became `perform-action`, `service` became `perform_action`, and `service_data` became `data`. The editor's `ui_action` selector is rendered by your own HA frontend, so on 2024.8 and later it writes the new spelling into the card config by default.

The card dispatches actions through `custom-card-helpers`, which only ever learned the old spelling: it reads `service` and `service_data`, and does nothing at all when it finds `perform_action`/`data` instead. An `icon_tap_action` (or any of the other three) built in the visual editor therefore looked correct in the config and silently did nothing when tapped.

The card now rewrites either spelling — and a config mixing the two, which HA's own selector will happily produce — to the form the dispatcher understands, so both work. Nothing in an existing dashboard needs editing; a config already written as `call-service` with `service`/`service_data` is unaffected.

### Composite tile names (v2.15.0)

`name` still takes a plain string and uses it verbatim, exactly as before. It now also accepts an **array of parts**, so a title can be assembled from the entry name, the cover's area, and literal text instead of being typed out per tile:

```yaml
name:
  - type: area                 # the area the cover is assigned to
  - type: text                 # literal text
    text: "—"
  - type: entry                # the ACP instance title
```

Parts are joined with a single space. A part that resolves empty is skipped rather than leaving a gap or a dangling separator — so a cover with no area assigned yields "Living room blind", not " — Living room blind". If *every* part resolves empty the card falls back to the discovered entry title, so a tile can never end up nameless.

This is mainly worth it on dashboards built from many similar instances, where "Kitchen — West blind" and "Kitchen — East blind" read better than the entry titles alone, and where you'd otherwise be hand-writing each one.

Existing string `name` values are untouched and need no migration.

### Icon tap behavior and the icon shape (v2.15.0)

`icon_tap_action` gives the cover glyph its own tap target, independent of the tile body — tapping the icon runs this action, tapping anywhere else runs `tap_action`. It takes the same `ActionConfig` shape as the fields above and **defaults to `none`**, so existing tiles are unchanged.

It also switches on the tinted pill behind the glyph, mirroring how Home Assistant works. HA draws that shape only when a tile's icon is interactive, and its `getEntityDefaultTileIconAction` returns `toggle` only for toggleable domains plus `button` / `input_button` / `scene`. **`cover` is in neither list** — which is why a native HA *cover* tile shows a bare glyph while a light or switch tile shows a tinted circle. Setting `icon_tap_action` to anything other than `none` opts the ACP tile into the same shape: a pill filled with the icon's own state color at 20% opacity, rising to 35% on hover.

The shape appears on the default `detailed` layout. On `layout: one-line` the glyph box is only 24px, so the tap action still works but no pill is drawn.

### Editor layout (v2.15.0)

The visual editor is grouped into collapsible sections modelled on HA's own tile editor — **Content**, **Controls**, **Badges**, **Dialog sections**, and **Interactions** (a Cover Group instead gets Content, Controls, Group row, and Interactions). Content is open by default; the rest are one click away. No configuration keys changed, so existing YAML is unaffected.

`show_tilt` is now available for cover tiles in the visual editor's **Controls** section. The card always honored it, but earlier versions only offered the toggle for Cover Group tiles, so venetian users had to set it in YAML.

### Cover icon and color (v2.13.0)

The tile's icon now resolves the way Home Assistant's own cards do: blinds, shades, garage doors, curtains, and the other cover device classes each get the icon HA would pick natively — with distinct open, partial, and closed glyphs — instead of one fixed icon for every cover. An explicit `icon` attribute on the underlying cover entity, or the card's own `icon:` config field, still overrides it. The `↑■↓` buttons follow suit: awnings, curtains, doors, and gates — whose travel is horizontal rather than vertical — get expand/collapse arrows instead of up/down.

Icon color now follows state, tinting the same way HA's own cover cards do: open, opening, and closing read in your theme's active cover color, closed dims to the inactive tier, and an offline cover switches to the unavailable color. Set `state_color: false` to turn this off and render the icon uncolored, as it was before v2.13.0.

### State text: Opening, Closing, Unavailable (v2.13.0)

The tile's second line combines the cover's localized state and its position — "Open · 42%", for example. A cover mid-move now reads Opening or Closing there, including covers that report motion but never publish a live position — the integration flags these with a short-lived transit direction so the tile has something to show besides a stale number. When the underlying cover entity goes offline, the tile shows Unavailable and dims to match Home Assistant's own unavailable-entity styling, instead of a blank or stale reading. "Offline" here means Home Assistant's `unavailable` state, or the entity having gone missing entirely — a cover reporting `unknown` is a different case, covered below. Turn the state text off on its own with `show_state: false`; position keeps showing independently, controlled by `show_position`.

### Covers that never report a position (v2.14.0)

Some covers never publish a position at all. A one-way RF blind — a Somfy RTS, typically — accepts open, close, and stop commands but has no return channel, so Home Assistant leaves it sitting at the `unknown` state indefinitely. That is not the same thing as being offline: the cover is reachable and every command still works.

Up to v2.13.0 the tile lumped `unknown` in with `unavailable` and gave these covers the full offline treatment — dimmed, `↑■↓` buttons disabled, tilt bar disabled, labeled "Unavailable". From v2.14.0 the two are separated. An `unknown` cover renders like any other live cover without position feedback: controls stay enabled, the tile is not dimmed, and the state line reads the cover's real state (or Opening/Closing mid-move) rather than "Unavailable". Its icon runs the normal `--state-cover-*` color cascade and lands in the inactive tier, so it reads grey rather than being painted with the unavailable color — the same convention Home Assistant's own frontend uses for `unknown`.

Because the cover reports no position of its own, the position readout and bar fall back to the integration's calculated target, exactly as they do for any other no-feedback cover. Only a genuinely `unavailable` or missing entity now suppresses those.

**v2.18.0:** The same distinction now reaches Cover Group membership. A missing position used to count a member as unreachable on its own, which mislabeled every one-way, assumed-state cover in a group's roster the same way — a Somfy-style RTS awning has no position to publish, so the group had nothing there and called it unavailable indefinitely, even while Home Assistant reported the cover as open, closed, or moving. The check now defers to Home Assistant's own state when there is one, and only falls back to the missing-position rule when Home Assistant has no state for the entity at all. This is what the group tile's state line draws on when it names a single member instead of the position range — see [Members' spread, not their average](Tile-Card#members-spread-not-their-average-v2170).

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

### One rail per managed cover (v2.16.0)

An entry that manages more than one cover — a day/night shade in the integration's `dual_entity` model, or a bank of shades on a single entry — used to render the first managed cover only. The other covers had no readout and no control on the tile at all.

From v2.16.0 every managed cover gets its own draggable rail, stacked in the space the single bar used to occupy, each with its own drag state, glyph label, and target tick. No config change is needed; a tile whose entry manages one cover looks exactly as it did.

Three options tune it:

```yaml
covers:                            # rail order and subset — omit a cover to hide its rail
  - cover.night_shade              # listed first, so it draws on top
  - cover.day_shade
controls_cover: cover.night_shade  # which cover the ↑■▼ buttons drive
controls_axis: position            # which axis they drive (position, tilt, …)
```

`covers` is edited by a sortable list in the visual editor and is threaded into the more-info dialog, so the dialog's rails match the tile's. All three default to today's behaviour: every managed cover renders in the integration's own order, and the buttons drive the resolved cover's position axis.

---

### Layered covers brace their rails together (v2.17.0)

A day/night shade's two rails, or a dual-panel cover's sheer and blackout panels, used to render exactly like a blind entry someone had attached two separate windows to — same glyph, same spacing, nothing to tell the two situations apart.

From v2.17.0 a stack whose rails belong to **one physical opening** draws a hairline brace tying them together. The card decides from the entry's `cover_type`: `cover_day_night_shade` and `cover_dual_panel` are the only two types the integration binds more than one cover to per opening. Any other cover type, a single rail, or a [Cover Group](Configuration-Cover-Groups) renders exactly as before.

Both kinds of stack also carry a `role="group"` with an accessible name, so the distinction reaches a screen reader rather than living only in the visual treatment. There is nothing to configure.

---

### Layered rails report both fabrics (v2.18.0)

A day/night shade whose fabrics sit at open-100% and closed-50% used to read exactly like one at open-100%, because the detailed-layout state line only ever described the resolved cover — never that its two rails disagreed.

When the two rails belong to one physical opening (see above) and their state or position actually differ, the state line now names both instead of just one. In sync, the tile keeps the shorter line it's always had.

---

### Tilt-only covers drive the axis they declare (v2.19.0)

A louvered roof has slats and nothing else — no carriage, no position to report. Through v2.18.0 the
card synthesized a position axis for it anyway, so the tile printed a `%` readout for a value the
entry never publishes, drew a position rail under it, and pointed the `↑■↓` buttons at an axis the
integration rejects outright. The reading was stale and the buttons could send a command that went
nowhere.

From v2.19.0 the card reads the entry's own declared axes. The `%` readout, the position rail, the
target marker, and the [snap-to-target button](#snap-a-cover-to-its-own-target-v2170) all render only
when the entry actually declares a position axis, and the `↑■↓` buttons drive the leading axis the
cover does have — the slat axis, on a tilt-only type. In the more-info dialog, a tilt-only cover keeps
its full row: name, state, and the position-mismatch icon are all still there. Only the position track
and its marker are withheld.

Covers that do declare a position axis — the overwhelming majority — render exactly as before. The
`controls_axis` option still overrides which axis the buttons drive when you want something other
than the leading one.

---

### Position bars draw coverage, not openness (v2.16.0)

A full bar now means **the cover is blocking the most sun**, not that the cover is open.

For a blind these are the same thing, so nothing appears to change. For an awning or an oscillating awning they are opposites — opening an awning extends it and blocks *more* sun — so those bars read inverted from how they did in v2.15.0 and earlier.

The polarity comes from the integration's per-axis `open_blocks_sun` flag rather than from the cover-type string, applied as a single render-time transform. This settles a long-standing disagreement with the [sky compass](Sky-Compass-Card), which has always drawn coverage: before v2.16.0 the same awning could show a nearly-full bar and a nearly-empty wedge at the same moment.

The numeric readout above the bar is unaffected — it stays the integration's own position value.

---

### Battery level (v2.16.0)

A cover with a battery reports it on the tile icon and in the more-info dialog. The card looks for a battery sensor on the cover's own device, and falls back to a `battery_level` attribute where the integration exposes one directly. Nothing is shown for a mains-powered cover with no battery sensor.

At or below **20%** the readout turns red. A battery sensor that stops reporting counts as low rather than being quietly dropped, so a dead sensor doesn't read as a healthy cover. When an entry manages several covers the tile shows the worst cell across them — the one you'd need to change first.

---

### Battery history link (v2.18.0)

The battery readout is now a link into Home Assistant's History panel. Clicking it opens History pre-loaded with every battery source in the entry — every battery sensor across every cover the entry manages — deduped, so two covers that share one physical device's battery sensor don't show up as two identical rows.

The cover more-info dialog and the Cover Group dialog now render the readout through the same component, so the group dialog gets the same worst-cell glyph and named-battery tooltip the cover dialog already had, instead of a separate, older display.

---

### Drag to set position and tilt (v2.15.0)

The position bar and the tilt bar are both draggable. Press anywhere on the track and slide — the fill and the percentage follow your finger live, and the move is only committed when you let go. Before v2.15.0 these were click-to-set only: a single tap jumped the cover to that point with no way to preview or adjust before committing.

Because the preview is client-side, dragging doesn't spray a command per pixel at the cover; one command goes out on release. Releasing outside the track, or cancelling the gesture, commits nothing.

A drag is treated as an ordinary interactive move, not a forced one, so it engages manual override on the same terms a click always did — your existing override behaviour is unchanged. On integration builds new enough to expose the combined `set_axes` service the card sends position and tilt together; on older builds it falls back to the per-axis services, so the control works either way.

The same drag behaviour applies to the position bars in the [panel card](Panel-Card) and the more-info dialog.

---

### Snap a cover to its own target (v2.17.0)

Each cover's position row carries a `mdi:target` button that drives that cover to the target the row is already drawing a marker for. On a multi-cover entry every row targets its own cover, so you can pull one shade back onto plan without touching the others.

The move goes out as `set_axes` with `force: true`. The integration reads that flag as *skip engaging manual override*, not *pin here* — so the cover moves and the automation pipeline stays in charge, free to re-decide on its next run. That is the opposite of dragging the bar, which is an interactive move and does engage an override.

> **Requires an integration new enough to expose `set_axes`.** The legacy per-axis service has no `force` flag to carry, so on an older integration this button would engage the very override it exists to avoid. The card detects the missing service and the button simply doesn't render.

---

### Tilt bar (venetian)

For venetian covers — where the slats tilt independently of the carriage — the tile renders an inline `TILT %` mini-bar beneath the position. It reads the cover's live `current_tilt_position` and commands the slat angle through the integration's `set_tilt` service; click or drag to set the angle.

The bar only appears when the integration exposes a tilt sensor (`sensor.<instance>_cover_tilt`) for that instance — single-axis blinds and awnings never see it. Set `show_tilt: false` to suppress it even on a venetian cover (for example, when the dialog already gives you the larger tilt control and you want the tile minimal). The same dual-axis control appears as a stacked Tilt row in the [panel cover bar](Panel-Card) and the more-info dialog.

---

### Where the cover is heading (v2.18.0)

Every position command now paints where the cover is heading until it arrives: a striped travel band and a marker running from the live position out to the commanded one. It covers every way of setting a position — a rail tap, a drag release, an arrow key, and the `↑` and `↓` buttons — and a pipeline-driven automatic move shows the same indicator, using the target tick the rail already draws as its destination.

The `■` button is the exception, and deliberately so: stop cancels the destination rather than becoming one. Wherever the cover halts *is* its position now, so stop clears the indicator instead of leaving it promising a move that was just abandoned.

For a cover that never reports arrival — a no-feedback cover, or one whose position sensor lags — the indicator holds for up to 60 seconds and then clears on its own rather than sitting there indefinitely. Anything within 2 points of the commanded target counts as arrived, so the indicator clears on a close-enough read instead of waiting for an exact match a lagging position sensor might never report.

The tile's and group tile's position bars and the more-info dialog's cover and tilt bars all share the same overlay and the same rules, so a move started from any one of them looks consistent everywhere else it's visible.

---

## Cover Group tile

Point `entry_id` at a [Cover Group](Configuration-Cover-Groups) entry (introduced in integration v2.28.0) instead of an ordinary cover entry and the tile switches to a different layout entirely — a group has no `↑■↓` controls and no pipeline winner to badge, since it drives other covers rather than being one itself:

- The group's title, its aggregate state (open / closed / mixed) and the spread of positions across its members (see [Members' spread, not their average](Tile-Card#members-spread-not-their-average-v2170)).
- A "N/M" badge counting how many of the group's members the group is currently driving, versus the full member roster.
- A scene `<select>` (Auto, All Open, All Closed, Privacy) and a lock toggle, both wired straight to the group's entities.

### Full control surface (v2.15.0)

Up to v2.14.0 the group tile was mostly a readout — for the member roster, the automation toggle, or the clear-overrides button you had to go to the [panel card](Panel-Card#cover-group-entries) or the integration itself. From v2.15.0 the tile and its dialog carry the whole surface:

- **Member automation toggle** — turn adaptive control on or off for every member at once.
- **Clear member overrides** — release manual overrides across the group in one action.
- **Per-member rows** — each member's own state, position, and controls, without leaving the tile.
- **Member badges** — member overrides roll up onto the group beside the "N/M" count, so you can see at a glance that *someone* in the group is overridden.

Five options gate them, each defaulting to **true**, so an existing group tile picks the full surface up with no config change:

```yaml
show_scene_select: true      # the scene <select>
show_lock: true              # the lock toggle
show_automation: true        # the member-automation toggle
show_clear_overrides: true   # the clear-member-overrides button
show_member_badges: true     # roll member overrides up as badges beside "N/M"
```

`show_clear_overrides: false` is the one worth reaching for deliberately — on a shared or wall-mounted dashboard it keeps a passer-by from clearing everyone's overrides with one tap.

### Climate on/off for the whole group (v2.20.0)

A sixth control turns [climate mode](Climate-Mode) on or off across every member of the group at once, sitting beside the automation toggle in the same row. It drives the group's own climate switch, so one tap reaches every member rather than your visiting each cover's tile in turn.

Unlike the five options above, it defaults to **off**:

```yaml
show_climate: true           # the group climate on/off toggle — default FALSE
```

That default is deliberate. A press changes climate behaviour on every member simultaneously, and nothing in the group's readout afterwards makes it obvious that it happened — so the control is opt-in per card rather than something an existing dashboard silently grows. Turn it on in the visual editor's **Group row** section, or in YAML as above.

Like the Automation button beside it, it is coloured by what the group's **members** are actually doing rather than by the group's own switch — see [Automation button colour](Tile-Card#automation-button-colour-v2150) for why that distinction matters. It reduces every member's climate mode to **all**, **some**, **none**, or **unknown**:

| State | Look | Glyph |
|---|---|---|
| **All** members using climate | Green | filled sun-thermometer |
| **Some** — the members disagree | Amber, announced to screen readers as a mixed toggle | outlined sun-thermometer |
| **None** | Grey and untinted — climate off is a state you chose, not a fault | thermometer-off |
| **Unknown** — an all-generic roster, or the registry not yet loaded | Falls back to the group's own switch | as above |

The button also names the count, so hovering it reads "Climate — 1 of 2 members using climate". Toggle climate on an individual cover's tile and the group button follows.

This matters most from the **some** state: a press sends *turn on*, bringing the stragglers up to match. Before this, the button coloured itself from the group's write-only switch — which restores to "on" after a restart whether or not any member has climate enabled — so a partly-enabled group looked fully enabled, and pressing it turned climate **off** everywhere, moving the group further from what the button showed.

The group's read-only climate sensor is a different signal and is not what colours this button: it reports *which mode* is acting (summer, winter, or mixed), not whether climate control is switched on.

Requires integration **v2026.8.0** or newer, which is where the group climate switch was added. On an older integration the button does not appear at all, whatever `show_climate` is set to — see [Cover Groups](Configuration-Cover-Groups).

### Automation button colour (v2.15.0)

The Automation button is coloured by what the group's members are actually doing, not by a single group-level flag. It reduces every member's automation state to one of **all**, **some**, **none**, or **unknown**, so a group where you disabled adaptive control on just one blind reads differently from one where it's off everywhere. Before this, a partially-automated group was indistinguishable from a fully-automated one.

From v2.20.0 the [Climate button](Tile-Card#climate-onoff-for-the-whole-group-v2200) works the same way, through the same member survey.

The tile card's `show_position`, `show_controls`, `show_badge`, `badges`, and tilt options do not apply to a group entry — the group tile ignores them. The [panel card](Panel-Card#cover-group-entries) still renders the same entry in its fuller group view.

### Members' spread, not their average (v2.17.0)

The group's aggregate sensor publishes a **mean**, and a mean describes a group only when its members agree. Three covers at 40% and two at 0% reported a tidy 24% — a value none of them held.

From v2.17.0 the group tile's rail draws the actual spread: solid out to the least-covered member, with a lighter band extending to the most-covered one. The state line reports that range rather than the mean.

When one member is the story — held on manual override, or unreachable — the state line names that member instead of the range, so a single stuck cover can't hide inside a range that looks reasonable.

### Roster rows fold by entry (v2.17.0)

The integration keys a group's member positions per **cover**, so an entry driving three covers used to contribute three roster rows that were three views of the same entry: same title, same badges, same target marker, told apart only by which rail happened to move.

Rows now fold by owning entry. One entry is one row, carrying that entry's covers as its rails — the same way a cover tile already renders a multi-cover entry elsewhere on the dashboard. Nothing to configure, and a group whose members are all single-cover entries looks unchanged.

Row resolution is sticky. An entry reload briefly strips its sensor's attributes, and without stickiness the row would collapse back into individual covers and tear down every nested tile card in the process.

### Rename roster rows per dashboard (v2.17.0)

`member_names` overrides the label on any roster row without renaming the underlying config entry everywhere else it's used — useful when the entry's own title is precise but too long for a group tile, or when a wall dashboard wants friendlier wording.

```yaml
member_names:
  <roster row key>: Kitchen west
```

The visual editor lists the current roster and gives each row its own field, so you don't have to work the keys out by hand. Leave a field blank and the row falls back to the entry's own title rather than storing an empty string.

As of v2.18.0, `member_names` lives in the same editor list as roster order and visibility — see [Roster order, visibility and names](Tile-Card#roster-order-visibility-and-names-v2180) below. This option itself is unchanged and still works on its own if `members` is never set.

### Roster order, visibility and names (v2.18.0)

`members` is a new, optional list of the group's roster, ordered the way you want it to render, as **cover entity ids**:

```yaml
members:
  - cover.day_shade
  - cover.night_shade
```

Omit it and a group tile behaves exactly as it always has — the integration's own roster order, every member shown. Set it and the roster becomes exactly those covers: a member left off the list is hidden, and a member the group gains after `members` is written stays hidden until you add it here too.

Hiding a member isn't only cosmetic. It also recomputes the group's aggregate percentage, its aggregate open/closed/mixed state, and the "N/M" who-won count over the covers still shown — so a hidden cover stops speaking through the summary line as well as the roster.

The editor's roster widget, previously a plain `member_names` field per row, is now one sortable list carrying order, visibility, and naming together: drag a row by its grip handle, or use the up/down arrows, to reorder it; the eye toggle hides a member from this card without touching its membership in the group itself; the name field still overrides the row's label. `members` is keyed by cover entity id rather than by roster row, because a row key only resolves back to its owning entry while that cover's owner can still be found — and the member most likely to be hidden is the unavailable one, exactly where that resolution fails.

### The group rail commits only on a deliberate drag (v2.17.0)

A tap on the group's position rail used to write straight through to every member, so a stray tap while reaching for the tile could flatten the whole group onto one value and pull every member off its own solar target.

The gesture now has to travel **4px** before it previews or commits anything. Short of that, a tap on the rail does nothing at all. Dragging past the threshold behaves as it always did.

---

## What the badge means

Each tile carries exactly one contextual badge, derived from the integration's pipeline winner:

| Badge | When it shows |
|---|---|
| `Auto` (green) | Default operation, no override is constraining the cover. |
| `Manual · HH:MM` (orange) | Manual override is active. HH:MM is the local-time clock at which the override expires. Carries the Resume and (v2.14.0+) Extend actions described below. |
| `Force` (red) | *Legacy value.* Force Override was merged into a priority-100 safety Custom Position slot (#563), which now surfaces as the `Custom` badge — so this badge effectively never fires on current releases. |
| `Sun protection` (red) | The weather safety handler is keeping the cover closed against wind / rain / heat. |
| `Glare` (red) | A glare-zone is currently being shielded. |
| `Climate` (teal) | The climate handler is in control (e.g. winter open-when-cold-and-sunny). |
| `Cloudy` (blue) | Cloud-suppression is active, defaulting the cover during low-irradiance periods. |
| `Custom · Table extension · 60% floor` (purple) | A custom-position slot is constraining the cover. The friendly name comes from the slot's bound binary sensor (integration v2.22.1+); falls back to `Custom #N · 60%`. `floor` appears only when the configured floor is actively raising the position above the autonomous calculation right now. |
| `Solar tracking` (green) | Solar tracking is the active handler. |
| `Occupancy` (yellow) | Occupancy-timeout is holding position. |

### The floor chip names its slot (v2.19.0, corrected in v2.20.0)

When a [custom-position slot](Configuration-Custom-Position) is holding a cover open in Minimum Mode,
the tile shows a floor chip beneath the state line. Through v2.18.0 that chip rendered only a glyph
and a percentage — `↥ 100%` — even though the slot had a configured name and the direct-action badge
above it was already showing that name.

From v2.19.0 the chip names the slot too: `↥ Aeration · 100%`. A slot with no configured name still
renders the bare percentage rather than an opaque `#2`.

**v2.19.0 and v2.19.1 read the wrong name.** The chip took the name of the *sensor entity* bound to
the slot rather than the name you gave the slot itself. Where the two happened to match — the common
case — nothing looked wrong, which is why the defect survived two releases. Where they differed, the
chip confidently printed the sensor's name and the badge above it printed the slot's, so one slot
read two different ways on the same tile.

From **v2.20.0** the chip reads the slot's own `custom_name`, the same value the badge and the
more-info dialog use, so one slot reads the same way everywhere. On an integration older than
v2026.8.0, which does not send `custom_name`, the chip falls back to the sensor-derived name it used
before — the old behaviour, not a blank.

Requires integration **v2026.8.0** or newer to show your configured slot name.

---

### Every badge explains itself on hover (v2.16.0)

Badge labels are abbreviated to fit the tile's width — a Manual badge carrying a countdown drops its `Manual ·` prefix down to a bare clock, and a custom-position badge with a slot name drops `Custom ·` down to the slot name alone. That keeps the tile narrow but leaves the label short of its full meaning.

From v2.16.0 hovering any badge states what it means in full, for every badge kind in the table above rather than only the ones that read as cryptic. The custom-position tooltip assembles itself from whichever of slot name, percentage, and floor mode apply to that particular badge.

### Badge colours follow your theme (v2.16.0)

Badge and floor-chip colours used to be literal hex values tuned against a light background, which meant several of them were hard to read on a dark theme — `custom_position` measured 1.6:1 contrast on Home Assistant's dark theme, well under the 4.5:1 floor these badges are meant to clear.

Backgrounds and text now mix against the theme's own `--primary-text-color`, landing at 6.1:1 in the worst case. Because the colour is derived from the theme rather than from the OS's light/dark preference, a custom HA theme is followed correctly instead of guessed at.

### Resume from the badge (v2.1.0)

The standalone **Resume** pill was removed. While a manual override is active, the badge itself becomes tappable and shows a ↺ icon; tapping it presses the integration's `Reset Manual Override` button — same effect as **Resume Auto** in the more-info dialog. The badge sits right-aligned inline on the state line, so the tile stays two rows tall whether or not a badge is showing. When the Occupancy-idle badge is suppressed, the tile falls back to the **Auto** badge rather than going blank (unless **Auto** is also disabled).

When the Extend action is also available (see below), the badge stops being one big tap target and instead carries two distinct buttons — a clock for Extend, the ↺ for Resume — so the two actions can't be confused for each other. Each gets its own 24 px touch target regardless of how small the glyphs render.

### Extend the override from the badge (v2.14.0)

A manual override expires at a fixed time, and until now the only way to push that time out from the dashboard was to cancel the override and set a new one. From v2.14.0 the Manual badge grows a clock button that opens a dialog for extending the override in place.

The dialog offers three ways to pick a new end time:

- **Until** — one-tap presets for meaningful upcoming moments, drawn from the integration's `position_forecast` sensor, so the choices are the same sun-acceptance-angle enter/exit events the [forecast strip](Panel-Card#forecast-strip) shows. Late in the day, when the sensor has no events left, the card tops the list up with the next sunrise and sunset computed locally, so the row never collapses to a single choice.
- **Add time** — `+15m`, `+30m`, `+1h`, `+2h` chips. These push out the *current* override end rather than restarting the clock from now, and they stack, so two taps of `+1h` adds two hours.
- **End at** — a clock-time input for an exact end. A time that has already passed today is read as tomorrow. The roll is done by calendar day rather than by adding 24 hours, so an override set across a daylight-saving transition still ends at the wall-clock time you typed.

A preview line shows the resolved end time and the countdown to it before you confirm. Confirming calls the integration's `engage_manual_override` service with an explicit end time, which pauses automatic control without moving the cover. The override applies to every cover in the config entry, matching what the badge itself summarizes.

> **Requires integration v2026.7.0 or newer**, which is where [`engage_manual_override`](Runtime-Configuration-Services#engage_manual_override) ships. On older integrations the card detects the missing service and the clock button simply doesn't render — Resume continues to work as before, so there is nothing to configure or disable.

### Tap to open more info

With `tap_action` unset, tapping anywhere on the tile body (everywhere except the ↑■↓ buttons and the tappable badge) opens the ACP more-info dialog with the full diagnostic surface — the sky compass, pipeline trace, cover bars, forecast strip, and overrides. The dialog's **Advanced** section also carries the **[Solar Calculation](Panel-Card#solar-calculation-section)** trace (the integration's `solar_calculation` sensor); it's on by default and hidden with `show_solar_calc: false`, and it self-hides when the integration doesn't expose the sensor. See [Panel Card → More-info dialog](Panel-Card#more-info-dialog) for everything the dialog carries.

Configure `tap_action` to route to anything else: `{action: more-info}` opens HA's native more-info on the resolved cover, `{action: navigate, navigation_path: /dashboard/blinds}` jumps to another view, and `{action: none}` makes the tile inert. `hold_action` and `double_tap_action` work the same way and run independently of `tap_action`.

### Dialog header buttons (v2.17.0)

The dialog header carries two shortcuts out of the card: a cog (`mdi:cog`) to the integration page, and a sliders glyph (`mdi:tune-variant`) to the device page. Through v2.16.0 those two glyphs were swapped, which read backwards either way round — a cog says *configure*, and configuring is what the integration page does.

The integration-page button also deep-links to **this card's entry**. It appends a `#config_entry=` hash that Home Assistant's own page reads to scroll the matching row into view and highlight it, so you land on your entry instead of an unsorted list, with HA's Configure cog one click away. A custom card can't open the options-flow dialog directly — that element is a lazy import inside HA's own bundle graph — so this hash is as close to a direct jump as a card can get. With no `entry_id` resolved it falls back to the bare integration page.

---

## Finding your `entry_id`

Open **Settings → Devices & Services**, click the Adaptive Cover Pro instance you want to show, and the URL ends in `config_entry=…`. That value is your `entry_id`. The visual editor lists them all in a dropdown, so you typically don't need to look this up manually.

---

## Reporting issues

Card issues → <https://github.com/jrhubott/adaptive-cover-pro-card/issues>
Integration issues → <https://github.com/jrhubott/adaptive-cover-pro/issues>

When filing a card issue, a browser devtools console screenshot is almost always the fastest path to a fix; the card logs its version and detailed diagnostics on every render.
