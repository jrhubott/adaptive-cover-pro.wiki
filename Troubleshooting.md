## Troubleshooting

> **Update first.** Many known issues are fixed in the latest release. Before diving into diagnostics, confirm you're on the latest version: **Settings → Devices & Services → Adaptive Cover Pro → version**.

When a cover is at an unexpected position, use the diagnostic sensors to trace exactly why.

> For a per-sensor / per-attribute reference of everything mentioned below, see [Diagnostic Sensors](Diagnostic-Sensors).

### Step 1: Check the Decision Trace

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
| `glare_zone` | A configured glare zone is active; cover positioned for glare protection |
| `weather_override` | Weather safety (wind/rain/UV) triggered; cover at the weather override position |
| `cloud_suppression` | Light level is below the cloud-suppression threshold; cover paused at default |
| `custom_position` | A custom-position binary sensor is active; cover at its configured position |

The **`trace` attribute** lists every handler evaluated, including why each one passed or was skipped, so you can see the full priority chain.

### Step 2: Check the Target Position Attributes

The `sensor.{device_name}_cover_position` sensor (displayed as **Target Position**) exposes two attributes that tell you more:

- **`reason`**: which pipeline rule claimed control and why (e.g. `"no active condition — default position 100%"`)
- **`position_explanation`**: where the final number came from after the pipeline decided (e.g. `"Sun Tracking (67%) → Max Position Limit → 80%"`)

Together these answer "who won?" and "where did this specific number come from?"

You can also check `actual_positions` and `all_at_target` on this same sensor to see whether each cover has actually reached the target position yet.

### Step 3: Cover Isn't Moving When You Expect It To

Check `sensor.{device_name}_last_skipped_action`. Its **state** is the machine-readable reason the most recent automatic move was suppressed:

| State | Meaning |
| ----- | ------- |
| `delta_too_small` | Change less than the configured minimum delta. Check `position_delta` vs. `min_delta_required` attributes. |
| `time_delta_too_small` | Not enough time since the last move. Check `elapsed_minutes` vs. `time_threshold_minutes` attributes. |
| `manual_override` | Automatic control is paused because a manual move was detected. |
| `auto_control_off` | The Automatic Control switch is off. |
| `no_capable_service` | No usable HA service found for this cover entity. |
| `service_call_failed` | HA service call was sent but threw an error. Check the HA logs. |
| `integration_disabled` | The integration is disabled in HA. Re-enable it under Settings → Devices & Services. |
| `dry_run` | Dry-run mode is active; commands are logged but not sent. Disable in the integration options. |
| `cover_unavailable` | The underlying cover entity is not yet registered or is reporting `unavailable`. Common right after HA restart on platforms that load late (e.g. Homematic IP); the integration will retry automatically once the entity comes online. |

The `current_position` attribute shows where the cover actually was when the skip occurred, and `trigger` shows what initiated the attempt (`solar`, `startup`, `sunset`, etc.).

**If `last_skipped_action` shows nothing recent but the cover still isn't responding**, the issue may be the time window rather than a skipped action; there's no skip code for "outside time window." Verify that the current time falls within your configured start/end window (**integration options → Automation**). Also check that the Automatic Control switch is on.

**If the cover is commanded but never arrives at the target**, see the [Position Verification](Position-Verification) page for how the reconciliation retry loop works, its 3-retry give-up behavior, and the `position_verification` / `retry_count` diagnostic sensors.

### Step 4: Climate Mode Behavior

If the decision trace shows `summer`, `winter`, or the cover is at an unexpected position while climate mode is enabled, check `sensor.{device_name}_climate_status`:

- **State**: `Summer Mode`, `Winter Mode`, or `Intermediate`
- **`active_temperature`**: the temperature value driving the decision
- **`is_presence`**: whether occupancy is currently detected
- **`is_sunny`** / **`lux_active`** / **`irradiance_active`**: current light condition readings

