## Dynamic temperature thresholds

Drive `temp_low`, `temp_high`, and `outside_threshold` from something other than a fixed number — a season, a helper, an outdoor sensor. There are two ways to do it, and the right one depends on whether you want a draggable dashboard control.

- **A template in the field (simplest).** Each of the three comfort thresholds accepts a Jinja2 template directly in the options UI, rendered to a number once per cycle. No helper, no automation, no service call. Use this when the value is a formula — by month, by presence, by a sensor reading.
- **The `set_climate` service (dashboard slider).** Wire an `input_number` helper to a slider and push it into the integration with `adaptive_cover_pro.set_climate`. Use this when you specifically want a slider on a dashboard that someone drags. The rest of this page covers that setup.

### A template in the field

Open the cover's **Climate → Temperature & Climate** options and type a template into Minimum Comfort Temperature, Maximum Comfort Temperature, or Outdoor Temperature Threshold:

```jinja
{# Cooler comfort band in winter, warmer in summer #}
{{ 23 if now().month in (11, 12, 1, 2) else 26 }}
```

```jinja
{# Follow a helper, falling back to 25 if it goes unavailable #}
{{ states('input_number.summer_high_temp') | float(25) }}
```

A template that fails to render falls back to the field's default for that cycle, and the resolved value shows up in diagnostics. See [Templated Thresholds](Templated-Thresholds) for the full behaviour and the complete list of fields that accept a template. If a formula covers your case, you are done here — the slider recipe below is only for when you want a hands-on dashboard control.

---

### Dashboard slider via `set_climate`

The `adaptive_cover_pro.set_climate` service accepts all three fields, validates them, and persists the result across restarts. Pair it with an `input_number` helper to get a draggable slider.

#### Step 1: Create the helpers

In **Settings → Helpers → Create Helper → Number**, add:

| Helper | Min | Max | Step | Unit | Initial value |
|---|---|---|---|---|---|
| `input_number.acp_temp_low` | 0 | 90 | 0.5 | °C | 21 |
| `input_number.acp_temp_high` | 0 | 90 | 0.5 | °C | 25 |

Or declare them in `configuration.yaml`:

```yaml
input_number:
  acp_temp_low:
    name: ACP — Low temperature threshold
    min: 0
    max: 90
    step: 0.5
    unit_of_measurement: "°C"
    initial: 21

  acp_temp_high:
    name: ACP — High temperature threshold
    min: 0
    max: 90
    step: 0.5
    unit_of_measurement: "°C"
    initial: 25
```

#### Step 2: Wire the automation

```yaml
automation:
  - alias: ACP — sync temperature thresholds from sliders
    trigger:
      - platform: state
        entity_id:
          - input_number.acp_temp_low
          - input_number.acp_temp_high
    condition:
      - condition: template
        value_template: >
          {{ states('input_number.acp_temp_low') | float <
             states('input_number.acp_temp_high') | float }}
    action:
      - service: adaptive_cover_pro.set_climate
        target:
          entity_id: cover.your_cover   # or use area_id / device_id
        data:
          temp_low: "{{ states('input_number.acp_temp_low') | float }}"
          temp_high: "{{ states('input_number.acp_temp_high') | float }}"
```

The `condition` block is optional. `set_climate` already rejects calls where `temp_low ≥ temp_high` with a service error, but the condition prevents the error notification appearing in the HA UI when someone drags the sliders into an invalid state.

#### Extending to outdoor threshold

Add a third helper (`input_number.acp_outside_threshold`) and extend the automation:

```yaml
action:
  - service: adaptive_cover_pro.set_climate
    target:
      entity_id: cover.your_cover
    data:
      temp_low: "{{ states('input_number.acp_temp_low') | float }}"
      temp_high: "{{ states('input_number.acp_temp_high') | float }}"
      outside_threshold: "{{ states('input_number.acp_outside_threshold') | float }}"
```

#### Adding a dashboard card

Once the helpers exist, add a standard Entities card or a [custom button card](https://github.com/custom-cards/button-card) pointing at the two `input_number` entities. HA renders `input_number` helpers as sliders automatically.

---

## Related pages

- [Templated Thresholds](Templated-Thresholds): putting a template straight into the threshold field
- [Runtime Configuration Services](Runtime-Configuration-Services): full `set_climate` field reference
- [Configuration — Climate](Configuration-Climate): climate mode options UI
- [Advanced Use Cases](Advanced-Use-Cases): all advanced use case recipes
