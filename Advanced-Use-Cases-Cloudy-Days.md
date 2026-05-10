## Handling variable cloud cover

On days with passing clouds, lux sensors can cause covers to yo-yo: lux drops below the suppression threshold, the cover opens to the default position, lux recovers, and the cover closes again. This page shows three approaches to smooth that out, from a single config change to a full template sensor workaround.

---

### Why it happens

Cloud suppression runs at priority 60 in the pipeline. When any configured cloud-suppression input (lux, irradiance, cloud coverage, weather state) indicates it isn't sunny enough, solar tracking is skipped and the cover returns to the default position. Because lux sensors respond immediately to lighting changes, a cloud passing for two or three minutes is enough to trigger the full open-then-close cycle.

---

### Option 1: Lower the lux threshold

The simplest fix. 3500lx triggers on brief cloud passages in many climates; a genuine overcast typically drops lux far lower. Try 1000lx and test over a few days. Most short cloud passages won't cross the threshold; the cover stays at its tracked position until the cloud clears.

Set the threshold under **Sun Tracking** → **Lux Threshold** in the integration's options.

---

### Option 2: Raise the default position

Cloud suppression returns the cover to the configured default position. If that's 0% (fully retracted), the cover swings fully open on every cloud patch. Setting the default to 20-30% limits how far it opens, so the motion is smaller even when suppression does fire.

Set the default under **Position** → **Default Position**.

---

### Option 3: Add a hold time via a template sensor

HA template binary sensors support `delay_on`, which only activates after the condition has been true for a set duration. Two variants, depending on what behavior you want when a genuine overcast arrives.

#### Variant A: partial open, cloud suppression bypassed

Remove the lux entity from the integration's cloud suppression config. Create a template binary sensor with `delay_on` and wire it to a Custom Position slot at priority 65:

```yaml
template:
  - binary_sensor:
      - name: "Genuinely Cloudy"
        state: "{{ states('sensor.your_lux_sensor') | int < 3500 }}"
        delay_on:
          minutes: 5
```

Then configure a Custom Position slot:

| Setting | Value |
|---------|-------|
| Custom Position Sensor | `binary_sensor.genuinely_cloudy` |
| Custom Position | 20-25% |
| Priority | 65 |

**Behavior:** brief clouds are ignored and solar tracking continues. After 5 minutes below threshold the custom position fires, holding the cover partway rather than fully open. When the cloud clears, the sensor turns off immediately and solar tracking resumes.

```
... → Custom(65: partial open) → Cloud Suppression(60: bypassed) → Solar(40) → ...
```

#### Variant B: keep cloud suppression, add hold time

Keep the lux entity in cloud suppression but feed it a debounced numeric sensor. It reports 10000lx until lux has been below threshold for 5 continuous minutes, then reports 0lx:

```yaml
template:
  - binary_sensor:
      - name: "Lux Below Threshold"
        state: "{{ states('sensor.your_lux_sensor') | int < 3500 }}"
        delay_on:
          minutes: 5

  - sensor:
      - name: "Debounced Lux"
        unit_of_measurement: lx
        state: >
          {% if is_state('binary_sensor.lux_below_threshold', 'on') %}
            0
          {% else %}
            10000
          {% endif %}
```

Use `sensor.debounced_lux` as the lux entity in cloud suppression with threshold 3500lx.

**Behavior:** for the first 5 minutes below threshold, the debounced sensor reports 10000lx and cloud suppression doesn't fire. After 5 minutes it reports 0lx and suppression fires normally, sending the cover to the default position.

```
... → Cloud Suppression(60: fires after 5 min) → Solar(40) → ...
```

---

### Choosing between the variants

| | Variant A | Variant B |
|---|---|---|
| Brief cloud (< 5 min) | Cover stays at solar-tracked position | Cover stays at solar-tracked position |
| Extended cloud (> 5 min) | Cover moves to configured partial position | Cover moves to default position |
| Cloud suppression handler fires | No | Yes |
| Decision trace during cloud | `solar` or `custom_position` | `cloud_suppression` |

Use Variant A when you want the cover to hold at a specific partial position during overcast. Use Variant B when you want the standard cloud-suppression fallback but delayed.

---

### Diagnosing the behavior

Check `sensor.{your_device}_decision_trace`. The state shows which handler won; the `trace` attribute lists every handler that evaluated and why. During a cloud patch you should see `cloud_suppression` (Variant B, or no debounce configured) or `solar` / `custom_position` (Variant A).

---

## Related pages

- [How It Decides](How-It-Decides): full priority chain with cloud suppression details
- [Custom Position](Configuration-Custom-Position): custom slot configuration reference
- [Sun Tracking](Configuration-Sun-Tracking): lux threshold and other tracking settings
- [Advanced Use Cases](Advanced-Use-Cases): all advanced use case recipes
