# Dashboard Cards

The **[Adaptive Cover Pro Card](https://github.com/jrhubott/adaptive-cover-pro-card)** is a bundle of five companion dashboard cards for this integration. One reads a single ACP instance as a full glanceable panel, one shrinks it to a chip for dense dashboards, one renders just the polar sun/FOV compass across several instances at once, one renders just the decision pipeline for a single instance, and one renders just the sun-elevation timeline across several instances at once.

All five read the integration's existing entities over websocket and call its existing services. **Zero integration-side changes required**: the cards are pure frontend consumers and work against any Adaptive Cover Pro version ≥ v2.14.0. Two capabilities need a newer integration: rendering a [Cover Group](Configuration-Cover-Groups) entry as a dedicated group view requires v2.28.0+ (the version that introduced the group entry type), and driving a venetian's tilt axis reads its axis list from the integration's `cover_discovery` payload when available, falling back gracefully to the original tilt-only detection on older builds.

---

## Cards in this bundle

The same JS file registers **six** custom elements in the dashboard card picker. Install once (see [Installation](Dashboard-Cards#installation) below) and all six appear.

| Card | Type | Reach for it when | Reference |
|------|------|----------|----------|
| **Adaptive Cover Pro** | `custom:adaptive-cover-pro-card` | You want the full dashboard panel for one ACP instance: compass, decision strip, cover bars, overrides, climate. | [Panel Card](Panel-Card) |
| **Adaptive Cover Pro — Tile** | `custom:adaptive-cover-pro-tile-card` | You want a compact chip-style row for dashboards packed with many ACP instances. | [Tile Card](Tile-Card) |
| **Adaptive Cover Pro — Sky Compass** | `custom:adaptive-cover-pro-sky-compass-card` | You want only the polar sun/FOV compass, optionally overlaying several instances on one plot. | [Sky Compass Card](Sky-Compass-Card) |
| **Adaptive Cover Pro — Decision Strip** | `custom:adaptive-cover-pro-decision-card` | You want only the decision pipeline for one instance — the handler trace with the winner highlighted — placed on its own. | [Decision Strip Card](Decision-Strip-Card) |
| **Adaptive Cover Pro — Solar Chart** | `custom:adaptive-cover-pro-solar-chart-card` | You want only the sun-elevation-vs-time chart, optionally overlaying several instances' sun acceptance angle windows on one timeline. | [Solar Chart Card](Solar-Chart-Card) |
| **Adaptive Cover Pro — History** | `custom:adaptive-cover-pro-history-card` | You want what the cover *did* over the last hours — recorded position, which handler was winning, sun/glare/override context, and the actions issued. | [History Card](History-Card) |

---

## Adding a card from an entity

Alongside picking a card from the dashboard card picker, you can start from the cover itself: in Home Assistant's **Add card → By entity** flow, select an Adaptive Cover Pro cover (a managed cover or one of the instance's ACP entities) and all six cards are suggested, each pre-filled with the config entry that owns that cover. Pick the one you want and it lands already pointed at the right instance.

The suggestion resolves the owning ACP config entry from Home Assistant's full entity registry, so it works whether you select a managed cover or a direct ACP entity, and it does not depend on the cover and the ACP instance sharing a device. Entities that aren't related to Adaptive Cover Pro simply don't offer these cards in the picker.

---

## Panel card

`custom:adaptive-cover-pro-card`

The full diagnostic surface for a single instance. It answers *what* the integration is doing, *why* it landed there, and lets you override it inline — a sky compass with the live sun dot, the 24-hour elevation curve, all 10 decision-pipeline handlers with the winner highlighted (and a throttle countdown when the integration is rate-limiting), per-cover position bars you can click to set (with a stacked tilt row for venetian covers), override countdowns, and an auto-hidden climate panel. Point `entry_id` at a [Cover Group](Configuration-Cover-Groups) entry instead and the panel swaps in a dedicated group view — aggregate position, scenes, lock, and a member roster — since a group has no sun geometry of its own to show. The visual editor picks the config entry from a dropdown and toggles each section with a checkbox.

![Panel card preview](https://raw.githubusercontent.com/jrhubott/adaptive-cover-pro-card/main/images/card-preview.png)

Full reference: **[Panel Card](Panel-Card)** — section breakdown, the sky-compass legend and `north_offset`, every config option, the more-info dialog, forecast strip (including the actual-vs-forecast overlay and the secondary-axis tilt track), custom-position slot controls, and cover-group rendering.

---

## Tile card

`custom:adaptive-cover-pro-tile-card`

A single-row chip for dashboards where eight or more instances sit side by side. It keeps only what you read at a glance: icon, name, position, an `↑■↓` control row, and one contextual badge that tracks the live pipeline winner. Tapping the tile opens the same diagnostic dialog the panel uses; while a manual override is active the badge turns into a one-tap `↺` resume. Point `entry_id` at a [Cover Group](Configuration-Cover-Groups) entry and the tile switches to a group variant instead: aggregate position and state, a scene picker, a lock toggle, and a "N/M" badge for how many members the group is currently driving.

![Tile card across four automation states](https://raw.githubusercontent.com/jrhubott/adaptive-cover-pro-card/main/images/tile-gallery.png)

Full reference: **[Tile Card](Tile-Card)** — YAML and visual editor, tap / hold / double-tap actions, per-badge toggles, the badge legend, and compact mode.

---

## Sky Compass card

`custom:adaptive-cover-pro-sky-compass-card`

The polar compass on its own, and the only card that takes **multiple** config entries. Give it several windows and it overlays each one's sun acceptance angle, blind spot, window-normal arrow, and cover-closure wedge on a single plot that shares one sun dot — a "which window sees the sun right now" overview for a whole façade.

![Sky compass tracking the sun across a full day](https://raw.githubusercontent.com/jrhubott/adaptive-cover-pro-card/main/images/sky-compass-timelapse.gif)

Full reference: **[Sky Compass Card](Sky-Compass-Card)** — multi-entry overlay, every layer toggle, and single- vs multi-entry behaviour.

---

## Decision Strip card

`custom:adaptive-cover-pro-decision-card`

Just the decision pipeline, on its own. It renders the same handler trace the panel card shows — every pipeline handler in priority order, matched/skipped state, the winning handler highlighted with its proposed position, and the optional plain-English "why this position?" summary — without the compass, cover bars, or controls around it. Reach for it when you want the *why* on a dashboard but the full panel is too much: a `compact` mode tightens the rows, and `hide_inactive_handlers` collapses the trace to just the winner and the handlers currently in play.

Full reference: **[Decision Strip Card](Decision-Strip-Card)** — YAML and visual editor, every config option, and compact mode.

---

## Solar Chart card

`custom:adaptive-cover-pro-solar-chart-card`

Just the sun-elevation-vs-time chart, on its own — the same "Sun Today" curve the panel card and Sky Compass card draw, without the polar compass or anything else around it. Like the Sky Compass card it takes one or more config entries at once, overlaying each entry's sun acceptance angle timing on a shared elevation curve. Reach for it when a dashboard wants the sun timeline by itself: a `compact` mode shrinks the chart and hides its header line.

Full reference: **[Solar Chart Card](Solar-Chart-Card)** — YAML and visual editor, every config option, and single- vs. multi-entry behaviour.

---

## History card

`custom:adaptive-cover-pro-history-card`

The only card that looks backwards. Where the panel and decision strip answer "what is it doing now", this one answers "what did it do earlier, and why" — a recorder-backed track of the cover's actual position over the last 6 to 72 hours, a banded strip naming which pipeline handler was winning at each moment, overlay bands for sun-in-FOV, glare, and manual override, and a list of the actions the integration issued (including the ones it *skipped*, with the reason). An Advanced section exposes the integration's diagnostic event buffer when it's available.

The position track steps rather than slopes: recorder history is a set of discrete state changes, so the card holds each value until the next one instead of drawing a diagonal that would imply movement that never happened.

Full reference: **[History Card](History-Card)** — YAML and visual editor, the `hours` window and recorder retention, each of the four tracks, and the Advanced event buffer.

---

## Sections layout

All five cards declare their own grid sizing, so Home Assistant's **Sections** view places and resizes them correctly without manual tuning. Each card reports a sensible default column span and row count along with min/max bounds; the full panel card also grows its row count with the number of sections you've enabled. Drag a card's resize handle in the Sections editor and it snaps to those bounds instead of the one-size-fits-all default HA applies to cards that don't advertise a size.

---

## Tooltips

Hover tooltips (on the sky compass, the decision strip, badges, and other SVG elements) are drawn by the card itself rather than relying on the browser's native `title` pop-up. The native pop-ups clip at the edge of the SVG viewport, ignore your Home Assistant theme, and can't follow the cursor; the card's own tooltip follows the pointer, flips to the other side when it would overflow the screen, and inherits the active theme's colors.

The default behavior needs no configuration. To tune or disable it, add a `tooltips` block to any of the five cards:

```yaml
type: custom:adaptive-cover-pro-card
entry_id: your_entry_id
tooltips:
  enabled: true        # set false to fall back to native browser tooltips
  offset: [12, 16]     # [right, down] pixel offset of the bubble from the cursor
  delay: 400           # open delay in milliseconds
```

Omit any field to keep its default (`enabled: true`, `offset: [12, 16]`, `delay: 400`). The same block is accepted by the panel, tile, sky-compass, decision-strip, and solar-chart cards.

---

## Installation

Installing the bundle once registers all five cards.

### HACS (recommended)

1. In HACS, open the **⋮** menu → **Custom repositories**.
2. Add `https://github.com/jrhubott/adaptive-cover-pro-card` with category **Dashboard**.
3. Search for **Adaptive Cover Pro Card**, download, and refresh your browser.
4. All five cards register in the card picker as **Adaptive Cover Pro - XXX**.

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

Bump the `?v=` query string every time you update: Home Assistant caches dashboard modules aggressively and a hard refresh alone does not invalidate them.

### After any install or upgrade

The browser often serves the old card version from its local cache even after HACS has delivered the new file. Two steps clear it reliably:

1. **Reload dashboard resources in HA.** Open **Developer Tools → Actions**, pick **`lovelace.reload_resources`**, and press **Perform action**. This updates the internal version stamp HA uses for the JS file without needing a restart, and it works in both storage-mode and YAML-mode setups. (The Settings UI also exposes a Reload resources menu, but only on YAML-mode dashboards, which is why most installs won't see it. Restarting Home Assistant has the same effect.)
2. **Hard-refresh the browser tab.** Press **Ctrl + Shift + R** (Windows / Linux) or **Cmd + Shift + R** (Mac), or hold **Shift** and click the browser's reload button. A plain reload (F5 / Cmd + R) reuses the cached file and is not enough.

If the old version is still showing after both steps, open browser developer tools (**F12**), go to the **Application** tab → **Storage** → **Clear site data**, then reload.

---

## Compatibility

- **Home Assistant:** 2024.5.0+
- **Adaptive Cover Pro:** v2.14.0+ (any release on this Wiki)

The cards use the `unique_id` of each ACP entity (via Home Assistant's entity registry) to identify sensors, so renames of entity IDs, devices, or friendly names do not break them.

### Works with "Only engage manual override from ACP commands"

The integration's **"Only engage manual override from Adaptive Cover Pro commands"** option (Automation → Manual Override, v2.23.0+) restricts manual-override engagement to commands routed through ACP itself. The cards are fully compatible: every command they send — click-to-set on the cover bars, position sliders in the more-info dialog, the Resume Auto pill, the custom-position slot toggles, and the integration's switches and buttons — goes through the ACP proxy entity or an `adaptive_cover_pro.*` service. With the option on, all card-driven actions continue to engage manual override exactly as before, while position changes from outside ACP (other automations, the default HA cover card, physical/RF remotes) are ignored. See [Tips and Tricks → ACP-only manual override](Tips-and-Tricks#acp-only-manual-override).

### Card shows the cover inverted (open vs. closed swapped)

If a cover bar, tile, or the Sky Compass draws the cover as open when it's
physically closed (or the reverse), the cover is reporting its position
**backwards** — `0 = open / 100 = closed`, the opposite of Home Assistant's
convention (`100 = open / 0 = closed`). There is deliberately **no per-card
"invert" toggle**, because a card-level flip fixes only that card and leaves
every other surface still reading the cover wrong.

The three options below are not equivalent, and the difference is *how far the
correction reaches*. Work down the list — the first option fixes everything and
costs nothing, the last one fixes everything but costs you an extra entity.

**Option 0 — Reverse the direction at the source (try this first).** Most blind
hardware can be told it is mounted backwards. Bond, Somfy, and the majority of
Zigbee blind firmwares expose a reverse-direction or motor-limits setting in
their own app or integration. Flipping it there fixes the position the entity
*reports*, so Home Assistant, ACP, the cards, voice assistants, and every
template all correct at once, with no ACP setting and no extra entity. This is
the only option with no caveats attached.

**Option A — Integration Inverse State toggle.** In the ACP entry's
**Options → Position** step, enable **Inverse State**. ACP then treats the cover
as `0 = open / 100 = closed`.

What this corrects, and what it doesn't:

| Surface | Corrected by Inverse State? |
| ------- | --------------------------- |
| The positions ACP **commands** | ✅ Always — this is what the toggle was built for |
| ACP's companion cards | ✅ From integration **v2026.8.0** + card **v2.15.0** |
| ACP's own position sensors and diagnostics | ✅ From integration v2026.8.0 |
| The default HA cover card and more-info dialog | ❌ Still shows the raw backwards value |
| Voice assistants | ❌ |
| Your own templates reading `current_position` | ❌ |

The reason for the split is that Inverse State changes what ACP *sends* and what
ACP *publishes*; it cannot change what the underlying cover entity reports about
itself, and that raw value is what every non-ACP surface reads.

> **On integration releases before v2026.8.0, the card row above was ✗ too.**
> Inverse State flipped dispatch only, so a correctly-tracking cover still drew
> backwards on the cards. Integration v2026.8.0 and card v2.15.0 together closed
> that gap. If the cards still look inverted, check both versions before
> anything else.

Inverse State can't be combined with Position Calibration — pick one. See
[Inverse State](Configuration-Position#position--thresholds).

**Option B — Normalising template cover (corrects every surface).** Wrap the
physical cover in a Home Assistant
[template cover](https://www.home-assistant.io/integrations/cover.template/)
that flips the position back to HA's convention, then point ACP (and your
dashboards) at the template entity instead of the raw cover. Because the
corrected value is what the entity itself reports, this fixes the default HA
card, voice assistants, and templates as well — the whole of the ✗ column above.
The cost is a second entity to maintain, which is why it sits below Option 0.

```yaml
# configuration.yaml
cover:
  - platform: template
    covers:
      living_room_blind_normalised:
        device_class: blind
        friendly_name: "Living Room Blind (normalised)"
        # Source reports 0 = open / 100 = closed — flip it to HA's convention.
        position_template: >
          {{ 100 - (state_attr('cover.living_room_blind', 'current_position') | int(0)) }}
        open_cover:
          service: cover.close_cover
          target: { entity_id: cover.living_room_blind }
        close_cover:
          service: cover.open_cover
          target: { entity_id: cover.living_room_blind }
        set_cover_position:
          service: cover.set_cover_position
          target: { entity_id: cover.living_room_blind }
          data:
            position: "{{ 100 - position }}"
        stop_cover:
          service: cover.stop_cover
          target: { entity_id: cover.living_room_blind }
```

Point your ACP entry at `cover.living_room_blind_normalised` and the cards track
it correctly.

**Which to choose:** if your hardware has a reverse-direction setting, use it and
stop there. Failing that, Option A is a single toggle and enough when ACP and its
cards are the only things you look at. Reach for Option B when other cards,
scripts, or voice assistants also touch the cover, since it is the only one of
the three that corrects what the entity itself reports.

---

## Reporting issues

Card issues → <https://github.com/jrhubott/adaptive-cover-pro-card/issues>
Integration issues → <https://github.com/jrhubott/adaptive-cover-pro/issues>

When filing a card issue, a browser devtools console screenshot is almost always the fastest path to a fix; the cards log their version and detailed diagnostics on every render.
