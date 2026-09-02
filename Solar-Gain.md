## Estimated Solar Gain

> **Availability:** v2026.9.0+.

The **Estimated Solar Gain** sensor reports roughly how many watts of solar energy are entering the room through the window right now, at the cover's current commanded position:

```
gain (W) ≈ glazed area (m²) × plane-of-array irradiance (W/m²) × effective transmittance (g)
```

It is **an estimate, not a measurement** — read it as ±30% or worse. It comes from published glazing and shading-fabric bands and a standard textbook irradiance model, not from anything measured about your actual hardware. Nothing about how a cover moves changes because of this feature; it's purely informational, feeding `sensor.{device}_solar_gain` and the diagnostics download.

The state is whole watts. `0 W` is a real, asserted value (the sun delivers nothing right now); `unknown` means one of the inputs below is missing, and the sensor's attributes say which one.

### Turning it on

The sensor only exists once you've configured an **irradiance sensor**. Without one there is no credible watt figure, so rather than ship a permanently-`unknown` entity, ACP doesn't create `sensor.{device}_solar_gain` at all.

1. Open the cover's options and go to **☁️ Weather, Light & Cloud**.
2. Set **Irradiance sensor (optional)** to a sensor reporting solar irradiance (this is the same sensor cloud suppression can optionally use — you don't need cloud suppression turned on for the gain sensor to work).
3. Set **Irradiance measurement plane** to match how that sensor is mounted (see [How the irradiance reading is used](Solar-Gain#how-the-irradiance-reading-is-used) below). Defaults to **Global horizontal**.

That's the whole requirement. The sensor now reports a gain figure using a fixed bare-glazing g of 0.70 even if you go no further — see the note on **Glazing solar transmittance** below, which only takes effect once you also turn on the toggle in the next section.

### Describing the cover's solar properties (optional)

By default the gain estimate treats the window as bare glass — it has no idea whether the cover is light-filtering sheer or a blackout blind. Turning on **Describe solar properties (estimate)** (`solar_properties_enabled`, on **📐 Cover Geometry**, **off by default**) tells ACP how much solar heat the glazing-plus-cover assembly blocks, and the gain estimate then blends toward that figure as the cover extends over the glass.

| Option | Default | Description |
| --- | --- | --- |
| **Describe solar properties (estimate)** | Off | Master toggle for this section. Off is purely informational absence — the gain sensor still works, just against bare glazing. |
| **Cover mounting side** | External | **External** — cover hangs outside the glazing, so absorbed heat re-radiates outdoors; typically 2–3× more effective at rejecting solar heat. **Internal** — cover hangs inside the room, so sunlight has already crossed the glass and most of what the fabric absorbs stays indoors. |
| **Cover shade** | Medium | **Light** (reflective, pale fabric), **Medium**, or **Dark** (absorbent, deep-toned fabric). Combined with mounting side to look up an estimated transmittance. Ignored once you set a Total solar transmittance below. |
| **Total solar transmittance (g), closed** | *(unset)* | Optional direct override (0.0–1.0) if your fabric or blind datasheet quotes a g-value for the fully-closed assembly. Leave empty to use the side/shade estimate. `0.0` is a real, valid entry (fully opaque to solar energy), not "unset" — clear the field to fall back to the estimate instead. |
| **Glazing solar transmittance (g), uncovered** | 0.70 | The bare glass alone, cover fully out of the way (0.0–1.0). 0.70 is typical of common double glazing; single glazing is nearer 0.85, modern triple or solar-control glass nearer 0.35–0.50. **Only takes effect while the toggle above is on.** With the toggle off, the gain sensor always uses the fixed 0.70 default here — not whatever you've typed into this field — since the whole solar-property description is switched out of the calculation. |

When the toggle is on, ACP blends the fully-covered g-value and the bare-glazing g-value by how much of the glass the cover currently covers, using the pipeline's **target** position (not the raw device readback) — so an inverse-state install reports the same gain as an uncalibrated one sitting at the same physical position. Cover types whose primary axis is a rotation rather than an area coverage (the slats tilt but never retract off the glass) have no such fraction to blend, and the fully-covered g-value applies regardless of position.

**Total solar transmittance (g), closed** left blank falls back to this preset table, interpolated from the normative EN ISO 52022 / EN 13363 bands:

| | Light | Medium | Dark |
| --- | --- | --- | --- |
| **External** | 0.12 | 0.18 | 0.22 |
| **Internal** | 0.45 | 0.50 | 0.55 |

These are estimates from published bands, never a measurement of your actual fabric — enter a **Total solar transmittance** above if your blind or fabric datasheet gives you a real number.

### Glazed area

Glass area comes from the cover type's own window-height-and-width geometry, so it's derived automatically for cover types that record both: [Vertical](Configuration-Vertical), [Venetian](Venetian-Blinds), [Roof/Skylight Window](Configuration-Roof-Window), [Dual Panel](Configuration-Dual-Panel), and [Day/Night Shade](Configuration-Day-Night-Shade).

Cover types whose schema has no window width — [Horizontal](Configuration-Horizontal) and [Oscillating](Configuration-Oscillating-Awning) awnings, [Tilt](Configuration-Tilt)-only blinds, [Sliding Curtain](Configuration-Sliding-Curtain), and [Louvered Roof](Configuration-Louvered-Roof) — have nothing to derive an area from. On those, the gain sensor reports `unknown` with `glass_area_unknown` **unless** you fill in **Glazed area (optional)** (`glass_area`, also on **📐 Cover Geometry**, 0.1–50 m²) by hand.

The same field also works as a manual override on cover types that *do* derive an area automatically: the rough opening from height × width overstates the actual glass, since a frame typically eats 10–25% of it. Enter a measured glass area there if you want a closer figure; leave it blank to use the derived value.

### How the irradiance reading is used

Almost every irradiance sensor is a pyranometer lying flat, facing straight up — it measures **global horizontal irradiance**, not what a tilted (usually vertical) window actually receives. **Irradiance measurement plane** tells ACP which case you're in:

- **Global horizontal** (default) — the sensor lies flat. ACP decomposes the horizontal reading into its beam and diffuse parts via the Erbs (1982) correlation, then projects both onto the window's own plane with an isotropic sky-dome transposition (Liu & Jordan), adding a ground-reflected term. The recovered beam component is clamped to the extraterrestrial beam at the top of the atmosphere, so a mis-scaled or mis-mounted sensor can't produce a physically impossible number that would otherwise multiply straight into the estimate.
- **Window plane** — the sensor is mounted on or beside the glass, already facing the way the window does. Its reading is plane-of-array irradiance already, and is used as-is with no transposition and no beam/diffuse split.

Below a sun elevation of 3°, the horizontal-to-plane transposition's math becomes numerically unstable (it involves dividing by the sine of the elevation), so ACP reports a hard `0 W` there instead of a large, meaningless number — the true gain at that elevation is negligible anyway. This guard only applies to the **Global horizontal** transposition; a **Window plane** sensor's low-angle reading is reported as-is, since there's no unstable division to guard against.

### The W/m² requirement

The estimated solar gain sensor requires the irradiance entity to report **W/m²**.

Home Assistant's `irradiance` device class also permits **BTU/(h·ft²)** — what HA shows when the entity's device (or your system) reports in imperial units. 1 BTU/(h·ft²) ≈ 3.15 W/m², so silently treating a BTU reading as W/m² would under-report gain by roughly a factor of three. ACP **refuses the reading rather than convert it**: when the irradiance entity reports anything other than W/m², the sensor reports `unknown`, its `unknown_reason` attribute reads `unsupported_irradiance_unit`, and its `irradiance_unit` attribute echoes back exactly what the entity reported so you can see the mismatch.

The first time this happens (and again if the entity or the mismatched unit changes), the integration also logs a warning naming the entity:

```
Irradiance entity sensor.xxx reports unit 'BTU/(h⋅ft²)' instead of W/m² — the
estimated solar gain sensor cannot use this reading and is reporting unknown.
Fix the entity's unit_of_measurement, or point the irradiance sensor option
at one that reports W/m², to restore it.
```

If you see this: either your irradiance sensor's device is configured for imperial units and needs to report W/m² instead, or you're on an HA imperial unit system and the entity itself is following that system. Point **Irradiance sensor (optional)** at a different entity that reports W/m², or fix the source entity's `unit_of_measurement`, and the gain sensor picks it back up on the next cycle — no restart needed.

### Reading the attributes

Every input to the calculation, and where it came from, rides in the sensor's attributes — the state alone is not meant to be trusted blind:

| Attribute | Meaning |
| --- | --- |
| `poa_w_m2` | Plane-of-array irradiance actually used — the transposed value in **Global horizontal** mode, or the raw reading passed through in **Window plane** mode. |
| `dni_w_m2` | Recovered beam (direct-normal) irradiance from the Erbs decomposition. `None` in **Window plane** mode, where no decomposition runs. |
| `dhi_w_m2` | Recovered diffuse-horizontal irradiance from the same decomposition. `None` in **Window plane** mode. |
| `clearness_index` | The Erbs correlation's `kt` (0–1): how much of the extraterrestrial beam actually reached the ground. `None` in **Window plane** mode. |
| `ghi_w_m2` | The raw irradiance reading, echoed back. `None` when the unit was refused (see above) or there's nothing to read. |
| `area_m2` | The glazed area used in the calculation. |
| `area_source` | `configured` (your **Glazed area** override), `derived` (height × width from the cover's own geometry), or `unknown` (neither is available — `area_m2` is `None` and the gain is `unknown`). |
| `effective_g` | The blended solar transmittance actually used (0–1). |
| `effective_g_source` | `direct` (your **Total solar transmittance** override), `preset` (the side/shade table), or `default` (solar properties are off — bare-glazing g stands in). |
| `cos_aoi` | Cosine of the angle of incidence between the sun and the window's own normal — the beam term's directional factor. |
| `plane_tilt_deg` | Tilt of the window plane from horizontal: 0° for a flat skylight, 90° for a vertical window. |
| `irradiance_plane` | Echoes the **Irradiance measurement plane** setting: `horizontal` or `window_plane`. |
| `model` | `isotropic_erbs` (the transposition ran) or `passthrough` (window-plane sensor, no transposition). |
| `unknown_reason` | Populated exactly when the state is `unknown`: `no_irradiance`, `glass_area_unknown`, `effective_g_unknown`, or `unsupported_irradiance_unit`. |
| `model_note` | `sun_too_low` when the transposition ran but sun elevation was under 3° and the gain was forced to a real `0 W`. Otherwise absent. |
| `position_pct` | The pipeline's **target** position at the moment of calculation — not necessarily where the cover physically is right now. |
| `position_source` | Always `target`, labelling the field above so a future change can't silently mean something different. |
| `shaded_fraction` | The share of the glass the cover covers at `position_pct` (0–1), or `None` for a cover type whose primary axis has no area-coverage concept. |
| `irradiance_unit` | The raw unit the irradiance entity currently reports, echoed even when it's the expected W/m² — the full audit trail, not just the rejection case. |

### Related pages

- [Diagnostic Sensors](Diagnostic-Sensors) for the rest of ACP's diagnostic sensors
- [Climate](Configuration-Climate) for the Irradiance sensor field shared with cloud suppression
- [Debug & Diagnostics](Configuration-Debug-Diagnostics) for the full diagnostics download, which carries the same `solar_gain` block
