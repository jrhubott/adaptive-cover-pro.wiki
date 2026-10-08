## Tilt

![Venetian slat measurement diagram](https://raw.githubusercontent.com/jrhubott/adaptive-cover-pro/main/images/diagram_tilt.svg)

> **One tilt seam for every tilt-capable type.** Since v2026.8.0 these settings are configured and controlled identically wherever a tilt axis exists — tilt-only covers, [venetian blinds](Venetian-Blinds), and the [louvered roof](Configuration-Louvered-Roof). The geometry labels are localized, and `set_tilt` / `set_axes` reach the axis the same way on each. Where a type differs, it is called out below.

| Variables | Default | Range | Description |
| --------- | ------- | ----- | ----------- |
| Slat Depth | 3 cm | 0.1–15 cm | Width of each slat, measured front to back. Shown in your Home Assistant unit system. Mini blinds ≈ 2.5 cm / 1 in, standard ≈ 5 cm / 2 in, wide slats ≈ 6.5–7.5 cm / 2.5–3 in. |
| Slat Spacing | 2 cm | 0.1–15 cm | Vertical distance between slat centres. Measure middle-of-slat to middle-of-slat. Usually slightly more than the slat depth so the slats overlap when closed. |
| Tilt Mode | Bi-directional | | How the tilt percentage maps to slat angle. See [Tilt modes](Configuration-Tilt#tilt-modes) below. |
| Tilt Angle at 0% | 0° | 0–180 | *Specify angles mode only.* Raw slat angle when the cover reports 0% tilt. |
| Tilt Angle at 100% | 180° | 0–180 | *Specify angles mode only.* Raw slat angle when the cover reports 100% tilt. |
| Tilt Percentage at Horizontal | 0 | 0–100 | *Specify angles mode only.* Optional third calibration point: the tilt percentage the cover reports when the slats are exactly horizontal (90°). `0` disables it and reproduces the two-point map exactly. Set it when the slats reach horizontal somewhere other than the midpoint of their travel — the map then uses two straight segments meeting at this point instead of one straight line end to end. Requires the 0% and 100% angles to sit on opposite sides of 90°. |
| Maximum Slat Tilt | 100 | 0–100 | Cap on the commanded tilt percentage. Lower it when fully-open slats reflect direct sun into the room — e.g. 70 if you get glare at peak sun angles. |
| Minimum Slat Tilt | 0 | 0–100 | Floor on the commanded tilt percentage. Raise it for blinds that go fully dark at 0% — e.g. 10 to always let some light through. |
| Apply maximum tilt only during sun tracking | Off | | When off, the cap applies to every computed tilt, including the parked tilt a venetian uses when the sun is outside the acceptance angle. When on, it applies only while the sun is actively tracked. Sunset tilt and custom-position tilts are never affected either way. |
| Apply minimum tilt only during sun tracking | Off | | The same distinction for the floor. |
| Tilt Output Transform | Clamp | | How the solar tilt demand is fitted into the Minimum–Maximum band. See [Clamp vs. Proportional](Configuration-Tilt#clamp-vs-proportional) below. |
| Tilt Safety Margin | 0.0 | 0.0–1.0 | Closes the slats slightly further than the exact grazing angle so a sliver of direct sun doesn't leak past at extreme angles. `0.0` is a no-op. See [Tilt safety margin](Venetian-Blinds#tilt-safety-margin). |
| Minimum Reflected Sun Angle | 0 | 0–90° | Keeps sun that bounces off the upper face of the slats out of the room. When the sun is high, the glare-blocking slat angle tilts the outer edge up and the slats act as a mirror aimed at the room, most noticeable with floor-to-ceiling glass. This sets the lowest angle above horizontal the reflected beam may leave at: the slats are tilted back toward (or past) horizontal just far enough to reach it, and never opened beyond the direct-sun cut-off. `0` disables it. Not offered on the [louvered roof](Configuration-Louvered-Roof). Minimum Slat Tilt is applied afterwards and can re-open the slats past this cap, so keep that floor low or the reflection comes back. See [Minimum Reflected Sun Angle](Configuration-Tilt#minimum-reflected-sun-angle) below. |
| Inverse Tilt | Off | | Enable when your hardware sends tilt `0` for slats-open and `100` for slats-closed. Affects the tilt axis only — the position axis has its own **Inverse State** setting. Common on KNX and some Somfy wiring. |

> Tilt-only and louvered-roof covers have no separate parked tilt, so the two *sun tracking only* toggles above make no difference on those types.

### Tilt modes

**Single direction** (`0% = closed / 100% = open`) — the slats rotate one way only, through roughly 90°.

**Bi-directional** (`0% = closed / 50% = open / 100% = closed`) — the default. The slats pass through horizontal at 50% and close again in the other direction, covering roughly 180°.

**Specify angles** — *added in v2026.8.0.* For calibrated slats whose travel matches neither preset. Set the raw slat angle at 0% and at 100% tilt directly, and the integration interpolates between them. Angles are absolute: `0°` = closed downward, `90°` = horizontal, `180°` = closed upward.

Reach for Specify angles when the presets misreport where horizontal actually falls — a blind whose slats run from 20° to 160° rather than a clean 0–180 will sit noticeably off the grazing angle under either preset, because both assume the endpoints. Entering the real endpoints fixes the mapping for the whole range at once.

By default those two endpoints interpolate as a single straight line, so 50% tilt always lands exactly halfway between the 0% and 100% angles. That's wrong for hardware whose slats pass horizontal somewhere other than the midpoint of their travel. **Tilt Percentage at Horizontal** (added in v2026.9.0) names the actuator percentage where the slats are actually horizontal, turning the map into two straight segments hinged at that point instead of one. Leave it at `0` — the disabled sentinel — and nothing changes: it reproduces the original two-point behaviour exactly, so existing configs are unaffected. Set it, for example, when your slats close downward at 0°, pass horizontal at 45% rather than 50%, and close upward at 130°; the 0% and 100% angles must sit on opposite sides of 90° for the mid-point to take effect.

### Minimum Reflected Sun Angle

*Added in v2026.10.0.* Blocking direct sun is not always the end of the glare problem. When the sun is high, the angle that just blocks the beam leaves the slats tilted with their outer edge up, and their upper face reflects the beam into the room. Direct sun is still blocked, but on a large south-facing facade with floor-to-ceiling glass the reflection can be a glare source of its own.

**Minimum Reflected Sun Angle** sets the lowest angle above horizontal the reflected beam may leave at, in degrees. The slats are tilted back toward (or past) horizontal just far enough to reach it, and are never opened beyond the direct-sun cut-off. The default `0` disables the setting and leaves the output unchanged.

To pick a value, take the nearest place someone sits or stands and divide eye height above the sill by distance from the glass: 1.2 m at 2 m is about 31°, 1.7 m at 1 m is about 60°. Start around 30° and raise it if reflections still reach eye level.

> **Minimum Slat Tilt can undo it.** Minimum Slat Tilt is applied after this angle and can re-open the slats past the cap. Keep that floor low, or the reflection returns.

It is offered on tilt-only and venetian covers, in the same Geometry step as the other slat settings. The louvered roof does not get it.

### Clamp vs. Proportional

*Added in v2026.8.0.* Narrowing the Minimum/Maximum Slat Tilt band raises the question of what to do with a solar demand that falls outside it, and the **Tilt Output Transform** setting answers it two ways.

**Clamp** (the default, and the pre-2026.8 behaviour) flat-caps the value at the band edge. Every demand above the maximum lands on the maximum, so the slats stop responding to the sun once the cap is reached.

**Proportional** linearly rescales the full 0–100% solar demand into the band instead, so the slats keep tracking the sun across the whole range, just over a smaller arc.

With Minimum 0% and Maximum 40%, a calculated 50% becomes **20%** under Proportional and **40%** under Clamp. The practical difference shows up across an afternoon: under Clamp a blind capped at 40% sits at exactly 40% for hours and then starts moving again; under Proportional it moves continuously the whole time.

> Proportional needs Maximum Slat Tilt to be greater than Minimum Slat Tilt. With the two equal there is no band to scale into, and the setting has nothing to do.
