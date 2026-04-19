## Troubleshooting

When a cover is at an unexpected position, use the diagnostic sensors to trace exactly why.

### Step 1 — Check the Decision Trace

The `sensor.{device_name}_decision_trace` sensor is the starting point. Its **state** tells you which pipeline handler won control:

| State | Meaning |
|-------|---------|
| `solar` | Sun is in the window's field of view; cover follows sun tracking |
| `default` | Sun is outside the field of view, elevation limits, or blind spot; cover is at default position |
| `manual_override` | You manually adjusted the cover; automatic control is paused |
| `force_override` | A safety binary sensor (rain, wind, etc.) is active; cover is at override position |
| `motion_timeout` | No motion detected after the configured timeout; cover returned to default |
| `summer` | Climate mode: temperature above max comfort threshold; cover closed to block heat |
| `winter` | Climate mode: temperature below min comfort threshold; cover opened for solar heating |

The **`trace` attribute** lists every handler evaluated — including why each one passed or was skipped — so you can see the full priority chain.

### Step 2 — Check the Target Position Attributes

The `sensor.{device_name}_cover_position` sensor (displayed as **Target Position**) exposes two attributes that tell you more:

- **`reason`** — which pipeline rule claimed control and why (e.g. `"no active condition — default position 100%"`)
- **`position_explanation`** — where the final number came from after the pipeline decided (e.g. `"Sun Tracking (67%) → Max Position Limit → 80%"`)

Together these answer "who won?" and "where did this specific number come from?"

You can also check `actual_positions` and `all_at_target` on this same sensor to see whether each cover has actually reached the target position yet.

### Step 3 — Cover Isn't Moving When You Expect It To

Check `sensor.{device_name}_last_skipped_action`. Its **state** is the machine-readable reason the most recent automatic move was suppressed:

| State | Meaning |
| ----- | ------- |
| `delta_too_small` | Change less than the configured minimum delta. Check `position_delta` vs. `min_delta_required` attributes. |
| `time_delta_too_small` | Not enough time since the last move. Check `elapsed_minutes` vs. `time_threshold_minutes` attributes. |
| `manual_override` | Automatic control is paused because a manual move was detected. |
| `auto_control_off` | The Automatic Control switch is off. |
| `no_capable_service` | No usable HA service found for this cover entity. |
| `service_call_failed` | HA service call was sent but threw an error. Check the HA logs. |

The `current_position` attribute shows where the cover actually was when the skip occurred, and `trigger` shows what initiated the attempt (`solar`, `startup`, `sunset`, etc.).

### Step 4 — Climate Mode Behavior

If the decision trace shows `summer`, `winter`, or the cover is at an unexpected position while climate mode is enabled, check `sensor.{device_name}_climate_status`:

- **State** — `Summer Mode`, `Winter Mode`, or `Intermediate`
- **`active_temperature`** — the temperature value driving the decision
- **`is_presence`** — whether occupancy is currently detected
- **`is_sunny`** / **`lux_active`** / **`irradiance_active`** — current light condition readings

