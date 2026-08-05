## Blindspot

> The blind spot is shown as an orange shaded area within the acceptance arc in the diagram above (see [Sun Tracking](Configuration-Sun-Tracking) section). It represents an angular range within the sun acceptance angle where obstructions (trees, buildings) block direct sunlight.

You can configure **up to 3 blind-spot slots** per instance (#701) — useful when more than one obstruction (say a tree and a neighbouring building) blocks different parts of the arc. Each slot carries the same fields:

Since #247 the left/right edges are stored as **signed gamma from the window normal**, where `0` is straight ahead (dead-center in front of the window) and positive is toward the left acceptance edge. The wedge spans **−Right ≤ gamma ≤ Left**, so it is only active when Left + Right > 0. (The old FOV-relative frame — where `0` meant the left FOV boundary — was retired; existing configs are migrated automatically.)

| Variables            | Default | Range                        | Example | Description                                                                                                          |
| -------------------- | ------- | ---------------------------- | ------- | -------------------------------------------------------------------------------------------------------------------- |
| Blind Spot Left (gamma from the window normal) | fov_left (90) | −fov_right to fov_left (−90 to 90 with a 90/90 FOV) | 35 | Upper (left) edge of the wedge, as signed gamma from the window normal: 0 = straight ahead, positive = toward the left acceptance edge. |
| Blind Spot Right (gamma from the window normal) | — | −fov_left to fov_right (−90 to 90 with a 90/90 FOV) | −15 | Lower (right) edge, **entered as its negation** — the wedge's lower bound is −(this value). Left + Right must be > 0. |
| Blind Spot Elevation | None    | 0-90                         | 50      | Sun-elevation threshold (degrees above the horizon) where the blind spot applies. Pair it with the elevation mode. |
| Blind Spot Elevation Mode | below | below / above           | above   | `below` (default) suppresses tracking while the sun is *below* the elevation threshold (a low obstruction such as a fence or building); `above` suppresses while the sun is *above* it (a high overhead obstruction such as an overhang, balcony, or deep recess). (#702) |

**Example — a horizontal overhang or awning above a window.** To stop the blind from closing while the sun is high enough that an overhead structure already shades the glass, set a wedge that covers the whole window front — **Left 90, Right 90** (a −90°–90° span) — with **elevation mode `above`** and the **elevation** set to the angle from the window's top edge up to the front lip of the overhang. Above that angle the sun is treated as blocked and tracking is suppressed; once it drops below (a low winter sun passing under the overhang), normal control resumes. Use one slot per window/overhang, since the shadow-line angle changes with the overhang's depth.

### Geometry: how the blind spot is measured

The blind spot is a pure angular wedge measured from a **single reference point: the window's center** (the azimuth/normal you configure). The configured cover width and height never enter the blind-spot test. Internally the slot carries only angular values (left, right, elevation, and an above/below elevation mode). The containment check compares the sun's bearing relative to the window normal against your left/right angles, with `0` meaning the sun is dead-center in front of the window.

This matters for wide covers. A wall on the left side of a 3 m terrace window clears the sun at a different angle depending on whether you sight from the left edge, the center, or the right edge. Because the calculation always uses the center, you compensate by hand:

- **Wall on the left:** the left edge of the window sees direct sun first as the sun emerges from behind the wall. Measure the blind-spot **exit** angle (the boundary where suppression ends) from the **left edge**.
- **Wall on the right:** mirror it. Measure the exit angle from the **right edge**.
- **Building in front, and you want suppression only while the *whole* window is shaded:** measure cross-wise for a narrower range. Take the left edge of the building from the **right edge** of the window, and the right edge of the building from the **left edge** of the window. Suppression then lifts as soon as direct sun can reach any part of the window.

The same single-reference rule applies to **Blind Spot Elevation**: it is a plain comparison of the sun's elevation against your threshold, with no sill-height or window-height correction. Estimate the threshold from the **bottom edge** of the window if you want tracking to resume the moment any part of the glass is lit. For a high obstruction such as an overhang, set the elevation mode to **above** and estimate the angle from the **top edge**.

For a small window these differences are negligible; for a wide terrace window the chosen reference edge can shift the blind-spot range by several degrees.
