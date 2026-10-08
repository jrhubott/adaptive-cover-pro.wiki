## My Position Support (Somfy RTS)

RTS motors (and some other brands) store a user-programmed "My" preset that can be triggered by sending `cover.stop_cover` while the cover is stationary. ACP can deliberately trigger this preset at specific moments, giving RTS-only covers a third discrete landing position.

**Setup:**
1. Program My on your remote (press and hold the My button on your Telis/Situo).
2. Estimate the position My represents (e.g. 40 %).
3. Set **My position value** to that number in the cover's options.
4. Enable **Use My at sunset** and/or **Slot N: use My position** on the relevant custom position slot.

> **Note:** ACP cannot query the motor to learn what My is set to. If you re-program My on the remote, update the *My position value* config field to match.

> **Note:** This feature only affects non-position-capable covers (Somfy RTS). Position-capable covers (Z-Wave, MQTT with set_cover_position) gracefully fall through to `set_cover_position(my_position_value)`; My routing via stop_cover is not used.

When climate mode is setup you will also get these entities:

| Entities                                   | Default | Description                                                                                                 |
| ------------------------------------------ | ------- | ----------------------------------------------------------------------------------------------------------- |
| `switch.{device_name}_climate_mode`        | `on`    | Enables climate mode strategy; otherwise, defaults to the standard strategy.                                |
| `switch.{device_name}_outside_temperature` | `on`    | Switches between inside and outside temperatures as the basis for determining the climate control strategy. |

**Diagnostic Sensors:**

These sensors are always created for every device (no configuration required). They help troubleshoot and monitor integration behavior.

#### Understanding Reason vs. Position Explanation

The Target Position sensor (`cover_position`) exposes two attributes that answer different questions about why a cover is at a given position:

| Attribute | Layer | Answers | Example |
| --------- | ----- | ------- | ------- |
| **`reason`** | Pipeline (override priority chain) | *Which rule won?* | `"no active condition — default position 100%"` |
| **`position_explanation`** | Calculation engine (post-pipeline) | *Where did this number come from?* | `"Sunset Position (100%)"` |

**`reason`** reflects the pipeline decision. The integration evaluates the handlers in priority order: custom-position safety slot (100) → weather (90) → manual override (80) → custom position (1–100, default 77) → motion timeout (75) → cloud suppression (60) → climate (50) → glare zone (45) → solar (40) → default (0). The `reason` tells you which handler claimed control and why it won.

**`position_explanation`** reflects what happened *after* the pipeline chose a position. Even when the same handler wins, the final number can differ due to sunset/sunrise position settings, min/max position limits, inverse state, interpolation, or safety margins. The `position_explanation` traces those post-pipeline adjustments.

**Example:** The pipeline's `default` handler says *"no active condition — use default position"*. But the position explanation says `"Sunset Position (100%)"` because the default position was further resolved using the configured sunset position setting. Both point to 100% here, but they describe different stages of the decision.

#### Diagnostic Sensor Reference

---

**`sensor.{device_name}_sun_position`**

State: current sun azimuth (degrees, 0–360).

| Attribute | Description |
| --------- | ----------- |
| `elevation` | Sun elevation above horizon (degrees). Tracking is suppressed outside the configured min/max elevation range. |
| `min_elevation` / `max_elevation` | Configured elevation limits from your setup. |
| `gamma` | Angle of the sun relative to the window's normal axis (degrees). Negative = sun is to the left of the window, positive = right. |
| `gamma_interpretation` | Human-readable angle category: `nearly perpendicular` (<10°), `oblique angle` (10–45°), `steep angle` (45–80°), `nearly parallel` (>80°). Safety margins activate above 45°. |
| `gamma_absolute_angle` | Absolute value of gamma. |
| `gamma_direction` | `left`, `right`, or `center` relative to the window. |
| `window_azimuth` | Configured window facing direction. |
| `fov_left` / `fov_right` | Configured sun acceptance angles (degrees left/right of window azimuth). |
| `azimuth_min` / `azimuth_max` | Absolute azimuth bounds of the window's sun acceptance angle. |
| `in_fov` | `true` when the sun is within the sun acceptance angle and tracking is active. |
| `blind_spot_range` | Azimuth range of the blind spot (only present when blind spot is configured). |

---

**`sensor.{device_name}_control_status`**

State: current automation status (`active`, `automatic_control_off`, `manual_override`, `outside_time_window`, or `sun_not_visible`).

