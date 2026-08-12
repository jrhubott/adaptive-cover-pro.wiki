## Enhanced Geometric Accuracy

Adaptive Cover Pro applies angle-dependent geometric calculations to ensure accurate sun blocking at extreme sun angles. These run automatically with no configuration required.

### Angle-Dependent Safety Margins

Safety margins automatically increase blind extension at extreme angles to compensate for geometric uncertainties:

- **Horizontal angles (gamma)**: Up to 20% increase when sun is at extreme side angles (>45° from direct front)
- **Low elevations**: Up to 15% increase when sun is near the horizon (<10° elevation)
- **High elevations**: Up to 10% increase when sun is nearly overhead (>75° elevation)
- **Combined extremes**: Margins multiply together (e.g., 85° gamma + 8° elevation ≈ 27% total increase)

Margins activate automatically, use smoothstep interpolation for smooth transitions, and are zero at normal angles (gamma < 45°, 10° < elevation < 75°). Check the "Solar Calculation" diagnostic sensor's `position_explanation` attribute to see the full decision chain, or compare it to the actual cover position to see the effect of safety margins.

#### Edge Case Handling

Automatic fallback positions for extreme conditions where standard calculations become unreliable:

| Condition | Behavior | Reason |
|-----------|----------|--------|
| Elevation < 2° | Full window coverage | Sun nearly horizontal, precise calculation unreliable |
| \|Gamma\| > 85° | Full window coverage | Sun perpendicular to window, standard formula unstable |
| Elevation > 88° | Simplified calculation | Sun nearly overhead, path length correction minimal |

### Optional Window Depth

For users who want maximum precision, the **Window Depth** parameter accounts for window reveals/frames creating additional shadow at angled sun positions.

#### Configuration

Located in the vertical blind configuration screen:

**Parameter:** Window Depth (Reveal)
**Range:** 0.0 - 5.0 meters
**Default:** 0.0 (disabled)
**Unit:** meters

**Typical values:**
- `0.0m` - Disabled (default)
- `0.05m` (2 inches) - Flush-mounted windows
- `0.10m` (4 inches) - Standard window frames
- `0.15m` (6 inches) - Deep reveals or thick walls

**How to measure:**
1. Stand outside your building
2. Measure from the outer wall surface to the inner edge of the window frame
3. Convert to meters (1 inch ≈ 0.025m, 1 foot ≈ 0.30m)

#### How It Works

The reveal soffit (the lintel) casts a shadow down the top of the glass:

```
Outer wall surface
    |
    |<-- Window Depth -->|
    |                    Window glass
    |___                 |
        \___             |
            \___         |   <-- lintel shadow, from the top down
                \___     |
                    \____|
                          Sun above
```

Window depth is a **full-open threshold, not a continuous offset**. The lintel shadow covers the same band at the top of the pane that the blind already covers from the top, so it can never justify a *partial* opening: it never protects glass the blind was not covering anyway. It can only ever push the blind to **fully open**, once the reveal shadow and the blind's own coverage together span the whole pane.

Mechanically, the calculation re-projects `effective_distance + window_depth`. If that drop reaches the window height, every ray is stopped either by the blind or by the reveal, so the cover opens fully. Below that threshold, window depth has **no effect on the position at all**.

**Effect magnitude:**
- **No effect** whenever the gate is not reached. The position is identical to `window_depth = 0`.
- **Jumps straight to 100% (fully open)** the moment the lintel shadow plus blind coverage span the pane.

There is no gradual middle. The transition is binary by design.

The gate is driven by `tan(elevation)`, so it fires **hardest near solar noon**, when the sun is high and the reveal casts its longest shadow down the glass. A deep reveal on a high-sun day can therefore hold the cover fully open through the middle of the day and then drop it as the sun falls.

