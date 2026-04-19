## Known Limitations & Best Practices

### Temperature Unit Consistency
**IMPORTANT:** All temperature sensors used in Climate mode must use the same unit system. The integration currently does not perform automatic unit conversion between Fahrenheit and Celsius.

- If your `Indoor Temperature Entity` reports in Celsius, your `Outdoor Temperature Entity` must also report in Celsius
- The `Minimum Comfort Temperature` and `Maximum Comfort Temperature` values should match your sensor units
- Mixing °F and °C will result in incorrect calculations

**Workaround:** Ensure all climate entities report in the same units, or use template sensors to convert them to a consistent unit.

### Start with Basic Mode
If you're new to Adaptive Cover Pro, we strongly recommend:

1. **Start with Basic Mode** - Configure and test basic sun position-based control first
2. **Understand the calculations** - Observe how your covers respond to sun position throughout the day
3. **Add Climate Mode gradually** - Once comfortable with Basic Mode, enable Climate Mode and add temperature/presence features incrementally

Climate Mode introduces additional complexity with temperature thresholds, presence detection, and weather conditions. Understanding Basic Mode operation first will help you troubleshoot issues more effectively.

### Venetian Blinds (Dual Control)
Home Assistant cover entities can only control a single dimension (position OR tilt angle, not both simultaneously). For venetian blinds that support both vertical movement and slat tilting:

**You must create TWO separate Adaptive Cover Pro instances:**
1. **Vertical instance** - Controls up/down position using the same cover entity
2. **Tilt instance** - Controls slat angle using the same cover entity

**Example:**
- Instance 1: "Adaptive Office Blind Vertical" → Controls `cover.office_blind` position (0-100%)
- Instance 2: "Adaptive Office Blind Tilt" → Controls `cover.office_blind` tilt angle (0-100%)

Both instances monitor the sun independently and send appropriate commands to the same physical device.

### Weather Entity Reliability
Weather entities in Home Assistant may not always reflect real-time conditions accurately, which can affect Climate Mode operation:

- Weather forecasts may lag actual conditions
- Some integrations update infrequently (e.g., hourly)
- Not all weather services distinguish between types of cloud cover

**Recommendations:**
- Consider using **lux sensors** or **irradiance sensors** for more accurate real-time light level detection
- The integration supports both `Lux Entity` and `Irradiance Entity` for direct sunlight measurement
- If using weather entities, verify they update frequently enough for your needs (every 5-15 minutes is ideal)

### Sensor Startup Reliability
The integration gracefully handles sensors that are unavailable during Home Assistant startup (common with Zigbee2MQTT, Z-Wave, and other hub-based devices):

- **Automatic recovery**: If temperature, lux, or irradiance sensors report `unavailable` or `None` during startup, the integration uses safe defaults and continues operating
- **Typical startup time**: Zigbee2MQTT devices often take 20-60 seconds to initialize after Home Assistant starts
- **No manual intervention required**: Once sensors become available, the integration automatically uses their values

**What happens during startup:**
- Missing lux/irradiance sensors → Defaults to "light available" (continues with weather-based operation)
- Missing temperature sensors → Defaults to "comfortable" range (uses basic glare calculations)
- Missing weather sensors → Uses sun position calculations only

This ensures your covers operate correctly even during brief sensor outages or Home Assistant restarts.

### Open/Close-Only Covers

Covers that only support OPEN and CLOSE commands (no position control) are supported with threshold-based control:

- The integration calculates position as normal (0-100%)
- If calculated position ≥ threshold → cover opens
- If calculated position < threshold → cover closes
- Default threshold is 50% (adjustable in Automation settings, 1-99%)

**Limitations:**
- Granular position control is not possible
- Intermediate positions are not available
- Tilt covers must support SET_TILT_POSITION (open/close mode not supported)

**Example Use Cases:**
- Simple roller shutters with only up/down buttons
- Garage doors with open/close only
- Budget blinds without position feedback

**Inverse State with Open/Close-Only Covers:**

The "Inverse the state" option works with open/close-only covers by inverting the calculated position **before** comparing to the threshold:

- Without inverse: Position 30% → 30% < 50% → CLOSE command
- With inverse: Position 30% → inverted to 70% → 70% ≥ 50% → OPEN command

This allows the integration to support covers with non-standard OPEN/CLOSE behavior that don't follow Home Assistant guidelines. Enable this option if your cover's OPEN and CLOSE commands appear to work backwards.

### Response Time and Control Delays

The integration uses periodic checks to balance responsiveness with system performance. Understanding these timing behaviors helps set appropriate expectations:

**Time Window Transitions (Start/End Times):**
- When start time or end time is reached, covers will respond within **1 minute**
- The integration checks time window state every minute and triggers immediate action when transitions occur
- Log messages will indicate: "Time window state changed: inactive → active" (or vice versa)

**Sun Position Changes:**
- Sun position changes trigger updates immediately
- Temperature, weather, and presence sensor changes also trigger immediate updates
- Delta position and delta time settings control how frequently covers actually move

**After Home Assistant Restart:**
- Covers are automatically repositioned during first refresh (typically within 30 seconds)
- Target positions are calculated and stored even if covers don't need to move
- Position verification begins immediately after first refresh

**Position Verification:**
- Every minute, the integration verifies covers reached their target positions
- If a mismatch is detected (e.g., cover failed to move), automatic retry occurs
- Up to 3 retry attempts before logging a warning

**Why Not Instant?**
- Periodic checks balance responsiveness with Home Assistant performance
- Prevents excessive processor usage from continuous monitoring
- 1-minute intervals are imperceptible for sun-based automation (sun moves slowly)
- Immediate triggers still available for sun position, temperature, and sensor changes

**Recommendation:**
- For time-critical automations at specific times, consider using Home Assistant automations that trigger on time patterns instead of relying on start/end times
- Start/end times are designed for daily operational windows, not precision timing