| Attribute | Description |
| --------- | ----------- |
| `reason` | Human-readable explanation of the current status (e.g. `"Manual override active — automatic control paused"`). |
| `automatic_control_enabled` | Whether the Automatic Control switch is on. |
| `time_window_status` | `Active` when the current time is within the configured start/end window; `Outside Window` otherwise. |
| `after_start_time` | Whether the current time is after the configured start time. |
| `before_end_time` | Whether the current time is before the configured end time. |
| `sun_validity_status` | `Valid`, `Invalid Elevation`, `In Blind Spot`, or `Invalid`. |
| `valid_elevation` | Whether the sun's elevation is within the configured min/max range. |
| `in_blind_spot` | Whether the sun is currently in the configured blind spot range. |
| `manual_covers` | List of cover entity IDs currently in manual override (only present when status is `manual_override`). |
| `delta_position_threshold` | Minimum position change (%) required before a new command is sent. |
| `delta_time_threshold_minutes` | Minimum time (minutes) that must pass between commands. |
| `position_delta_from_last_action` | Position change since the last command. Compare to `delta_position_threshold` to understand why a move was suppressed. |
| `seconds_since_last_action` | Time elapsed since the last command. Compare to `delta_time_threshold_minutes`. |
| `last_updated` | Timestamp of the most recent coordinator update. |

---

**`sensor.{device_name}_decision_trace`**

State: the winning pipeline handler (`solar`, `default`, `manual_override`, `custom_position`, `motion_timeout`, `summer`, `winter`, or `unknown`).

Shows the full reasoning of the override priority chain. Every handler is evaluated each cycle; the highest-priority handler that matches wins the cover position, while other handlers still contribute sensor data (e.g. Climate Status is always populated). This is the most detailed view of *why* the cover is at its current position.

