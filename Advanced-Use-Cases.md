## Advanced Use Cases

Recipes for wiring Adaptive Cover Pro to other Home Assistant entities and automations. Each pattern uses the [Runtime Configuration Services](Runtime-Configuration-Services) to change settings at runtime without touching the Options UI.

---

## Dynamic temperature thresholds

**Goal:** Adjust `temp_low` and `temp_high` from a dashboard slider or another entity, without opening the integration options every time.

**How it works:** Create `input_number` helpers for each threshold, then use an automation to call `adaptive_cover_pro.set_climate` whenever a slider changes. The service validates that `temp_low < temp_high` before saving, and the change persists across restarts.

### Step 1 — Create the helpers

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

### Step 2 — Wire the automation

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

The `condition` block is optional — `set_climate` already rejects calls where `temp_low ≥ temp_high` with a service error — but adding the condition prevents the error notification in the HA UI when someone accidentally drags the sliders into an invalid state.

### Extending to outdoor threshold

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

### Adding a dashboard card

Once the helpers exist, drop a standard Entities card or a [custom button card](https://github.com/custom-cards/button-card) onto your dashboard pointing at `input_number.acp_temp_low` and `input_number.acp_temp_high`. HA renders `input_number` helpers as sliders automatically.

---

## Dynamic tracking window

**Goal:** Drive the start and end of the tracking window from `input_datetime` helpers rather than fixed times — useful if your schedule changes by season or day type.

```yaml
input_datetime:
  acp_start:
    name: ACP — Tracking window start
    has_time: true
  acp_end:
    name: ACP — Tracking window end
    has_time: true
```

```yaml
automation:
  - alias: ACP — sync tracking window from helpers
    trigger:
      - platform: state
        entity_id:
          - input_datetime.acp_start
          - input_datetime.acp_end
    action:
      - service: adaptive_cover_pro.set_automation_timing
        target:
          entity_id: cover.your_cover
        data:
          start_entity: input_datetime.acp_start
          end_entity: input_datetime.acp_end
```

`set_automation_timing` stores the entity reference, not the current time value, so the coordinator re-reads it each cycle. Changing the helper later automatically shifts the window with no further automation needed.

---

## Related pages

- [Runtime Configuration Services](Runtime-Configuration-Services) — full reference for all `adaptive_cover_pro.*` services
- [Configuration — Climate](Configuration-Climate) — climate mode options UI
- [Configuration — Automation](Configuration-Automation) — tracking window and delta options UI
