## Entities

The integration dynamically adds multiple entities based on the used features.

**Note on Entity Naming:**

Entity IDs follow the pattern: `{domain}.{area_name}_{device_name}_{entity_name}`

Where `{device_name}` is the slugified version of the device name you configured during setup, and `{area_name}` is prepended by Home Assistant when the device sits in an area. A shade named "Dining Room Shade" in the Dining Room area therefore becomes `binary_sensor.dining_room_dining_room_shade_sun_infront` — the repetition is normal. The tables below omit the area segment for readability; check your own install for the exact IDs, or skip the lookup entirely and use [Template Self-References](Template-Self-References), which resolves them for you.

**Example:** For a device named "Adaptive Living Room Blind":
- `sensor.adaptive_living_room_blind_cover_position`
- `switch.adaptive_living_room_blind_automatic_control`
- `binary_sensor.adaptive_living_room_blind_sun_infront`

The entities below are created for every cover instance unless the row says otherwise — a few are gated on a feature or a cover type, and those carry their condition inline.

> **Looking for diagnostic sensors?** The full reference for every diagnostic sensor and binary sensor the integration exposes — `decision_trace`, `control_status`, `last_cover_action`, `last_skipped_action`, `sun_position`, `position_verification`, `motion_status`, `travel_calibration`, and more — lives on [Diagnostic Sensors](Diagnostic-Sensors).

> **Referring to these entities from a template field?** Don't paste the entity ID — it changes if the entity, device, or area is ever renamed. Option templates get an `acp` namespace that resolves this instance's own entities by a stable name: `{{ is_state(acp.sun_infront, 'on') }}`. See [Template Self-References](Template-Self-References) for the full key list.

**Language.** Since v2026.10.0, the names of sensors, binary sensors and the Reset Manual Override button follow the Home Assistant language (English, German or French), and so do the states of Control Status, Occupancy Status, Climate Status and Last Skipped Action. Existing entity IDs do not change. A cover added on a German or French install gets entity IDs built from the localized names. See [Diagnostic Sensors](Diagnostic-Sensors).

**Device.** On Home Assistant 2026.8 and later, Adaptive Cover Pro's entities live on its own device for each cover, shown as connected via the physical cover's device, and the device takes the physical cover's area. An existing duplicate device from earlier versions is adopted in place, so its device ID and the dashboards and automations that use it keep working. Home Assistant may show a Repair for a leftover duplicate device that holds none of Adaptive Cover Pro's entities. Check it before dismissing it.

---

**`sensor.{device_name}_cover_position`** *(displayed as "Target Position")*

State: current target position (%) determined by the integration.

| Attribute | Description |
| --------- | ----------- |
| `reason` | Which pipeline rule is driving the position (e.g. `"no active condition — default position 100%"`). |
| `control_method` | The winning pipeline handler: `solar`, `default`, `manual_override`, `weather_override`, `cloud_suppression`, `custom_position`, `glare_zone`, `motion_timeout`, `summer`, or `winter`. |
| `position_explanation` | How the final position number was derived (e.g. `"Sun Tracking (67%) → Max Position Limit → 80%"`). |

