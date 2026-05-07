## Entities

The integration dynamically adds multiple entities based on the used features.

**Note on Entity Naming:**

Entity IDs follow the pattern: `{domain}.{device_name}_{entity_name}`

Where `{device_name}` is the slugified version of the device name you configured during setup.

**Example:** For a device named "Adaptive Living Room Blind":
- `sensor.adaptive_living_room_blind_cover_position`
- `switch.adaptive_living_room_blind_automatic_control`
- `binary_sensor.adaptive_living_room_blind_sun_infront`

These entities are always available:

---

**`sensor.{device_name}_cover_position`** *(displayed as "Target Position")*

State: current target position (%) determined by the integration.

| Attribute | Description |
| --------- | ----------- |
| `reason` | Which pipeline rule is driving the position, answering *"what decision rule won?"* (e.g. `"no active condition — default position 100%"`). See [Understanding Reason vs. Position Explanation](Entities#understanding-reason-vs-position-explanation). |
| `position_explanation` | How the final position number was determined after the pipeline chose a position, answering *"where did this specific number come from?"* (e.g. `"Sunset Position (100%)"` or `"Sun Tracking (67%) → Max Position Limit → 80%"`). |
| `control_method` | The winning pipeline handler: `solar`, `default`, `manual_override`, `force_override`, `weather_override`, `cloud_suppression`, `custom_position`, `glare_zone`, `motion_timeout`, `summer`, or `winter`. |
| `raw_calculated_position` | The raw geometric sun-tracking position before any limits, climate adjustments, or inversion are applied. |
| `edge_case_detected` | `true` when geometric edge-case handling was triggered (e.g. very low elevation or near-parallel sun angle). |
| `safety_margin` | The safety margin multiplier applied to the geometric calculation (≥1.0; activates at steep gamma or low/high elevation). |
| `effective_distance` | The effective distance used in the geometric calculation after sill height offset is applied. |
| `actual_positions` | Dict of every managed cover entity ID → its current reported position. Lets you compare where covers actually are vs. the target at a glance. |
| `all_at_target` | `true` when every cover with a known position is within the position tolerance of the target. `false` indicates one or more covers haven't reached the desired position yet. |

---

**`sensor.{device_name}_climate_status`** *(only when Climate Mode is configured)*

State: active climate mode (`solar`, `summer`, `winter`, `default`, etc.).

| Attribute | Description |
| --------- | ----------- |
| `is_sunny` | Whether the **weather entity state** matches the list of "sunny weather conditions" you configured (e.g. `sunny`, `partlycloudy`). This is not a general brightness indicator and has nothing to do with the cloud coverage percentage sensor. If no weather entity or no conditions are configured, it defaults to `true` (assumes sunny, nothing to check against). |
| `is_presence` | Whether the configured presence entity is currently active. |
| `lux_active` | `true` when lux is at or below the configured threshold (low-light condition). Only present when a lux sensor is configured. |
| `irradiance_active` | `true` when solar irradiance is at or below the configured threshold. Only present when an irradiance sensor is configured. |
| `active_temperature` | The temperature value being used for climate decisions (inside or outside depending on config). |
| `indoor_temperature` | Current inside temperature reading. |
| `outdoor_temperature` | Current outside temperature reading (from sensor or weather entity). |
| `temp_switch` | Which temperature comparison direction is active (`summer` or `winter`). |

**Note on `is_sunny` vs. cloud suppression:** Cloud suppression can be triggered by any of four independent signals — weather state not sunny, lux below threshold, irradiance below threshold, or cloud coverage above threshold. If you only use the cloud coverage percent sensor, `is_sunny` will remain `true` (no weather entity to check) while cloud suppression still fires correctly via the cloud coverage threshold. The two signals are independent and do not conflict.

---

| Entities | Default | Description |
| --------------------------------------------- | -------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `sensor.{device_name}_control_method` | `solar` | **Cover Position Driver**: Shows what is currently controlling the cover position. Values (in priority order): **`force_override`** — a force-override binary sensor is active; cover moves to the configured override position. **`weather_override`** — wind speed, rain rate, or a severe-weather sensor exceeded its threshold; covers retract to the safe position. **`manual_override`** — you manually moved the cover; automatic control is paused. **`custom_position`** — a custom-position binary sensor is active; cover moves to the configured position for that slot. **`motion_timeout`** — no occupancy detected after the configured timeout; cover returns to its default position. **`cloud_suppression`** — lux, irradiance, cloud coverage, or weather indicates no direct sun; solar tracking is skipped and cover returns to default. **`summer`** — climate mode active and temperature is above the max threshold; cover closes to block heat. **`winter`** — climate mode active and temperature is below the min threshold; cover opens to maximise solar heat gain. **`glare_zone`** — vertical blinds only: sun would reach a protected floor zone; cover extends to shield it. **`solar`** — sun is within the field of view; cover follows the calculated sun-position. **`default`** — sun is outside the field of view, elevation limits, blind spot, or the sunrise/sunset offset window; cover holds the default position. |
| `sensor.{device_name}_start_sun` | | Shows the starting time when the sun enters the window's view, with an interval of every 5 minutes. |
| `sensor.{device_name}_end_sun` | | Indicates the ending time when the sun exits the window's view, with an interval of every 5 minutes. |
| `binary_sensor.{device_name}_manual_override` | `off` | Indicates if manual override is engaged for any blinds. |
| `binary_sensor.{device_name}_sun_infront` | `off` | Indicates whether the sun is in front of the window within the designated field of view. |
| `switch.{device_name}_integration_enabled` | `on` | **Master kill switch.** When OFF: any ACP-in-flight cover moves are stopped immediately (`cover.stop_cover`, capability-checked), *no* further commands are sent under any circumstances — including Force Override, Weather, and reconciliation. Use this when you need ACP completely silent (e.g. child safety, maintenance, testing). Diagnostic sensors continue updating. Re-enabling resumes on the next natural update cycle; covers are not snapped back to a calculated position. |
| `switch.{device_name}_automatic_control` | `on` | **Solar tracking toggle.** When OFF, the integration stops sending solar, climate, custom-position, motion-timeout, and end-of-time-window Return-to-Default commands. Force Override (priority 100) and Weather Override (priority 90) still fire because they are safety handlers — they must act regardless of whether sun-tracking is paused. Use Integration Enabled (above) if you need those blocked too. |
| `switch.{device_name}_manual_override` | `on` | **Manual Override Detection Switch**: Enables automatic detection of manual position changes. When enabled, the integration monitors your covers and pauses automatic control if you manually adjust a cover's position (via physical controls, app, or automation). The cover remains in manual mode for the configured duration (default: 2 hours), after which automatic control resumes. This allows you to temporarily take control without disabling automation entirely. Turn this switch off to disable manual override detection and always apply calculated positions. |
| `switch.{device_name}_return_to_default_when_disabled` (vertical & horizontal only) | `off` | When enabled, covers return to their default position *immediately* when you turn Automatic Control OFF (a one-time reposition on the toggle event). Distinct from the *end-of-time-window* Return-to-Default (`return_sunset` option), which fires at the configured end time and is itself gated on Automatic Control — see [Operational Hours](Configuration-Automation#operational-hours). |
| `switch.{device_name}_motion_control` *(only when motion sensors configured)* | `on` | **Motion Control Switch**: Enables or disables motion-based automatic positioning. When off, the motion timeout handler is skipped (lower-priority handlers such as climate and solar remain active). Useful for temporarily disabling occupancy-based control without removing the sensor configuration. |
| `button.{device_name}_reset_manual_override` | `on` | Resets manual override tags for all covers; if `switch.{device_name}_automatic_control` is on, it also restores blinds to their correct positions. |
| `sensor.{device_name}_manual_override_end_time` | | Timestamp showing when the manual override expires and automatic control resumes. Unknown when no override is active. Includes a `per_entity` attribute with individual expiry times per cover. See [diagnostic sensor reference](Entities#diagnostic-sensor-reference) for full details. |