> **v2.18.0 (#231):** when climate mode is on, presence is detected, and the sun is active, the `glare_zone` handler (priority 45) now runs; previously the climate handler's `GLARE_CONTROL` branch short-circuited to solar, blocking glare zones entirely. If a decision trace shows `glare_zone` where you used to see `solar`, this is the fix in action.

> **Glare zones and presence.** If a presence sensor is configured, glare zones follow the same rule as regular glare control; they do not activate when nobody is home. If glare zones aren't triggering when expected, check that `is_presence` is `true` in the climate status sensor.

### Step 5: Force Override Active

If the decision trace shows `force_override`, check `sensor.{device_name}_force_override_triggers`. The **`per_sensor` attribute** shows every configured binary sensor and its current state. Any sensor reporting `on` will override automatic control and move covers to the configured override position.

**Minimum position mode not behaving as expected.** If "Minimum position mode" is enabled for force override but covers are moving all the way to the override position instead of staying at their current (higher) position, check whether sun tracking is disabled; the minimum position mode calculation requires the correct base position and can behave unexpectedly when sun tracking is off. Ensure you're on the latest release and re-test.

### Step 6: Motion Control Unexpected

If motion control is configured and behavior is unexpected, check `sensor.{device_name}_motion_status`:

- **State**: `motion_detected`, `timeout_pending`, `no_motion`, or `waiting_for_data`
- **`motion_timeout_end_time`**: when the current timeout will fire
- **`last_motion_time`**: timestamp of the most recent detected motion

### Step 7: Position Doesn't Match the Calculation

If the cover moved but not to the expected position, check the `sun_position` and `cover_position` sensors:

- **`sensor.{device_name}_sun_position`**: check `gamma` (angle of sun relative to window normal) and `elevation`. High `gamma` values (>45°) and low elevations (<10°) trigger automatic safety margins that extend the blind further.
- **`raw_calculated_position`** on `cover_position`: the geometric position before limits, climate adjustments, or margins. Compare to the actual cover position to see the effect of safety margins, min/max limits, or interpolation.

**Enable Sun Tracking and Glare Zones are independent.** The "Enable Sun Tracking" switch gates only *distance-based solar positioning*; it does not affect glare zones. Glare zones are independently controlled by their own switch and remain active regardless of the sun tracking toggle. If you've disabled sun tracking and glare zones have stopped firing, check that the glare zones switch is still on.

**Position calibration direction.** Calibration maps **calculated position (input) → actual command sent (output)**. The left column is what the engine outputs; the right column is what gets sent to the cover. For example, mapping calculated 25% → actual 11% means a 25% engine result sends an 11% command. If covers are consistently stopping too low or too high after calibration, verify the direction isn't inverted.

**Blind spot reference frame.** Blind spot angles are measured from the **left FOV boundary** (`fov_left`), not from the window normal / azimuth center. If a blind spot is blocking the wrong part of the FOV or not triggering where expected, verify that the angles are counted from `fov_left` rather than from center.

**Tilt-only covers (v2.18.0, #234).** Some covers, common with Z-Wave venetian blinds and certain KNX actuators, support `SET_TILT_POSITION` but not `SET_POSITION`. Earlier versions mis-routed these through `open_cover`/`close_cover` because routing relied on the configured `sensor_type` rather than per-entity capabilities; the result was a two-minute reconciliation retry loop where the integration kept sending position commands the motor couldn't acknowledge. Cover Pro now inspects each cover's `supported_features` and auto-routes tilt-only covers through `set_cover_tilt_position`. If you still see routing oddities, confirm the cover's `supported_features` bitmask exposes `SET_TILT_POSITION`. Covers that temporarily report `STATE_UNKNOWN` (common on Z-Wave after restart) now still pass the capability check as long as `supported_features` is populated.

**Debug toggles without the UI.** Most debug-relevant options (enable/disable integration, motion/climate/cloud toggles, delta thresholds, custom position slots) can be flipped from an automation using the [Runtime Configuration Services](Runtime-Configuration-Services) instead of the options flow; useful when reproducing an issue on a live install.

### Step 8: Manual Override Triggered Unexpectedly

If the decision trace shows `manual_override` and you didn't actually touch the cover, the integration is reading a state change that didn't come from its own commands. Common causes:

- **Slow covers or covers that report only a final position.** The transit window expires mid-move and the next intermediate update looks like a manual change. See "Slow Covers and Covers That Don't Report Movement" below for the full fix.
- **Venetian dual-axis blinds** (Somfy IO via Tahoma, KNX, Shelly 2PM). After a position command the motor back-rotates the slats, which publishes a tilt value the integration has to classify as either a side-effect or a genuine user change. The [Timeouts and Manual-Override Detection](Venetian-Blinds#timeouts-and-manual-override-detection) section on the Venetian Blinds page covers the three layered timeouts, what each one protects against, and the tradeoff during the 45 s publish-lag window.
- **Anything else.** Enable **Debug Mode → Manual Override category** (see the "Debug Mode (No YAML Required)" section below) and reproduce. The `manual_override_history` block in the diagnostics download shows every decision with position values, threshold, and reason.

In every case, the **Reset Manual Override** button on the integration's device page forces ADP to disengage immediately and resume automatic control.

### Slow Covers and Covers That Don't Report Movement

Some covers take longer than the default 45-second transit window to complete a full traverse: large motorized blinds, heavy outdoor awnings, or covers on older radio-protocol motors are common examples. Others complete their transit silently, reporting only their final position when they arrive (no intermediate updates). Both can trigger a false manual override if the integration's transit-protection window closes before the cover finishes moving.

**Symptom:** a cover enters manual override shortly after an automatic sunset close, a default-position reset, or any slow automatic command, even though you didn't touch the cover.

**Why it happens:** the integration protects covers in transit from false override detection. By default this protection window resets whenever the cover reports it moved closer to its target and times out after 45 seconds of no observed progress. For a slow cover, the 45-second window may expire mid-transit, causing the next intermediate position report to look like a manual move.

**Fix: increase the Transit Timeout.** Open the cover's options → **Debug & Diagnostics** → **Transit Timeout**. Set it to at least 1.5× your longest full-traverse time. A 90-second full traverse → set 120–150 s. A 3-minute awning → set 240–300 s.

> **If your cover doesn't report intermediate positions** (common with Somfy RTS, some Z-Wave motors, and other radio-protocol actuators), the timer still works; it just measures from when the command was sent rather than from the last position update. You still need to set the timeout to at least as long as the full traverse.

**How to measure traverse time:**
1. Enable **Dry Run** in Debug & Diagnostics so no automatic commands fire.
2. Note the current time and manually close the cover fully.
3. Note when it stops and calculate the elapsed seconds.
4. Set **Transit Timeout** to that value plus 20–30 s buffer, then disable Dry Run.

**If increasing the timeout doesn't help** or the false override happens at other times (not during transit), enable **Debug Mode + Manual Override** category and reproduce the issue. The log will show exactly why the override was triggered: position delta, direction check result, and which backstop fired. Download a Diagnostics snapshot after reproducing and attach it to a [GitHub issue](https://github.com/jrhubott/adaptive-cover-pro/issues).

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

For targeted troubleshooting, especially manual override detection issues, use the built-in **Debug Mode** instead of editing `configuration.yaml`.

**How to enable:**
1. Open the integration options → scroll to **Admin** → select **🔍 Debug & Diagnostics**
2. Toggle **Enable Debug Mode** on
3. Select which **Log Categories** to trace:
   - **Manual Override**: detection decisions, grace period, wait-for-target (most useful for "cover won't respect manual control" issues)
   - **Reconciliation**: the 1-minute position retry loop
   - **Pipeline**: the priority handler chain decisions
   - **Motion**: motion sensor events and timeout state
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
- `manual_override_history`: every override decision: set / reset / rejected, with position values, threshold, and reason
- `cover_command_state`: per-entity snapshot of `target_call`, `wait_for_target`, retry count, safety target, and last command time

**When to disable:** Turn Debug Mode off after collecting data; INFO-level logs are persistent and the ring buffer uses a small amount of memory per event.

**Privacy:** Diagnostics contain entity IDs and position history but no credentials or location data; safe to attach to public GitHub issues.
