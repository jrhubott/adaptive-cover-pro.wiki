## Glare Zones

**Vertical blinds only.** Glare Zones let you pin down specific floor areas (a couch, a desk, a TV) and lower the blind only as far as needed to keep direct sun off those spots — instead of using one "shaded distance" value for the whole room. The dedicated `glare_zone` handler runs at **priority 45**, between climate (50) and the base solar handler (40), so when a zone needs deeper coverage than solar tracking alone would give, it wins.

The handler compares each active zone's effective distance against the cover's base distance and picks the **closest active zone** — the closest zone demands the most blind coverage (smaller effective distance → lower position% → more blind deployed). When every active zone is already in shadow from normal solar tracking, the handler falls through and the solar handler takes over.

---

## Coordinate System

Zone positions use a coordinate system with its origin at the **centre of the window**, projected onto the floor:

```
        Window (centre = origin)
             |
         Y = 0  (at the glass)
             |
         Y = 50 cm  <-- Zone Y: distance from glass into room
             |
         Y = 100 cm
             |    <-- Zone circle (radius = 30 cm by default)
         Y = 150 cm
```

- **X** — horizontal position along the wall. `0` = directly in front of the window centre. Positive = right when standing inside facing the window; negative = left.
- **Y** — distance into the room, perpendicular to the window. Must be **positive** (can't be behind the glass). Typical range: 50–300 cm.
- **Radius** — the circular protection zone around the (X, Y) point. Larger radius → lower blind position → more blind deployed.

**Units:** X, Y, and Radius are all entered in **centimetres** on stable releases. Beta releases (v2.19.0+) use **metres**.

**Example:** A sofa centred 150 cm in front of a window and 60 cm to the left would be `X = -60, Y = 150, Radius = 60` (cm, stable).

---

## How Activation Works

The glare zone handler fires only when **all** of these are true:

1. **Sun is inside the field of view** — the sun's azimuth is within your configured Left/Right FOV angles.
2. **Direct sun is valid** — the sun's elevation is above the minimum and the current time is within the configured start/end window (and outside sunrise/sunset offsets).
3. **A zone switch/sensor is `on`** — each zone is active only while its paired binary sensor or switch is `on`. If no zone sensor is configured, the zone is always active.
4. **The zone needs more blind than solar tracking** — the handler traces a sun ray at the current azimuth through the zone circle, calculates the effective closest point of the zone facing the sun, and checks if that effective distance is less than the base solar-tracking distance. If the zone is already in shadow from normal tracking, the handler passes through.

When multiple zones are active, the **closest zone to the window** (smallest effective distance) wins — that's the most restrictive one, needing the most blind deployed.

---

## Per-Zone Configuration

Up to 4 zones per instance:

| Variable | Default | Range | Description |
| -------- | ------- | ----- | ----------- |
| Enable Glare Zones | `False` | | Master toggle for the multi-zone feature. |
| Window Width | 100 cm | | Width of the window — used to check whether a sun ray geometrically reaches a zone. |
| Zone Name 1–4 | (empty) | | Friendly name (e.g. "Couch", "Desk"). |
| Zone X 1–4 | 0 | -500 to 500 cm | Horizontal offset from window centre. Positive = right when facing window from inside. |
| Zone Y 1–4 | 100 cm | 0 to 1000 cm | Distance into the room. Must be positive. |
| Zone Radius 1–4 | 30 cm | 10 to 200 cm | Size of the protected area. Larger = more blind deployed. |

---

## Troubleshooting: Zone Never Activates

If your glare zones are configured but never fire, work through these checks:

**1. Master toggle and zone switches**
Confirm "Enable Glare Zones" is on. Each zone also has its own enable/disable switch in HA — confirm the zone switches are `on`.

**2. Sun must be inside the FOV**
The handler only runs when the sun's azimuth is within your configured Left/Right FOV. If the sun is outside the FOV, the handler is skipped entirely. Check the `sun_in_fov` attribute on the cover's position sensor.

**3. Zone Y must be smaller than your blocking distance**
If your Zone Y value is *greater than* the cover's "distance to shaded area" (blocking distance), the zone is already in shadow from normal solar tracking and the glare handler passes through silently. For example: if your blocking distance is 200 cm and your Zone Y is 300 cm, the zone will never activate. Set Zone Y to a value less than your blocking distance.

**4. Check the time window**
The handler respects the configured start/end time window and sunrise/sunset offsets. Outside those windows, it's skipped.

**5. Use diagnostics to see exactly why it's skipping**
Download the diagnostics for the cover (HA → Settings → Devices & Services → Adaptive Cover Pro → Download Diagnostics) and look for `pipeline_trace` → `glare_zone`. The `describe_skip` field shows exactly which gate blocked it: `"outside time window"`, `"no active glare zones or sun not in FOV"`, `"zone already in shadow"`, etc.

The `active_zone_names` attribute on `sensor.{device}_cover_position` lists which zones are contributing. If it's empty when you expect zones to be active, start with the diagnostics trace.

---

## Behaviour Notes

- Requires the sun to be in the field of view and a valid direct-sun angle (`gamma`). Outside the time window or on a non-blind cover type, the handler is skipped.
- **v2.17.5 (#213):** fixed zone selection to pick the closest zone (most restrictive) rather than the farthest. If you configured zones before v2.17.5 and the blind looked "too open," re-check distances.
- **v2.18.0 (#231):** glare zones now take effect when climate mode is active and presence is detected. Climate's `GLARE_CONTROL` strategy now defers to the glare zone handler instead of short-circuiting to a solar position.
- **v2.19.0+ (beta):** zone coordinates changed from centimetres to metres. Divide your existing X/Y/Radius values by 100 when upgrading to beta.
- Diagnostic: the `active_zone_names` attribute on `sensor.{device}_cover_position` lists which zones are contributing, and the `reason` attribute names the winning zone and its effective distance.
