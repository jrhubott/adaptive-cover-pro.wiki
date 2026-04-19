## Common

![Field of View and Blind Spot diagram](https://raw.githubusercontent.com/jrhubott/adaptive-cover-pro/main/images/diagram_fov.svg)

| Variables                     | Default | Range | Description                                                                                              |
| ----------------------------- | ------- | ----- | -------------------------------------------------------------------------------------------------------- |
| Entities                      | []      |       | Denotes entities controllable by the integration                                                         |
| Window Azimuth                | 180     | 0-359 | The compass direction of the window, discoverable via [Open Street Map Compass](https://osmcompass.com/) |
| Default Position              | 60      | 0-100 | Initial position of the cover in the absence of sunlight glare detection                                 |
| Minimal Position              | 100     | 0-99  | Minimal opening position for the cover, suitable for partially closing certain cover types               |
| Maximum Position              | 100     | 1-100 | Maximum opening position for the cover, suitable for partially opening certain cover types               |
| Field of view Left            | 90      | 0-180 | Unobstructed viewing angle from window center to the left, in degrees                                    |
| Field of view Right           | 90      | 0-180 | Unobstructed viewing angle from window center to the right, in degrees                                   |
| Minimal Elevation             | None    | 0-90  | Minimal elevation degree of the sun to be considered                                                     |
| Maximum Elevation             | None    | 1-90  | Maximum elevation degree of the sun to be considered                                                     |
| Default position after Sunset | 0       | 0-100 | Cover's default position from sunset to sunrise                                                          |
| Offset Sunset time            | 0       |       | Additional minutes before/after sunset                                                                   |
| Offset Sunrise time           | 0       |       | Additional minutes before/after sunrise                                                                  |
| Inverse State                 | False   |       | Calculates inverse state for covers fully closed at 100%                                                 |

#### How to Measure Field of View

Field of View (FOV) defines the horizontal angular range where the integration actively tracks the sun. Outside this range the sun is treated as "not in front of the window" and the cover returns to the default position.

**Measurement steps:**
1. Stand at the centre of the window, inside your room, looking straight out (perpendicular to the wall — this is the azimuth direction).
2. Look left: find the furthest point where direct sunlight can enter through the window without being blocked by a wall, pillar, overhang, or neighbouring building. Estimate the angle between straight-ahead and that point. That is **FOV Left**.
3. Repeat looking right for **FOV Right**.
4. A smartphone protractor app (or a simple protractor held flat) makes this easier to measure accurately.

**Recommended values by situation:**

| Situation | FOV Left / Right |
|-----------|-----------------|
| Standard window, no obstructions | 45° each side |
| Wide window or sliding glass door | 60–75° each side |
| Narrow window or recessed into a thick wall | 30° each side |
| Protecting furniture or artwork from any direct sun | Measure actual unobstructed angle (see below) |

**Protecting fragile furniture or artwork:** The default 90° per side (180° total) is intentionally wide to work for most installations. However, if your goal is to prevent *any* direct sunlight from reaching a specific area, use the *actual* unobstructed angle your window allows — not the default. Measure from the window centre to the edge of whichever wall, column, or frame first blocks direct sun on each side. A tighter FOV means the blind engages as soon as direct sun could enter, and stays in the default (typically more closed) position at all other times.

**Example:** A south-facing window set into a 60 cm thick wall may only allow direct sun within ±40° of perpendicular. Setting FOV Left and FOV Right to 40° each ensures the blind is always active during those hours, rather than the wider 90° default which would leave gaps.

#### Position Limits: Min and Max Position

The Minimum Position and Maximum Position settings create boundaries for automatic cover control. Each limit has an associated toggle — **Apply min/max only during sun tracking** — that controls **which handlers** the limit clamps.

**Toggle OFF (default, recommended)** — the limit applies to **all handler outputs**: solar tracking, climate mode, cloud suppression, motion timeout, custom positions, the default state, everything. The cover never goes below the configured minimum or above the maximum.

**Toggle ON (advanced)** — the limit applies **only to the solar handler** (priority 40). Climate mode, cloud suppression, motion timeout, custom positions, and the default state see the full 0–100% range. This was clarified in v2.17.5 (#105) — previously the limit was inconsistently applied to cloud and climate outputs as well.

> **⚠️ Footgun:** With the toggle ON, cloud suppression, climate strategies (winter open to 100%, summer close to 0%), or a custom-position slot can move the cover outside the configured min/max range. If you configured a minimum position to keep covers partially open for privacy, that guarantee only holds during active sun tracking.

> **Note:** The configured **sunset position** is always exempt from min/max limits regardless of the toggle — it is sent as-is so covers can fully close (or open) at night even if a minimum is set.

**Common use cases** (with the toggle OFF):
- **Minimum Position** (e.g., 20%): Prevents cover from fully closing, maintains some natural light, protects from jamming at bottom
- **Maximum Position** (e.g., 80%): Prevents cover from fully opening, maintains some privacy/shade, protects from jamming at top

#### Position Interpolation (Range Adjustment)

Position Interpolation allows you to adjust how calculated positions (0-100%) map to actual cover positions sent to your devices. This is useful for covers with non-standard behavior or limited operating ranges.

**When to use:**
- Covers that don't respond across the full 0-100% range
- Covers that need inverted operation (alternative to `inverse_state`)
- Covers requiring non-linear position mapping

**Simple Mode** (Start/End values):

Configure two values to linearly map the 0-100% calculated range to a custom output range.

| Use Case | Configuration | Result |
|----------|---------------|--------|
| **Limited Range Cover** | Start: 10%, End: 90% | 0% calculated → 10% sent<br>100% calculated → 90% sent<br>50% calculated → 50% sent |
| **Inverted Operation** | Start: 100%, End: 0% | 0% calculated → 100% sent<br>100% calculated → 0% sent<br>50% calculated → 50% sent |
| **Offset Range** | Start: 20%, End: 80% | 0% calculated → 20% sent<br>100% calculated → 80% sent<br>50% calculated → 50% sent |

**Advanced Mode** (Point Lists):

For non-linear mappings, define custom control points. Useful for covers with aggressive closing behavior or custom position curves.

**Example - Aggressive Closing:**
```
Normal List:     [0, 25, 50, 75, 100]
Interpolated List: [0, 15, 35, 60, 100]
```

This mapping causes the cover to close more aggressively:
- 0% calc → 0% sent (no change)
- 25% calc → 15% sent (closes more)
- 50% calc → 35% sent (closes more)
- 75% calc → 60% sent (closes more)
- 100% calc → 100% sent (no change)

**Example - Inverted with Custom Curve:**
```
Normal List:     [0, 25, 50, 75, 100]
Interpolated List: [100, 75, 50, 25, 0]
```

**Important Notes:**
- Interpolation is applied **AFTER** position calculation and **BEFORE** sending to cover
- Works with both position-capable and open/close-only covers
- Cannot be used together with `inverse_state` (choose one or the other)
- List mode requires at least 2 points, values must be sorted ascending in Normal List
