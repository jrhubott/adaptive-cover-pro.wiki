## Cover Types

> **Auto-detection (v4):** Since v4, cover type is inferred from the cover entity's HA `device_class` at creation time. `awning` → Horizontal; `shutter` / `curtain` / `shade` → Vertical; `blind` triggers a disambiguation prompt (roller vs. venetian); `garage` / `gate` / `door` / `damper` are rejected as unsupported. You can still override the inferred type during the disambiguation step if needed.

> **Specific motor or controller?** See [Hardware Compatibility](Hardware-Compatibility) for the settings particular hardware (Shelly, Somfy, KNX, Zigbee shades, skylights) needs to work correctly.

|              | Vertical                      | Horizontal                      | Tilted                          | Venetian Blind (Dual-Axis)      |
| ------------ | ----------------------------- | ------------------------------- | ------------------------------- | ------------------------------- |
|              | <img src="https://raw.githubusercontent.com/jrhubott/adaptive-cover-pro/main/images/image.png" width="150"> | <img src="https://raw.githubusercontent.com/jrhubott/adaptive-cover-pro/main/images/image-2.png" width="150"> | <img src="https://raw.githubusercontent.com/jrhubott/adaptive-cover-pro/main/images/image-1.png" width="150"> | <img src="https://raw.githubusercontent.com/jrhubott/adaptive-cover-pro/main/images/image-3.png" width="150"> |
| **Movement** | Up/Down                       | In/Out                          | Tilting                         | Up/Down + Tilt                  |
|              | [variables](Configuration-Vertical)        | [variables](Configuration-Horizontal)        | [variables](Configuration-Tilt) | [details](Venetian-Blinds)      |
| **Note**     |                               |                                 |                                 | Single HA entity with both `set_cover_position` and `set_cover_tilt_position`. See [Venetian Blinds](Venetian-Blinds) for hardware compatibility and migration from paired instances. |

### Oscillating (drop-arm) awning

A variant of the horizontal awning whose arm **sweeps through an arc** as it opens, so the fabric angle is a function of the open percentage rather than a fixed value (e.g. Somfy PositionableScreen). Choose **Oscillating awning (drop-arm)** in the cover-type picker. See [Oscillating Awning](Configuration-Oscillating-Awning) for the geometry parameters and the angle-vs-position model.

### Roof / skylight window

A position-only cover for a window set into a **sloped roof** (skylight, Velux-style roof window). The engine computes sun illumination and shade projection against the tilted plane rather than a vertical pane, so tracking starts and stops at the right times for the roof pitch. Choose **Roof window** in the cover-type picker. See [Roof / Skylight Window](Configuration-Roof-Window) for the pitch and ridge-height settings and the tilted-plane model.
