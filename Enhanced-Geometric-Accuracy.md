## Enhanced Geometric Accuracy

Adaptive Cover Pro includes sophisticated geometric calculations to ensure accurate sun blocking even at extreme sun angles. These improvements work automatically - no configuration required.

### Angle-Dependent Safety Margins

Safety margins automatically increase blind extension at extreme angles to compensate for geometric uncertainties:

- **Horizontal angles (gamma)**: Up to 20% increase when sun is at extreme side angles (>45° from direct front)
- **Low elevations**: Up to 15% increase when sun is near the horizon (<10° elevation)
- **High elevations**: Up to 10% increase when sun is nearly overhead (>75° elevation)
- **Combined extremes**: Margins multiply together (e.g., 85° gamma + 8° elevation ≈ 27% total increase)

Margins activate automatically, use smoothstep interpolation for smooth transitions, and are zero at normal angles (gamma < 45°, 10° < elevation < 75°). Check the "Calculated Position" diagnostic sensor's `position_explanation` attribute to see the full decision chain, or compare it to the actual cover position to see the effect of safety margins.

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
**Range:** 0.0 - 0.5 meters (0 - 50cm)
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

Window depth creates an additional horizontal offset at angled sun positions:

```
Outer wall surface
    |
    |<-- Window Depth -->|
    |                    Window glass
                         |
                         Sun at angle
```

At angled sun positions (gamma > 10°), the window depth effectively extends the glare zone, requiring the blind to extend further to block sunlight.

**Effect magnitude:**
- **Zero effect** at gamma < 10° (sun directly in front)
- **Minimal effect** at gamma 10-30° (1-3cm additional extension)
- **Moderate effect** at gamma 30-60° (3-8cm additional extension)
- **Significant effect** at gamma > 60° (8-15cm additional extension)

**Example:**
- Window depth: 0.10m (4 inches)
- Sun angle: gamma = 45° from window normal
- Additional blind extension: ≈7cm
- Result: Tighter sun blocking at angled positions

#### When to Use Window Depth

**Enable window depth (set > 0) if:**
- You notice sun "leaking" around the blind at extreme angles
- Your windows have deep reveals (thick walls, recessed frames)
- You want maximum precision for critical applications (art preservation, glare-sensitive workspaces)
- You're willing to measure window depth accurately

**Leave at default (0.0) if:**
- Your windows are flush-mounted or nearly flush
- Current sun blocking is satisfactory
- You prefer simpler configuration

#### Backward Compatibility

- **Existing installations:** Unaffected — window_depth defaults to 0.0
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

#### Window Depth Contribution

```python
if window_depth > 0 and |gamma| > 10°:
    depth_contribution = window_depth × sin(|gamma|)
    effective_distance = base_distance + depth_contribution
```

#### Regression Testing

All enhancements are verified to:
- Maintain <5% deviation from baseline at normal angles
- Never reduce protection (always ≥ baseline position)
- Produce no NaN, infinity, or numerical errors
- Provide smooth transitions across all angle ranges

#### Test Coverage

- Dedicated tests for geometric accuracy
- 1,795 total tests (all passing)
- High code coverage on calculation engine

### Diagnostic Sensors

Use the always-on diagnostic sensors to monitor enhanced geometric accuracy:

**Key sensors:**
- `Sun Position` — state is sun azimuth; attributes include `sun_elevation` and `gamma` (angle of sun relative to window normal). `gamma` is the key input to safety margins — values above 45° or below 10° elevation trigger increased extension.
- `Calculated Position` — raw geometric sun-tracking position before any overrides, climate adjustments, or limits; the `position_explanation` attribute on the **Cover Position** sensor shows the full decision chain after all adjustments
- `Control Status` — current automation status and why the cover is or isn't moving

Compare the `Calculated Position` sensor to the actual cover position to see the effect of safety margins.

### Troubleshooting

**Q: My blinds extend more than before at extreme angles**
A: This is expected behavior. Safety margins automatically increase extension at challenging angles to ensure effective sun blocking. Check the `position_explanation` attribute on the "Calculated Position" diagnostic sensor to see the full decision chain, or compare "Calculated Position" to actual cover position to confirm margins are active.

**Q: Should I enable window depth?**
A: Only if you notice sun leaking at extreme angles or have deep window reveals (>10cm). Most users don't need this.

**Q: Can I disable the safety margins?**
A: No, safety margins are automatic and cannot be disabled. They're essential for reliable sun blocking at extreme angles. However, margins are zero at normal angles (gamma < 45°, 10° < elevation < 75°).

**Q: How do I measure window depth accurately?**
A: Use a tape measure or ruler to measure from the outer wall surface (outside your home) to the inner edge of the window frame. If you're unsure, leave at the default (0.0) — the automatic safety margins work well without it.
