## Blindspot

> The blind spot is shown as an orange shaded area within the FOV in the diagram above (see [Sun Tracking](Configuration-Sun-Tracking) section). It represents an angular range within the field of view where obstructions (trees, buildings) block direct sunlight.

| Variables            | Default | Range                 | Example | Description                                                                                                          |
| -------------------- | ------- | --------------------- | ------- | -------------------------------------------------------------------------------------------------------------------- |
| Blind Spot Left      | None    | 0-max(fov_right, 180) |         | Start point of the blind spot on the predefined field of view, where 0 is equal to the window azimuth - fov left.    |
| Blind Spot Right     | None    | 1-max(fov_right, 180) |         | End point of the blind spot on the predefined field of view, where 1 is equal to the window azimuth - fov left + 1 . |
| Blind Spot Elevation | None    | 0-90                  |         | Minimal elevation of the sun for the blindspot area.                                                                 |

### Geometry: how the blind spot is measured

The blind spot is a pure angular wedge measured from a **single reference point: the window's center** (the azimuth/normal you configure). The configured cover width and height never enter the blind-spot test. Internally the slot carries only angular values (left, right, elevation, and an above/below elevation mode). The containment check compares the sun's bearing relative to the window normal against your left/right angles, with `0` meaning the sun is dead-center in front of the window.

This matters for wide covers. A wall on the left side of a 3 m terrace window clears the sun at a different angle depending on whether you sight from the left edge, the center, or the right edge. Because the calculation always uses the center, you compensate by hand:

- **Wall on the left:** the left edge of the window sees direct sun first as the sun emerges from behind the wall. Measure the blind-spot **exit** angle (the boundary where suppression ends) from the **left edge**.
- **Wall on the right:** mirror it. Measure the exit angle from the **right edge**.
- **Building in front, and you want suppression only while the *whole* window is shaded:** measure cross-wise for a narrower range. Take the left edge of the building from the **right edge** of the window, and the right edge of the building from the **left edge** of the window. Suppression then lifts as soon as direct sun can reach any part of the window.

The same single-reference rule applies to **Blind Spot Elevation**: it is a plain comparison of the sun's elevation against your threshold, with no sill-height or window-height correction. Estimate the threshold from the **bottom edge** of the window if you want tracking to resume the moment any part of the glass is lit. For a high obstruction such as an overhang, set the elevation mode to **above** and estimate the angle from the **top edge**.

For a small window these differences are negligible; for a wide terrace window the chosen reference edge can shift the blind-spot range by several degrees.
