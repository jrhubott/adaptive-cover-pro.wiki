## Runtime Configuration Services

Adaptive Cover Pro exposes services under the `adaptive_cover_pro` domain so automations, scripts, and templates can change integration settings at runtime without opening the Options UI.

**Common semantics**

| Property | Behaviour |
|---|---|
| **Persistent** | Changes are written into `config_entry.options` and survive HA restarts. |
| **Reloading** | After a successful call the integration reloads automatically; the new setting takes effect on the next update cycle. |
| **Null clears** | Pass `null` (or `none` in Jinja) to any optional field to remove it from options and revert to the schema default. |
| **Targeting** | Every service accepts a standard `target:` block. Non-ACP entities in the target are silently ignored. |
| **Validation** | Each service validates cross-field consistency before saving. Failed validation raises a service error; no partial writes. |
| **Omitted fields** | Fields you don't pass are left completely unchanged. |

---

## Targeting

All services (except `export_config`, `export_all_config`, and `import_config`, which target a config entry or a file instead of a cover) use HA's standard target block. You can target by entity, device, or area, and pass multiple IDs:

```yaml
# By cover entity
target:
  entity_id: cover.living_room_blind

# By device
target:
  device_id: abc123def456

# By area (updates all ACP covers in the area)
target:
  area_id: living_room

# Multiple targets
target:
  entity_id:
    - cover.living_room_blind
    - cover.office_blind
```

> **Picking a target in the UI.** As of v2026.7.0, every target-based service also declares a `device:` selector scoped to Adaptive Cover Pro, alongside the existing `entity:` selector. That's what makes **Developer Tools → Actions**' target picker list your ACP cover instances on the **Device** tab. Before this, the Entity tab only offered ACP's own helper entities (diagnostic sensors, switches, buttons) — never the covers themselves, since Adaptive Cover Pro doesn't own the cover entity.

---

## Integration-level services