> **Changed in 2026.8.0.** Before that release, window depth added a continuous `window_depth × sin(|gamma|)` term that only engaged at `|gamma| > 10°`, which made it a no-op at solar noon. That formula opened the shutter from the bottom and leaked sun past the configured distance, and it was replaced by the lintel gate in [#1169](https://github.com/jrhubott/adaptive-cover-pro/issues/1169). If you have a non-zero window depth, expect the **Solar Calculation** sensor to sit at 100% around midday where it previously traced a gradual ramp. That is the fix working, not a regression. Set Window Depth back to `0.0` if you prefer the cover to keep tracking through the middle of the day.

#### When to Use Window Depth

**Enable window depth (set > 0) if:**
- Your windows have deep reveals (thick walls, recessed frames) that visibly shade the glass when the sun is high
- You want the cover to open fully when the reveal is already doing the shading for you
- You're willing to measure window depth accurately

Because the gate is all-or-nothing, an over-stated depth will hold the cover open through the middle of the day. Measure it rather than estimating, and start at `0.0` if you are unsure.

**Leave at default (0.0) if:**
- Your windows are flush-mounted or nearly flush
- Current sun blocking is satisfactory
- You prefer simpler configuration

#### Backward Compatibility

- **Existing installations:** Unaffected; window_depth defaults to 0.0
- **Optional enhancement:** Set window_depth > 0 only if needed
- **No performance impact:** Adds minimal computational cost

### Technical Details

#### Safety Margin Formula

The integration calculates safety margins using smoothstep interpolation for smooth transitions:

```python
# Gamma margin (horizontal angles)
if gamma_abs > 45°:
    t = (gamma_abs - 45°) / 45°  # 0 at 45°, 1 at 90°
    smooth_t = t² × (3 - 2t)     # Smoothstep
    margin += 0.2 × smooth_t     # Up to 20%

# Elevation margins
if elevation < 10°:
    t = (10° - elevation) / 10°
    margin += 0.15 × t  # Up to 15%
elif elevation > 75°:
    t = (elevation - 75°) / 15°
    margin += 0.10 × t  # Up to 10%
```

#### Window Depth Contribution (lintel gate)

```python
if window_depth > 0:
    gated_height = project_drop(effective_distance + window_depth)
    if gated_height >= h_win:
        return h_win          # fully open: reveal shadow + blind span the pane
    # below the gate, window_depth does not affect the result at all
```

`project_drop` is the same projection the base calculation uses, so the identity
`gated_height == base_height + lintel_shadow` holds exactly with no separate trig.
Routing through it also means pitched glass (roof windows) gets the right answer
through its own override.

Note the asymmetry: this gate can only ever open the cover further, never close it.
`window_depth = 0` is bit-identical to having no gate at all.

#### Regression Testing

All enhancements are verified to:
- Maintain <5% deviation from baseline at normal angles
- Never reduce protection (always ≥ baseline position)
- Produce no NaN, infinity, or numerical errors
- Provide smooth transitions across all angle ranges

#### Test Coverage

- Dedicated tests for geometric accuracy
- Full test suite passing (run the suite for the current count)
- High code coverage on calculation engine

### Diagnostic Sensors

Use the always-on diagnostic sensors to monitor enhanced geometric accuracy:

**Key sensors:**
- `Sun Position`: state is sun azimuth; attributes include `sun_elevation` and `gamma` (angle of sun relative to window normal). `gamma` is the key input to safety margins; values above 45° or below 10° elevation trigger increased extension.
- `Solar Calculation`: raw geometric sun-tracking position before any overrides, climate adjustments, or limits; the `position_explanation` attribute on the **Cover Position** sensor shows the full decision chain after all adjustments
- `Control Status`: current automation status and why the cover is or isn't moving

Compare the `Solar Calculation` sensor to the actual cover position to see the effect of safety margins.

### Troubleshooting

**Q: My blinds extend more than before at extreme angles**
A: This is expected behavior. Safety margins automatically increase extension at challenging angles to ensure effective sun blocking. Check the `position_explanation` attribute on the "Solar Calculation" diagnostic sensor to see the full decision chain, or compare "Solar Calculation" to actual cover position to confirm margins are active.

**Q: Should I enable window depth?**
A: Only if you notice sun leaking at extreme angles or have deep window reveals (>10cm). Most users don't need this.

**Q: Can I disable the safety margins?**
A: No, safety margins are automatic and cannot be disabled. They're essential for reliable sun blocking at extreme angles. However, margins are zero at normal angles (gamma < 45°, 10° < elevation < 75°).

**Q: How do I measure window depth accurately?**
A: Use a tape measure or ruler to measure from the outer wall surface (outside your home) to the inner edge of the window frame. If you're unsure, leave at the default (0.0); the automatic safety margins work well without it.
