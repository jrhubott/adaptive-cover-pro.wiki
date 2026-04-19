## Glare Zones

**Vertical blinds only.** Glare Zones let you pin down specific floor areas (a couch, a desk, a TV) and lower the blind only as far as needed to keep direct sun off those spots — instead of using one "shaded distance" value for the whole room. The dedicated `glare_zone` handler runs at **priority 45**, between climate (50) and the base solar handler (40), so when a zone needs deeper coverage than solar tracking alone would give, it wins.

The handler compares each active zone's effective distance against the cover's base distance and picks the **closest active zone** — the closest zone demands the most blind coverage (smaller effective distance → lower position% → more blind deployed). When every active zone is already in shadow from normal solar tracking, the handler falls through and the solar handler takes over.

**Per-zone configuration** (up to 4 zones per instance):

| Variables | Default | Range | Description |
| --------- | ------- | ----- | ----------- |
| Enable Glare Zones | `False` | | Master toggle for the multi-zone feature. |
| Window Width | 100 cm | | Width of the window — used to check whether a sun ray can geometrically reach a zone. |
| Zone Name 1–4 | (empty) | | Friendly name (e.g. "Couch", "Desk"). A zone is considered active while the paired binary sensor/switch is `on`. |
| Zone X 1–4 | 0 | -500 to 500 cm | Horizontal offset along the wall — positive = right when facing the window from inside. |
| Zone Y 1–4 | 100 cm | 0 to 1000 cm | Distance into the room, perpendicular to the window. Must be positive. |
| Zone Radius 1–4 | 30 cm | 10 to 200 cm | Size of the area to keep shaded. Larger radius = lower position = more blind deployed. |

**Behaviour notes**

- Requires the sun to be in the field of view and a valid direct-sun angle (`gamma`). Outside the time window or on a non-blind cover type, the handler is skipped.
- **v2.17.5 (#213):** fixed zone selection to pick the closest zone (most restrictive) rather than the farthest. If you configured zones before v2.17.5 and the blind looked "too open," re-check distances.
- **v2.18.0 (#231):** glare zones now take effect when climate mode is active and presence is detected. Climate's `GLARE_CONTROL` strategy now defers to the glare zone handler instead of short-circuiting to a solar position.
- Diagnostic: the `active_zone_names` attribute on `sensor.{device}_cover_position` lists which zones are contributing, and the `reason` attribute names the winning zone and its effective distance.
