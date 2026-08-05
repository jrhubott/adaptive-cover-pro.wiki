# Command Queue

> **Availability:** not in v2026.8.0. This ships in the next monthly stable release.

A **command queue** makes covers take turns transmitting. Covers that name the same queue never send a command at the same moment, which stops one-way radio backends from losing frames to collisions.

You need this if, and only if, your covers share a radio that has no acknowledgement: Somfy RTS, RFXtrx, and similar 433/868 MHz one-way protocols. On Zigbee, Z-Wave, KNX, WiFi, or anything else that acknowledges a command, leave it alone. Covers with no queue set behave exactly as they did before this feature existed.

## The problem it solves

RTS motors never confirm receipt. Two frames keyed at the same instant collide, and both are simply lost. The motor does not retry and Home Assistant never learns anything went wrong: the cover just does not move.

This bites hardest on installs where each cover is its own Adaptive Cover Pro entry. Sun geometry is shared, so covers on the same facade compute the same trigger time and fire together. A 16-cover install across four facades will routinely have several covers deciding to move at 12:30, and several more at 16:30, purely because the sun reached the same angle for all of them.

## Why the Cover Group stagger does not cover this

A reasonable assumption, and a wrong one. The **stagger delay** in [Cover Groups](Configuration-Cover-Groups) only spaces commands that the *group itself* dispatches: a scene activation, a group position call, a lock release. It sits inside the group's fan-out path.

Each member's own sun-tracking pipeline never touches that path. A member calculates and fires on its own schedule, with no knowledge of what any other entry is doing. So grouping by facade fixes collisions within a group's scene actions and does nothing for everyday automatic tracking. Two different groups, or two ungrouped covers, can still key the radio in the same instant.

The two mechanisms are independent and can be used together. Stagger orders a group's own fan-out; the queue arbitrates between entries whatever triggered them.

## Setting it up

**Step 1 is the whole feature.** Open each cover's options, go to **⏱️ Movement & Schedule**, and type a name into **Command queue**. Use the same name on every cover that shares a transmitter.

Matching ignores case and extra spaces, so `Facade South`, `facade south`, and `Facade  South` are the same queue. The name you typed is what you see in the UI; the folding happens only when matching.

That is enough. A named queue serializes immediately, at a 5 second gap, with no further setup. The field is also part of the **Automation** sync category, so [Copy Settings to Other Covers](Copy-Settings-to-Other-Covers) will push one queue name to every cover you select in a single step. On a 16-cover install that is the difference between one action and sixteen.

Leave the field blank for no queue. That is the default.

### Changing the gap

To use anything other than 5 seconds, create the queue as an entry. From the integration's **Add** menu, choose **Create command queue**, give it the same name your covers use, and set **Gap between commands** (0 to 60 seconds).

Creating the entry is optional and always has been. It exists so you can tune the gap and see who joined. A queue name that matches no entry still works.

Changing the gap takes effect on each cover's next command. No reload, no restart.

Queue names are unique: a second entry with the same name is refused, because the name is the identity covers link by. Deleting a queue entry does not touch any cover's settings; the queue reverts to the 5 second default and keeps working.

### Picking a gap

5 seconds is a reasonable starting point for RTS. If you still see missed commands, raise it. The practical ceiling is not the 60 second maximum but your reconciliation budget: a queue with N covers needs roughly N × gap seconds to work through a full round, and covers that do not get a turn within a cycle wait for the next one.

## Queue Overview

A queue entry's options include **🚦 Queue Overview**, a read-only list of every cover currently naming that queue. Use it to catch the failure this feature is most likely to produce: a typo that silently puts one cover on a queue of its own. If a cover is missing from the list, its name does not match.

## How it interacts with everything else

The queue sits between "Adaptive Cover Pro decided to move this cover" and "the command is actually sent". It changes *when* a command leaves, never *what* position was chosen. Every part of [the decision pipeline](How-It-Decides) runs first and is unaffected.

Three behaviours are worth knowing:

**Safety jumps the line but still takes its spacing.** A weather override, a priority-100 [Custom Position](Configuration-Custom-Position) slot, or an explicit user command goes ahead of routine sun tracking that is already waiting. It does not skip the gap. A storm retraction firing across sixteen covers at once is the single most collision-prone moment there is, so that is exactly when spacing matters most. Safety must not wait behind tracking; it must still be spaced.

**A newer decision replaces an older waiting one.** Only one command per cover can be waiting at a time. If the sun moves while a cover is queued, the newer target replaces the queued one rather than stacking behind it, and the older one is recorded as skipped with the reason `superseded_in_queue`. Without this, a busy queue would eventually transmit targets that were twenty seconds stale.

**No command waits forever.** Each command has a 30 second wait budget. If the queue is still busy when that runs out, the command transmits anyway. Spacing is best-effort under heavy load, not a hard guarantee, and a jammed queue can never leave a cover stuck.

## What it does not do

- It does not retry a lost frame. Nothing in RTS can tell you a frame was lost. The queue reduces collisions; it does not detect them. For covers that stop short of their target, see [Position Verification](Position-Verification).
- It does not serialize commands from outside Adaptive Cover Pro. Another automation, a physical remote, or the HA cover card writing directly to `cover.*` bypasses the queue entirely.
- It does not group covers for any other purpose. Queue membership is not a roster, has no scenes, and grants no bulk control. That is [Cover Groups](Configuration-Cover-Groups).
- It does not replace [My Position](My-Position-Support-Somfy-RTS) or any other RTS-specific setting. Those solve a different problem, and most RTS installs want both.

## Diagnostics

Each cover's diagnostics carry the queue outcome for its last command: which queue it used, how long it waited, how many covers were ahead of it, and whether it went immediately, waited its turn, or transmitted on an expired budget. A run of `budget_expired` outcomes means the queue is oversubscribed and the gap is too high for the number of covers on it.

The queue entry's own diagnostics report the resolved gap, whether that gap came from an entry or the default, and how many covers are attached.

See [Debug & Diagnostics](Configuration-Debug-Diagnostics).

## Related pages

- [Hardware Compatibility](Hardware-Compatibility) for the full list of RTS-specific settings
- [My Position Support (Somfy RTS)](My-Position-Support-Somfy-RTS) for reaching a third position on open/close-only motors
- [Cover Groups](Configuration-Cover-Groups) for orchestration, scenes, and the group stagger
- [Automation](Configuration-Automation) for the page the queue field lives on
- [How It Decides](How-It-Decides) for the pipeline that runs before the queue is consulted