| Attribute | Description |
| --------- | ----------- |
| `trace` | Ordered list of all evaluated handlers. Each entry has `handler` (name), `matched` (true if it claimed control), `reason` (why it did or didn't match), and `position` (what it would have set). |
| `reason` | The winning handler's plain-language explanation; same value as the `reason` attribute on the Cover Position sensor. |
| `sun_azimuth` / `sun_elevation` / `gamma` | Sun geometry snapshot at the time of the last decision. |
| `in_field_of_view` | Whether the sun was in the window's sun acceptance angle when the decision was made. |
| `elevation_valid` | Whether the sun's elevation was within the configured range. |
| `in_blind_spot` | Whether the sun was in the blind spot. |
| `direct_sun_valid` | Whether the calculation engine considered direct sun tracking valid. |

---

**`sensor.{device_name}_last_cover_action`**

State: summary of the most recent cover command sent: the service, the cover, the position sent and the time (e.g. `set_cover_position → living_room_blind → 60% at 14:23:07`).

| Attribute | Description |
| --------- | ----------- |
| `entity_id` | The cover entity the command was sent to. |
| `service` | HA service called: `set_cover_position`, `open_cover`, or `close_cover`. |
| `position` | The position value sent to the cover (after inverse state, if applicable). |
| `calculated_position` | The position the integration calculated before sending (before inverse state). |
| `inverse_state_applied` | `true` if the position was inverted before sending (for covers that use a reversed 0/100 scale). |
| `timestamp` | When the command was sent. |
| `covers_controlled` | Number of cover entities commanded at once. |
| `threshold_used` | (Open/close-only covers) The threshold position used to decide open vs. close. |
| `threshold_comparison` | (Open/close-only covers) Human-readable comparison, e.g. `"67 >= 50"`. |

---

**`sensor.{device_name}_last_skipped_action`**

State: the reason the most recent automatic move was suppressed (e.g. `"delta_too_small"`, `"manual_override"`, `"auto_control_off"`). State is `"no_action_skipped"` (shown as "No Action Skipped" in English) when the last update sent a command successfully.

Use this when a cover doesn't move and you expect it to: it tells you exactly why the command was suppressed, what the cover was actually at, and what thresholds were in play.

**Always-present attributes:**

| Attribute | Description |
| --------- | ----------- |
| `entity_id` | The cover that would have been commanded. |
| `calculated_position` | The position the integration wanted to send. |
| `current_position` | The cover's actual reported position at the moment the skip occurred. Compare to `calculated_position` to understand the gap. |
| `trigger` | What initiated the positioning attempt: `solar`, `startup`, `sunset`, `reconciliation`, `custom_position`, `end_time_default`, etc. |
| `inverse_state_applied` | `true` if inverse-state mapping was active when the skip happened. |
| `timestamp` | When the skip occurred. |

**Reason-specific attributes** (present only for the relevant skip reason):

| Attribute | Skip reason | Description |
| --------- | ----------- | ----------- |
| `position_delta` | `delta_too_small` | Absolute difference between current and target position (e.g. `2`). |
| `min_delta_required` | `delta_too_small` | Configured minimum change threshold (e.g. `5`). Move suppressed because `position_delta < min_delta_required`. |
| `elapsed_minutes` | `time_delta_too_small` | Minutes elapsed since the last command was sent (e.g. `1.4`). |
| `time_threshold_minutes` | `time_delta_too_small` | Configured minimum time between commands in minutes. Move suppressed because `elapsed_minutes < time_threshold_minutes`. |

---

**`sensor.{device_name}_manual_override_end_time`**

State: timestamp when the most recent manual override expires and automatic control resumes. Unknown when no override is active.

| Attribute | Description |
| --------- | ----------- |
| `per_entity` | Dict of cover entity ID → ISO timestamp showing the individual expiry time for each cover currently in manual override. |

---

**`sensor.{device_name}_position_verification`**

State: current maximum retry count (0–3) across all controlled covers. Increments each time the integration re-sends a position command after detecting a mismatch between the target and actual cover position.

| Attribute | Description |
| --------- | ----------- |
| `max_retries` | Configured maximum number of retries before giving up. |
| `retries_remaining` | How many more retries are available before the limit is reached. |
| `per_entity_retries` | Dict of cover entity ID → current retry count. |
| `last_verification` | Timestamp of the most recent verification check across all covers. |
| `per_entity_verification` | Dict of cover entity ID → timestamp of last verification for that cover. |

---

**`sensor.{device_name}_motion_status`**

State: current motion control state (`not_configured`, `motion_detected`, `timeout_pending`, `no_motion`, or `waiting_for_data`). Shows `not_configured` when no motion sensors have been set up; attributes are absent in this state.

| Attribute | Description |
| --------- | ----------- |
| `motion_timeout_seconds` | Configured timeout (seconds) before covers return to default position after last motion. |
| `motion_timeout_end_time` | ISO timestamp when the current timeout will fire (present when a timeout is pending or active). |
| `last_motion_time` | ISO timestamp of the most recently detected motion event. |

---

**`sensor.{device_name}_climate_status`** *(only created when climate mode is configured)*

State: current climate operating mode (`Summer Mode`, `Winter Mode`, or `Intermediate`).

| Attribute | Description |
| --------- | ----------- |
| `active_temperature` | The temperature value being used for climate decisions (indoor or outdoor, per your setting). |
| `temperature_unit` | Unit of the active temperature (°C or °F). |
| `indoor_temperature` | Current indoor temperature reading. |
| `outdoor_temperature` | Current outdoor temperature reading. |
| `temp_switch` | `true` when using outdoor temperature, `false` when using indoor. |
| `is_presence` | Whether presence/occupancy is currently detected (when a presence entity is configured). |
| `is_sunny` | Whether the weather entity or lux/irradiance reading indicates sunny conditions. |
| `lux_active` | Whether the lux sensor reading is above the configured threshold (when lux sensor configured). |
| `irradiance_active` | Whether the irradiance sensor reading is above the configured threshold (when irradiance sensor configured). |

---

**`binary_sensor.{device_name}_position_mismatch`** *(disabled by default)*

State: `on` when any controlled cover's actual position differs from the target position by more than the tolerance threshold. Uses HA's `problem` device class: appears as a problem in the UI when active.

| Attribute | Description |
| --------- | ----------- |
| `tolerance` | Position tolerance (%): differences within this range are ignored. |
| `entities` | Dict of cover entity ID → `target_position`, `actual_position`, `position_delta`, `mismatch` (true/false), `retry_count`. |

---

**Note:** Motion and climate sensors are only created when the corresponding features are configured. The `position_mismatch` binary sensor is created for all devices but is disabled by default; enable it in the entity registry if you want to track position drift.

### Showing movement on a dashboard

RTS covers report no position, so a card has nothing to draw between closed and open. [Travel Time Calibration](Travel-Time-Calibration) closes that gap — but an RTS cover cannot be *measured*, because it reports arrival the instant it is commanded. Enter its travel time by hand instead (**Options → Calibration → Travel Time → Enter times manually**); a stopwatch and one full close is enough.

#### Transit direction

*Added in v2026.8.0.* An open/close-only cover reports neither a position nor an `opening` / `closing` state, so nothing distinguishes "moving" from "arrived" — the cover claims to be there the moment the command goes out.

The integration already runs a transit-timeout window (~45 s) during which it treats a commanded move as still in flight. It now publishes a **direction** for that window as well, in the `transit_states` attribute on `sensor.{device}_cover_position` and in the downloaded diagnostics:

| Value | Meaning |
| ----- | ------- |
| `opening` | A commanded move is in flight toward a more-open position |
| `closing` | A commanded move is in flight toward a more-closed position |
| *(absent)* | No move in flight, or the cover reports real positions |

The direction is derived from the routed target against the cover's prior position, so `open_cover` reads `opening`, `close_cover` reads `closing`, and a stop-onto-My reads whichever direction My lies in. It clears at exactly the moment the transit timer clears the waiting flag.

Covers that report real positions are excluded — they already animate through their changing percentage, and a synthetic direction on top would be redundant. This is what lets the companion card show "Opening…" on an RTS cover the way it shows a moving bar on a position-reporting one.

#### Reported position after a stop onto My

*Added in v2026.8.0.* Related problem, same hardware: pressing stop so the cover lands on its My preset used to leave the reported position unknown, because an assumed-state cover has no position to read back.

The integration now records the configured **My Position Value** as the cover's assumed position when a move lands on My with enough confidence to be sure — every ACP-initiated My move, and an external stop only when the false-positive guards pass. It is a fallback: it surfaces only when the live read returns nothing, and never masks a real reported position. Any genuine state change, new command, or override reset discards it.
