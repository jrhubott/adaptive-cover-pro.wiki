## Runtime Configuration Services

Adaptive Cover Pro exposes services under the `adaptive_cover_pro` domain so automations, scripts, and templates can change integration settings at runtime without opening the Options UI. The full service schema lives in [`services.yaml`](custom_components/adaptive_cover_pro/services.yaml).

**Semantics common to every service**

- **Persistent.** Changes are written into `config_entry.options` and survive Home Assistant restarts.
- **Reloading.** After a successful call the integration is reloaded automatically, so the new setting takes effect on the next update cycle.
- **Null clears.** Pass `null` to any optional field to remove it from options (the next reload reverts to the schema default).
- **Targeting.** Every service accepts the standard Home Assistant `target:` block — `entity_id`, `device_id`, or `area_id`. Non-ACP entities in the target are silently ignored.
- **Cross-field validation.** Each service validates internal consistency before saving: blind-spot distance ordering, temperature threshold ordering (`temp_low < temp_high`), custom position slot completeness, time-window start/end mutual exclusion with entity-driven equivalents, and the sunset/my-position dependency. Failed validation raises a service error; no partial writes.

### Integration-level services

These four operate on the integration as a whole rather than a single option.

| Service | What it does |
|---|---|
| `adaptive_cover_pro.integration_enable` | Re-enables targeted instances. Covers stay where they are; positioning resumes on the next update cycle. |
| `adaptive_cover_pro.integration_disable` | Disables targeted instances. In-flight ACP moves are stopped immediately; timers cancel and reconciliation state clears. |
| `adaptive_cover_pro.emergency_stop` | **Panic button.** Sends `cover.stop_cover` to every cover that is actively **opening or closing** on targeted instances (capability-checked), then disables the integration. Stationary covers are not sent `stop_cover` — this prevents Somfy "My" / favorite-position triggers on motors that move to a preset when stopped while idle. With no target, acts on all ACP instances. |
| `adaptive_cover_pro.export_config` | Returns the cover configuration as JSON for use in the simulation notebook. Call from **Developer Tools → Services**, then copy the response into the `CONFIG` variable in `notebooks/simulate_cover.ipynb`. |

### Runtime configuration services (v2.18.0)

Fifteen typed services each own a cohesive slice of options. Fields not passed are left unchanged; fields passed as `null` are cleared.

| Service | Touches |
|---|---|
| `set_position_limits` | `default_height`, `min_position`, `max_position`, `enable_min_position`, `enable_max_position`, `open_close_threshold`, `inverse_state` |
| `set_sunset_sunrise` | `sunset_position`, `sunset_offset`, `sunrise_offset`, `sunset_use_my`, `my_position_value` |
| `set_automation_timing` | `delta_position`, `delta_time`, `start_time`/`start_entity`, `end_time`/`end_entity`, `return_sunset` |
| `set_manual_override` | `manual_override_duration`, `manual_override_reset`, `manual_threshold`, `manual_ignore_intermediate` |
| `set_force_override` | `force_override_sensors`, `force_override_position`, `force_override_min_mode` |
| `set_custom_position` | One slot (1–4): `sensor`, `position`, `priority`, `min_mode`, `use_my` |
| `set_motion` | `motion_sensors`, `motion_timeout` |
| `set_light_cloud` | `weather_entity`, `weather_state`, `lux_entity`/`lux_threshold`, `irradiance_entity`/`irradiance_threshold`, `cloud_coverage_entity`/`cloud_coverage_threshold`, `cloud_suppression` |
| `set_climate` | `climate_mode`, `temp_entity`, `temp_low`/`temp_high`, `outside_temp`/`outside_threshold`, `presence_entity`, `transparent_blind`, `winter_close_insulation` |
| `set_weather_safety` | All wind/rain/severe-weather override inputs, override position, min mode, and clear timeout |
| `set_sun_tracking` | `enable_sun_tracking`, `set_azimuth`, `fov_left`/`fov_right`, `min_elevation`/`max_elevation`, `distance_shaded_area` |
| `set_blind_spot` | `blind_spot`, `blind_spot_left`/`blind_spot_right`, `blind_spot_elevation` |
| `set_interpolation` | `interp`, `interp_start`/`interp_end`, `interp_list`, `interp_list_new` |
| `set_geometry` | Cover-type-aware: window height/width/depth/sill (vertical), awning length/angle (horizontal), slat depth/distance/tilt mode (tilt). Invalid cross-type fields are rejected. |
| `set_option` | **Generic escape hatch** — update any single option by key name. Identity keys (`name`, `mode`, `group`, `linked_device_id`) are rejected. |

**Example — drive sunset position from a mosquito sensor**

```yaml
# Lower the blinds at dusk only when mosquitoes are out.
automation:
  - alias: ACP — mosquito-aware sunset position
    trigger:
      - platform: state
        entity_id: binary_sensor.mosquitoes_active
    action:
      - service: adaptive_cover_pro.set_sunset_sunrise
        target:
          device_id: abc123def456
        data:
          sunset_position: >
            {{ 20 if is_state('binary_sensor.mosquitoes_active', 'on') else none }}
          sunset_offset: -15
```

Passing `null` (rendered as `none` in Jinja) for `sunset_position` clears the override so the cover falls back to `default_height` at end of window.

**When to reach for `set_option`**

`set_option` is the lower-level escape hatch for a single key not covered by the typed services — rare, since the typed services cover the full options surface. Use it when a brand-new option has shipped in the code but hasn't yet been wrapped by a typed service, or when scripting a one-off tweak from Developer Tools. Because it bypasses the typed schemas, it performs only the minimum safety checks (identity-key rejection + per-key validation); prefer a typed service when one exists.
