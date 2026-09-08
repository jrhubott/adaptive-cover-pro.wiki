## Position & Thresholds

### Position Targets

| Variable | Default | Range | Description |
| -------- | ------- | ----- | ----------- |
| Default Position | 100, or 0 for awnings | 0–100 | Cover position when sun is not in front of the window. A new instance starts with the cover out of the way: 100 for blinds, tilts, venetians and the rest; 0 for awnings, where 0 means retracted. |
| Sunset Position | _none_ | 0–100 | Cover position from sunset to sunrise. Clear the slider to fall back to the Default Position. |
| End-of-Window Position | _none_ | 0–100 | Cover position to set when the operational **end time** is reached, regardless of astronomical sunset. Clear the slider to disable. *Added in v2.29.0 — see [End-of-window position](Configuration-Position#end-of-window-position) below.* |
| Use My Preset at Sunset | False | | Send the Somfy My position command instead of the Sunset Position value |
| My Position Value | None | 1–99 | Somfy My preset position (%). Used by the sunset toggle and by any Custom Position slot with "Use My Preset" enabled. See [My Position Support](My-Position-Support-Somfy-RTS). |
| Offset Sunset Time | 0 | -120–120 | Additional minutes before (negative) or after (positive) sunset |
| Offset Sunrise Time | 0 | -120–120 | Additional minutes before (negative) or after (positive) sunrise. By default the [Start Time](Configuration-Automation) still wins when it is earlier than sunrise; enable **Wait for sunrise before starting** below to begin at whichever is later. |
| Sunset Time Entity | _none_ | sensor / input_datetime | Optional entity whose state is a datetime. When set, replaces the astral-computed sunset as the window boundary. See [Elevation-defined sunset/sunrise](Configuration-Position#elevation-defined-sunsetsunrise-custom-entity-source) below. |
| Sunrise Time Entity | _none_ | sensor / input_datetime | Optional entity whose state is a datetime. When set, replaces the astral-computed sunrise as the morning boundary of the sunset position. It does not delay the Start Time unless **Wait for sunrise before starting** below is enabled. See [Elevation-defined sunset/sunrise](Configuration-Position#elevation-defined-sunsetsunrise-custom-entity-source) below. |
| Wait for sunrise before starting | False | | *Added in v2026.9.1.* Off (default): automatic control starts at the [Start Time](Configuration-Automation) even when that is earlier than sunrise, so the sunset position ends right at the Start Time — the Sunrise Time Entity and Sunrise Offset play no part in that boundary. On: the day starts at whichever is later, the Start Time or resolved sunrise (Sunrise Time Entity if set, plus Sunrise Offset) — until then the cover holds the sunset position and climate mode stays off. No effect when the Start Time is blank (a blank start already waits for sunrise) or already later than sunrise. Off by default, so no existing install changes behaviour on upgrade. |
| Inverse State | False | | Inverts position logic: 0% = fully open, 100% = fully closed. Use for covers that report position backwards. Cannot be combined with Position Calibration. If the *card* still displays the cover inverted, see [Dashboard Cards](Dashboard-Cards#card-shows-the-cover-inverted-open-vs-closed-swapped). |
| Open/Close Threshold | 50 | 1–99 | For covers that only support open/close (no position control): positions below this value send a "close" command; at or above send "open". |
| Enable Position Calibration | False | | Enables the Position Calibration step for non-linear or range-limited covers. See [Position Calibration](Configuration-Position#position-calibration-range-adjustment) below. |

### Elevation-defined sunset/sunrise (custom entity source)

By default, the sunset/sunrise window is driven by astronomical sunset/sunrise from Home Assistant's sun integration, plus the optional fixed `Offset Sunset Time` / `Offset Sunrise Time` minute offsets. Those offsets are season-invariant: a +30-minute offset is 30 minutes after astronomical sunset whether it's June or December.

If you want the window to track an **elevation-defined** sunset/sunrise (for example, "sunset at -4° elevation" — true dusk after civil twilight) so it adapts naturally across seasons, point the **Sunset Time Entity** and/or **Sunrise Time Entity** fields at a sensor or `input_datetime` whose state is an ISO-8601 datetime.

The [Sun2 integration](https://github.com/pnbruckner/ha-sun2) is the typical source — it exposes per-elevation sunset/sunrise datetime sensors out of the box.

**How it interacts with the existing options:**

- When the entity is set and its state parses as a datetime, that value **replaces** the astral sunset/sunrise inside the position calculation.
- `Offset Sunset Time` / `Offset Sunrise Time` are **additive on top** of the entity-provided value. Use them to fine-tune (e.g., entity says 21:14, offset +15 → window boundary at 21:29).
- If the entity is unavailable, unknown, or its state can't be parsed as a datetime, the integration silently falls back to astral — so removing the entity from your system or having it temporarily unavailable doesn't break automation.
- Either field can be set independently — you can override sunset only, sunrise only, or both.

**Example — Sun2 civil dusk:**

1. In the Sun2 integration, add a sun sensor at elevation `-4°` (civil dusk) and `-4°` again on the rising side (or `0°` for actual sunrise — whatever fits your room).
2. Sun2 creates `sensor.sun_next_setting_at_minus_4` and `sensor.sun_next_rising_at_minus_4` (names vary by Sun2 config).
3. In ACP's Position step, set **Sunset Time Entity** to that sensor; same for the sunrise side.
4. Leave `Offset Sunset Time` at 0 (or add a small fixed offset on top).

### End-of-window position

*Added in v2.29.0.* Sometimes the operational **end time** (the close of the automation window, on the [Automation](Configuration-Automation) step) lands well before astronomical sunset — for example 19:30 in midsummer. **End-of-Window Position** lets you set a fixed position the cover takes from the end time onward, independent of the sunset behaviour.

- It requires **"Move covers to current default position when end time is reached"** to be enabled.
- When both End-of-Window Position and Sunset Position are set, the end-of-window value applies **from the end time until astronomical sunset**, then the Sunset Position takes over.
- `0%` = closed (blinds lowered / awning retracted), `100%` = open (blinds raised / awning extended).
- Clear the slider (leave it empty) to disable — the default. Existing installs keep their prior behaviour.

### Daytime gate (sunset/sunrise)

*Added in v2.29.0.* By default the sunset/sunrise window is purely time-driven (astronomical, or the elevation-defined entities above). The **daytime gate** lets a binary sensor or a Jinja template decide when it's "day" — useful when you want the close to follow real darkness (a lux sensor, a Sun2 dark sensor) rather than a clock.

Configured on the **Behaviour (Timing & Thresholds)** step:

| Field | Default | Meaning |
| ----- | ------- | ------- |
| **Daytime gate sensors** | _none_ | One or more binary sensors. `on` / active = daytime (track the sun); `off` = treat as night and apply the sunset position. |
| **Daytime gate template (optional)** | _none_ | A Jinja template; truthy = daytime. |
| **Daytime gate template logic** | OR | How the template combines with the sensors — `OR` (either says day) or `AND` (both must say day). |

When the gate reads dark while the clock window is still open, the integration dispatches the night/custom position rather than continuing to sun-track; a gate state change triggers an immediate reposition rather than waiting for the next cycle. Leave all three fields unset (the default) and behaviour is unchanged — the window stays purely time-driven.

**Sensor-outage resilience** *(v2.30.2)* — if every configured gate sensor (and the template, when used) goes `unavailable` or `unknown` at once, the gate does not panic-switch. It holds its **last-known day/night verdict for two minutes**, so a brief sensor blip (a Zigbee dropout, a restart of the source integration) never triggers a spurious reposition. If the sensors recover inside that window, sensor-driven gating resumes immediately with no visible change. If they stay unavailable past two minutes, the gate falls back to the **astronomical (astral) sunrise/sunset** window — the same clock-driven behaviour you'd get with no gate configured — rather than freezing on a stale reading. When the sensors come back, the gate returns to following them.

### Position Limits

| Variable | Default | Range | Description |
| -------- | ------- | ----- | ----------- |
| Minimum Position | 0 | 0–99 | Lowest position the cover will move to automatically |
| Min Position During Sun Tracking | _none_ | 0–99 | Optional separate floor that applies only while the sun is within the sun acceptance angle. When set, it replaces **Minimum Position** for sun-tracking calculations; leave blank to use Minimum Position for both. Useful when a cover has a mechanical dead zone at the bottom of travel that sun-tracking should skip while still allowing a full close at sunset. |
| Maximum Position | 100 | 1–100 | Highest position the cover will move to automatically |
| Apply min only during sun tracking | False | | When ON: **Minimum Position** only clamps the solar (sun-tracking) handler. The default/rest state, climate, cloud suppression, motion timeout, and glare can then go below the minimum. |
| Apply max only during sun tracking | False | | When ON: **Maximum Position** only clamps the solar handler. The other calculated handlers can then go above the maximum. |

These two toggles are independent: you can enforce the floor everywhere while only sun-tracking the ceiling, or vice versa.

#### What the limits clamp

**Toggle OFF (default, recommended)**: the limit clamps every **calculated** position — solar tracking, the default/rest state, climate mode, cloud suppression, motion timeout, glare, and manual-override recovery. None of those goes below the configured minimum (or above the maximum).

**Toggle ON (advanced)**: the limit clamps **only the solar handler** (priority 40). The other calculated handlers see the full 0–100% range.

> **⚠️ Important — explicitly-configured fixed targets are NOT clamped.** Regardless of either toggle, ACP sends these positions exactly as you configure them, even when they fall below Minimum Position (or above Maximum Position):
> - **Sunset Position** — exempt by design so covers can fully close (or open) at night. If you leave Sunset Position blank it falls back to the **Default Position**, which at night is also sent unclamped — so a Default Position below your minimum will go below it at night.
> - **Custom Position** slots (exact mode) — set each slot's value within your min/max range yourself, or use the slot's *minimum position mode* (a floor that only raises the winner, never lowers it).
> - **Weather Override** position — same: set it within range, or use its minimum position mode.
> - **My / hardware preset** — sent as the cover's stored preset.
>
> To make **Minimum Position a true hard floor for every ACP action** (e.g. to protect a cover that must never drop below a safe height), also set each of the above at or above your minimum. The clamp on calculated positions then combines with in-range fixed targets so the cover never goes below the floor.

> **Note on Venetian blinds & `close_cover`:** On a position-capable cover ACP always uses `set_cover_position` with the resolved value — it never issues a bare `close_cover`. The Venetian [drift reset](Venetian-Blinds#drift-reset) only rotates the slats (tilt axis); it never lowers the carriage. So neither path bypasses Minimum Position.

> **⚠️ Footgun (toggle ON):** With a toggle ON, cloud suppression or a climate strategy (winter open to 100%, summer close) can move the cover outside the configured range. If you set a minimum to keep covers partially open for privacy, that guarantee only holds during active sun tracking while the toggle is ON.

> **v2.29.0:** The **summer climate close** path now honours the sun-tracking minimum before returning its final position, so a raised sun-tracking floor (above) is no longer over-closed when summer climate mode decides to shut the cover.

**Common use cases** (with the toggle OFF):
- **Minimum Position** (e.g., 20%): Prevents cover from fully closing, maintains some natural light, protects from jamming at the bottom
- **Maximum Position** (e.g., 80%): Prevents cover from fully opening, maintains some privacy/shade, protects from jamming at the top

> **Note:** Whether the integration re-sends a target until the cover reaches it (or commands once and trusts the result) is controlled by **Enable position matching**, off by default. See [Position Matching](Configuration-Position-Matching).

### Position Calibration (Range Adjustment)

Position Calibration maps a **calculated position (input)**, what the integration works out from the sun angle, to an **actual position sent to the cover (output)**. Use this when your cover doesn't respond correctly to standard 0–100% commands.

**Direction always flows Input → Output.** The integration calculates a desired position (input); your mapping transforms it into the command actually sent to the cover (output). Getting this backwards produces a mirrored curve; if your cover closes when it should open, swap the two lists.

Enable calibration with the **Enable Position Calibration** toggle on the Position page, then configure it under **Options → Calibration → Position Calibration**.

> **Moved.** This step used to sit at the top level of the options menu. It now lives under **Calibration**, alongside [Travel Time Calibration](Travel-Time-Calibration) — which measures how long a cover takes to move, rather than remapping where it goes.

**When to use:**
- Covers that don't respond across the full 0–100% range
- Covers requiring non-linear position mapping
- Covers that need inverted operation (alternative to `inverse_state`)

**Simple Mode** (2-point calibration):

Set *Calibration input 0% maps to (output %)* and *Calibration input 100% maps to (output %)* to define the output range for the two extremes. Everything in between is interpolated linearly.

| Use Case | 0% maps to | 100% maps to | Result |
| -------- | ---------- | ------------ | ------ |
| **Limited Range Cover** | 10% | 90% | 0% calculated → 10% sent; 100% calculated → 90% sent |
| **Inverted Operation** | 100% | 0% | 0% calculated → 100% sent; 100% calculated → 0% sent |
| **Offset Range** | 20% | 80% | 0% calculated → 20% sent; 100% calculated → 80% sent |

**Advanced Mode** (Point Lists):

Define multiple control points for non-linear curves. The integration linearly interpolates between consecutive points.

- **Calculated positions (input)**: the positions the integration calculates (what goes in). Example: `[0, 25, 50, 75, 100]`
- **Actual positions to send (output)**: the commands sent to the cover (what comes out). Example: `[0, 15, 35, 60, 100]`

Both lists must have the same number of entries. Values in the input list must be in ascending order.

**Example: Aggressive Closing:**
```
Calculated positions (input):      [0, 25, 50, 75, 100]
Actual positions to send (output): [0, 15, 35, 60, 100]
```

This mapping causes the cover to close more aggressively:
- 0% calculated → 0% sent (no change)
- 25% calculated → 15% sent (closes more)
- 50% calculated → 35% sent (closes more)
- 75% calculated → 60% sent (closes more)
- 100% calculated → 100% sent (no change)

**Example: Inverted with Custom Curve:**
```
Calculated positions (input):      [0, 25, 50, 75, 100]
Actual positions to send (output): [100, 75, 50, 25, 0]
```

**Important Notes:**
- Calibration is applied **AFTER** position calculation and **BEFORE** sending to the cover
- Works with both position-capable and open/close-only covers
- Cannot be used together with `inverse_state` (choose one or the other)
- List mode requires at least 2 points; both lists must have the same length
