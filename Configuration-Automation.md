## Automation

| Variables                                  | Default      | Range | Description                                                                                    |
| ------------------------------------------ | ------------ | ----- | ---------------------------------------------------------------------------------------------- |
| Minimum Delta Position                     | 2            | 1-90  | Minimum position change required before another change can occur. Throttles **normal** moves only — forced moves bypass it (see note below).                              |
| Minimum Delta Time                         | 2            |       | Minimum time gap between position changes. Throttles **normal** moves only — forced moves bypass it (see note below).                                                      |
| Position Match Tolerance                   | 3            | 0-20  | Dead-band (in %) within which a cover is treated as already _at_ the target, so no command is (re)sent. Raise this when a motor settles a few percent short of fully open/closed (e.g. reports 98% when commanded to 100%) and keeps emitting repeated commands / audible relay clicks. Applies to **every** command path, including force and weather-safety overrides — if the cover is within tolerance of the safety target, no command fires. Also used by the [Position Verification](Position-Verification) reconciliation loop. Default 3 preserves the long-standing reconciliation tolerance. |
| Start Time                                 | `"00:00:00"` |       | Earliest time a cover can be adjusted each day. Leave it **blank** with an End Time set and the window opens at **sunrise** instead of midnight (see note below) |
| Start Time Entity                          | None         |       | The earliest moment a cover may be changed. _Overrides the `start_time` value_                 |
| Manual Override Duration                   | `2 hours`    |       | Minimum duration for manual control status to remain active                                    |
| Manual Override reset Timer                | False        |       | Resets duration timer each time the position changes while the manual control status is active |
| Manual Override Threshold                  | None         | 0-99  | Minimal position change to be recognized as manual change                                      |
| Manual Override ignore intermediate states | False        |       | Ignore StateChangedEvents that have state `opening` or `closing`                               |
| Only engage manual override from ACP commands | False     |       | When enabled, only position changes routed through the ACP proxy entity or the `adaptive_cover_pro.set_position` service engage manual override; changes from other automations, the default HA cover card, and physical/RF remotes are ignored. Enable this — and drive covers via the [Proxy Cover Entity](Proxy-Cover-Entity) or the [ACP Card](Dashboard-Cards) — if you get false manual overrides. See [Troubleshooting → workaround](Troubleshooting#workaround--stop-unexpected-manual-overrides-entirely). |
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

> **Forced moves bypass the delta gates.** *Minimum Delta Position* and *Minimum Delta Time* throttle only **normal** sun-tracking and climate moves. Some moves are *forced* and fire immediately regardless of either delta — by design, so safety and explicit triggers are never delayed:
>
> - **Weather / safety overrides** and any [Custom Position](Configuration-Custom-Position) at **priority 100** (the "safety" level).
> - A **custom-position sensor edge that wins the pipeline** — when a custom-position binary sensor changes state and that slot is the active decision, the move is sent right away.
>
> So if covers move more often than *Minimum Delta Time* seems to allow, the cause is usually one of these forced paths — most often a binary sensor flickering near dawn/dusk — not the delta setting being ignored. The *Position Match Tolerance* dead-band still suppresses no-op commands on every path, but the time and position deltas do not apply to forced moves. See [How It Decides](How-It-Decides) for the full priority chain.

## Command Queue

*Available from the next monthly stable release; not in v2026.8.0.*

The **Command queue** field is for one thing: stopping covers on a one-way radio from keying the transmitter at the same instant. Somfy RTS and RFXtrx motors never acknowledge a command, so two frames sent together collide and both are lost, silently.

Type the same queue name on every cover that shares a transmitter. They then take turns, holding the air for 5 seconds after each send. Nothing else about the cover changes: the queue affects only when a command leaves, never which position was chosen.

Blank is the default and means no queue. On any acknowledged protocol, leave it blank.

Two things that commonly trip people up:

- The **stagger delay** in [Cover Groups](Configuration-Cover-Groups) is not the same mechanism and does not do this. It spaces only the commands a group dispatches itself, so it never touches a member's own sun tracking.
- Creating a Command Queue entry is optional. A queue name works at the 5 second default with no entry behind it. Create one only to change the gap or to see which covers joined.

Full reference, including the gap, safety ordering, and diagnostics: **[Command Queue](Command-Queue)**.
