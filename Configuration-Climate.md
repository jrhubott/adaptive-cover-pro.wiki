## Climate

The Climate configuration is split into two sections matching the options flow: **Light & Cloud** (sensors for cloud suppression and brightness detection) and **Temperature & Climate** (temperature-based cover strategy).

---

### Light & Cloud

These settings control how the integration detects overcast or low-light conditions and optionally suppresses solar tracking when direct sun is not present.

| Variable | Default | Range | Description |
| -------- | ------- | ----- | ----------- |
| Weather Entity | None | | HA weather entity (e.g. `weather.home`). Used as a cloud suppression trigger via state matching and optionally as an outdoor temperature source. |
| Weather Conditions | `sunny`, `partlycloudy`, `clear` | | Which HA weather states mean **"the sun is out"** — not which count as cloudy. Multi-select; default selection is ☑ `sunny`, ☑ `partlycloudy`, ☐ `cloudy`, ☑ `clear`. Cloud suppression fires when the weather entity's current state is **not** in this set; a match means sun is present and climate strategies apply. |
| Is Sunny Sensor | None | | Optional `binary_sensor` / `input_boolean` / `switch` / `schedule` that **authoritatively** sets the is-sunny flag. ON → sun is present; OFF → sun is absent and cloud suppression fires regardless of weather state. Unavailable / unknown falls back to the Weather Entity / Weather Conditions logic above. Use this when you compute sun-on-window upstream (e.g. azimuth-gated irradiance) and want to feed Adaptive Cover Pro a clean boolean. |
| Lux Entity | None | | Sensor returning measured lux (e.g. `sensor.lux`). |
| Lux Threshold | 1000 | | Lux value below which cloud suppression fires. In non-summer climate mode, above threshold: use optimal position; below threshold: use default position or fully open in winter. |
| Irradiance Entity | None | | Sensor returning measured irradiance (W/m²) (e.g. `sensor.irradiance`). |
| Irradiance Threshold | 300 | | Irradiance value below which cloud suppression fires. |
| Cloud Coverage Entity | None | | Sensor returning cloud coverage percentage. |
| Cloud Coverage Threshold | None | % | Cloud coverage percentage above which cloud suppression fires. |
| Cloud Suppression | False | | **Master toggle for cloud suppression.** When OFF (default): lux, irradiance, and cloud coverage entities are read and exposed as sensors but do not affect cover positions. When ON: if any configured light sensor falls below its threshold (or cloud coverage exceeds its threshold, or the weather state matches), solar tracking is suppressed and the cover moves to the default position. |
| Cloudy slat angle (optional) | Empty | 0–100% | *Venetian blinds only.* Slat tilt to command while cloud suppression is holding. 0% = slats closed, 100% = slats open. Empty keeps the slats where they are, which is how cloud suppression behaved before this option existed. |
| Open fully after (optional) | Empty | duration | How long cloud suppression may keep holding before the cover opens fully instead of staying at its cloudy position and slat angle. Empty (or all zeros) holds for as long as the cloud lasts. Offered on every cover type. See [Cloudy slat angle and Open fully after](Configuration-Climate#cloudy-slat-angle-and-open-fully-after). |

> **Note:** Weather Entity, Lux, Irradiance, and Cloud Coverage are independent inputs; any one can trigger suppression on its own when Cloud Suppression is ON. Configure only the sensors you have available.
>
> When **Is Sunny Sensor** is set, its ON/OFF reading is authoritative over Weather Entity / Weather Conditions. Weather state is consulted only as a fallback when the sensor is unavailable.
>
> 💡 **`cloudy` dropped from the default selection.** Earlier releases pre-selected `cloudy` even though this field names the states meaning "the sun is out" — with it checked, that state never actually contributed to cloud suppression. This is a schema-default change only: it changes what a **new** install starts with. An existing config entry keeps whatever list it already persists, so nothing moves for current installs and there's nothing to reconfigure.
>
> ⚠️ **Is Sunny Sensor only replaces the weather-state check.** If you also configure a Lux, Irradiance, or Cloud Coverage entity, those remain live and can trigger suppression independently even when Is Sunny Sensor reads ON. If debouncing is your goal, use Is Sunny Sensor as the **single** cloud-suppression signal and leave the Lux / Irradiance / Cloud Coverage entity fields unset. See [Handling Variable Cloud Cover](Advanced-Use-Cases-Cloudy-Days) for worked examples.

> 💡 **Lux, Irradiance, and Cloud Coverage Threshold each accept a Jinja2 template** as well as a fixed number, so the trigger point can follow a sensor, a helper, or the time of year. See [Templated Thresholds](Templated-Thresholds).

#### Cloudy slat angle and Open fully after

*Added in v2026.10.0.* Both options are empty by default, so an existing install behaves as before.

**Cloudy slat angle (optional)** is offered on venetian blinds, the cover type with a slat axis independent of the carriage. Without it, cloud suppression named no slat angle, so on a tilt-only venetian the slats stayed wherever the last sun-tracking cycle left them for as long as the cloud held. With it set, the slats go to that angle while suppression is holding.

A cloudy slat angle on its own still leaves the blind down for as long as the cloud lasts. **Open fully after (optional)** ends that: once cloud suppression has held continuously for the chosen time, the cover opens fully instead of staying at its cloudy position. The position it opens to is the unshaded one for the cover type, so an awning retracts rather than extends. On a tilt-only venetian the carriage opens too, which matters for a door-mounted blind. See [Venetian tilt-only](Advanced-Use-Cases-Venetian-Tilt-Only).

This is not the **Smoothing hold time**. The smoothing hold time decides how quickly cloud suppression engages and releases. Open fully after decides how long suppression may stay engaged. A brief sunny spell resets the clock, so use the smoothing hold time to ride out short gaps. Changing the delay while suppression is already holding takes effect immediately.

The **Cloud Escalation End Time** sensor (`sensor.{device_name}_cloud_escalation_end_time`) shows when the cover will open fully. It is a timestamp, with the attributes `phase`, `delay_seconds` and `started_at`, and it keeps its value across a Home Assistant restart. Restarting does not hand the cover a fresh full hold.

---

### Temperature & Climate

These settings enable climate-aware cover control based on indoor and outdoor temperatures. See [Climate Mode](Climate-Mode) for a detailed explanation of winter, summer, and intermediate strategies.

| Variable | Default | Range | Description |
| -------- | ------- | ----- | ----------- |
| Climate Mode | False | | Master toggle for temperature-based cover control. When OFF, temperature sensors are ignored. |
| Indoor Temperature Entity | None | | `climate.living_room` \| `sensor.indoor_temp`: temperature sensor or climate entity. |
| Auto-resolve Temperature Sensor from Area | True | | When no Indoor Temperature Entity is set above, fall back to the temperature sensor configured on this cover's Home Assistant area. Lets you duplicate a cover across rooms without picking a sensor for each. The explicit entity above always wins. Turn this off to leave the sensor unset when none is chosen. |
| Minimum Comfort Temperature | 21 | 0–150 | Lower bound of the comfort range. Below this in winter → open covers to let solar heat in. |
| Maximum Comfort Temperature | 25 | 0–150 | Upper bound of the comfort range. Above this in summer → close covers to block solar heat. |
| Outdoor Temperature Entity | None | | Outdoor temperature sensor (e.g. `sensor.outdoor_temp`). The Weather Entity in the Light & Cloud section can also serve as this source. |
| Outdoor Temperature Source | Live reading | | Which outdoor reading climate mode uses. **Live reading** (default) is the outdoor sensor or the weather entity's current temperature. **Forecast daily high** uses today's forecast maximum from the configured weather entity, falling back to the live reading when no forecast is available. **Higher of live and forecast** takes whichever is warmer, so a cool morning that will heat up still trips summer close. The forecast comes from the weather entity you already configured — there is no extra picker. See [Forecast-Based Shading](Advanced-Use-Cases-Forecast-Based-Shading). |
| Outdoor Temperature Threshold | 25 | 0–150 | Minimum outdoor temperature for summer mode. Summer requires **both** this threshold to be exceeded **and** the season-driving temperature to be above Maximum Comfort Temperature; if the outdoor reading falls below this, summer closing is suppressed however warm the room is. Leave blank and the outdoor gate passes automatically. |
| Presence Entity | None | | Binary sensor for room occupancy. When configured and the room is unoccupied, climate mode is skipped. |
| Presence Template | None | | Optional Jinja2 template reporting occupancy. Truthy (`on`/`true`/`1`) counts as occupied, falsy as empty. Use it for composite occupancy such as *anyone home AND awake*. A template that is empty or fails to render gives no opinion, leaving the Presence Entity to decide. |
| Presence Template Logic | OR | | How the Presence Template combines with the Presence Entity. **OR** (default) — occupied when either is active. **AND** — occupied only when both are. With no entity configured the template alone decides in either mode. |
| Transparent Blind | False | | Enable for sheer or translucent blinds — fabric you can see through even when fully closed. Read in exactly one place: the **summer** branch of the *With Presence* strategy, where it permits closing to 0% to block solar heat while diffused light still reaches the room. With it off (opaque blind), summer cooling is skipped on that path and the calculated sun-tracking position is used instead. It has no effect on the *Without Presence* path or on any winter strategy. See [Climate Mode](Climate-Mode). |
| Winter Close for Insulation | False | | When ON: in winter conditions (cold outdoor temperature), close covers at night for thermal insulation, even when there is no sun. |
| Full Close in Summer Heat | False | | When ON, summer heat-blocking closes the cover all the way to the global **Minimum Position**, ignoring the higher **Min Position During Sun Tracking** floor. Use it for full heat protection in summer even while the sun is directly on the window. It has no effect outside summer, and the maximum-position limit still applies. See [Position](Configuration-Position). |
| Extreme Heat Threshold (Outside) | None | | Outdoor temperature above which the cover holds a fixed position all day, regardless of sun position, presence, or season, pre-empting every other climate strategy including winter heating. Blank disables extreme-heat mode (the default). Read in the outside sensor's own unit. Accepts a fixed number or a Jinja2 template. See [Extreme heat](Climate-Mode#extreme-heat) and [Cloud suppression and the extreme-heat hold](Configuration-Climate#cloud-suppression-and-the-extreme-heat-hold) below. |
| Extreme Heat Hold Position | 0 (fully closed) | 0–100 | Position the cover holds while extreme heat is active. Blank means fully closed. Set a partial value (e.g. 30) to keep some daylight. On tilt covers this is the slat angle percentage. Still respects your minimum/maximum position limits. |
| Glare Tracking Seasons | All seasons | | Multi-select of the seasons in which glare-control sun tracking may run: Winter, Intermediate, Summer. In any deselected season the cover returns to its default position instead of tracking the sun. Winter and summer climate actions — heating, insulation, cooling — are unaffected; only the glare-tracking fall-through is gated. See [Glare Zones](Configuration-Glare-Zones). |
| Smoothing Hold Time | 0 | 0–3600 s | Seconds a change in the calculated season must persist before it takes effect. Debounces a temperature reading that dithers across a threshold so the cover does not move every cycle. `0` applies changes immediately. The same delay applies entering and leaving a season. |
| Low Temperature Release Threshold | None | 0–150 | Optional hysteresis edge for the winter threshold. Once winter is active it stays active until the temperature rises to at least this value, rather than releasing the moment it climbs back above Minimum Comfort Temperature. Set it **above** Minimum Comfort Temperature. Blank disables hysteresis. |
| High Temperature Release Threshold | None | 0–150 | Optional hysteresis edge for the summer-warm threshold. Once warm is active it stays active until the temperature falls to this value or below. Set it **below** Maximum Comfort Temperature. Blank disables hysteresis. |
| Outside Temperature Release Threshold | None | 0–150 | Optional hysteresis edge for the outdoor summer guard. Once satisfied it stays satisfied until the outdoor temperature falls to this value or below. Set it **below** Outdoor Temperature Threshold. Blank disables hysteresis. |
| Extreme Heat Release Threshold | None | 0–150 | Optional hysteresis edge for extreme heat. Once extreme-heat mode is active it stays active until the outdoor temperature falls to this value or below. Set it **below** Extreme Heat Threshold. Blank disables hysteresis. |

> ⚠️ **The season is driven by the Indoor Temperature Entity unless you say otherwise.** Configuring an Outdoor Temperature Entity does not by itself make the outdoor reading decide winter/summer — it only feeds the Outdoor Temperature Threshold gate and extreme heat. To hand the season decision to the outdoor sensor, turn on the cover's **Outside Temperature** switch. Since v2026.10.0 the switch is visible on the device page by default on new installs and starts off. An install created earlier keeps the switch disabled in the entity registry: enable it on the device page under "+N entities not shown" first, then turn it on. See [Which temperature decides the season](Climate-Mode#which-temperature-decides-the-season).

> ⚠️ **Forecast sources need a weather entity.** Selecting *Forecast daily high* or *Higher of live and forecast* without a Weather Entity configured in the Light & Cloud section silently degrades to the live reading — there is nothing to fetch a forecast from. The [Configuration Summary](Configuration-Summary-Screen) flags this with a warning so it doesn't go unnoticed.

> 💡 **Every temperature threshold on this page accepts a Jinja2 template** as well as a fixed number — the comfort bounds, the outdoor threshold, extreme heat, and all four release thresholds — so the comfort band can shift by season, presence, or an `input_number` helper without an external automation. See [Templated Thresholds](Templated-Thresholds), and [Dynamic Temperature Thresholds](Advanced-Use-Cases-Dynamic-Temperature-Thresholds) for a worked example.

#### Stopping the cover from flapping

Two independent controls address a temperature that hovers on a threshold, and they solve different halves of the problem.

**Release thresholds** widen the band. A single crossing point means the season flips the instant the reading wobbles by 0.1°; a release threshold splits that into a trigger edge and a separate release edge, so the condition has to travel a real distance before it lets go. With Maximum Comfort Temperature at 25 and High Temperature Release Threshold at 23, summer engages at 25 and holds until the room drops to 23.

**Smoothing Hold Time** adds patience. Where a release threshold asks *how far*, the hold time asks *how long* — a season change must persist for the configured number of seconds before it takes effect. This is the better fit when the reading is noisy rather than genuinely borderline, such as a sensor in direct sun that spikes when a cloud passes.

They compose. A 23/25 band with a 300-second hold time requires both a real 2° swing and five minutes of it before the cover moves.

#### Cloud suppression and the extreme-heat hold

Cloud suppression runs at priority 60, above climate's priority 50 (see the [handler priority table](Configuration-Custom-Position)). On an overcast but hot afternoon that ordering used to let suppression win outright: the cover opened to its default or cloudy position while the sun was still inside the window's field of view — exactly when the room is hottest and still taking direct sun. A few minutes later climate caught up, matched **Extreme Heat Threshold (Outside)**, and closed the cover again, so the cover visibly flipped open then closed.

Cloud suppression now defers whenever climate would produce an extreme-heat result on the same cycle — the extreme-heat hold position stays in effect instead of being briefly overridden. The deferral only engages while **Climate Mode** is on; with Climate Mode off, cloud suppression behaves exactly as before. The decision trace reports `cloud suppression deferred — extreme-heat hold takes precedence`, so the deferral is visible in diagnostics rather than looking like a missed cycle.

Handler priority itself is unchanged. Cloud suppression above climate is still correct for summer cooling, winter heating, and the low-light path — only the extreme-heat case gets this carve-out.