For position-derivation attributes (`raw_calculated_position`, `edge_case_detected`, `safety_margin`, `effective_distance`, `actual_positions`, `all_at_target`), see [Diagnostic Sensors](Diagnostic-Sensors#position-derivation-attributes-on-cover_position).

---

**`sensor.{device_name}_control_status` → `cover_discovery` attribute** *(self-discovery payload)*

The control-status sensor carries a `cover_discovery` attribute, sitting alongside `cover_type`, that describes per instance what kind of cover this is and which control axes it has — so a dashboard or the [companion card](Dashboard-Cards) can render and drive the cover without hardcoding axis knowledge. It is additive: consumers that only read `cover_type` are unaffected.

Shape (a venetian, which is dual-axis):

```yaml
cover_discovery:
  cover_type: cover_venetian                 # stable cover-type id
  cover_label: Venetian Blind (Dual-Axis)    # localized display label
  axes:
    - id: position                           # "position" or "tilt"
      label: Position                        # localized axis label
      label_key: axes.position               # stable id a card can localize against
      min: 0
      max: 100
      unit: "%"
      capability_key: has_set_position        # underlying HA capability flag
      state_attr: current_position            # HA attribute the axis reads back from
      service_attr: position                  # field name on the set_position / set_axes call
      open_blocks_sun: false                  # whether opening this axis lets sun through
      supported: true                         # does this instance's cover actually support it
    - id: tilt
      label: Tilt
      label_key: axes.tilt
      min: 0
      max: 100
      unit: "%"
      capability_key: has_set_tilt_position
      state_attr: current_tilt_position
      service_attr: tilt_position
      open_blocks_sun: false
      supported: true
```

A position-only cover (vertical blind, awning) lists just the `position` axis; a venetian lists both. `supported` is an entry-level rollup across the instance's managed covers, so a card can decide whether to render each control. Axis labels are translated (English, German, French). Pair this with the [`set_axes` service](Runtime-Configuration-Services#set_axes) to move any combination of axes in a single call.

---

**`sensor.{device_name}_climate_status`** *(only when Climate Mode is configured)*

State: `summer_mode`, `winter_mode`, or `intermediate`, shown in the UI as "Summer Mode", "Winter Mode" and "Intermediate". A template must compare against the raw value, not the display string. See [Diagnostic Sensors](Diagnostic-Sensors#climate--motion) for the full attribute table (temperatures, presence, sunny/lux/irradiance flags).

**Note on `is_sunny` vs. cloud suppression:** Cloud suppression can be triggered by any of four independent signals: weather state not sunny, lux below threshold, irradiance below threshold, or cloud coverage above threshold. If you only use the cloud coverage percent sensor, `is_sunny` will remain `true` (no weather entity to check) while cloud suppression still fires correctly via the cloud coverage threshold. The two signals are independent and do not conflict.

---

| Entities | Default | Description |
| --------------------------------------------- | -------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `sensor.{device_name}_decision_trace` | `solar` | **Cover Position Driver**: its state is the winning pipeline handler as a single string. See [Diagnostic Sensors](Diagnostic-Sensors#pipeline--decisions) for every possible value and what each means. |
| `sensor.{device_name}_start_sun` | | Shows the starting time when the sun enters the window's view, with an interval of every 5 minutes. |
| `sensor.{device_name}_end_sun` | | Indicates the ending time when the sun exits the window's view, with an interval of every 5 minutes. |
| `binary_sensor.{device_name}_manual_override` | `off` | Indicates if manual override is engaged for any blinds. |
| `binary_sensor.{device_name}_sun_infront` | `off` | Indicates whether the sun is in front of the window within the designated sun acceptance angle. |
| `switch.{device_name}_integration_enabled` | `on` | **Master kill switch.** When OFF: any ACP-in-flight cover moves are stopped immediately (`cover.stop_cover`, capability-checked), *no* further commands are sent under any circumstances, including safety-priority custom positions, Weather, and reconciliation. Use this when you need ACP completely silent (e.g. child safety, maintenance, testing). Diagnostic sensors continue updating. Re-enabling resumes on the next natural update cycle; covers are not snapped back to a calculated position. |
| `switch.{device_name}_automatic_control` | `on` | **Solar tracking toggle.** When OFF, the integration stops sending solar, climate, custom-position, motion-timeout, and end-of-time-window Return-to-Default commands. Safety-priority custom positions (priority 100) and Weather Override (priority 90) still fire because they are safety handlers; they must act regardless of whether sun-tracking is paused. Use Integration Enabled (above) if you need those blocked too. |
| `switch.{device_name}_manual_override` | `on` | **Manual Override Detection Switch**: Enables automatic detection of manual position changes. When enabled, the integration monitors your covers and pauses automatic control if you manually adjust a cover's position (via physical controls, app, or automation). The cover remains in manual mode for the configured duration (default: 2 hours), after which automatic control resumes. This allows you to temporarily take control without disabling automation entirely. Turn this switch off to disable manual override detection and always apply calculated positions. |
| `switch.{device_name}_return_to_default_when_disabled` *(every cover type except Venetian Blind (Dual-Axis) and Day/Night Shade)* | `off` | When enabled, covers return to their default position *immediately* when you turn Automatic Control OFF (a one-time reposition on the toggle event). On a tilt-primary cover (Venetian / Tilt Blind, Louvered Roof) the default sent is the slat angle rather than a position — added in v2026.9.1; before that release those two types didn't get this switch at all. Distinct from the *end-of-time-window* Return-to-Default (`return_sunset` option), which fires at the configured end time and is itself gated on Automatic Control; see [Operational Hours](Configuration-Automation). |
| `switch.{device_name}_outside_temperature` *(only with Climate Mode and a weather or outdoor-temperature entity)* | `off` | When on, the outdoor temperature decides winter/summer instead of the indoor temperature. Visible by default on installs created since v2026.10.0; on an earlier install it stays disabled in the entity registry until you enable it. See [Which temperature decides the season](Climate-Mode#which-temperature-decides-the-season). |
| `switch.{device_name}_motion_control` *(only when motion sensors **or** occupancy media players are configured)* | `on` | **Motion Control Switch**: Enables or disables motion-based automatic positioning. When off, the motion timeout handler is skipped (lower-priority handlers such as climate and solar remain active). Useful for temporarily disabling occupancy-based control without removing the sensor configuration. |
| `button.{device_name}_reset_manual_override` | `on` | Resets manual override tags for all covers; if `switch.{device_name}_automatic_control` is on, it also restores blinds to their correct positions. |
| `sensor.{device_name}_manual_override_end_time` | | Timestamp when the manual override expires. `unknown` when no override is active. See [Diagnostic Sensors](Diagnostic-Sensors#override--manual-state) for the `per_entity` attribute. |
| `sensor.{device_name}_cloud_escalation_end_time` | | Timestamp when cloud suppression will stop holding and open the cover fully. `unknown` when nothing is holding or **Open fully after** is not set. See [Cloudy slat angle and Open fully after](Configuration-Climate#cloudy-slat-angle-and-open-fully-after). |
