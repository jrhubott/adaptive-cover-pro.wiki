## Setup

Adaptive Cover Pro supports three cover types: `Vertical`, `Horizontal`, and `Venetian (Tilted)`. Each type has its own configuration parameters. To set up a sensor, find the azimuth of your window using [Open Street Map Compass](https://osmcompass.com/).

If you leave the name blank in the first step, ACP fills it in after you pick a cover entity:

- If the selected cover belongs to a named HA device, the integration takes the device's name verbatim — e.g. a Zigbee device called "Patio Stairs Shade" produces the title "Patio Stairs Shade". No type prefix is added in this case.
- Otherwise it falls back to "Adaptive {entity name}" with the cover-type prefix attached at the start — e.g. "Vertical Adaptive Living Room Blind".

You can override either default at any point during the create flow.

Entity selection and device association live on a single combined **Covers & Device** step (v2.17.5). If the selected entities are linked to a physical device, the device picker appears on the same form; the previous two-step flow has been retired.

**Configuration Summary:** After completing all setup steps, a summary screen shows your entire configuration in plain English before the entry is created. It explains what your cover will control, how each active rule works, and shows the full override priority chain at a glance. The same summary is accessible any time from the options menu under **Configuration Summary**, useful when reviewing or troubleshooting a cover's behavior.

Example summary output:

```
Your Cover
Vertical Blind controlling cover.living_room_blind
2.1m tall window, blocking sun 0.5m from the glass

How It Decides
☀️ Tracks the sun (azimuth 180°, ±90°/90° field of view) and calculates position
   to block direct sunlight.
🕒 from 07:30 until 20:00. After end time/sunset → 0%.
✋ Manual override: pauses automatic control when you move the cover
   (pauses for 120 min, threshold 5%, resets on next move).
🌡️ Climate mode: adjusts strategy for heating/cooling
   (comfort range 16–24°C, using sensor.indoor_temp, weather: weather.home).
☁️ Cloud suppression: skips sun tracking when lux < 1000 lx → default (60%).
🌧️ Weather safety: if wind > 50 km/h → covers retract to 0% (waits 600s
   after clearing).
🔒 Force override: if any of 1 sensor is on → covers go to 100%
   (overrides everything else).

Position Limits
Range: 10%–95% (during sun tracking only) · Default: 60% · Min change: 2% ·
Min interval: 2 min · Inverse state · Interpolation on

Decision Priority (highest wins, ✅ active ❌ not configured)
✅Force(100) → ✅Weather(90) → ✅Manual(80) → ❌Custom(77) → ❌Motion(75) → ✅Cloud(60)
→ ✅Climate(50) → ❌Glare(45) → ✅Solar(40) → ✅Default(0)
```
