## Features

### Core sun tracking

- Individual service devices for [`vertical`, `horizontal`, `tilt`, `venetian`, `oscillating awning`, and `roof window` covers](Cover-Types), plus a virtual building-profile device
- Two calculation modes, [Basic and Climate](How-It-Decides), both wrapped by a shared override pipeline
- Binary sensor tracking when the sun is in front of the window
- `start` and `end` time sensors
- Smart device naming: suggests a device name based on the selected cover entity

### Cover support

- **Ten physical cover types**: [vertical](Configuration-Vertical), [horizontal awning](Configuration-Horizontal), [tilt](Configuration-Tilt), [venetian](Venetian-Blinds), [oscillating awning](Configuration-Oscillating-Awning), [roof / skylight window](Configuration-Roof-Window), [louvered roof](Configuration-Louvered-Roof), [sliding curtain](Configuration-Sliding-Curtain), [day/night shade](Configuration-Day-Night-Shade), and [dual panel](Configuration-Dual-Panel) — plus the virtual [Building Profile](Building-Profile) and [Cover Group](Configuration-Cover-Groups) entry types. See [Cover Types](Cover-Types)
- **Change a cover's type after creation** without re-minting entity IDs — the options flow offers only types the bound entities can satisfy and names the ones it filtered out
- **[Position-capable and open/close-only covers](Cover-Types)**, detected automatically at runtime
  - Configurable threshold for open/close decision (default 50%)
  - **Transit direction** on no-feedback covers: a synthetic `opening` / `closing` state during the transit window so a card can show movement a Somfy RTS cover cannot report itself