> **v2.18.0 (#231):** when climate mode is on, presence is detected, and the sun is active, the `glare_zone` handler (priority 45) now runs — previously the climate handler's `GLARE_CONTROL` branch short-circuited to solar, blocking glare zones entirely. If a decision trace shows `glare_zone` where you used to see `solar`, this is the fix in action.

### Step 5 — Force Override Active

If the decision trace shows `force_override`, check `sensor.{device_name}_force_override_triggers`. The **`per_sensor` attribute** shows every configured binary sensor and its current state. Any sensor reporting `on` will override automatic control and move covers to the configured override position.

### Step 6 — Motion Control Unexpected

If motion control is configured and behavior is unexpected, check `sensor.{device_name}_motion_status`:

- **State** — `motion_detected`, `timeout_pending`, `no_motion`, or `waiting_for_data`
- **`motion_timeout_end_time`** — when the current timeout will fire
- **`last_motion_time`** — timestamp of the most recent detected motion

### Step 7 — Position Doesn't Match the Calculation

If the cover moved but not to the expected position, check the `sun_position` and `cover_position` sensors:

- **`sensor.{device_name}_sun_position`** — check `gamma` (angle of sun relative to window normal) and `elevation`. High `gamma` values (>45°) and low elevations (<10°) trigger automatic safety margins that extend the blind further.
- **`raw_calculated_position`** on `cover_position` — the geometric position before limits, climate adjustments, or margins. Compare to the actual cover position to see the effect of safety margins, min/max limits, or interpolation.

**Tilt-only covers (v2.18.0, #234).** Some covers — common with Z-Wave venetian blinds and certain KNX actuators — support `SET_TILT_POSITION` but not `SET_POSITION`. Earlier versions mis-routed these through `open_cover`/`close_cover` because routing relied on the configured `sensor_type` rather than per-entity capabilities; the result was a two-minute reconciliation retry loop where the integration kept sending position commands the motor couldn't acknowledge. Cover Pro now inspects each cover's `supported_features` and auto-routes tilt-only covers through `set_cover_tilt_position`. If you still see routing oddities, confirm the cover's `supported_features` bitmask exposes `SET_TILT_POSITION`. Covers that temporarily report `STATE_UNKNOWN` (common on Z-Wave after restart) now still pass the capability check as long as `supported_features` is populated.

**Debug toggles without the UI.** Most debug-relevant options (enable/disable integration, motion/climate/cloud toggles, delta thresholds, custom position slots) can be flipped from an automation using the [Runtime Configuration Services](Runtime-Configuration-Services) instead of the options flow — useful when reproducing an issue on a live install.

### Enable Debug Logging

For the deepest detail, enable debug logging in `configuration.yaml`:

```yaml
logger:
  default: warning
  logs:
    custom_components.adaptive_cover_pro: debug
```

Restart Home Assistant and check **Settings → System → Logs**. With debug logging active you will see detailed entries such as:

```
Position explanation changed: Sun tracking (45%) → Climate: Winter Heating → 100%
Skipping cover.living_room_blind: position delta too small
Vertical calc: elev=32.5°, gamma=18.3°, dist=2.500→2.500, base=1.234, margin=1.000, clipped=1.234
Sun visibility transition detected: ON → OFF (sun left field of view)
```

Each log entry is prefixed with the device name so you can filter by device in multi-instance setups.

### Debug Mode (No YAML Required)

For targeted troubleshooting — especially manual override detection issues — use the built-in **Debug Mode** instead of editing `configuration.yaml`.

**How to enable:**
1. Open the integration options → scroll to **Admin** → select **🔍 Debug & Diagnostics**
2. Toggle **Enable Debug Mode** on
3. Select which **Log Categories** to trace:
   - **Manual Override** — detection decisions, grace period, wait-for-target (most useful for "cover won't respect manual control" issues)
   - **Reconciliation** — the 1-minute position retry loop
   - **Pipeline** — the priority handler chain decisions
   - **Motion** — motion sensor events and timeout state
4. Adjust the **event buffer size** if needed (default 50 events, up to 200)
5. Save

**What it does:**
- Selected categories are logged at **INFO level**, so they appear in the HA log without the global debug setting
- A rolling ring buffer of manual-override decisions is kept in memory and included in every diagnostics download

**How to collect a bug report:**
1. Enable Debug Mode and select the relevant categories
2. Reproduce the issue (move the cover manually, wait for incorrect behavior)
3. Go to **Settings → Devices & Services → Adaptive Cover Pro** → select the affected cover → **Download Diagnostics**
4. Attach the downloaded JSON to the GitHub issue

The most useful sections in the diagnostics JSON are:
- `manual_override_history` — every override decision: set / reset / rejected, with position values, threshold, and reason
- `cover_command_state` — per-entity snapshot of `target_call`, `wait_for_target`, retry count, safety target, and last command time

**When to disable:** Turn Debug Mode off after collecting data — INFO-level logs are persistent and the ring buffer uses a small amount of memory per event.

**Privacy:** Diagnostics contain entity IDs and position history but no credentials or location data — safe to attach to public GitHub issues.
