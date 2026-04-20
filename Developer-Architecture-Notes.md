# Developer Architecture Notes


### Data Coordinator Pattern

The integration uses Home Assistant's **Data Coordinator Pattern**:

```
┌─────────────────────────────────────┐
│  AdaptiveDataUpdateCoordinator      │
│  (coordinator.py)                   │
│                                     │
│  - Manages entity listeners         │
│  - Coordinates updates              │
│  - Calls calculation engine         │
│  - Controls cover entities          │
└─────────┬───────────────────────────┘
          │
          ├──> Listens to: sun, temp, weather, presence
          │
          ├──> Calls: AdaptiveVerticalCover/Horizontal/Tilt
          │            (calculation.py)
          │
          └──> Updates: sensor, switch, binary_sensor, button
                        (platform files)
```

### Cover Calculation Classes

Position calculations are in `calculation.py`:

- **`AdaptiveVerticalCover`** - Up/down blind calculations
- **`AdaptiveHorizontalCover`** - In/out awning calculations
- **`AdaptiveTiltCover`** - Slat rotation calculations
- **`NormalCoverState`** - Basic sun position mode
- **`ClimateCoverState`** - Climate-aware mode

Each has a `calculate_position()` method that returns 0-100.

### State Flow

```
1. State Change (sun/temp/weather/presence)
   ↓
2. Coordinator: async_check_entity_state_change()
   ↓
3. Coordinator: _async_update_data()
   ↓
4. Calculation: calculate_position()
   ↓
5. Coordinator: Apply inverse/interpolation
   ↓
6. Coordinator: Check if should control
   ↓
7. Coordinator: Call cover service
   ↓
8. Coordinator: Update entity listeners
   ↓
9. Entities: _handle_coordinator_update()
```

### Inverse State Behavior

**CRITICAL:** Do not change this behavior without careful consideration.

The `inverse_state` feature handles covers that don't follow Home Assistant guidelines:

1. Calculate position (0-100)
2. Apply inverse if enabled: `state = 100 - state`
3. For open/close-only covers: Compare inverted state to threshold
4. Send command to cover

See CLAUDE.md "Inverse State Behavior" section for full details.

### Configuration Flow UI

The integration provides a comprehensive multi-step configuration UI (`config_flow.py`):

**Enhanced User Experience:**
- **Rich Field Descriptions:** Every configuration field includes detailed descriptions with practical examples, recommended values, and context
- **Visual Units:** All numeric selectors display appropriate units (°, %, m, cm, minutes, lux, W/m²)
- **Consistent Interface:** NumberSelector with sliders for most numeric inputs, providing clear min/max bounds
- **Technical Term Explanations:** Complex concepts like azimuth, FOV (field of view), and elevation are explained in user-friendly language

**Translation Support:**
- English is the single source of truth: `translations/en.json`
- Shipped languages: English (en), German (de), French (fr)
- Additional languages are added via the `acp-translate` skill on maintainer request — see the Translations section in `CLAUDE.md`

**Configuration Steps:**
1. Initial setup: Choose cover type (vertical/horizontal/tilt)
2. Cover-specific settings: Dimensions, orientation, tracking parameters
3. Automation settings: Delta position/time, manual override, start/end times
4. Climate mode (optional): Temperature, presence, weather, lux/irradiance sensors
5. Weather conditions (if climate mode enabled)
6. Blind spot (optional): Define obstacles that block sun
7. Interpolation (optional): Custom position mapping for non-standard covers

**Best Practices for Config Flow Changes:**
- Always add `data_description` for new fields in `translations/en.json`, then run the `acp-translate` skill to propagate to DE/FR
- Use `NumberSelector` with `unit_of_measurement` for all numeric inputs
- Provide practical examples and typical values in descriptions
- Test configuration flow on mobile and desktop interfaces
- Keep descriptions concise but informative (2-4 sentences ideal)

## Additional Resources

- **User Documentation:** [README](https://github.com/jrhubott/adaptive-cover-pro/blob/main/README.md)
- **AI Assistant Instructions:** [CLAUDE.md](https://github.com/jrhubott/adaptive-cover-pro/blob/main/CLAUDE.md)
- **Home Assistant Docs:** https://developers.home-assistant.io/
- **Python Async Guide:** https://docs.python.org/3/library/asyncio.html
- **Ruff Documentation:** https://docs.astral.sh/ruff/

## Getting Help

- **Issues:** https://github.com/jrhubott/adaptive-cover-pro/issues
- **Discussions:** https://github.com/jrhubott/adaptive-cover-pro/discussions
- **Home Assistant Community:** https://community.home-assistant.io/

---

**Happy developing! 🚀**