- **[Tilt-only covers](Configuration-Tilt)** (Z-Wave, some KNX): entities that expose only `SET_TILT_POSITION` are routed through `set_cover_tilt_position` automatically, regardless of the configured cover type
- **Unified tilt axis** across every tilt-capable type: min/max tilt with sun-only flags, a proportional output transform, a safety margin, and a `specify angles` mode for slats whose travel matches neither preset
- **[Minimum Reflected Sun Angle](Configuration-Tilt#minimum-reflected-sun-angle)** for tilt-only and venetian covers: a floor on the angle the sun leaves the slats at, for facades where the reflection off the slats is its own glare problem
- **Snap closed below threshold** ([Automation](Configuration-Automation#snap-closed-below-threshold)): an opt-in that sends a barely-open sun-tracking position the rest of the way closed
- **[Inverse state](Cover-Types)** support for covers that report position with reversed semantics
- **[Oscillating awning pivot offset](Configuration-Oscillating-Awning#pivot-offset-standoff-from-the-glass)**: model the arm housing's standoff from the glass (0–2 m) so the dropped fabric shades lower on the pane at low sun
- **[Travel time calibration](Travel-Time-Calibration)**: measures how long each cover takes to traverse its range — each direction separately, with actuator start delay held apart — so dashboards can animate movement instead of jumping to the end. Covers whose state Home Assistant only assumes (Somfy RTS and kin) cannot be measured and take a hand-entered time instead. With the [proxy cover](Proxy-Cover-Entity) enabled, any cover card animates without needing to know anything about Adaptive Cover Pro.

### Safety & overrides

- **[Custom-position safety slot](Configuration-Custom-Position)**: a custom-position slot set to priority 100 lets binary sensors (rain, wind, window-open, fire-alarm, etc.) move covers to a configured safe position at top priority — it acts outside the time window and bypasses the delta gates. ("Force Override" is now the legacy name for this safety custom slot.)
  - Default position 0% (fully retracted) or customizable (e.g. 100% for security sensors)
  - **Minimum position mode**: treat the override position as a floor rather than a fixed target
  - Manual control still works while a safety custom-position slot is active
- **[Weather safety](Configuration-Weather-Safety)** (priority 90): wind speed, rain rate, or severe-weather binary sensors trigger retraction with a configurable recovery timeout
- **Manual override** (priority 80): automatic detection of physical/app/voice cover moves pauses automatic control; persists across HA reboots and integration reloads
- **Motion-based automatic control** (priority 75): OR logic across any number of occupancy sensors; when none have detected motion for the configured timeout (30–3600 s, default 300 s), covers return to default. Leave the sensor list empty to disable.

### Climate & light

- **[Climate mode](Climate-Mode)**: temperature-aware winter / summer / intermediate strategy with optional presence, weather, lux, and irradiance inputs; a dedicated switch toggles it on/off and a Climate Status sensor reports the current strategy
- **[Glare zones](Configuration-Glare-Zones)** (vertical blinds only, priority 45): protect named floor areas from direct sunlight; each zone has distance, width, and priority
- **[Cloudy slat angle and Open fully after](Configuration-Climate#cloudy-slat-angle-and-open-fully-after)**: while cloud suppression holds, a venetian can take its own slat angle, and any cover type can open fully once the cloud has held past a delay you choose
- **Cloud suppression** (priority 60): lux, irradiance, cloud coverage, or a weather entity's state can suppress solar tracking and return the cover to default; sensor changes trigger immediate re-evaluation
- **[Boolean-state templates](Templated-Thresholds#boolean-state-templates)**: the Is Sunny, Presence, Is Raining, and Is Windy inputs accept a Jinja template (OR/AND-combined with the companion entity), not just an entity
- **[Blind spot](Configuration-Blindspot)**: signed angular range from the window normal where a tree, pillar, or neighbouring building blocks direct sun
- **[Forecast as the outdoor temperature source](Configuration-Climate)**: drive climate mode from today's forecast daily high, or from whichever of live and forecast is warmer, so a cool morning that will heat up still trips summer close
- **[Extreme-heat all-day close](Climate-Mode#extreme-heat)**: hold a fixed position through a heatwave regardless of sun, presence, or season
- **[Hold time and hysteresis](Configuration-Climate#stopping-the-cover-from-flapping)** on climate thresholds and cloud suppression, so a reading hovering on a threshold stops moving the cover every cycle
- **[Seasonal glare gating](Configuration-Glare-Zones)**: restrict glare-control tracking to chosen seasons while leaving heating, insulation, and cooling untouched
- **Auto-resolve the indoor temperature sensor** from the cover's Home Assistant area, so a duplicated cover picks up the right room without hand-picking a sensor

### Adaptive control

- Master **Integration Enabled** kill switch + per-instance **Automatic Control** toggle
- Optional return to default position when automatic control is disabled
- [Start / end time window](Configuration-Automation) (fixed clock times or driven by sensors / `input_datetime`)
- **[Daytime gate](Configuration-Position#daytime-gate-sunsetsunrise)** for sunset/sunrise: gate the close on a binary sensor or template so it follows real darkness rather than the clock
- **[Sun tracking gate](Configuration-Sun-Tracking#sun-tracking-gate)**: gate sun tracking itself on a binary sensor or template — track only while the AC is cooling, say. Unlike the daytime gate it suppresses only solar positioning; the chain falls through to the default position and everything else keeps running
- **[End-of-window close position](Configuration-Position#end-of-window-position)**: a fixed position applied when the operational end time is reached, independent of sunset
- Minimum position change and minimum interval between moves
- **[Custom positions](Configuration-Custom-Position)**: up to 10 sensor-triggered positions, each with its own priority (1–100; a slot at 100 carries safety semantics)
- **[Configurable handler priorities](Configuration-Custom-Position#reordering-the-built-in-handlers)**: re-order the seven built-in pipeline handlers per cover (1–99) to decide which override wins when two apply
- **Automatic Position Verification**: every minute, confirms covers reached the commanded position; up to 3 retries before backing off; respects manual override, Automatic Control, Integration Enabled, and the time window (see [Position Verification](Position-Verification))

### Runtime configuration

- **17 runtime configuration services**: `adaptive_cover_pro.set_position_limits`, `set_sunset_sunrise`, `set_automation_timing`, `set_manual_override`, `set_force_override` (deprecated shim), `set_custom_position`, `set_occupancy`, `set_motion` (deprecated shim), `set_light_cloud`, `set_climate`, `set_weather_safety`, `set_sun_tracking`, `set_blind_spot`, `set_interpolation`, `set_geometry`, `set_venetian`, and the `set_option` escape hatch
- **Direct control**: `set_position`, `set_tilt`, and the generalized **`set_axes`**, which drives any combination of axes a cover reports and works on open/close-only hardware; the `cover_discovery` sensor attribute tells you which axes an entity actually has
- Change any setting from automations, scripts, or templates without opening the Options UI; all changes persist across restarts and trigger a full integration reload
- See [Runtime Configuration Services](Runtime-Configuration-Services) for the full reference

### Diagnostics & troubleshooting

- **Always-on diagnostic sensors** (diagnostic entity category, no setup required): 10 always-created plus up to 3 conditional (see [Debug & Diagnostics](Configuration-Debug-Diagnostics)):
  - **Sun Position**: azimuth, elevation, gamma, FOV bounds, in_fov
  - **Control Status**: why covers are/aren't moving, delta thresholds, time since last action; annotates an active venetian tilt-only custom slot (`… — tilt fixed by Custom #N`)
  - **Decision Trace**: full pipeline evaluation showing which handler won and why; `position_explanation` on the Target Position sensor shows the complete chain (e.g. `"Sun tracking (45%) → Climate: Winter Heating → 100%"`)
  - **Last Skipped Action**: most recent suppressed move with reason, position delta, and thresholds
  - **Last Cover Action**: most recent cover command with full details; the state shows the service, cover, position sent and time
  - **Manual Override End Time**: when automatic control will resume; persists across reboots
  - **Cloud Escalation End Time**: when cloud suppression will stop holding and open the cover fully (set by **Open fully after**); persists across reboots
  - **Position Verification**: last check time and retry count per cover
  - **Motion Status**: motion control state; shows `not_configured` when no motion sensors are set up
  - **Climate Status** *(when climate mode is configured)*: active temperature and climate strategy
  - **Position Mismatch** binary sensor *(disabled by default)*: true when any cover is outside the position tolerance
- **Debug Mode**: toggle INFO-level category logs (manual override, reconciliation, pipeline, motion) + a rolling ring buffer included in diagnostics downloads; no `configuration.yaml` edits required

### [Enhanced geometric accuracy](Enhanced-Geometric-Accuracy) (automatic)

- Angle-dependent safety margins for better sun blocking at extreme angles
- Automatic edge case handling for very low (<2°) and very high (>88°) sun elevations
- Smooth transitions across all sun angles using smoothstep interpolation
- Optional **Window Depth** parameter for advanced precision with deep reveals
- Optional **Sill Height** for raised windows
- Backward-compatible: existing installations benefit immediately; `window_depth=0` and `sill_height=0` are identical to earlier versions

### Configuration Summary (built-in review screen)

- Shown as the final step of initial setup and available any time from the options menu
- Organized into four sections, only rendering what is actually configured:
  - **Your Cover**: what is being controlled and the physical window dimensions
  - **How It Decides**: narrative explanation of every active rule in priority order
  - **Position Limits**: default position, min/max range, delta thresholds, and flags (inverse state, interpolation) on one line
  - **Decision Priority**: compact one-line reference of all 10 pipeline handlers with ✅ / ❌ status
- **Cover Warnings**: flags open/close-only covers, `assumed_state`, mixed capabilities across entities, and configured position limits that will never apply; hidden when nothing is flagged
