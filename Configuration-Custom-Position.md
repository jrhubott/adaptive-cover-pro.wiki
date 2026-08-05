## Custom Position

Up to 10 custom position slots, each pairing a trigger (one or more binary sensors, an optional Jinja2 condition template, or both) with a fixed cover position. When the slot is active, the cover moves to the configured position; each slot has an independently configurable priority (1–100). Slots 6–10 behave identically to slots 1–5 — the same fields, the same priority and safety semantics — they simply give you more independent rules per cover.

**Slot 5 at priority 100 is the safety-priority slot** — it inherits the semantics of the former [Force Override](Configuration-Force-Override) feature. If you were using Force Override, your configuration has been migrated to slot 5 automatically. See [Safety Priority](Configuration-Custom-Position#safety-priority--the-force-override-replacement) below.

| Variable | Default | Range | Description |
| --------- | ------- | ----- | ----------- |
| Slot Name 1–10 | Unset | | Optional label for the slot. When set, it replaces "Custom #N" wherever the slot is named — the [Configuration Summary](Configuration-Summary-Screen) rules, the decision trace, and the priority preview — so a list of ten slots reads as *Window open*, *Guest arriving*, *Movie night* rather than by number. Leave blank to keep the numbered label. |
| Trigger Sensors 1–10 | None | | One or more binary sensors. When **any** sensor in the list is `on`, the slot is triggered (OR logic). Can be combined with a condition template. |
| Condition Template 1–10 | None | | Optional Jinja2 condition template. Renders once per cycle; a truthy result triggers the slot. Combined with the sensor list via the **Combine Mode** setting. |
| Combine Mode 1–10 | OR | OR / AND | How sensor state and template result are combined. **OR** (default): the slot is active if either the sensor list OR the template is truthy. **AND**: the slot is active only when both are truthy simultaneously. |
| Custom Position 1–10 | 0 | 0–100 | Cover position (%) to move to when the slot is active. |
| Custom Position Priority 1–10 | 77 | 1–100 | Pipeline evaluation priority. Higher = evaluated before lower-priority handlers. Priority 100 enables safety semantics (see below). |
| Minimum Mode 1–10 | Off | | When enabled, the position acts as a minimum floor: the cover won't go below it, but higher positions from solar tracking or other handlers are still allowed through. Whether the floor also applies to a **manually-placed cover** depends on the slot's priority relative to Manual Override's effective priority (80 by default) — see [Priority and manual moves](Configuration-Custom-Position#priority-and-manual-moves). |
| Use My Preset 1–10 | Off | | When enabled, sends the **Somfy My position** command instead of the numeric position value. Requires **My Position Value** to be set in [Position settings](Configuration-Position). See [My Position Support](My-Position-Support-Somfy-RTS). |
| Tilt for Slot 1–10 | Unset | 0–100 | **Venetian covers only** — ignored for other cover types. Tilt angle (%) to set when the slot is active. Leave unset to let the engine calculate tilt automatically. |
| Tilt Only 1–10 | Off | | **Venetian covers only.** When enabled, the slot fixes *only* the slat angle and does not claim the carriage position — solar tracking still decides how far the blind hangs. Overrides Minimum Mode and Use My Preset for that slot. See [Tilt-only mode](Configuration-Custom-Position#tilt-only-mode-venetian) below. |
| Maximum Position 1–10 | Unset | 0–100 | Ceiling applied while the slot's trigger is active. Lower positions from sun tracking or other handlers pass through untouched; anything above is clamped down to this. The mirror of Minimum Mode. If it conflicts with a minimum, the minimum wins. |
| Minimum Tilt 1–10 | Unset | 0–100 | **Venetian covers only.** Floor applied to the calculated tilt while the slot's trigger is active — a lower calculated tilt is raised to it, a higher one is left alone. Unlike Tilt Only, which pins an exact angle, this is a boundary. |
| Maximum Tilt 1–10 | Unset | 0–100 | **Venetian covers only.** Ceiling applied to the calculated tilt while the slot's trigger is active — a higher calculated tilt is lowered to it. |

### How it fits in the pipeline

```
Weather(90) → Manual(80) → Custom(1–100) → Motion(75) → Cloud(60) → Climate(50) → Glare(45) → Solar(40) → Default(0)
```

Custom position slots are evaluated in descending priority order. A slot at priority 100 fires before Weather (90). A slot at default priority 77 fires after Manual (80) but before Motion (75). Multiple slots can be configured at different priorities to stack logic.

### Reordering the built-in handlers

*Added in v2.29.0.* The priorities shown above are the **defaults**, not fixed values. Each of the seven built-in handlers has a configurable priority you can change per cover in the **🔀 Handler Priorities** step of the options flow. This lets you re-order the decision chain — for example, raise Climate above Cloud Suppression, or drop Glare Zone below Solar.

| Handler | Default priority | Option key |
| ------- | ---------------- | ---------- |
| Weather | 90 | `weather_priority` |
| Manual Override | 80 | `manual_override_priority` |
| Motion Timeout | 75 | `motion_timeout_priority` |
| Cloud Suppression | 60 | `cloud_suppression_priority` |
| Climate | 50 | `climate_priority` |
| Glare Zone | 45 | `glare_zone_priority` |
| Solar | 40 | `solar_priority` |

- **Range:** each priority accepts **1–99**.
- **100 is reserved** for the custom-slot safety semantic (see [Safety Priority](Configuration-Custom-Position#safety-priority--the-force-override-replacement)), so a built-in handler caps at 99.
- **Priority 0 — the always-last `default` handler — is not configurable.** It is the floor of the chain and always evaluates last, guaranteeing a fallback position.
- **Clearing a value restores the default.** Leave a field unset (or clear it) and the handler reverts to its class-default priority from the table above.

When two handlers would both apply on the same cycle, the one with the **higher** effective priority wins the position. Custom position slots (1–100) interleave into this same ordering, so a custom slot's priority is directly comparable to a built-in handler's.

## Automatic Control and the schedule window

These are two separate gates, and custom position slots interact with them differently.

**Automatic Control (the toggle switch):** all custom position slots fire even when Automatic Control is disabled. The cover moves to the configured position regardless of whether the automation switch is off. This is intentional — a sensor-triggered override is an explicit user action that should take effect immediately.

**Schedule window (start/end time):** only priority-100 slots bypass the time window. Slots at default priority (77) or any other priority below 100 are blocked outside the configured start/end window and do not send a command. If you need a custom position to fire at any hour — a storm shutter, a security input, anything that can't wait for the window to open — set its priority to 100.

The difference matters most for night-time or off-hours use cases. A slot at priority 77 with auto control off: **fires**. The same slot outside the time window at 2 AM: **does not fire**.

Priority-100 slots also retry via the reconciliation path when a cover misses a command (e.g. it was in transit). Slots at lower priorities do not — if the command didn't land, it won't be resent.

## Safety Priority — the Force Override replacement

Any custom position slot whose priority is set to **100** inherits the former Force Override safety semantics:

- Commands fire **outside the configured start/end schedule window** — a safety-priority slot is never blocked by the time window.
- **Manual override is ignored** — the slot fires even while you've manually moved the cover, so a position you set by hand will be overridden when the trigger goes active.
- The **automatic-control toggle is ignored** — the slot fires even when Automatic Control is switched OFF.
- Both the **delta-position** and **delta-time** send gates are bypassed — the command goes out immediately regardless of how recently the cover was last commanded.
- Commands are **retried by the reconciliation loop** if the cover missed them (e.g. during transit).
- When the slot deactivates, the cover returns immediately to the pipeline-calculated position, bypassing the delta gates on release as well.

> ⚠️ **Caution — a safety-priority slot overrides everything.** Because priority 100 bypasses the auto-control toggle, manual override, *and* the time window, a slot bound to a sensor that flips on its own (a temperature threshold, a sun-elevation helper, an alarm input) can move the cover at any hour — including the middle of the night, with Automatic Control off. If you only want a slot to act while ACP is tracking and inside your schedule, give it a priority **below 100** (the default 77 is a good choice). Reserve priority 100 for genuine safety inputs (storm, wind, security) that truly must act regardless of every other setting. (This is the cause behind issue #711: an outside-temperature threshold sensor on a priority-100 slot opened a blind at 4 am.)

**Slot 5 at priority 100** is the default migration target. If your install had Force Override configured before v2.28.0-beta.7, the v3.2 migration copied your sensors and position into slot 5 automatically. No action required — your Force Override behaviour is preserved exactly.

### Migration from Force Override

If you upgrade from a version that had a dedicated Force Override step:

1. Open your cover's options and go to **Custom Positions**.
2. Slot 5 should be pre-populated with your previous Force Override trigger sensor and target position at priority 100.
3. Verify the settings look correct, then save.

If you want to migrate a Force Override to a different slot (e.g. slot 1 with priority 100), you can copy the values manually and clear slot 5.

The `set_force_override` service is retained for one release as a deprecation shim — existing automations that call it continue to work, but log a deprecation warning. Replace those calls with `adaptive_cover_pro.set_custom_position` targeting slot 5.

## Constraining a value instead of replacing it

*Added in v2026.8.0.* A slot's **Position** field replaces whatever the pipeline computed. That is the wrong tool when you want a rule like *"while the window is open, the slats must be at least 50% open"* — a plain slot would also drag a calculated 75% back down to 50%, throwing away sun tracking's answer in the direction you didn't care about.

Four fields express a boundary rather than a replacement. Each leaves the calculated value alone when it is already acceptable, and moves it only when it isn't:

| Field | Effect while the trigger is active |
| ----- | ---------------------------------- |
| **Minimum Mode** | The slot's Position becomes a floor. Higher calculated positions pass through. |
| **Maximum Position** | Ceiling. Lower calculated positions pass through. |
| **Minimum Tilt** | Floor on the slat angle. Higher calculated tilts pass through. |
| **Maximum Tilt** | Ceiling on the slat angle. Lower calculated tilts pass through. |

The window-contact case becomes one slot: trigger on the contact sensor, set **Minimum Tilt** to 50, and leave Position and Tilt unset. Sun tracking keeps computing the optimal slat angle and keeps winning whenever it asks for 50% or more; only a calculated angle below 50% gets raised. The carriage position is untouched, and because bounds are applied to computed values regardless of priority, storm protection, weather safety, and every other handler keep their normal precedence — you do not need to reach for priority 100.

Bounds compose. Setting both Minimum Tilt and Maximum Tilt on one slot pins the calculated angle into a band. If a minimum and a maximum ever conflict, the minimum wins.

## Minimum Mode and external commands

Minimum mode is enforced inside ACP's pipeline — it constrains the position ACP itself sends to the cover. It does **not** intercept direct `cover.set_cover_position` calls from a dashboard, script, or other automation. A direct call to `cover.set_cover_position` reaches the cover unchanged and also marks the cover as manually overridden, pausing ACP automation.

To enforce the active minimum-mode floor from automations and dashboards, call the integration's own service:

```yaml
service: adaptive_cover_pro.set_position
target:
  entity_id: cover.living_room_blind
data:
  position: 30
```

The service clamps the requested position up to the highest active minimum-mode floor before sending the command — **subject to the priority rule below**. If no slot is active, the call is a pass-through. Tilt is not affected. See [Known Limitations](Known-Limitations#minimum-mode-floor-is-not-enforced-on-external-service-calls).

### Priority and manual moves

*Added in v2026.8.0.* A slot's **bound** — a minimum-mode floor, a maximum-position ceiling, or a tilt minimum/maximum — only moves a manually-placed cover when the slot's priority is **strictly above Manual Override's effective priority** (80 by default, and changeable per cover in [Handler Priorities](Configuration-Custom-Position#reordering-the-built-in-handlers)). This makes a bound obey the same priority hierarchy as everything else in the pipeline:

- **Priority above Manual Override** (e.g. 82): a manual move past the bound is clamped back to it, and stays clamped for as long as the manual override is armed.
- **Priority at or below Manual Override** — including the **default 77**: the manual position is left alone for the whole override window. A deliberate user command outranks the bound.

"Manual/user move" here means any command ACP mediates: the `adaptive_cover_pro.set_position` service, the opt-in proxy cover entity, the **My Position** button, and group fan-out. It also covers a raw command ACP merely *observes* — once that trips manual-override detection, the same rule applies.

**The rule holds for the duration, not just at the moment of the command.** Through v2026.8.0-beta this was only half true: the command itself was let through, and then the very same floor raised the cover back on the next update cycle, typically within seconds. That is fixed — see issue [#1170](https://github.com/jrhubott/adaptive-cover-pro/issues/1170).

This does **not** change how a bound composes with automatic handlers (solar, climate, weather, etc.). Those positions are values ACP computed, and they are clamped regardless of priority, so a bound keeps filtering sun and climate exactly as before. Only a cover that something is actively *holding* — a manual override, or a group lock — is priority-protected.

> **Group locks.** A [cover-group](Configuration-Cover-Groups) lock holds its members at priority 100, so no bound below 100 can move a locked cover. Only a safety-priority (100) slot reaches one.

> **Physical protection.** Because the clamp runs before dispatch, a bound above Manual Override is a true pre-move guard for ACP-mediated commands — the motor never receives an out-of-bound value. A **raw** command that bypasses ACP entirely (a wall remote, or `cover.set_cover_position` on the underlying cover entity) can't be intercepted by any integration: ACP only sees it after the motor has already moved. Whether it then corrects the cover follows the same priority rule as above — a bound at or below Manual Override will *not* pull the cover back, because the raw move engaged manual override. If a below-floor drop would damage hardware — for example a blind directly in front of an open window — give the slot a priority above Manual Override **and** drive the cover through ACP's proxy cover entity. (See issues #472 and #1170.)

## Tilt-only mode (venetian)

> **Venetian covers only.** This mode has no effect on vertical blinds, awnings, or tilt-only covers — the option only appears for venetian (dual-axis) covers.

Normally a custom position slot claims **both axes**: when its trigger is active, it pins the carriage position *and* the slat tilt. **Tilt-only mode** decouples them. When the slot is active:

- Only the **slat angle** is fixed, to the slot's **Tilt** value.
- The **carriage position is released** — solar tracking (or whatever handler wins the position pipeline) continues to decide how far the blind hangs.
- **Minimum Mode** and **Use My Preset** are ignored for that slot (the config summary shows a warning when you combine them).

The canonical use case: open the slats fully on overcast days for maximum daylight with no glare, while still letting the sun-tracking algorithm position the blind. See the full recipe in [Advanced Use Cases → Venetian Tilt-Only on Overcast Days](Advanced-Use-Cases-Venetian-Tilt-Only).

### How it interacts with priority

A tilt-only slot resolves on the **tilt axis** independently of the position winner. Among multiple active tilt-only slots, the **highest-priority** one supplies the tilt. The slot's tilt is applied only when the winning position handler hasn't already set its own tilt — so a higher-priority handler that explicitly controls tilt keeps it. In the normal "solar wins position" case (solar leaves tilt for the engine), the tilt-only value flows straight through.

### Interaction with global tilt-only mode

Venetian covers also have a global **Tilt-only** control method (set under the venetian/tilt settings) that closes the carriage and works the slats. When a per-slot tilt-only contribution is active, that global carriage-close is **suppressed for the cycle** so the position axis genuinely follows the sun, as intended. The two features don't fight.

### Decision trace

A tilt-only slot won't appear as the *position* winner (that's solar, by design). Instead it shows up as a matched `custom_position` step on the tilt axis in `sensor.{your_device}_decision_trace` — look for the slot reporting the fixed slat angle with the position handed off to sun tracking.

### Control Status annotation

*Added in v2.29.0.* Because a tilt-only slot never wins the position axis, it used to be invisible on the Control Status — the position winner owned the whole status string. The active tilt-only slot is now surfaced there too: the `reason` attribute on `sensor.{your_device}_control_status` is annotated with **` — tilt fixed by Custom #N`** (where *N* is the slot number), appended to whatever the position winner reported. A solar-tracked venetian with slot 2 supplying the tilt reads like `Solar Tracking — tilt fixed by Custom #2`. The same fact also appears in the position explanation as `tilt fixed at {tilt}% by Custom #N`.

## Multi-sensor OR and condition templates

Each slot supports three trigger types that can be mixed:

**Trigger Sensors (OR logic):** configure multiple binary sensors in the same slot. The slot activates when *any* sensor is `on`. This replaces the pattern of using a template binary sensor to OR multiple inputs together.

**Condition Template:** an optional Jinja2 expression. When it renders truthy, it contributes to the slot's trigger. You can reference any HA state, attribute, or helper:

```jinja2
{{ is_state('sun.sun', 'above_horizon') and state_attr('sun.sun', 'elevation') | float > 20 }}
```

**Combine Mode (OR / AND):** controls how the sensor list and the condition template interact:
- **OR** (default): the slot is active when the sensor list *or* the template is truthy — either alone is sufficient.
- **AND**: the slot is active only when *both* the sensor list and the template are truthy at the same time.

> **Tip:** AND mode with no trigger sensors configured degenerates to template-only OR — the config summary displays a warning in this case. Configure at least one sensor if you intend AND behaviour.

**Example use cases:**
- A bedroom schedule sensor forces blinds closed (0%) for an afternoon nap
- A movie sensor moves living room blinds to 80% when the TV is on
- A Somfy cover uses its stored My preset when a specific scene is active
- Multiple sensors at different priorities let you stack logic (e.g. "watching TV" overrides general solar but a "morning coffee" sensor takes priority over both)
- A safety-priority slot (priority 100) closes all covers when a storm sensor or alarm input fires, even outside the automation schedule window
- A terrace/balcony door contact holds the blind fully open (position 100) while the door is open, so it can't close over an open door — see [Suppress Closing While a Door Is Open](Advanced-Use-Cases-Door-Open-Lockout-Suppression)
