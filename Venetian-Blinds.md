## Venetian Blinds (Dual-Axis)

![Venetian blind dual-axis diagram](https://raw.githubusercontent.com/jrhubott/adaptive-cover-pro/main/images/diagram_venetian.svg)

The **Venetian Blind (Dual-Axis)** cover type drives BOTH the vertical position
AND the slat tilt of a single Home Assistant cover entity from a single Adaptive
Cover Pro instance. It is the right pick when your blind exposes both
`set_cover_position` and `set_cover_tilt_position` services on one entity,
typical for KNX, Somfy IO/Tahoma, Shelly 2PM, and similar dual-axis hardware.

> Closes [#33](https://github.com/jrhubott/adaptive-cover-pro/issues/33). Shipped
> in v2.20.0; enhanced with **tilt-only mode** and **continuous tilt tracking** in v2.21.0.

### When to use this cover type

| Use this if ... | Use [Vertical](Configuration-Vertical) or [Tilt](Configuration-Tilt) instead if ... |
| --- | --- |
| Your blind has both vertical movement AND slat tilt on the same HA cover entity | Your hardware separates them into two HA entities |
| You want one Adaptive Cover Pro instance to coordinate both axes | You want different position vs. tilt logic per blind |
| You see "manual override" trips every time the cover moves vertically (motor back-rotates the slats) | Your blind only has one axis |

If you currently run a paired `cover_blind` + `cover_tilt` setup against the
same physical blind, see [Migration from paired instances](Venetian-Blinds#migration-from-paired-instances)
below.

### Geometry inputs

The setup wizard's Geometry step for venetian collects BOTH vertical-blind and
slat-tilt parameters in a single screen. Reuse the same values you'd use for
their single-axis counterparts.

| Variable | Default | Range | Description |
| --- | --- | --- | --- |
| Window Height | 2.1 m | 0.1–50 m | Glass area covered (top to bottom of the protected zone) |
| Window Width | 1.0 m | 0.1–50 m | Width of the glass / blind |
| Window Depth | 0.0 m | 0–5 m | Reveal depth: how far the window sits inside the wall |
| Sill Height | 0.0 m | 0–50 m | Height of the sill above floor; used for sun-penetration math |
| Slat Depth | 3 cm | 0.1–15 cm | Width of each slat (front to back) |
| Slat Distance | 2 cm | 0.1–15 cm | Vertical centre-to-centre between slats |
| Tilt Mode | Bi-directional | mode1 / mode2 | mode1 = 0–90°, mode2 = 0–180° |
| **Tilt Safety Margin** | 0.0 | 0.0–1.0 | Closes the slats a little further than the exact grazing angle so a sliver of direct sun does not leak past at extreme sun angles (low elevation, edge of FOV). `0.0` (default) keeps the exact grazing angle — a byte-for-byte no-op, so existing setups are unchanged. Raise toward `1.0` to apply the full geometry-aware margin the vertical axis already uses, in the slat-closing direction. See [Tilt safety margin](Venetian-Blinds#tilt-safety-margin) below. |
| Skip Tilt Above Position | 95 % | 50–100 % | Skip the tilt command when the commanded position exceeds this value. At high positions the slats are retracted into the housing — tilting is physically meaningless and causes an unnecessary motor back-drive. Increase this threshold if your blind can still tilt near the top; decrease it if the motor tries to tilt when fully raised. |
| **Tilt Skip Mode** | Neutral | neutral / suppress | What to send for the tilt axis once the position is above **Skip Tilt Above Position**. `neutral` (default) sends a benign fully-open tilt to overwrite the actuator's cached slat angle — the behaviour KNX and Shelly need so the slats don't snap back to a stale value. `suppress` sends no tilt command at all, so blinds whose position and tilt share one motor (coupled-axis) stay parked on the open endpoint instead of being nudged (issue #748). Leave on `neutral` unless a coupled-axis blind visibly re-tilts when raised past the skip threshold. |
| **Post-settle Hold** | 3.0 s | 0.0–10.0 s | How long to wait after the carriage reports it has settled before sending the tilt command. Most motors (KNX, Somfy IO, Shelly 2PM) back-rotate the slats for ~1–2 s after vertical motion stops; the hold lets that firmware reassert finish so the tilt command lands *after* it instead of being overwritten. Raise this if you observe the slats snapping back to a stale angle a second or two after a position change (FGR223 with slower actuator firmware has been seen needing 3–4 s). Lower it toward 0 if your actuator commits to its final position instantly. |
| **Post-settle Wait Mode** | Fixed delay | fixed_delay / entity_state | How the integration waits between the carriage settling and sending the tilt command. `fixed_delay` (default) always waits the full **Post-settle Hold** duration above — safe for every actuator. `entity_state` instead polls the cover entity's own state and sends the tilt command the moment it stops reporting `opening`/`closing`, so actuators with reliable motion states (e.g. Shelly 2PM) don't wait longer than they need to. Falls back to the fixed-delay wait if the entity's state is unavailable, or if the carriage is still moving once the Post-settle Hold budget elapses. |
| **Operating Mode** | position and tilt | position_and_tilt / tilt_only | See [Operating modes](Venetian-Blinds#operating-modes) below. |
| **Tilt-only scope** | All automatic control | all_automatic_control / sun_tracking_only | *Tilt only mode only.* Which automatic decisions pin the carriage closed at 0%. See [Tilt only](Venetian-Blinds#tilt-only) below. |
| **Inverse Tilt** | off | on / off | Inverts the tilt axis only. Enable when your hardware's tilt 0 means slats-open and 100 means slats-closed (opposite of the HA convention). This is separate from the position-axis "Inverse state" toggle. Most covers do not need this — only enable if the slats move the wrong way. |

See [Configuration-Vertical](Configuration-Vertical) and
[Configuration-Tilt](Configuration-Tilt) for diagrams of how each value is
measured.

### Operating modes

Two modes control how the position and tilt axes interact. Select one in the Geometry step under **Operating Mode**.

#### Position and tilt (default)

The cover lowers to the engine-calculated position and the slats tilt to the optimal angle for that position. Both axes move in sequence on each update cycle. Best for blinds where you want the position to track the sun's elevation while the slats fine-tune the angle.

- Position tracks sun elevation (same as `cover_blind`)
- Slat angle is derived from the position the engine chose
- Tilt updates continuously even when the position has not changed (e.g. when sun azimuth shifts but elevation holds steady)

#### Tilt only

The cover closes completely to position 0% for every automatic decision — sun tracking, cloud suppression, and climate — while only the slat angle tracks the sun. Best when you always want full coverage and want maximum glare control through tilt alone.

- Position is forced to 0% (closed) whenever an automatic handler wins, by default
- Slat angle tracks the sun continuously on every update cycle while sun tracking is in control
- Non-solar pipeline decisions (weather, manual override, custom position) still work normally — the position rewrite only applies to the automatic winners named above

> **Tilt is SOLAR-only**: the tilt angle is only calculated and sent when the solar handler wins the pipeline. For all other control methods (default position, weather safety, manual override, custom position, climate, etc.) no tilt command is issued — the slats remain at whatever angle the last solar cycle set them to.

**Tilt-only scope** (`venetian_tilt_only_scope`, Geometry step, *added in v2026.9.0*) controls which of those automatic decisions the carriage pin applies to. **All automatic control** (default) pins the carriage for sun tracking, cloud suppression, and climate alike — the behaviour described above. **Sun-tracking only** narrows the pin to sun-tracking wins alone: a cloud-suppression or climate win now releases the carriage instead — it rises normally, while the slats hold their last commanded angle, since cloud suppression and climate decisions don't command a tilt.

This matters most for a tilt-only venetian mounted on a door or walkway: under the default scope, a cloud-suppression or climate win closes the carriage just as hard as sun tracking does, which physically blocks the door on every overcast day. Switch to **Sun-tracking only** to fix that. Manual override, custom position, weather, motion, and out-of-window decisions already move the carriage under both settings — this option only changes what an automatic winner does. See [Venetian tilt-only on overcast days](Advanced-Use-Cases-Venetian-Tilt-Only) for the door-access use case worked through end to end.

### Tilt safety margin

The tilt axis calculates the *exact* grazing slat angle — the shallowest tilt
that still blocks direct sun through the slat gap. With no slack, common slat
geometries land at or near horizontal, and at the edge of the sun acceptance angle or
at low sun elevation a sliver of direct sun can leak past onto the floor.

The **Tilt Safety Margin** (Geometry step) closes the slats a little further
than that exact angle to absorb real-world geometry error and off-axis sun. It
reuses the same angle-dependent geometry margin the vertical position axis
already applies (via `SafetyMarginCalculator`), but in the slat-*closing*
direction — the extra closure concentrates at the extreme angles where leaks
happen and is zero at benign midday angles.

- **`0.0` (default)** — off. The slat angle is exactly today's grazing value; a
  byte-for-byte no-op, so upgrading changes nothing for existing setups.
- **`1.0`** — the full geometry margin. This is capped at exactly the magnitude
  the vertical axis uses, so tilt can never be pushed more aggressively than the
  already-proven vertical curve.
- **In between** — scales that margin proportionally. Start around `0.3–0.5` if
  you see residual sun and raise until it clears.

Prefer this geometry-aware margin over manually forcing the slats flatter with a
blunt maximum-tilt cap: the margin adds closure only when the geometry needs it,
where a fixed cap over-closes the slats all day. The margin is applied before
the tilt min/max clamp, so any tilt cap you set still wins as a hard ceiling.

This option is **venetian only** — standalone `cover_tilt` covers are
unaffected. It surfaces in both the initial setup wizard and the options flow.

### How dual-axis sequencing works

When the engine resolves a new position for a venetian instance, the integration:

1. Sends `cover.set_cover_position` with the engine's resolved position.
2. Polls the cover's `current_position` attribute every 500 ms until either:
   - the cover reports a position within tolerance of the target, OR
   - the position stops changing for 3 consecutive samples (handles motors
     that overshoot and back-track), OR
   - the 60-second timeout fires.
3. Waits according to **Post-settle Wait Mode**: `fixed_delay` (default) always waits **Post-settle Hold** seconds (default 3.0 s) after settle is reported; `entity_state` instead polls the cover's own state and proceeds the moment it stops reporting `opening`/`closing`, falling back to the fixed wait if the state is unavailable or still moving once the hold budget elapses. Either way, this lets the motor finish its back-rotate / firmware reassert before the next command lands.
4. Sends `cover.set_cover_tilt_position` with the slat angle the engine derives
   for that resolved position — unless the commanded position exceeds the
   **Skip Tilt Above Position** threshold (default 95 %). Above the threshold,
   **Tilt Skip Mode** decides what happens: `neutral` (default) sends a benign
   fully-open tilt to overwrite the actuator's cached angle, while `suppress`
   sends no tilt command at all so coupled-axis blinds stay parked on the open
   endpoint (issue #748).

**Continuous tilt tracking**: when the sun azimuth shifts but the engine's calculated position is the same as the cover's current position, no `set_cover_position` command is sent. In that case the integration still sends a `set_cover_tilt_position` command to update the slat angle. This ensures the slats track the sun even when the blind's height stays constant throughout a portion of the day.

Real-motor venetians (KNX, Somfy IO, Shelly 2PM) back-rotate the slats as a
side-effect of vertical motion. Sequencing the commands lets the motor finish
its full vertical-then-back-rotate cycle before our tilt command lands, so the
two commands do not fight.

### Drift reset

Some motors — especially ones that report back an internal position/tilt
estimate rather than reading a real angle sensor — drift out of true after
many small tilt adjustments: each individual command lands close enough to
pass tolerance, but the error keeps accumulating in one direction over the
day. **Drift reset** periodically drives the slats through an endpoint and
back to physically re-zero them, flushing that accumulated error.

| Variable | Default | Range | Description |
| --- | --- | --- | --- |
| **Drift-reset Threshold** (`venetian_tilt_reset_threshold`) | 0 (disabled) | 0–5000 % accumulated | Accumulated commanded tilt-% change that triggers a reset. Each real tilt send (not deduped, not a dry run, not gated) adds the size of that tilt change to a per-cover running total; crossing this threshold drives the slats to an endpoint (see Direction below) and back to the target. `0` disables the feature entirely — this is the default, so upgrading changes nothing until you raise it. |
| **Drift-reset Direction** (`venetian_tilt_reset_direction`) | Open | open / close | Which endpoint the reset drives to before returning to the target. `open` (default) drives fully open, then back — the original behaviour. `close` drives fully closed, then back instead — useful for a cover that sits near-closed during tracking (a faster, quieter reset) or for an actuator that re-zeros the slats on a close command. |
| **Drift-reset Scope** (`venetian_tilt_reset_scope`) | All tilt commands | all_tilt_commands / sun_tracking_only | Which tilt commands are allowed to accumulate drift and trigger the reset. `all_tilt_commands` (default) counts every tilt send — the original behaviour. `sun_tracking_only` restricts the accumulator to solar-tracking commands (the pipeline's winning handler is Solar), so a Custom Position slot, manual override, or climate mode that fixes the tilt to a specific angle no longer counts toward the reset and doesn't trigger the full-open-then-return cycle in the middle of an unrelated hold. |

All three options are venetian-only and live on the Geometry step alongside
the other tilt settings.

**When to use Sun-tracking-only scope:** if you also use a Custom Position
slot to hold the tilt at a fixed angle at certain times (e.g. a privacy angle
at dusk), the default `all_tilt_commands` scope counts those custom-position
tilt sends toward the drift accumulator too — so the visible full-open reset
cycle can fire while a custom position is holding the slats, which reads as
an unexpected movement. Switching to `sun_tracking_only` keeps the reset
tied to the repeated small solar-tracking adjustments that actually cause
mechanical drift, and leaves discrete custom/manual/climate tilt targets
alone.

### Timeouts and Manual-Override Detection

#### The detection problem

Manual override on a venetian is hard because two events look identical from
the outside: a non-ADP tilt change (Home Assistant UI, a physical or virtual
remote, voice assistant, another automation) and the actuator back-rotating
the slats as a side-effect of finishing a position command. Both arrive as a
sudden tilt-axis delta with no ADP-issued command in flight. The integration
uses layered timeouts to bias toward suppressing motor side-effects in the
moments after a position command, then progressively reverts to override
detection as time passes.

#### Three layered timeouts (both axes from v2.23.4; tilt axis only before that)

After a `set_cover_position` command lands, both the tilt axis and (from
v2.23.4) the position axis are gated by three windows that run concurrently.
Any one that's still open suppresses the manual-override path.

- **Command grace (5 s)**, `COMMAND_GRACE_PERIOD_SECONDS`. Axis deltas in
  the first 5 seconds after `set_cover_position` are always suppressed.
  Catches the immediate hardware-acknowledged back-rotate that fires
  before `cover.state` even leaves `opening`/`closing`.
- **Post-settle delta cap (5 s window, delta ≤ 30 %)**,
  `VENETIAN_POST_SETTLE_CAP_GRACE_SECONDS`. Once `cover.state` reports
  settled, drift up to 30 % is suppressed for the next 5 seconds. Catches
  the normal back-rotate burst small actuators publish right after stop.
- **Post-settle publish lag (default 45 s, any delta — configurable from v2.23.4)**,
  see [Publish-lag window](Venetian-Blinds#publish-lag-window-tuning) below. The clock
  starts the moment the sequencer **observes** the `moving → settled`
  transition inside its internal settle loop, not the moment the command
  was sent. Catches slow-bus republish on integrations like KNX and Somfy
  IO via Tahoma where the back-rotate value lands tens of seconds after
  the cover physically settles.

> **v2.23.4 — cross-axis suppression.** Before v2.23.4 these windows
> protected only the tilt axis. A late position-state publish from a slow
> actuator (KNX, Fibaro, Shelly republish) could fire `manual_override_set`
> 30-90 s after a commanded move. From v2.23.4 the same three windows
> protect the position axis too, and the publish-lag window is exposed as
> a per-instance option. See [#33](https://github.com/jrhubott/adaptive-cover-pro/issues/33).

#### Startup grace in the settle detector

`VENETIAN_POSITION_SETTLE_STARTUP_GRACE_SECONDS = 6.0`. Some actuators
(notably Somfy IO via Tahoma) take 3-5 seconds to begin physical travel
after the service call. During that pre-motion window `cover.state` still
reads `open`/`closed` and `current_position` is unchanged. Without this
grace, the settle detector would mistake the pre-motion same-position
samples for a stall, declare settle, and start the 45 s publish-lag clock
20-30 seconds before the cover actually stops moving. The 6 s startup
grace blocks stall declaration until either (a) the cover has been
observed in `opening` or `closing` at least once, or (b) 6 seconds of
wall-clock time have elapsed since the settle loop began.

#### What you'll see

When the layered timeouts catch a motor side-effect, the Decision Trace
shows `manual_override_rejected_tilt_suppression`. When a non-ADP tilt
change arrives **after** all three windows close (you adjusted the tilt
from Home Assistant, a remote, or another automation), the trace shows
`manual_override_set` and the manual-override switch flips.

A non-ADP tilt change that lands **during** one of the windows is treated
as a motor side-effect and won't trip override: the integration can't
tell the two apart while a command is still settling. If you adjust the
tilt from outside ADP within ~45 s of an ADP-driven position command, the
integration will keep tracking. The **Reset Manual Override** button on
the integration's device page is the escape hatch.

#### Publish-lag window tuning

From v2.23.4, the post-settle publish-lag window (third bullet above) is
exposed as a per-instance option under **Geometry → Publish-lag window (s)**.
Default 45 s, range 15–180 s. The other two windows remain compile-time
constants — open an issue if you need them tunable.

**When to widen.** The 45 s default suits Somfy IO via Tahoma and most KNX
setups. Widen toward 60–120 s if:

- Your actuator publishes a stale `current_position` (or stale tilt) 30–90 s
  after the cover has physically stopped — common on slow KNX bus, certain
  Fibaro / Shelly republish behaviour, and some Z2M reporting intervals.
- You see `manual_override_set` events that fire well after a commanded
  move with no user touch, especially right when the sun leaves the FOV
  and the cover commands itself open.

**How to identify the symptom from diagnostics.** Download the integration's
diagnostics JSON (Devices & Services → Adaptive Cover Pro → Download
Diagnostics) and look in the debug block for:

- `primary_axis_suppression_last_24h` — a per-entity counter of how many
  times the publish-lag window saved you from a false override in the last
  24 hours. Absent or `0` means the window isn't firing for you and the
  default is fine. A daily count climbing into the dozens means the window
  is doing useful work and you should consider widening it so it covers
  the long tail.
- `manual_override_rejected_primary_axis_suppression` events in the
  `manual_override_history` block — the suppression's audit trail, one
  entry per fired suppression. The event records the delta and timing that
  triggered it.

A WARN-level log line also fires on the first suppression per process and
no more than once per hour per entity, e.g.:

```
Primary-axis manual override suppressed for cover.living_room_blind
  (publish-lag, age=58.2s, count_last_24h=7).
  If this fires repeatedly for the same actuator, increase
  'venetian_backrotate_publish_lag' in options.
```

**When to narrow.** Decrease the window only if you have an unusually fast
actuator and want tighter false-touch detection — most users should leave
the default alone or widen it. Narrower windows let genuine user touches
register sooner after an ADP-driven move, at the cost of risking the kind
of false override #33 documented.

### Decision Trace and diagnostics

For venetian instances, the Decision Trace sensor adds a synthetic terminal
step labelled `venetian_engine` after the normal handler chain. Its
`reason` field shows the slat-angle calculation, and a new `tilt` attribute
appears alongside the position the pipeline resolved:

For **position and tilt** mode:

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

For **tilt only** mode, an extra `venetian_mode` step appears before `venetian_engine` showing the position rewrite:

```yaml
trace:
  - handler: solar
    matched: true
    reason: "sun in FOV — position 60%"
    position: 60
  - handler: venetian_mode
    matched: true
    reason: "tilt-only mode: position 60% → 0% (closed); tilt drives the slats"
    position: 0
    tilt: 80
  - handler: venetian_engine
    matched: true
    reason: "slat angle for position 0% — tilt 80%"
    position: 0
    tilt: 80
```

The diagnostics download includes a `tilt` field on the same level as
`position` whenever the cover type is `cover_venetian`.

### Position limits

The **Maximum Position** and **Minimum Position** options (in the Position Settings step) constrain the **carriage (vertical) axis** only. They set a floor and ceiling on how far the cover raises or lowers. They do not cap the slat tilt angle — tilt is computed from sun geometry and is not bounded by these values.

If you want to prevent the cover from opening above a certain point, set `max_position`. If you want to prevent it from closing below a certain point, set `min_position`. The slat angle will still track the sun freely within those carriage bounds.

Dedicated tilt-axis min/max limits are planned as a future enhancement; until then, the **Skip Tilt Above Position** threshold (Geometry step) is the closest equivalent — it suppresses the tilt command entirely when the cover is raised above that point.

### Out of scope

These are still deferred; each is tracked and will land in a later release:

- **Auto-suspend on physical switch open/close**: fully opening the cover via
  a wall switch suspending auto-control until you fully close it. Raised in
  #33; needs more design before implementation.
- **Per-axis override config**: today `force_override_position`,
  `custom_position_N`, climate position, and `sunset_position` are scalar
  (they set position; tilt is engine-derived). Adding optional per-axis tilt
  companions is a follow-up.
- **Glare zones for venetian**: currently `cover_blind` only.
- **Cloud-suppression staged tilt** ([#175](https://github.com/jrhubott/adaptive-cover-pro/issues/175)): now unblocked.

### Migration from paired instances

Existing setups that used **two** Adaptive Cover Pro instances (one
`cover_blind` and one `cover_tilt`, both pointing at the same physical entity)
should consolidate to a single venetian instance:

1. **Note your existing settings**: geometry, schedules, sensors, climate
   thresholds, force/weather/custom override config from both old instances.
2. Delete both old instances from **Settings → Devices & services →
   Adaptive Cover Pro**.
3. Add a new instance and pick **Venetian Blind (Dual-Axis)** as the cover type.
4. Re-enter your geometry and any overrides. Most non-geometry options can be
   copied over verbatim from the `cover_blind` instance; the venetian engine
   makes its own slat decisions, so the `cover_tilt` instance's override config
   is no longer needed.
5. Use the **Decision Trace** sensor to sanity-check the first few cycles.

A guided merge flow inside the config UI is on the follow-up list. For v2.20.0,
this manual migration is the recommended path.

### Hardware confirmed

> For the full list of motors/controllers and the settings they need — including
> Shelly, Somfy, KNX, slow Zigbee shades, and skylights — see
> [Hardware Compatibility](Hardware-Compatibility).

These integrations have been confirmed compatible during the v2.20.0 beta cycle:

- **KNX** (single cover entity exposing both services)
- **Somfy IO / Tahoma Switch (local API)**: single-motor blinds that close
  vertically then back-rotate to set tilt
- **Shelly 2PM**

If your dual-axis venetian uses a different integration and works (or doesn't),
please report on
[#33](https://github.com/jrhubott/adaptive-cover-pro/issues/33) so we can
expand this list.
