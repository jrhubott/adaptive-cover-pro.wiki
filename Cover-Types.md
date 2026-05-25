## Cover Types

> **Auto-detection (v4):** Since v4, cover type is inferred from the cover entity's HA `device_class` at creation time. `awning` → Horizontal; `shutter` / `curtain` / `shade` → Vertical; `blind` triggers a disambiguation prompt (roller vs. venetian); `garage` / `gate` / `door` / `damper` are rejected as unsupported. You can still override the inferred type during the disambiguation step if needed.

|              | Vertical                      | Horizontal                      | Tilted                          | Venetian Blind (Dual-Axis)      |
| ------------ | ----------------------------- | ------------------------------- | ------------------------------- | ------------------------------- |
|              | <img src="https://raw.githubusercontent.com/jrhubott/adaptive-cover-pro/main/images/image.png" width="150"> | <img src="https://raw.githubusercontent.com/jrhubott/adaptive-cover-pro/main/images/image-2.png" width="150"> | <img src="https://raw.githubusercontent.com/jrhubott/adaptive-cover-pro/main/images/image-1.png" width="150"> | <img src="https://raw.githubusercontent.com/jrhubott/adaptive-cover-pro/main/images/image-3.png" width="150"> |
| **Movement** | Up/Down                       | In/Out                          | Tilting                         | Up/Down + Tilt                  |
|              | [variables](Configuration-Vertical)        | [variables](Configuration-Horizontal)        | [variables](Configuration-Tilt) | [details](Venetian-Blinds)      |
| **Note**     |                               |                                 |                                 | Single HA entity with both `set_cover_position` and `set_cover_tilt_position`. See [Venetian Blinds](Venetian-Blinds) for hardware compatibility and migration from paired instances. |
