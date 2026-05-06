## Venetian Blinds (Dual-Axis)

![Venetian blind dual-axis diagram](https://raw.githubusercontent.com/jrhubott/adaptive-cover-pro/main/images/diagram_venetian.svg)

The **Venetian Blind (Dual-Axis)** cover type drives BOTH the vertical position
AND the slat tilt of a single Home Assistant cover entity from a single Adaptive
Cover Pro instance. It is the right pick when your blind exposes both
`set_cover_position` and `set_cover_tilt_position` services on one entity —
typical for KNX, Somfy IO/Tahoma, Shelly 2PM, and similar dual-axis hardware.

> Closes [#33](https://github.com/jrhubott/adaptive-cover-pro/issues/33). Shipped
> in v2.20.0.

### When to use this cover type

| Use this if ... | Use [Vertical](Configuration-Vertical) or [Tilt](Configuration-Tilt) instead if ... |
| --- | --- |
| Your blind has both vertical movement AND slat tilt on the same HA cover entity | Your hardware separates them into two HA entities |
| You want one Adaptive Cover Pro instance to coordinate both axes | You want different position vs. tilt logic per blind |
| You see "manual override" trips every time the cover moves vertically (motor back-rotates the slats) | Your blind only has one axis |

If you currently run a paired `cover_blind` + `cover_tilt` setup against the
same physical blind, see [Migration from paired instances](#migration-from-paired-instances)
below.

### Geometry inputs

The setup wizard's Geometry step for venetian collects BOTH vertical-blind and
slat-tilt parameters in a single screen. Reuse the same values you'd use for
their single-axis counterparts.

| Variable | Default | Range | Description |
| --- | --- | --- | --- |
| Window Height | 2.1 m | 0.1–50 m | Glass area covered (top to bottom of the protected zone) |
| Window Width | 1.0 m | 0.1–50 m | Width of the glass / blind |
| Window Depth | 0.0 m | 0–5 m | Reveal depth — how far the window sits inside the wall |
| Sill Height | 0.0 m | 0–50 m | Height of the sill above floor — used for sun-penetration math |
| Slat Depth | 3 cm | 0.1–15 cm | Width of each slat (front to back) |
| Slat Distance | 2 cm | 0.1–15 cm | Vertical centre-to-centre between slats |
| Tilt Mode | Bi-directional | mode1 / mode2 | mode1 = 0–90°, mode2 = 0–180° |

See [Configuration-Vertical](Configuration-Vertical) and
[Configuration-Tilt](Configuration-Tilt) for diagrams of how each value is
measured.

### How dual-axis sequencing works

When the engine resolves a new position for a venetian instance, the integration:

1. Sends `cover.set_cover_position` with the engine's resolved position.
2. Polls the cover's `current_position` attribute every 500 ms until either:
   - the cover reports a position within tolerance of the target, OR
   - the position stops changing for 3 consecutive samples (handles motors
     that overshoot and back-track), OR
   - the 60-second timeout fires.
3. Sends `cover.set_cover_tilt_position` with the slat angle the engine derives
   for that resolved position.

Real-motor venetians (KNX, Somfy IO, Shelly 2PM) back-rotate the slats as a
side-effect of vertical motion. Sequencing the commands lets the motor finish
its full vertical-then-back-rotate cycle before our tilt command lands, so the
two commands do not fight.

### Manual override on dual-axis

Manual override is evaluated **per-axis** for venetian:

- **Position-axis drift** behaves exactly as it does for a `cover_blind`. A
  user-initiated change to `current_position` beyond the threshold still trips
  manual override and pauses automation as usual.
- **Tilt-axis drift** is suppressed for **90 seconds** after each
  `set_cover_position` command. The motor's back-rotate runs inside that window
  and is intentionally ignored — that drift is not a user touch. After the
  window elapses, a tilt delta still trips manual override (e.g. you grab the
  wand and rotate the slats yourself).

This mirrors the OPs' real-world expectation in #33: moving the cover up/down
should not be misread as a tilt override, but actually touching the slats
should still be respected.

### Decision Trace and diagnostics

For venetian instances, the Decision Trace sensor adds a synthetic terminal
step labelled `venetian_engine` after the normal handler chain. Its
`reason` field shows the slat-angle calculation, and a new `tilt` attribute
appears alongside the position the pipeline resolved:

```yaml
trace:
  - handler: solar
    matched: true
    reason: "sun in FOV — position 60%"
    position: 60
  - handler: venetian_engine
    matched: true
    reason: "slat angle for position 60% — tilt 80%"
    position: 60
    tilt: 80
```

The diagnostics download includes a `tilt` field on the same level as
`position` whenever the cover type is `cover_venetian`.

### Out of scope (v2.20.0)

These were intentionally deferred to keep the first dual-axis release focused.
Each is tracked in `todo.md` and will land in a later release:

- **Auto-suspend on physical switch open/close** — fully opening the cover via
  a wall switch suspending auto-control until you fully close it. Raised in
  #33; needs more design before implementation.
- **Per-axis override config** — today `force_override_position`,
  `custom_position_N`, climate position, and `sunset_position` are scalar
  (they set position; tilt is engine-derived). Adding optional per-axis tilt
  companions is a follow-up.
- **Glare zones for venetian** — currently `cover_blind` only.
- **Cloud-suppression staged tilt** ([#175](https://github.com/jrhubott/adaptive-cover-pro/issues/175)) — now unblocked.

### Migration from paired instances

Existing setups that used **two** Adaptive Cover Pro instances (one
`cover_blind` and one `cover_tilt`, both pointing at the same physical entity)
should consolidate to a single venetian instance:

1. **Note your existing settings** — geometry, schedules, sensors, climate
   thresholds, force/weather/custom override config — from BOTH old instances.
2. Delete both old instances from **Settings → Devices & services →
   Adaptive Cover Pro**.
3. Add a new instance and pick **Venetian Blind (Dual-Axis)** as the cover type.
4. Re-enter your geometry and any overrides. Most non-geometry options can be
   copied over verbatim from the `cover_blind` instance — the venetian engine
   makes its own slat decisions, so the `cover_tilt` instance's override config
   is no longer needed.
5. Use the **Decision Trace** sensor to sanity-check the first few cycles.

A guided merge flow inside the config UI is on the follow-up list. For v2.20.0,
this manual migration is the recommended path.

### Hardware confirmed

These integrations have been confirmed compatible during the v2.20.0 beta cycle:

- **KNX** (single cover entity exposing both services)
- **Somfy IO / Tahoma Switch (local API)** — single-motor blinds that close
  vertically then back-rotate to set tilt
- **Shelly 2PM**

If your dual-axis venetian uses a different integration and works (or doesn't),
please report on
[#33](https://github.com/jrhubott/adaptive-cover-pro/issues/33) so we can
expand this list.
