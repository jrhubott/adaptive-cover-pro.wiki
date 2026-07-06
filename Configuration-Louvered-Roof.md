## Louvered Roof

A cover type for a **bioclimatic pergola** or louvered roof ("Lamellendach") — rotating slats mounted in a **horizontal or gently pitched roof plane**, turning around a fixed horizontal axis. The integration optimizes the **slat angle** to cut off direct sun while keeping the roof as open as possible for diffuse light and ventilation, then drives that angle through `set_cover_tilt_position`.

Choose **Louvered roof** in the cover-type picker when you add or reconfigure an instance.

> A louvered roof is a **tilt-only** cover type. It commands a slat tilt percentage exactly like a [venetian tilt blind](Configuration-Tilt) — same slat geometry, same tilt modes, same position calibration — but the sun geometry behind that angle is computed against a **roof plane** instead of a vertical facade.

---

### Why not a venetian or a roof window?

The two halves of this problem already existed in the integration, but never combined:

- A **[venetian / tilt](Configuration-Tilt)** blind optimizes the slat cut-off angle, but assumes the slats hang in a **vertical window**. The profile angle is measured against a vertical facade and the "window azimuth" has no meaningful equivalent for a roof, so the computed angles come out physically wrong.
- A **[roof window](Configuration-Roof-Window)** gets the tilted-plane sun geometry right (`roof_pitch`, angle-of-incidence illumination), but it is a **position-only** cover — it models a shade sliding over pitched glass, with no slat-angle output.

The louvered-roof type is the cross-product: the venetian cut-off solver, driven by a profile angle taken against the roof plane and the slat-axis orientation.

---

### Geometry options

The louvered roof reuses the venetian **slat** settings and adds one roof setting on top of the usual field-of-view angles:

| Setting | Range | Default | Meaning |
| --- | --- | --- | --- |
| **Slat Depth** | 0.1–15 cm | 3 cm | Depth of one lamella, front to back. |
| **Slat Distance** | 0.1–15 cm | 2 cm | Center-to-center spacing between slats. |
| **Tilt Mode** | Mode1 / Mode2 | Mode2 (0–180°) | `Mode1` = 0–90° travel, `Mode2` = 0–180°. Match your drive's physical range. |
| **Maximum Tilt** | 0–100 | 100 | Upper clamp on the tilt percentage the integration will command. |
| **Minimum Tilt** | 0–100 | 0 | Lower clamp on the tilt percentage. |
| **Roof Pitch** | 0–90° | **0°** | The slope of the roof plane, **measured from horizontal**. `0°` is a flat pergola roof (slat angle driven purely by solar elevation, independent of sun direction). A pitched pergola sits a few degrees up; `90°` reduces exactly to a vertical [venetian](Configuration-Tilt) blind. |

> **The azimuth field is the slat-plane facing direction.** The standard **Azimuth** on the sun-tracking screen is reused as the compass direction the slats "tilt toward" (perpendicular to the horizontal rotation axis). On a flat roof (pitch `0°`) it has little effect because a flat roof is lit from every direction; on a pitched roof it orients the plane the way the roof window's azimuth does. The **field-of-view** angles behave as usual and can restrict tracking to a slice of the sky.

The slat measurement diagram and calibration are identical to the [Tilt](Configuration-Tilt) page — measure one slat front-to-back for depth and center-to-center for spacing.

---

### How the slat-angle model works

The cut-off geometry is a 2-D cross-section taken in the plane **perpendicular to the rotation axis**: given slats of depth `d` spaced `s`, find the tilt that just blocks a ray arriving at profile angle `β`. That solver is orientation-agnostic — only `β` changes between a vertical venetian and a roof plane. The louvered-roof type takes `β` against the roof plane (using the same slope trigonometry as the roof window) and feeds it into the shared cut-off solver.

Two limits anchor the model and are verified in the test suite:

- **Flat roof (`0°`), sun due-azimuth** → the cut-off is a pure **solar-elevation** function: `|β| = 90° − elevation`. Overhead midday sun closes the slats flat; low morning/evening sun opens them. This is the *complement* of the vertical case — the profile is measured against the horizontal plane, not a vertical facade.
- **Vertical (`90°`)** → the model reduces to the venetian/tilt engine **bit-for-bit**, so a louvered roof set vertical and a real venetian blind compute the same slat angle.

**Illumination gate.** Because a flat roof is lit from any azimuth once the sun clears the horizon, the vertical field-of-view hemisphere test would be wrong. The louvered-roof type uses the same **angle-of-incidence** test as the roof window: direct sun is only considered when it strikes the working face of the roof plane. At pitch `0°` that reduces to "the sun is above the horizon," independent of direction; on a pitched roof it behaves like the roof-window gate.

---

### What it supports

| Capability | Louvered roof |
| --- | --- |
| Slat **tilt** optimization | ✅ |
| Tilt modes (0–90° / 0–180°) | ✅ |
| Min / max tilt clamps + position calibration | ✅ |
| Return to default when disabled | ✅ |
| Roof pitch (horizontal → pitched) | ✅ |
| Position (open/close) tracking | ❌ — tilt-only |
| [Glare zones](Configuration-Glare-Zones) | ❌ |

A louvered roof requires a cover that advertises `set_cover_tilt_position`; if none of the bound covers support it the integration warns during setup. The full decision pipeline — [weather safety](Configuration-Weather-Safety), [manual override](Configuration-Automation), [motion](Configuration-Automation), [climate](Configuration-Climate), [custom positions](Configuration-Custom-Position), and defaults — applies unchanged, since the slat angle flows through the standard tilt axis.

---

### Tips

- **Start flat.** For a standard bioclimatic pergola with a level roof, leave **Roof Pitch** at `0°`. You only need to change it if the whole roof plane is tilted.
- **Set the tilt mode to match the drive.** Many pergola motors travel a full 0–180° (`Mode2`); a drive that only rotates a quarter turn is `Mode1` (0–90°). The wrong mode maps angles to the wrong percentage.
- **Slat depth and spacing matter most for the cut-off point.** They set how far the slats must close before a ray is fully blocked — measure them rather than guessing.
- **Encoder feedback helps verify.** If your controller reports `current_tilt_position` reliably, you can compare the commanded slat angle in the [diagnostic trace](Diagnostic-Sensors) against the physical angle to confirm the geometry for your latitude.

---

### Related

- [Cover Types](Cover-Types) — the full cover-type comparison
- [Tilt](Configuration-Tilt) — the shared slat geometry and tilt-mode calibration
- [Roof / Skylight Window](Configuration-Roof-Window) — the tilted-plane sun geometry this type reuses
- [Sun Tracking](Configuration-Sun-Tracking) — azimuth, field-of-view, and elevation limits
- [Diagnostic Sensors](Diagnostic-Sensors) — the `solar_calculation` trace exposes the roof-plane and slat-angle intermediates
