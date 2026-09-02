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
| Weather Override Tilt | None | 0–100 | Slat angle (%) the override sets alongside the position when a weather condition is active. 0% = slats closed, 100% = slats open. Leave blank to leave the slats at whatever angle the last solar cycle put them — the pre-2026.9.0 behaviour. Ignored while **Minimum Position Mode** is on, since in that mode weather only raises a position floor and never drives the tilt axis. Venetian-blind covers only — see the note below. |
| Minimum Position Mode | Off | | When enabled, the override position acts as a minimum floor: the cover won't close below it, but higher positions from solar tracking are still allowed. When disabled (default), the cover is always sent to the exact override position. |
| Recovery Timeout | 300 s | 0–3600 | Seconds to wait after all conditions clear before resuming automatic control. Prevents covers from rapidly cycling when conditions are borderline. |
| Bypass Automatic Control | True | | When `on`, weather override fires even if Automatic Control is disabled. Ensures safety-critical retraction always happens. |
| Act Outside the Time Window | True | | When `on` (default), weather overrides keep protecting covers after the operational time window closes, outranking the end-of-window and sunset positions. Turn it off to confine weather response to the configured start/end window. See [Acting outside the time window](Configuration-Weather-Safety#acting-outside-the-time-window) below. |

> 💡 **Weather Override Tilt only appears on venetian blinds.** The field named only a position before 2026.9.0, so on a venetian the slats stayed wherever the last solar cycle left them — a shade retracted for a storm but still tilted wide open. Day/Night Shade is deliberately excluded: its second axis is a fabric blend, not a slat angle, so there's no slat angle for a weather condition to set. **Minimum Position Mode** also stays position-only — with it on, any configured Weather Override Tilt is not applied.

> 💡 **Wind Speed Threshold, Rain Rate Threshold, and Wind Direction Tolerance each accept a Jinja2 template** as well as a fixed number, so the safety limits can vary by season or by an upstream sensor. A template that fails to render falls back to the field default for that cycle. See [Templated Thresholds](Templated-Thresholds).

> 💡 **Need a wind window that is wider on one side than the other** (an awning sheltered by a neighbouring house on one side, exposed on the other)? The built-in Wind Direction Tolerance is symmetric, but the **Is Windy template** can describe an asymmetric arc with independent left/right tolerances. See the worked example in [Templated Thresholds → Worked example: an asymmetric wind window](Templated-Thresholds#worked-example-an-asymmetric-leftright-wind-window).

### Acting outside the time window

Weather safety is a *safety* override, and in this integration that means something specific: it is one of only two things allowed to move a cover after your end time. Every other handler stands down when the clock window closes, and the end-of-window or sunset position is what the cover would otherwise hold. Weather outranks both, at any hour. That is what retracts an awning in a 03:00 storm.

It is also why the override can look like it is ignoring your end-time position. If you use the weather override as a comfort rule rather than hardware protection, say rain raises an interior blind to 100%, it will do that at midnight too, and it will sit on top of the end-of-window position you configured.

Raising the handler's priority does not change this. The permission to act after the end time comes from weather being a *safety* handler, not from its priority number, so a `weather_priority` of 98 behaves exactly like one of 10. See the [handler priority table](Configuration-Custom-Position).

**Act Outside the Time Window** is the switch that does change it. Leave it on and nothing about your setup changes. Turn it off and weather response is confined to the configured start/end window:

- Inside the window, behaviour is identical.
- Outside it the weather handler stands down, and the decision trace reads `weather · outside time window`, the same way solar, climate, glare zones, and cloud suppression already do.
- With **Minimum Position Mode** on, the weather floor stops binding outside the window as well, so the opt-out cannot be quietly defeated by the floor holding the cover up.
- At the end time the cover moves to the end-of-window or sunset position you configured, instead of staying where weather put it.

> ⚠️ **This follows your clock window, not the daytime gate.** If you use a sun-elevation or daylight gate, a dark overcast morning that falls inside your start/end times still counts as inside the window, and weather protection keeps acting there. Only the clock decides. The two deliberately disagree, and every guard that decides whether a cover may be *moved* reads the clock.

> 💡 **One known limitation.** If you turn this off *and* leave **Adjust at end time** off (see [Configuration Automation](Configuration-Automation)), no command is dispatched when the window closes, so a weather position booked before the close stays booked overnight. With [Position Matching](Configuration-Position-Matching) also enabled, a cover moved by hand overnight gets pulled back to it. Tracked in [issue #1311](https://github.com/jrhubott/adaptive-cover-pro/issues/1311).
