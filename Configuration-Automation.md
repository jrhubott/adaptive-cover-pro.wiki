## Automation

| Variables                                  | Default      | Range | Description                                                                                    |
| ------------------------------------------ | ------------ | ----- | ---------------------------------------------------------------------------------------------- |
| Minimum Delta Position                     | 2            | 1-90  | Minimum position change required before another change can occur. Throttles **normal** moves only — forced moves bypass it (see note below).                              |
| Minimum Delta Time                         | 2            |       | Minimum time gap between position changes. Throttles **normal** moves only — forced moves bypass it (see note below).                                                      |
| Position Match Tolerance                   | 3            | 0-20  | Dead-band (in %) within which a cover is treated as already _at_ the target, so no command is (re)sent. Raise this when a motor settles a few percent short of fully open/closed (e.g. reports 98% when commanded to 100%) and keeps emitting repeated commands / audible relay clicks. Applies to **every** command path, including force and weather-safety overrides — if the cover is within tolerance of the safety target, no command fires. Also used by the [Position Verification](Position-Verification) reconciliation loop. Default 3 preserves the long-standing reconciliation tolerance. |
| Snap closed below threshold                | Off          |       | *Added in v2026.10.0.* Sends a barely-open sun-tracking position all the way closed instead of leaving a hard-to-see sliver of light through. See [Snap closed below threshold](Configuration-Automation#snap-closed-below-threshold). |
| Snap closed threshold                      | 10           | 1-50 (%) | How close to fully closed a sun-tracking position must be before it is snapped the rest of the way. Only used when *Snap closed below threshold* is on. |
| Start Time                                 | `"00:00:00"` |       | Earliest time a cover can be adjusted each day. Leave it **blank** with an End Time set and the window opens at **sunrise** instead of midnight (see note below). If this time is earlier than sunrise and you want to wait for daylight instead, enable **Wait for sunrise before starting** on the [Position & Thresholds](Configuration-Position) step (see note below). |
| Start Time Entity                          | None         |       | The earliest moment a cover may be changed. _Overrides the `start_time` value_                 |
| Manual Override Duration                   | `2 hours`    |       | How long manual control stays active in *Fixed duration* mode, and the fallback for every other mode. See [Manual Override](Manual-Override#when-it-ends) |
| Manual Override Duration Mode              | Fixed duration |     | What the duration is measured against: *Fixed duration*, or until the next sunset / sunrise / sun event / end of the time window. Use a sun-relative mode for the close-the-blind-at-dusk case so it stays closed all night. See [Manual Override](Manual-Override#when-it-ends) |
| Manual Override reset Timer                | False        |       | **Extends** the hold on every touch. With it off, only the first touch sets the end time and later adjustments don't push it out |
| Manual Override Threshold                  | None         | 0-99  | Minimal position change to be recognized as manual change. Always floored at 3% — setting 0 or 1 does not make detection more sensitive |
| Manual Override ignore intermediate states | False        |       | Ignore StateChangedEvents that have state `opening` or `closing`                               |
| Only engage manual override from ACP commands | False     |       | When enabled, only position changes routed through the ACP proxy entity or the `adaptive_cover_pro.set_position` service engage manual override; changes from other automations, the default HA cover card, and physical/RF remotes are ignored. Note the input sensors below are **not** gated by this and keep working. Enable this — and drive covers via the [Proxy Cover Entity](Proxy-Cover-Entity) or the [ACP Card](Dashboard-Cards) — if you get false manual overrides. See [Troubleshooting → workaround](Troubleshooting#workaround--stop-unexpected-manual-overrides-entirely). |
| Input sensors that trigger manual override | None (empty) |       | Binary sensors (or switches / `input_boolean` helpers) whose **off→on** edge engages manual override on every cover in the instance — for a physical wall switch wired to an input, e.g. a Shelly 2PM's `binary_sensor.*_cover_input_0`. Only the rising edge counts; a sensor restored already-on at startup does nothing. See [Manual Override](Manual-Override#input-sensors-and-templates) |
| Input template that triggers manual override | None       |       | Jinja2 template whose truthy render does the same. Rising-edge only, no combine mode, works with no companion sensor. A falsy, empty, or broken template does nothing, and it never *releases* an override — the duration does that |
| Transit Timeout                            | `45`         | 15-600 | How long a cover may travel without reporting progress before its next position report counts as a manual move. Raise to 1.5× your longest full traverse for slow covers. See [Debug & Diagnostics](Configuration-Debug-Diagnostics#transit-timeout) |
| End Time                                   | `"00:00:00"` |       | Latest time a cover can be adjusted each day                                                   |
| End Time Entity                            | None         |       | The latest moment a cover may be changed . _Overrides the `end_time` value_                    |
| Adjust at end time                         | `False`      |       | Make sure to always update the position to the default setting at the end time. Only fires when Automatic Control is ON; if Automatic Control is disabled, covers stay where they are at end time. |
| **Motion Sensors** (Occupancy-based control) |   |   |   |
| Motion Sensors for Occupancy Control       | None (empty) |       | List of binary sensors that control sun positioning based on room occupancy. When ANY sensor detects motion, covers use automatic positioning. When ALL sensors show no motion for the timeout duration, covers return to default position. Leave empty to disable feature. |
| Motion Occupancy Template                  | None         |       | Optional Jinja2 condition template treated as an extra occupancy source. When it renders truthy the room counts as occupied, OR'd with the Motion Sensors above. Renders falsy / fails safely (an empty or broken template never holds the room occupied), and can be used on its own with no motion sensors set. See [Templated Thresholds](Templated-Thresholds#motion-occupancy-template). |
| Motion Timeout Duration                    | `300`        | 30-3600 | Duration (in seconds) to wait after last motion before returning covers to default position. Prevents rapid position changes when motion sensors toggle frequently. Default: 300 seconds (5 minutes). |
| **Command Queue** |   |   |   |
| Command queue                              | None (blank) |       | Name of a queue this cover shares with others, so they never transmit at the same moment. For one-way radio backends (Somfy RTS, RFXtrx) where simultaneous commands collide and are lost. Matching ignores case and extra spaces. Blank means no queue, which is the default and leaves dispatch unchanged. See [Command Queue](Command-Queue). |

> **A blank Start Time anchors the window to sunrise.** If you leave *Start Time* empty and set an *End Time*, the operational window runs from **today's sunrise** to that end time, not from midnight. Before v2026.8.2 the lower bound sat at 00:00, so the window re-opened at local midnight and — with every override handler standing down in darkness — the default handler drove the cover to its daytime default in the middle of the night. The Configuration Summary shows this shape as "from sunrise". If sunrise is unavailable for any reason the bound fails open, so the window behaves as it did before rather than locking the cover out. Setting an explicit *Start Time* (including the `00:00:00` default) is unaffected.
>
> **An explicit Start Time earlier than sunrise does *not* wait for sunrise, unless you turn that on.** Until v2026.9.1 the Sunrise Time Entity and Sunrise Offset played no part in an explicit Start Time — the window opened, and the night position ended, right at that Start Time even if it was well before sunrise. The new opt-in **Wait for sunrise before starting** option ([Position & Thresholds](Configuration-Position)) floors the effective start at whichever is later, the Start Time or the resolved sunrise; until then the cover holds the sunset position and climate mode stays off. It's off by default, so every existing install keeps today's behaviour unless you switch it on, and it has no effect when Start Time is already blank (which anchors to sunrise regardless, per the note above) or later than sunrise.

> **Forced moves bypass the delta gates.** *Minimum Delta Position* and *Minimum Delta Time* throttle only **normal** sun-tracking and climate moves. Some moves are *forced* and fire immediately regardless of either delta — by design, so safety and explicit triggers are never delayed:
>
> - **Weather / safety overrides** and any [Custom Position](Configuration-Custom-Position) at **priority 100** (the "safety" level).
> - A **custom-position sensor edge that wins the pipeline** — when a custom-position binary sensor changes state and that slot is the active decision, the move is sent right away.
>
> So if covers move more often than *Minimum Delta Time* seems to allow, the cause is usually one of these forced paths — most often a binary sensor flickering near dawn/dusk — not the delta setting being ignored. The *Position Match Tolerance* dead-band still suppresses no-op commands on every path, but the time and position deltas do not apply to forced moves. See [How It Decides](How-It-Decides) for the full priority chain.

### Snap closed below threshold

A sun-tracking demand of 2 or 3% only lets a sliver of light through and leaves the cover looking slightly ajar. With **Snap closed below threshold** on, any sun-tracking position that is above fully closed but below the **Snap closed threshold** (default 10%, range 1-50%) is sent to the closed endpoint instead. The setting is off by default.

- It applies to sun-tracking positions only. Climate, weather and sunset positions keep their own intent.
- It applies to the position axis only. Slat tilt is left alone.
- An active minimum position always wins over the snap. If a minimum position keeps the cover open anyway, the snap changes nothing.
- On an awning, which is closed at 100%, the snap target is the awning's own closed endpoint (100), not 0.
- An already-closed position is untouched, and the forecast the integration publishes, which the companion card's elevation chart plots, shows the snapped value so it matches what the cover is sent.

## Manual Override

The nine Manual Override rows above have their own step in the options flow — **✋ Manual Override** on the options menu, not this Automation screen. They are listed here because they govern the same thing this page does: when the integration is allowed to move a cover.

Manual override is bigger than its settings. There are five separate ways ACP can decide you moved a cover, a rejection ladder that explains every false positive, five ways the hold can end, and a set of things that look like they should clear an override but deliberately don't.

Full decision tree, detection internals, and diagnostics: **[Manual Override](Manual-Override)**.

## Command Queue

*Available from the next monthly stable release; not in v2026.8.0.*

The **Command queue** field is for one thing: stopping covers on a one-way radio from keying the transmitter at the same instant. Somfy RTS and RFXtrx motors never acknowledge a command, so two frames sent together collide and both are lost, silently.

Type the same queue name on every cover that shares a transmitter. They then take turns, holding the air for 5 seconds after each send. Nothing else about the cover changes: the queue affects only when a command leaves, never which position was chosen.

Blank is the default and means no queue. On any acknowledged protocol, leave it blank.

Two things that commonly trip people up:

- The **stagger delay** in [Cover Groups](Configuration-Cover-Groups) is not the same mechanism and does not do this. It spaces only the commands a group dispatches itself, so it never touches a member's own sun tracking.
- Creating a Command Queue entry is optional. A queue name works at the 5 second default with no entry behind it. Create one only to change the gap or to see which covers joined.

Full reference, including the gap, safety ordering, and diagnostics: **[Command Queue](Command-Queue)**.
