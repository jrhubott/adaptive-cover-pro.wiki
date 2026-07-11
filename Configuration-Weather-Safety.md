## Weather Safety

The Weather Override handler (priority 90) moves covers to a safe retract position and bypasses automatic control when wind speed, rain rate, or a binary severe-weather sensor exceeds its threshold. Safety covers retract immediately; when all conditions clear the cover waits a configurable timeout before returning to automatic control.

| Variables | Default | Range | Description |
| --------- | ------- | ----- | ----------- |
| Weather Safety (enable) | Off | | Master on/off for the whole weather-override feature. When off, all weather sensors and templates are ignored. New covers default off; covers that existed before this toggle was added are migrated on. |
| Wind Speed Sensor | None | | Numeric sensor (km/h or m/s) measuring wind speed. |
| Wind Speed Threshold | 50.0 | 0–200 | Wind speed above which covers retract. Units must match your sensor. |
| Wind Direction Sensor | None | | Optional numeric sensor (degrees). When set, override only applies when wind is within the tolerance of the window azimuth. |
| Wind Direction Tolerance | 45° | 5–180 | Degrees either side of the window azimuth within which wind direction activates the override. |
| Rain Rate Sensor | None | | Numeric sensor (mm/h) measuring rain intensity. |
| Rain Rate Threshold | 1.0 | 0–100 | Rain rate above which covers retract. |
| Is Raining Sensor | None | | Binary sensor that activates the override when `on`. |
| Is Windy Sensor | None | | Binary sensor that activates the override when `on`. |
| Severe Weather Sensors | None | | List of additional binary sensors (storm, hail, etc.); any `on` triggers the override. |
| Weather Override Position | 0 | 0–100 | Cover position (%) to move to when any condition is active. Default 0% = fully retracted/closed. |
| Minimum Position Mode | Off | | When enabled, the override position acts as a minimum floor: the cover won't close below it, but higher positions from solar tracking are still allowed. When disabled (default), the cover is always sent to the exact override position. |
| Recovery Timeout | 300 s | 0–3600 | Seconds to wait after all conditions clear before resuming automatic control. Prevents covers from rapidly cycling when conditions are borderline. |
| Bypass Automatic Control | True | | When `on`, weather override fires even if Automatic Control is disabled. Ensures safety-critical retraction always happens. |

> 💡 **Wind Speed Threshold, Rain Rate Threshold, and Wind Direction Tolerance each accept a Jinja2 template** as well as a fixed number, so the safety limits can vary by season or by an upstream sensor. A template that fails to render falls back to the field default for that cycle. See [Templated Thresholds](Templated-Thresholds).

> 💡 **Need a wind window that is wider on one side than the other** (an awning sheltered by a neighbouring house on one side, exposed on the other)? The built-in Wind Direction Tolerance is symmetric, but the **Is Windy template** can describe an asymmetric arc with independent left/right tolerances. See the worked example in [Templated Thresholds → Worked example: an asymmetric wind window](Templated-Thresholds#worked-example-an-asymmetric-leftright-wind-window).
