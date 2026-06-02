# Dashboard Cards

The **[Adaptive Cover Pro Card](https://github.com/jrhubott/adaptive-cover-pro-card)** is a bundle of three companion dashboard cards for this integration. One reads a single ACP instance as a full glanceable panel, one shrinks it to a chip for dense dashboards, and one renders just the polar sun/FOV compass across several instances at once.

All three read the integration's existing entities over websocket and call its existing services. **Zero integration-side changes required**: the cards are pure frontend consumers and work against any Adaptive Cover Pro version ≥ v2.14.0.

---

## Cards in this bundle

The same JS file registers **three** custom elements in the dashboard card picker. Install once (see [Installation](#installation) below) and all three appear.

| Card | Type | Reach for it when | Reference |
|------|------|----------|----------|
| **Adaptive Cover Pro** | `custom:adaptive-cover-pro-card` | You want the full dashboard panel for one ACP instance: compass, decision strip, cover bars, overrides, climate. | [Panel Card](Panel-Card) |
| **Adaptive Cover Pro — Tile** | `custom:adaptive-cover-pro-tile-card` | You want a compact chip-style row for dashboards packed with many ACP instances. | [Tile Card](Tile-Card) |
| **Adaptive Cover Pro — Sky Compass** | `custom:adaptive-cover-pro-sky-compass-card` | You want only the polar sun/FOV compass, optionally overlaying several instances on one plot. | [Sky Compass Card](Sky-Compass-Card) |

---

## Panel card

`custom:adaptive-cover-pro-card`

The full diagnostic surface for a single instance. It answers *what* the integration is doing, *why* it landed there, and lets you override it inline — a sky compass with the live sun dot, the 24-hour elevation curve, all 10 decision-pipeline handlers with the winner highlighted, per-cover position bars you can click to set, override countdowns, and an auto-hidden climate panel. The visual editor picks the config entry from a dropdown and toggles each section with a checkbox.

![Panel card preview](https://raw.githubusercontent.com/jrhubott/adaptive-cover-pro-card/main/images/card-preview.png)

Full reference: **[Panel Card](Panel-Card)** — section breakdown, the sky-compass legend and `north_offset`, every config option, the more-info dialog, forecast strip, and custom-position slot controls.

---

## Tile card

`custom:adaptive-cover-pro-tile-card`

A single-row chip for dashboards where eight or more instances sit side by side. It keeps only what you read at a glance: icon, name, position, an `↑■↓` control row, and one contextual badge that tracks the live pipeline winner. Tapping the tile opens the same diagnostic dialog the panel uses; while a manual override is active the badge turns into a one-tap `↺` resume.

![Tile card across four automation states](https://raw.githubusercontent.com/jrhubott/adaptive-cover-pro-card/main/images/tile-gallery.png)

Full reference: **[Tile Card](Tile-Card)** — YAML and visual editor, tap / hold / double-tap actions, per-badge toggles, the badge legend, and compact mode.

---

## Sky Compass card

`custom:adaptive-cover-pro-sky-compass-card`

The polar compass on its own, and the only card that takes **multiple** config entries. Give it several windows and it overlays each one's field of view, blind spot, window-normal arrow, and cover-closure wedge on a single plot that shares one sun dot — a "which window sees the sun right now" overview for a whole façade.

![Sky compass tracking the sun across a full day](https://raw.githubusercontent.com/jrhubott/adaptive-cover-pro-card/main/images/sky-compass-timelapse.gif)

Full reference: **[Sky Compass Card](Sky-Compass-Card)** — multi-entry overlay, every layer toggle, and single- vs multi-entry behaviour.

---

## Installation

Installing the bundle once registers all three cards.

### HACS (recommended)

1. In HACS, open the **⋮** menu → **Custom repositories**.
2. Add `https://github.com/jrhubott/adaptive-cover-pro-card` with category **Dashboard**.
3. Search for **Adaptive Cover Pro Card**, download, and refresh your browser.
4. The cards register in the card picker as **Adaptive Cover Pro - XXX**.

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

---

## Reporting issues

Card issues → <https://github.com/jrhubott/adaptive-cover-pro-card/issues>
Integration issues → <https://github.com/jrhubott/adaptive-cover-pro/issues>

When filing a card issue, a browser devtools console screenshot is almost always the fastest path to a fix; the cards log their version and detailed diagnostics on every render.
