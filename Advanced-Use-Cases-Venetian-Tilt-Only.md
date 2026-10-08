## Venetian tilt-only on overcast days

On a venetian blind, an overcast sky is the ideal time to open the slats fully: there's no direct sun to filter, so flat-open slats give the most daylight and the cleanest view. But you usually still want the *carriage* — how far the blind hangs down — to keep following the sun-tracking algorithm, so the blind is already in the right place when the sun returns.

This recipe wires a cloud sensor to a Custom Position slot in **tilt-only mode**: when it's overcast, the slats snap fully open while solar tracking keeps deciding the carriage position. When the sun comes back, tracking resumes control of both axes with no manual override and no fuss.

> **Venetian covers only.** Tilt-only mode is a venetian (dual-axis) feature. On vertical blinds, awnings, and single-axis tilt covers the option doesn't appear.

---

### Why the alternatives fall short

| Approach | Limitation |
|---|---|
| **Cloud suppression** | Moves the *carriage* to a fixed cloudy position. Since v2026.10.0 it also has a **Cloudy slat angle (optional)** setting, so it can pin the slats while it holds. That angle is one fixed value for as long as suppression holds. This recipe is still the way to drive the slats from your own sensor and condition. See [Cloudy slat angle and Open fully after](Configuration-Climate#cloudy-slat-angle-and-open-fully-after). |
| **An HA automation calling `cover.set_cover_tilt_position`** | A direct tilt command marks the cover as manually overridden and **pauses ACP automation** until the override clears. |
| **A normal Custom Position slot** | Claims *both* axes — pinning the slats also freezes the carriage, so the blind stops following the sun. |

Tilt-only mode is the purpose-built answer: it claims the tilt axis only and leaves position under the pipeline.

---

### Step 1 — Create an "overcast" binary sensor

Any binary sensor works. A simple lux-threshold [Template Binary Sensor](https://www.home-assistant.io/integrations/template/) with a `delay_on` keeps brief cloud passages from flapping the slats:

```yaml
template:
  - binary_sensor:
      - name: "Overcast No Direct Sun"
        unique_id: overcast_no_direct_sun
        state: "{{ states('sensor.outdoor_lux') | float(0) < 15000 }}"
        delay_on:
          minutes: 5
        delay_off:
          minutes: 3
```

Adjust the threshold to your climate — pick a value that sits clearly below bright/sunny readings but above genuine dusk. You can also use a weather-state sensor, an `is_sunny` debounced sensor, or any other condition you like; tilt-only mode doesn't care where the signal comes from. See [Handling Variable Cloud Cover](Advanced-Use-Cases-Cloudy-Days) for robust hysteresis patterns if your lux readings are noisy.

### Step 2 — Configure a tilt-only Custom Position slot

In the integration's options, open **Custom Position** and fill in one slot:

| Setting | Value |
|---|---|
| Custom Position Sensor | `binary_sensor.overcast_no_direct_sun` |
| **Tilt for Slot** | `100` (fully open slats) |
| **Tilt Only** | ✅ On |
| Priority | leave default (77) |

The **Custom Position** value, **Minimum Mode**, and **Use My Preset** are all ignored for a tilt-only slot — only the **Tilt** value is used. (If you leave one of those on, the config summary flags it with a warning.)

### Step 3 — Confirm in the summary

The [configuration summary](Configuration-Summary-Screen) renders the slot like this:

```
🎯 Custom #1: if binary_sensor.overcast_no_direct_sun is on → tilt only
   (slat fixed at 100%; position driven by sun tracking)  [P77]
```

---

### What happens

```
Overcast (sensor on):
   ... → Custom #1 (tilt only: slats → 100%) → Solar (40: drives carriage) → ...

Sunny again (sensor off):
   ... → Solar (40: drives BOTH carriage and slats) → ...
```

- **Overcast:** slats open to 100%, carriage stays wherever solar tracking puts it.
- **Sunny:** the slot drops out entirely and solar tracking resumes control of both axes — slats angle to filter the sun, carriage tracks as normal.
- No manual override is ever set, so automation never pauses.

---

### Stacking with other conditions

Because the trigger is just a binary sensor, you can encode richer logic in a template sensor — e.g. "overcast **and** during the day **and** someone's home":

```yaml
template:
  - binary_sensor:
      - name: "Overcast Daytime Occupied"
        state: >
          {{ states('sensor.outdoor_lux') | float(0) < 15000
             and not is_state('sun.sun', 'below_horizon')
             and is_state('binary_sensor.home_occupied', 'on') }}
        delay_on:
          minutes: 5
```

You can also run **multiple** tilt-only slots at different priorities — say, slats fully open when merely overcast, but a tighter angle for a privacy condition at a higher priority. The highest-priority active tilt-only slot wins the tilt axis. See [Custom Position → Tilt-only mode](Configuration-Custom-Position#tilt-only-mode-venetian) for the priority and global-mode interaction details.

---

### Diagnosing the behavior

Check `sensor.{your_device}_decision_trace`. With a tilt-only slot active you'll see **solar** winning the position axis and the **custom_position** slot reporting its fixed slat angle on the tilt axis — the position is explicitly handed off to sun tracking, not claimed by the slot.

---

## Operating Mode: Tilt only, and the carriage-pin scope

The recipe above uses a Custom Position *slot's* Tilt Only flag, layered on top of ordinary position-and-tilt operation. Venetian covers also have a separate, cover-wide **Operating Mode: Tilt only** (Geometry step) that drives the whole install off the slat angle alone — see [Venetian Blinds → Operating modes](Venetian-Blinds#operating-modes). If your venetian is set to that mode and mounted over a door or a walkway, this section is for you.

### The problem

Operating Mode: Tilt only pins the carriage closed at 0% for every *automatic* winner — sun tracking, cloud suppression, and climate — by default. On an overcast day the sun never enters the tracking window, cloud suppression or a climate mode takes over instead, and the carriage stays pinned shut all the same. For a door-mounted venetian, that's the door physically blocked for the whole overcast day.

### The fix — Tilt-only scope

Set **Tilt-only scope** (`venetian_tilt_only_scope`, Geometry step) to **Sun-tracking only**:

| Setting | Carriage pinned closed for |
| --- | --- |
| **All automatic control** (default) | Sun tracking, cloud suppression, and climate |
| **Sun-tracking only** | Sun tracking only |

Under **Sun-tracking only**, a cloud-suppression or climate win releases the carriage instead — it rises normally. The slats hold their last commanded angle rather than tracking further, since climate decisions don't command a tilt and cloud suppression commands one only when you set **Cloudy slat angle (optional)** (Climate → Light & Cloud).

Since v2026.10.0 there is also a built-in way to release the door entirely on a long overcast spell: set **Open fully after (optional)** in [Climate](Configuration-Climate#cloudy-slat-angle-and-open-fully-after). Once cloud suppression has held that long, the carriage opens too.

Manual override, custom position, weather, motion, and out-of-window decisions already move the carriage under both settings — this option only changes what an automatic winner does.

---

### Related pages

- [Custom Position](Configuration-Custom-Position): full custom-slot reference, including the tilt-only behavior section
- [Venetian (Dual-Axis) Blinds](Venetian-Blinds): how venetian covers resolve position and tilt
- [Handling Variable Cloud Cover](Advanced-Use-Cases-Cloudy-Days): debouncing noisy lux sensors
- [How It Decides](How-It-Decides): the full priority chain
- [Advanced Use Cases](Advanced-Use-Cases): all advanced use case recipes