These act on the integration as a whole rather than on a configuration option. Alongside the six below, the integration also registers direct-control services — `stop`, `set_position`, `set_tilt`, `set_axes` — and `get_diagnostics` (see [Direct control services](Runtime-Configuration-Services#direct-control-services) at the end of this page).

### `integration_enable`

Re-enables Adaptive Cover Pro on targeted instances. Covers stay where they are; positioning resumes on the next natural update cycle.

**Fields:** none (target only)

```yaml
service: adaptive_cover_pro.integration_enable
target:
  entity_id: cover.living_room_blind
```

---

### `integration_disable`

Disables targeted instances. Any ACP-in-flight moves are stopped immediately (`cover.stop_cover`). Deferred motion and weather timers are cancelled and reconciliation state is cleared.

**Fields:** none (target only)

```yaml
service: adaptive_cover_pro.integration_disable
target:
  area_id: living_room
```

---

### `emergency_stop`

Panic button. Sends `cover.stop_cover` to every cover that is **actively opening or closing** on targeted instances (capability-checked), then disables the integration. Stationary covers do **not** receive `stop_cover`, preventing Somfy "My" / favourite-position triggers on motors that move to a preset when stopped while idle. With no target, acts on all ACP instances and all their covers.

**Fields:** none (target optional; omit to hit everything)

```yaml
# Triggered by a physical button or emergency automation
service: adaptive_cover_pro.emergency_stop
```

---

### `export_config`

Returns the cover configuration as JSON for use in the simulation notebook. Call from **Developer Tools → Services**, then copy the response into the `CONFIG` variable in `notebooks/simulate_cover.ipynb`.

| Field | Type | Required | Description |
|---|---|---|---|
| `config_entry_id` | config_entry | **yes** | The ACP config entry to export |

**Response shape:**

```json
{
  "export_version": 1,
  "name": "Living Room Blind",
  "cover_type": "cover_blind",
  "location": {
    "latitude": 52.37,
    "longitude": 4.89,
    "elevation": 5,
    "timezone": "Europe/Amsterdam"
  },
  "common": {
    "azimuth": 180,
    "fov_left": 90,
    "fov_right": 90,
    "distance_shaded_area": 0.5
  },
  "vertical": {
    "h_win": 2.1,
    "window_width": 1.4,
    "window_depth": 0.0,
    "sill_height": 0.0
  }
}
```

The `vertical`, `horizontal`, or `tilt` key is present depending on cover type.

```yaml
service: adaptive_cover_pro.export_config
data:
  config_entry_id: abc123def456abc123def456
```

---

### `export_all_config`

Writes the full `options` of **every loaded** Adaptive Cover Pro config entry to `adaptive_cover_pro_export.json` in your Home Assistant config directory, as a single lossless JSON snapshot — no per-cover `config_entry_id` needed. The file is written atomically, so a concurrent read never sees a partial write.

**Fields:** none.

**Response** (also returned as service-response data for confirmation in Developer Tools):

```json
{ "file": "/config/adaptive_cover_pro_export.json", "count": 3 }
```

**File contents:**

```json
{
  "export_version": 1,
  "exported_at": "2026-07-07T12:00:00+00:00",
  "entries": [
    {
      "entry_id": "01abc23def456...",
      "title": "Living Room Blind",
      "options": { "azimuth": 180, "fov_left": 90, "...": "..." }
    }
  ]
}
```

```yaml
service: adaptive_cover_pro.export_all_config
```

Run this before changing settings you might want to roll back, or to produce a file you'll hand-edit and feed to `import_config` below.

---

### `import_config`

Reads a JSON file previously written by `export_all_config` and applies each entry's `options` back onto the **matching live config entry** (matched by `entry_id`). An `entry_id` that doesn't correspond to a current Adaptive Cover Pro config entry is skipped, not created — this restores or overwrites an existing cover's settings, it does not clone a new cover into existence.

| Field | Type | Required | Description |
|---|---|---|---|
| `filename` | string | no | Path to the JSON file. Relative paths resolve against the HA config directory. Defaults to `adaptive_cover_pro_export.json` |

**Behavior:**

- **Full replace per entry.** Any option key present on the live entry but absent from the imported entry is dropped and reverts to its schema default on the next reload — export first and edit only the keys you want to change, rather than hand-writing a partial file from scratch.
- **Internal markers preserved.** `_`-prefixed migration-state keys already on the live entry are kept regardless of what the import file contains.
- **Partial validation.** Numeric keys are checked against the same min/max bounds the Options UI enforces; an out-of-range or non-numeric value records `"error: ..."` for that one entry without aborting the rest of the batch. Non-numeric options (booleans, selects, strings) are applied as-is and may still surface an error when the entry reloads.
- **Path safety.** The resolved file must stay inside the HA config directory — a path that escapes it raises a service error.

**Response:** a per-entry result dict, e.g. `{"01abc23def456...": "updated", "01xyz789...": "skipped"}`.

```yaml
service: adaptive_cover_pro.import_config
data:
  filename: adaptive_cover_pro_export.json
```

**Cloning a cover's settings onto another:** open the exported file, copy the source cover's `options` object over the target's `options` (leave the target's own `entry_id` untouched), save, then run `import_config`. This clones every geometry/behavior option in one shot. For copying just a few setting groups instead of the whole options set, use the Options UI's [Copy Settings to Other Covers](Copy-Settings-to-Other-Covers) flow.

---

## Configuration services

Sixteen typed services each own a cohesive slice of options (the fifteen below plus `set_venetian`, which sets the venetian sequencing options — `venetian_post_settle_hold`, `venetian_tilt_skip_above`, `venetian_tilt_skip_mode`, `venetian_backrotate_publish_lag`, `venetian_mode`). Fields not passed are left unchanged; fields passed as `null` are cleared.

---

### `set_position_limits`

Update default position, min/max position caps, open/close threshold, and inverse state.

| Field | Type | Range | Description |
|---|---|---|---|
| `default_height` | number | 0–100 % | Position when the sun is not visible |
| `min_position` | number | 0–99 % | Hard floor: cover will not go below this |
| `min_position_sun_tracking` | number | 0–99 % | Optional separate floor that applies only during sun tracking. When set, it overrides `min_position` on sun-tracking paths; leave it unset to use `min_position` everywhere |
| `max_position` | number | 1–100 % | Hard ceiling: cover will not go above this |
| `apply_limits_during_tracking_only` | boolean | – | `true` = min/max apply only during sun tracking; `false` = always enforced. Replaces the separate `enable_min_position` + `enable_max_position` booleans from v3 (the v3 keys still work via the migration shim). |
| `open_close_threshold` | number | 1–99 % | Position below which open/close-only covers are treated as closed |
| `inverse_state` | boolean | – | `true` = invert position (0 % = open, 100 % = closed) for covers that report state backwards |

```yaml
service: adaptive_cover_pro.set_position_limits
target:
  entity_id: cover.living_room_blind
data:
  default_height: 30
  min_position: 10
  max_position: 95
  apply_limits_during_tracking_only: false   # always enforce the floor
```

---

### `set_sunset_sunrise`

Update end-of-window position, sunset/sunrise time offsets, and Somfy "My" position behaviour.

| Field | Type | Range | Description |
|---|---|---|---|
| `sunset_position` | number | 0–100 % | Position at end of tracking window. `null` = fall back to `default_height` |
| `sunset_offset` | number | −120–120 min | Shift end-of-window trigger relative to actual sunset |
| `sunrise_offset` | number | −120–120 min | Shift start-of-window trigger relative to actual sunrise |
| `sunset_use_my` | boolean | – | `true` = use `my_position_value` instead of `sunset_position` |
| `my_position_value` | number | 1–99 % | Somfy "My" preset. Required when `sunset_use_my` is `true` or any custom position uses `use_my` |

**Validation:** `sunset_use_my: true` requires `my_position_value` to be set (either in the same call or already stored).

```yaml
# Drive sunset position from a sensor
service: adaptive_cover_pro.set_sunset_sunrise
target:
  device_id: abc123def456
data:
  sunset_position: >
    {{ 20 if is_state('binary_sensor.mosquitoes_active', 'on') else none }}
  sunset_offset: -15
```

Passing `none` for `sunset_position` clears the override so the cover falls back to `default_height` at end of window.

---

### `set_automation_timing`

Update position and time delta thresholds, tracking window start/end, and the return-to-sunset behaviour.

| Field | Type | Range | Description |
|---|---|---|---|
| `delta_position` | number | 1–90 % | Minimum position change before sending a cover command |
| `delta_time` | number | 2–60 min | Minimum time between cover commands |
| `start_time` | time | HH:MM:SS | Fixed start of tracking window. **Mutually exclusive** with `start_entity` |
| `start_entity` | entity | sensor, input_datetime | Entity whose state provides the start time. **Mutually exclusive** with `start_time` |
| `end_time` | time | HH:MM:SS | Fixed end of tracking window. **Mutually exclusive** with `end_entity` |
| `end_entity` | entity | sensor, input_datetime | Entity whose state provides the end time. **Mutually exclusive** with `end_time` |
| `return_sunset` | boolean | – | `true` = force-send `sunset_position` when the time window ends |

**Validation:** `start_time` and `start_entity` cannot both be set. Same constraint applies to `end_time` / `end_entity`.

```yaml
# Dynamic window driven by input_datetime helpers
service: adaptive_cover_pro.set_automation_timing
target:
  entity_id: cover.office_blind
data:
  start_entity: input_datetime.work_start
  end_entity: input_datetime.work_end
  delta_position: 5
  return_sunset: true
```

---

### `set_manual_override`

Update manual override duration, reset-on-window-start behaviour, and the detection threshold.

| Field | Type | Range | Description |
|---|---|---|---|
| `manual_override_duration` | duration | – | How long a manual move overrides ACP. Format: `{hours: 2}`, `{minutes: 30}`, etc. |
| `manual_override_reset` | boolean | – | `true` = clear any active override when the tracking window starts |
| `manual_threshold` | number | 0–99 % | Position change that triggers manual override detection. `null` = any movement qualifies |
| `manual_ignore_intermediate` | boolean | – | `true` = ignore opening/closing transitional states for detection purposes |

```yaml
service: adaptive_cover_pro.set_manual_override
target:
  entity_id: cover.living_room_blind
data:
  manual_override_duration:
    hours: 2
  manual_override_reset: true
  manual_threshold: 5   # ignore sub-5% nudges
```

---

### `set_force_override` *(deprecated)*

Legacy shim retained for backward compatibility. It writes `force_override_sensors` / `force_override_position` / `force_override_min_mode` into custom-position **slot 5**, pinned at safety priority 100, and logs a deprecation warning (#563). Prefer `set_custom_position` with `slot: 5`. Behaviour: when any listed sensor turns on, the cover moves to the fixed position outside the time window and bypassing the delta gates.

| Field | Type | Range | Description |
|---|---|---|---|
| `force_override_sensors` | list[binary_sensor] | – | Sensors that trigger the override. Empty list or `null` = disable |
| `force_override_position` | number | 0–100 % | Target position when a sensor is active |
| `force_override_min_mode` | boolean | – | `true` = treat position as a minimum floor rather than a fixed target |

```yaml
# Close blinds completely when projector is on
service: adaptive_cover_pro.set_force_override
target:
  entity_id: cover.living_room_blind
data:
  force_override_sensors:
    - binary_sensor.projector_on
  force_override_position: 0
  force_override_min_mode: false
```

---

### `set_custom_position`

Update one of ten independent custom-position slots. Each slot ties a binary sensor to a target position at a configurable pipeline priority.

| Field | Type | Range | Required | Description |
|---|---|---|---|---|
| `slot` | number | 1–10 | **yes** | Which slot to update |
| `sensor` | binary_sensor | – | no | Trigger sensor. Set both `sensor` and `position` together, or `null` both to clear the slot |
| `position` | number | 0–100 % | no | Target position when sensor is active |
| `priority` | number | 1–99 | no | Pipeline priority (default 77). Higher = evaluated earlier |
| `min_mode` | boolean | – | no | `true` = treat position as a minimum floor |
| `use_my` | boolean | – | no | `true` = use `my_position_value` instead of `position` |

**Validation:** `sensor` and `position` are all-or-nothing; you can't set one without the other.

```yaml
# Slot 1: nap time — lower blinds when sleeping
service: adaptive_cover_pro.set_custom_position
target:
  entity_id: cover.bedroom_blind
data:
  slot: 1
  sensor: input_boolean.nap_time
  position: 5
  priority: 80   # beats solar (40); does NOT move a cover already held by manual override —
                 # that needs a priority strictly above manual's (81+). See Manual-Override.
```

```yaml
# Clear slot 2
service: adaptive_cover_pro.set_custom_position
target:
  entity_id: cover.bedroom_blind
data:
  slot: 2
  sensor: null
  position: null
```

---

### `set_occupancy`

Configure the sensors, media players, and timeout that drive **Occupancy Detection**. While any source reports the space as occupied, the cover positions normally; once every source has been clear for `occupancy_timeout` seconds, the occupancy-timeout handler (priority 75) may apply its own position.

| Field | Type | Range | Description |
|---|---|---|---|
| `occupancy_sensors` | list[binary_sensor] | motion/occupancy/presence | Binary sensors indicating occupancy. Empty list = disable this source |
| `occupancy_media_players` | list[media_player] | | Media players treated as occupancy — any player that is not `off` counts as occupied. Empty list = disable this source |
| `occupancy_timeout` | number | 30–3600 s | Seconds to wait after occupancy clears before applying the occupancy-timeout position |

```yaml
service: adaptive_cover_pro.set_occupancy
target:
  entity_id: cover.office_blind
data:
  occupancy_sensors:
    - binary_sensor.office_motion
    - binary_sensor.office_presence
  occupancy_media_players:
    - media_player.office_tv
  occupancy_timeout: 600   # 10 minutes
```

```yaml
# Disable occupancy detection entirely
service: adaptive_cover_pro.set_occupancy
target:
  entity_id: cover.office_blind
data:
  occupancy_sensors: []
  occupancy_media_players: []
```

> **Renamed in v2026.8.0.** This feature was called *Motion Override* through v2026.7.x. It has always reacted to presence sensors and, since media-player support landed, to whether a TV is on — "motion" undersold it, so the UI, the decision trace, and this service now say **Occupancy Detection**. The stored option keys are still `motion_sensors`, `motion_timeout`, and friends, so nothing in your config changes.

#### `set_motion` (deprecated)

`set_motion` still works and still targets the same options, but it only reaches the sensors and the timeout — it has no media-player field. It logs a deprecation warning on every call and will be removed in a future major release. Migrate by renaming the fields:

| `set_motion` | `set_occupancy` |
|---|---|
| `motion_sensors` | `occupancy_sensors` |
| `motion_timeout` | `occupancy_timeout` |
| — | `occupancy_media_players` |

---

### `set_light_cloud`

Update light/cloud inputs: weather entity, sunny-state filter, lux sensor, irradiance sensor, cloud coverage sensor, and cloud suppression toggle.

| Field | Type | Range | Description |
|---|---|---|---|
| `weather_entity` | weather entity | – | Weather entity for condition readings. `null` = none |
| `weather_state` | list[string] | see options below | Weather condition states considered "sunny" |
| `lux_entity` | sensor (illuminance) | – | Illuminance sensor. `null` = none |
| `lux_threshold` | number | 0–100 000 lux | Lux above which the cover is considered in direct sunlight |
| `irradiance_entity` | sensor (irradiance) | – | Solar irradiance sensor. `null` = none |
| `irradiance_threshold` | number | 0–2000 W/m² | W/m² above which the cover is in direct sunlight |
| `cloud_coverage_entity` | sensor | – | Sensor reporting cloud coverage %. `null` = none |
| `cloud_coverage_threshold` | number | 0–100 % | Above this % the sky is considered overcast |
| `cloud_suppression` | boolean | – | `true` = suppress solar positioning when cloud coverage exceeds threshold |

**`weather_state` options:** `clear-night`, `clear`, `cloudy`, `fog`, `hail`, `lightning`, `lightning-rainy`, `partlycloudy`, `pouring`, `rainy`, `snowy`, `snowy-rainy`, `sunny`, `windy`, `windy-variant`, `exceptional`

```yaml
service: adaptive_cover_pro.set_light_cloud
target:
  entity_id: cover.south_blind
data:
  lux_entity: sensor.living_room_lux
  lux_threshold: 50000
  cloud_coverage_entity: sensor.openweathermap_cloud_coverage
  cloud_coverage_threshold: 70
  cloud_suppression: true
```

---

### `set_climate`

Enable climate-aware positioning and configure the temperature thresholds, outdoor temperature override, presence entity, and insulation behaviour.

| Field | Type | Range | Description |
|---|---|---|---|
| `climate_mode` | boolean | – | Master toggle for temperature-aware positioning |
| `temp_entity` | climate or sensor | – | Indoor temperature source. `null` = none |
| `temp_low` | number | 0–90 ° | Below this = winter strategy. Must be < `temp_high` |
| `temp_high` | number | 0–90 ° | Above this = summer strategy. Must be > `temp_low` |
| `outside_temp` | sensor | – | Outdoor temperature sensor. `null` = none |
| `outside_threshold` | number | 0–100 ° | Outdoor temp above which summer strategy is forced |
| `presence_entity` | device_tracker / zone / binary_sensor / input_boolean | – | Occupancy indicator. `null` = none |
| `transparent_blind` | boolean | – | `true` = treat the blind as semi-transparent for climate calculations |
| `winter_close_insulation` | boolean | – | `true` = fully close the cover on cold days to improve insulation |

**Validation:** `temp_low` must be strictly less than `temp_high`.

```yaml
service: adaptive_cover_pro.set_climate
target:
  entity_id: cover.living_room_blind
data:
  climate_mode: true
  temp_entity: sensor.living_room_temperature
  temp_low: 18
  temp_high: 24
  outside_temp: sensor.outside_temperature
  outside_threshold: 28
  presence_entity: input_boolean.someone_home
```

---

### `set_weather_safety`

Configure the weather-safety handler, which overrides automatic control to protect covers from wind and rain damage. This handler runs at priority 90, above manual override and sun tracking.

| Field | Type | Range | Description |
|---|---|---|---|
| `weather_bypass_auto_control` | boolean | – | `true` = weather override ignores the Automatic Control toggle |
| `weather_wind_speed_sensor` | sensor | – | Wind speed sensor. `null` = none |
| `weather_wind_direction_sensor` | sensor | – | Wind direction sensor (degrees). `null` = none |
| `weather_wind_speed_threshold` | number | 0–200 | Speed above which the cover retracts (units must match sensor) |
| `weather_wind_direction_tolerance` | number | 5–180 ° | Degrees either side of the window azimuth within which wind is a threat |
| `weather_rain_sensor` | sensor | – | Rain accumulation sensor. `null` = none |
| `weather_rain_threshold` | number | 0–100 | Accumulation above which the cover retracts |
| `weather_is_raining_sensor` | binary_sensor | – | Active-rain indicator. `null` = none |
| `weather_is_windy_sensor` | binary_sensor | – | Dangerous-wind indicator. `null` = none |
| `weather_severe_sensors` | list[binary_sensor] | – | Severe weather indicators (OR logic). Empty list = none |
| `weather_override_position` | number | 0–100 % | Position to move to when a weather condition triggers |
| `weather_override_min_mode` | boolean | – | `true` = treat position as a minimum floor |
| `weather_timeout` | number | 0–3600 s | Seconds to wait after conditions clear before resuming automatic control |
| `weather_outside_window` | boolean | – | `true` (default) = weather keeps acting after the time window closes, outranking the end-of-window and sunset positions. `false` = confine weather response to the start/end window. See [Weather Safety](Configuration-Weather-Safety) |

```yaml
service: adaptive_cover_pro.set_weather_safety
target:
  area_id: patio
data:
  weather_wind_speed_sensor: sensor.wind_speed
  weather_wind_speed_threshold: 40
  weather_wind_direction_sensor: sensor.wind_bearing
  weather_wind_direction_tolerance: 45
  weather_is_raining_sensor: binary_sensor.rain_detected
  weather_override_position: 0   # fully retract
  weather_timeout: 300           # wait 5 min after clear
  weather_bypass_auto_control: true
```

---

### `set_sun_tracking`

Update azimuth, sun acceptance angle, elevation limits, shaded-area distance, and the sun-tracking master toggle.

| Field | Type | Range | Description |
|---|---|---|---|
| `enable_sun_tracking` | boolean | – | Master toggle for solar-position-based cover control |
| `azimuth` | number | 0–359 ° | Compass direction the window faces |
| `fov_left` | number | 0–180 ° | Degrees left of the azimuth within which the sun affects this cover |
| `fov_right` | number | 0–180 ° | Degrees right of the azimuth within which the sun affects this cover |
| `min_elevation` | number | 0–90 ° | Sun elevation below which the cover is not moved. `null` = no minimum |
| `max_elevation` | number | 0–90 ° | Sun elevation above which the cover is fully opened. `null` = no maximum |
| `distance_shaded_area` | number | 0.1–50 m | Distance from the window to the edge of the shaded area |

```yaml
service: adaptive_cover_pro.set_sun_tracking
target:
  entity_id: cover.south_blind
data:
  enable_sun_tracking: true
  azimuth: 195
  fov_left: 70
  fov_right: 70
  min_elevation: 5
  distance_shaded_area: 0.5
```

---

### `set_blind_spot`

Define an angular zone within the sun acceptance angle where the sun position produces glare that the cover cannot fully block (e.g. when a wall cuts off part of the window at certain sun angles). Angles are measured **inward from your FOV left boundary**, not from the window azimuth.

| Field | Type | Range | Description |
|---|---|---|---|
| `blind_spot` | boolean | – | `true` = blind spot zone is active |
| `blind_spot_left` | number | 0–359 ° | Left edge of the zone in degrees inward from FOV left boundary |
| `blind_spot_right` | number | 1–360 ° | Right edge of the zone. Must be > `blind_spot_left` |
| `blind_spot_elevation` | number | 0–90 ° | Max sun elevation for the zone to apply. `null` = always apply |

**Validation:** `blind_spot_right` must be strictly greater than `blind_spot_left`.

```yaml
service: adaptive_cover_pro.set_blind_spot
target:
  entity_id: cover.east_blind
data:
  blind_spot: true
  blind_spot_left: 10
  blind_spot_right: 35
  blind_spot_elevation: 30
```

---

### `set_interpolation`

Map the calculated position through a lookup table before it's sent to the cover. Useful for covers whose motor response is non-linear.

| Field | Type | Range | Description |
|---|---|---|---|
| `interp` | boolean | – | `true` = apply interpolation mapping to the calculated position |
| `interp_start` | number | 0–100 % | Calculated position at which interpolation begins. `null` = none |
| `interp_end` | number | 0–100 % | Calculated position at which interpolation ends. `null` = none |
| `interp_list` | list[string] | – | Input positions for the lookup table (e.g. `["0","25","50","75","100"]`) |
| `interp_list_new` | list[string] | – | Output positions mapped from `interp_list` (must be same length) |

```yaml
service: adaptive_cover_pro.set_interpolation
target:
  entity_id: cover.living_room_blind
data:
  interp: true
  interp_list: ["0", "25", "50", "75", "100"]
  interp_list_new: ["0", "20", "45", "70", "100"]
```

---

### `set_geometry`

Update cover geometry dimensions. Supply only the fields that apply to your cover type; invalid cross-type fields are rejected.

**Vertical blind fields**

| Field | Type | Range | Description |
|---|---|---|---|
| `window_height` | number | 0.1–50 m | Window height |
| `window_width` | number | 0.1–50 m | Window width |
| `window_depth` | number | 0–5 m | Window reveal depth (affects sun penetration calculation) |
| `sill_height` | number | 0–50 m | Height from floor to window sill (affects effective shading height) |

**Awning fields**

| Field | Type | Range | Description |
|---|---|---|---|
| `window_height` | number | 0.1–50 m | Window height (shared with vertical) |
| `length_awning` | number | 0.3–6 m | Awning projection length |
| `angle` | number | 0–45 ° | Awning tilt angle |

**Tilt blind fields**

| Field | Type | Range | Description |
|---|---|---|---|
| `slat_depth` | number | 0.1–15 cm | Venetian slat depth |
| `slat_distance` | number | 0.1–15 cm | Distance between slats |
| `tilt_mode` | select | `mode1`, `mode2` | Slat angle calculation mode |

```yaml
# Vertical blind
service: adaptive_cover_pro.set_geometry
target:
  entity_id: cover.bedroom_blind
data:
  window_height: 2.1
  window_width: 1.4
  window_depth: 0.08
  sill_height: 0.9

# Awning
service: adaptive_cover_pro.set_geometry
target:
  entity_id: cover.patio_awning
data:
  window_height: 2.4
  length_awning: 3.5
  angle: 15
```

---

### `set_option`

Generic escape hatch: update any single option by its internal key name. Identity keys (`name`, `mode`, `group`, `linked_device_id`) are rejected. This bypasses the typed cross-field schemas and performs only per-key validation, so prefer a typed service when one exists.

| Field | Type | Required | Description |
|---|---|---|---|
| `option` | string | **yes** | Internal option key (e.g. `default_percentage`, `sunset_position`) |
| `value` | string | **yes** | New value. Pass `null` to clear an optional field |

```yaml
# Use when a new option has shipped but isn't yet wrapped by a typed service
service: adaptive_cover_pro.set_option
target:
  entity_id: cover.living_room_blind
data:
  option: "some_new_option_key"
  value: "42"
```

---

## Common patterns

### Seasonal default position

```yaml
# Change default height based on season via an input_select
automation:
  - alias: ACP — seasonal default height
    trigger:
      - platform: state
        entity_id: input_select.season
    action:
      - service: adaptive_cover_pro.set_position_limits
        target:
          area_id: living_room
        data:
          default_height: >
            {% set s = states('input_select.season') %}
            {{ 20 if s == 'winter' else 50 if s == 'spring' else 30 }}
```

---

### Weather-driven awning retract

```yaml
# Retract awning on high wind; restore after 5 minutes once wind drops
automation:
  - alias: ACP — wind safety
    trigger:
      - platform: numeric_state
        entity_id: sensor.wind_speed
        above: 45
    action:
      - service: adaptive_cover_pro.set_weather_safety
        target:
          entity_id: cover.patio_awning
        data:
          weather_wind_speed_sensor: sensor.wind_speed
          weather_wind_speed_threshold: 45
          weather_override_position: 0
          weather_timeout: 300
```

---

### Update all covers in a room at once

```yaml
# Push new sun tracking settings to every cover in the conservatory
service: adaptive_cover_pro.set_sun_tracking
target:
  area_id: conservatory
data:
  enable_sun_tracking: true
  azimuth: 210
  fov_left: 60
  fov_right: 60
```

---

### Clearing a field back to its default

```yaml
# Remove the sunset_position override — cover will use default_height at end of window
service: adaptive_cover_pro.set_sunset_sunrise
target:
  entity_id: cover.living_room_blind
data:
  sunset_position: null
```

---

### Custom position from a scene/activity sensor

```yaml
# Slot 1: movie time — lower living room blind when film is playing
service: adaptive_cover_pro.set_custom_position
target:
  entity_id: cover.living_room_blind
data:
  slot: 1
  sensor: binary_sensor.tv_playing_film
  position: 10
  priority: 82
```

---

### Disable/re-enable on vacation

```yaml
automation:
  - alias: ACP — disable on departure
    trigger:
      - platform: state
        entity_id: input_boolean.on_vacation
        to: "on"
    action:
      - service: adaptive_cover_pro.integration_disable
        target:
          area_id: whole_house

  - alias: ACP — re-enable on return
    trigger:
      - platform: state
        entity_id: input_boolean.on_vacation
        to: "off"
    action:
      - service: adaptive_cover_pro.integration_enable
        target:
          area_id: whole_house
```

---

## Validation errors

If a service call fails with a validation error, nothing is saved. Common mistakes:

| Error | Cause | Fix |
|---|---|---|
| `temp_low must be less than temp_high` | `temp_low` ≥ `temp_high` | Ensure low < high (e.g. 18 and 24) |
| `sensor and position must both be set or both null` | `set_custom_position` with only one of the pair | Set both `sensor` and `position`, or pass `null` for both |
| `start_time and start_entity are mutually exclusive` | Both `start_time` and `start_entity` supplied | Remove one |
| `end_time and end_entity are mutually exclusive` | Both `end_time` and `end_entity` supplied | Remove one |
| `sunset_use_my requires my_position_value` | `sunset_use_my: true` but no value stored | Add `my_position_value` to the same call |
| `blind_spot_right must be greater than blind_spot_left` | Right ≤ left | Swap or increase `blind_spot_right` |
| `field X is not valid for cover type Y` | e.g. `slat_depth` on a vertical blind | Use only the fields for your cover type (see `set_geometry`) |
| `option X is an identity key and cannot be changed` | Trying to change `name`, `mode`, `group`, or `linked_device_id` via `set_option` | Use the Options UI for these fields |
| `<Cover type> cover <entity> does not support the 'tilt' axis` | `set_axes` (or `set_tilt`) targeting an axis the cover lacks, e.g. `tilt` on a position-only blind | Request only axes the cover has — check the `cover_discovery` sensor attribute |
| `set_axes requires at least one axis in 'axes'` | `set_axes` called with an empty `axes` map | Include at least `position` or `tilt` |

---

## Direct control services

Besides the option-mutation services above, the integration registers a few services that act on the covers directly rather than on stored configuration.

### `stop`

Sends `cover.stop_cover` to targeted covers that are currently moving (capability-checked). Unlike `emergency_stop`, it does **not** disable the integration.

**Fields:** none (target only)

### `engage_manual_override`

Engages (or extends) manual override on the targeted covers **without sending any cover command** — automatic control pauses and the cover holds exactly where it is. This covers two cases a manual nudge can't: pinning a cover that is already at the position you want, and extending an override that is about to expire without moving the cover twice (#793).

| Field | Type | Required | Description |
|---|---|---|---|
| `end_time` | datetime | no | Absolute time the override should end. See [Timezone behavior](Runtime-Configuration-Services#timezone-behavior) below. Wins over `duration` when both are given and it is valid and in the future. |
| `duration` | duration | no | Extend an active override by this much, or engage fresh for this long if none is active. Always relative to now — no timezone concerns. Ignored when a valid future `end_time` is given. |

With neither field set, the override runs for the configured default duration (`manual_override_duration`, see [set_manual_override](Runtime-Configuration-Services#set_manual_override)).

#### Engage vs. extend

- **No override active:** `duration` engages a fresh override lasting exactly that long; no fields engages for the configured default.
- **Override already active:** `duration` **extends** the current end time by that amount — it adds to the existing end rather than restarting the clock, so repeated calls keep pushing the end further out.
- A valid future `end_time` sets an absolute end, replacing whatever end was previously in effect.
- A past or unparseable `end_time` is **silently ignored** — the call falls through to the `duration` rule, then to the default duration. There is no error or log, so if an override doesn't last as long as you expected, check the `end_time` value you sent for a parsing or timezone problem first.

#### Timezone behavior

An `end_time` with no UTC offset (no trailing `Z` or `+HH:MM`) is interpreted as **UTC**, not your Home Assistant instance's local timezone.

This matters most in Developer Tools → Actions: the date/time picker submits the value you type without an offset, so it is treated as UTC. If you are east of UTC (e.g. Europe), the override ends *later* than the wall-clock time you typed; west of UTC, *earlier*.

To specify a local time, pass an ISO 8601 string with an explicit offset, or render one with a template — `now()` in Home Assistant templates is timezone-aware in your configured local zone, and `.isoformat()` keeps the offset:

```yaml
# Hold until 22:00 local time in a UTC+2 zone
service: adaptive_cover_pro.engage_manual_override
target:
  entity_id: cover.living_room_blind
data:
  end_time: "2026-07-04T22:00:00+02:00"
```

```yaml
# Hold for 2 hours from now, timezone-safe
service: adaptive_cover_pro.engage_manual_override
target:
  entity_id: cover.living_room_blind
data:
  end_time: "{{ (now() + timedelta(hours=2)).isoformat() }}"
```

When you just mean "N hours or minutes from now", prefer `duration` — it has no timezone dimension at all:

```yaml
service: adaptive_cover_pro.engage_manual_override
target:
  entity_id: cover.living_room_blind
data:
  duration:
    hours: 2
```

#### Verifying what you got

`sensor.{device_name}_manual_override_end_time` (see [Entities](Entities)) is a timestamp sensor, so the frontend always displays it in your local timezone regardless of how you specified `end_time` — check it after the call to confirm the override ends when you expect. `binary_sensor.{device_name}_manual_override` turns `on` as soon as the call is processed.

### `set_position`

Applies a user position to targeted covers, routed through the same path as a manual move (so it engages manual-override handling and respects safety-priority custom-position and weather floors).

| Field | Type | Range | Required | Description |
|---|---|---|---|---|
| `position` | number | 0–100 % | **yes** | Target cover position |

### `set_tilt`

Applies a tilt position to targeted covers that support tilt.

| Field | Type | Range | Required | Description |
|---|---|---|---|---|
| `tilt_position` | number | 0–100 % | **yes** | Target tilt position |

### `set_axes`

Sets one or more control axes (position and/or tilt) on the targeted covers in a single call, so you can move a dual-axis cover to a height *and* a slat tilt without juggling separate `set_position` and `set_tilt` calls. Each requested axis is introspected against the cover's own axis set and dispatched through the same path as the single-axis services, so manual-override handling and the safety-priority position/weather floors apply exactly as they do for `set_position` / `set_tilt`.

| Field | Type | Range | Required | Description |
|---|---|---|---|---|
| `axes` | object | – | **yes** | Map of axis targets. Include only the axes you want to move — keys are `position` and/or `tilt`, each value `0–100 %` |
| `force` | boolean | – | no | `true` skips manual-override engagement. Default `false`, so a call engages manual override like a dashboard slider |

Requesting an axis the cover does not support rejects the **whole** call (see [Validation errors](Runtime-Configuration-Services#validation-errors)) rather than silently moving only the axes that are supported — a position-only blind rejects a `tilt` target, while a venetian accepts both.

```yaml
# Move a venetian blind to 60 % height and 30 % slat tilt in one call
service: adaptive_cover_pro.set_axes
target:
  entity_id: cover.living_room_venetian
data:
  axes:
    position: 60
    tilt: 30
```

```yaml
# Position only, skipping manual-override engagement
service: adaptive_cover_pro.set_axes
target:
  entity_id: cover.kitchen_awning
data:
  axes:
    position: 40
  force: true
```

Which axes a cover actually has is discoverable at runtime without a service call: the control-status sensor exposes a `cover_discovery` attribute alongside `cover_type`, listing each axis with its label, range, capability flag, and `supported` state. `set_position` and `set_tilt` remain as thin single-axis wrappers over the same path, so existing automations keep working unchanged.

### `get_diagnostics`

Returns the current diagnostic snapshot for targeted instances as service-response data (usable from Developer Tools → Actions or a `response_variable` in an automation).

**Fields:** none (target only)
