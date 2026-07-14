# What's New

A curated, newest-first list of recent user-facing features across **Adaptive Cover Pro** (the integration) and its **companion Lovelace card**. Each entry links to the documentation for that feature.

For the complete change history including bug fixes, see the full release notes:
[Integration releases](https://github.com/jrhubott/adaptive-cover-pro/releases) · [Card releases](https://github.com/jrhubott/adaptive-cover-pro-card/releases).

---

## Integration

### [v2026.7.2](https://github.com/jrhubott/adaptive-cover-pro/releases/tag/v2026.7.2) — 2026-07-10
- **Bug-fix patch.** [Copy Settings to Other Covers](Copy-Settings-to-Other-Covers) now actually copies the Schedule & Timing fields (`minimize_movements`, `max_coverage_steps`) and every venetian custom-position tilt setting — both were quietly skipped by the sync even when you selected their category. Blind-spot slots 2 and 3 now activate when their left edge sits at its minimum of 0, instead of the slot silently never engaging because the frontend dropped the at-minimum value. And a stop-triggered "My position" override now records the originating Home Assistant context (`user_id`, `id`, `parent_id`) in its diagnostics event, so a phantom trigger can be told apart from a legitimate external stop. → [Diagnostics event buffer](Configuration-Debug-Diagnostics#manual-override-event-buffer-size) · [full release notes](https://github.com/jrhubott/adaptive-cover-pro/releases/tag/v2026.7.2)

### [v2026.7.1](https://github.com/jrhubott/adaptive-cover-pro/releases/tag/v2026.7.1) — 2026-07-09
- **Bug-fix patch.** Selecting a Building Profile during full setup now pre-fills the inherited weather, light, and climate sensors on the following wizard steps instead of leaving them blank, so you can see what you're inheriting and threshold fields render with the right unit labels. Duplicating a cover now clamps each blind-spot slot to the destination window's field of view on save, so a copied slot can't store an out-of-range angle the slider would reject. And the configured minimum-interval cooldown now holds on routine solar cycles instead of being bypassed, so covers no longer move more often than the interval allows. See the [full release notes](https://github.com/jrhubott/adaptive-cover-pro/releases/tag/v2026.7.1).

### [v2026.7.0](https://github.com/jrhubott/adaptive-cover-pro/releases/tag/v2026.7.0) — 2026-07-07
- **First CalVer release** — the integration switches from SemVer to Year.Month.Patch versioning, matching Home Assistant's own scheme: `2.30.2` was the last SemVer release, this one ships as `2026.7.0`. The switch only touches the version string — every default and option keeps working exactly as before, and there's nothing to migrate. → [Versioning & Cadence](Developer-Release-Process#versioning--cadence)
- **Bulk config export/import services** — two new service actions, `export_all_config` and `import_config`, write every cover's full configuration to a single JSON file and apply it back by config entry. Useful for a quick offline backup before changing settings, or for cloning a working setup onto another cover. → [Export](Runtime-Configuration-Services#export_all_config) · [Import](Runtime-Configuration-Services#import_config)
- **Engage manual override service** — a new `engage_manual_override` service pauses automatic control on the targeted covers without moving them, for automations that need to pin a cover in place or extend an override that's about to expire. Landing alongside it: a cover now holds its exact position the instant override engages instead of drifting once a safety window closes. → [Runtime Configuration Services](Runtime-Configuration-Services#engage_manual_override)
- **Venetian tilt refinements** — four related changes to the dual-axis venetian engine. A configurable **Tilt Safety Margin** closes the slats a little further at extreme sun angles so a sliver of direct sun doesn't leak past, and a `suppress` **Tilt Skip Mode** sends no tilt command at all above the skip threshold for coupled-axis blinds that shouldn't be nudged off their open endpoint. An `entity_state` **Post-settle Wait Mode** polls the cover's own state instead of always sleeping a fixed hold, and a **Drift-reset Scope** option restricts the mechanical drift-reset cycle to solar-tracking commands only. → [Venetian Blinds](Venetian-Blinds#tilt-safety-margin) · [Drift reset](Venetian-Blinds#drift-reset)
- **Geometry config-step reorganization** — window azimuth, field of view, and shaded distance now live on the Cover Geometry step instead of Sun Tracking, grouped with the window's other physical measurements; sun elevation limits stay on Sun Tracking so you can sync them independently of a window's physical facing. → [Sun Tracking](Configuration-Sun-Tracking)
- **Device target selector on every service action** — every Adaptive Cover Pro service that accepts a target now also declares a device selector, so Developer Tools → Actions lists your ACP cover instances directly on the Device tab instead of only ACP's helper entities on the Entity tab. → [Runtime Configuration Services](Runtime-Configuration-Services#targeting)
- **Select-all toggle in Copy Settings to Other Covers** — flip every cover in the sync step's checklist at once instead of clicking through them individually; with it on, the picker becomes an exclude list instead of an include list. → [Copy Settings to Other Covers](Copy-Settings-to-Other-Covers#choosing-the-target-covers)

This release also fixes `default_tilt` values sitting outside a venetian's own tilt range, full 0/100 endpoint commands not always settling fully closed/open on venetian covers, broken help text on the `end_time` service description, an invalid device filter that blocked the new device target selector, and `max_position: 0` being treated as unset on close-only covers. See the [full release notes](https://github.com/jrhubott/adaptive-cover-pro/releases/tag/v2026.7.0).

### [v2.30.2](https://github.com/jrhubott/adaptive-cover-pro/releases/tag/v2.30.2) — 2026-06-29
- **Daytime gate rides out sensor outages** — when every configured daytime-gate sensor goes unavailable at once (a Zigbee dropout, a source integration restarting), the gate now holds its last-known day/night verdict for two minutes instead of switching immediately. Sensors that recover inside the window resume gating with no visible change; sensors that stay down past two minutes hand off cleanly to the astronomical sunrise/sunset window rather than freezing on a stale reading. → [Daytime gate](Configuration-Position#daytime-gate-sunsetsunrise)

This release also fixes diagnostics export during an entry reload, restores 0/100 endpoint commands when a sunset or default position lands exactly on an endpoint, scopes same-position tolerance to the endpoints only, and corrects French UI phrasing. See the [full release notes](https://github.com/jrhubott/adaptive-cover-pro/releases/tag/v2.30.2).

### [v2.30.0](https://github.com/jrhubott/adaptive-cover-pro/releases/tag/v2.30.0) — 2026-06-28
- **Roof/skylight window cover type** — a new cover type with pitch-aware sun geometry for windows set into a sloped roof. Configure the roof pitch and the window's height above the ridge so shading is computed on the tilted plane rather than a vertical pane. Closes the oldest open feature request. → [Roof / Skylight Window](Configuration-Roof-Window)
- **Building profiles** — a new virtual entry type that holds shared building-level weather and climate sensors once, then propagates them live to every cover linked to it, instead of re-entering the same sensors on each cover. A linked cover can still override any inherited sensor locally, and an overview screen compares all linked covers side by side. → [Building Profile](Building-Profile)
- **Sun Tracking switch** — a runtime switch that pauses solar tracking without a reload while keeping glare-zone protection active, so the cover stops following the sun but still closes when the sun would shine into the room. Defaults on, so existing installs keep tracking. → [Sun Tracking](Configuration-Sun-Tracking)
- **Three blind-spot slots with elevation modes** — blind-spot configuration expands from one slot to three, and each slot gains an elevation mode that blocks intrusion either below or above a threshold elevation. Slot 1 reuses the existing keys, so current configurations carry forward unchanged. → [Blindspot](Configuration-Blindspot)
- **Ten custom-position slots** — custom-position slots grow from five to ten, with slots 6–10 behaving identically to the existing ones and respecting the same priority range. → [Custom Position](Configuration-Custom-Position)
- **Endpoint-aware open/close** — when a cover supports `set_position`, open and close commands now drive the carriage to its physical endpoints instead of issuing a generic open/close, with an opt-in delta gate for mechanically coupled covers that park short of 0/100. → [Position](Configuration-Position)
- **Weather override master toggle** — a single on/off switch for the entire weather handler. New installs default it off; upgrades that already have weather sensors configured are migrated to on, so behaviour is unchanged. → [Weather Safety](Configuration-Weather-Safety)
- **Opt-in summer-close sun-floor bypass** — let summer climate mode close the cover regardless of sun position. Off by default; enabling it changes nothing for installs that leave it unset. → [Climate Mode](Climate-Mode)
- **Venetian drift-reset cycle** — periodically drive the slats through an endpoint and back to flush mechanical actuator drift, with a configurable accumulated-tilt threshold and a configurable reset direction (open or close) for hardware that re-zeroes on a close. Disabled by default. → [Tilt](Configuration-Tilt)
- **Manual override from external input sensors** — name a list of binary sensors (e.g. a physical wall switch wired through a Shelly input) whose press engages manual override on every cover in the instance, without waiting for a position-change report. → [Automation](Configuration-Automation)
- **`set_tilt` service** — drive the venetian slat angle from an automation without moving the carriage, mirroring `set_position` semantics including the `force` flag. → [Runtime Configuration Services](Runtime-Configuration-Services)
- **Live `solar_calculation` diagnostic sensor** — a per-cover sensor whose state is the per-cycle computed position and whose attributes carry the full geometric trace (sun elevation, gamma, engine intermediates, and a nested tilt sub-trace for venetians), for validating the calculation in real time. → [Diagnostic Sensors](Diagnostic-Sensors)

### [v2.29.0](https://github.com/jrhubott/adaptive-cover-pro/releases/tag/v2.29.0) — 2026-06-24
- **Config flow restructured into a 4-layer setup** — creating or reconfiguring an instance now follows a staged "physical → behaviour → decide → move" pipeline, with a **Quick Setup** path (window basics + sun tracking) or a **Full Setup** path through every layer. Nothing is locked in; every screen stays reachable from the Configure menu. → [First-Time Setup](First-Time-Setup)
- **Reorder the built-in handler priorities** — the seven built-in pipeline handlers (Weather, Manual, Motion, Cloud, Climate, Glare, Solar) each have a configurable priority (1–99) in a new **🔀 Handler Priorities** step, so you can decide which override wins when two apply — e.g. raise Climate above Cloud Suppression. Clearing a value restores its default. → [Custom Position](Configuration-Custom-Position#reordering-the-built-in-handlers)
- **Daytime gate for sunset/sunrise** — gate the sunset/sunrise window on a binary sensor or Jinja template so the close follows real darkness (a lux sensor, a Sun2 dark sensor) instead of the clock. A gate change repositions immediately. Defaults to off — the window stays time-driven. → [Position](Configuration-Position#daytime-gate-sunsetsunrise)
- **Boolean-state templates for is_sunny / presence / weather** — the Is Sunny, Presence, Is Raining, and Is Windy inputs now accept a Jinja template (with an OR/AND combine mode against the companion entity), alongside the numeric threshold templates from v2.28.0. All optional; unset leaves existing entity-based config unchanged. → [Templated Thresholds](Templated-Thresholds#boolean-state-templates)
- **End-of-window close position** — set a fixed position the cover takes when the operational end time is reached, independent of sunset. Useful when your end time lands well before dusk (e.g. 19:30 in summer) and you want covers closed for the evening. → [Position](Configuration-Position#end-of-window-position)
- **Summer climate respects the sun-tracking minimum** — the summer climate close now honours a configured sun-tracking minimum position, so installs with a raised floor (e.g. a roller-shutter dead zone) are no longer over-closed when summer mode shuts the cover. → [Position](Configuration-Position#position-limits)
- **Tilt-only custom slot surfaced in Control Status** — when a venetian custom-position slot fixes only the slat angle while another handler owns the carriage, the Control Status reason now shows which slot is doing it (`… — tilt fixed by Custom #N`), so the tilt overlay is no longer invisible. → [Custom Position](Configuration-Custom-Position#control-status-annotation)
- **Awning pivot-to-pane offset** — oscillating (drop-arm) awnings gain a **Pivot Offset From Window** setting (0–2 m) for the horizontal standoff of the arm housing from the glass, so the dropped fabric shades lower on the pane at low sun. A monotone-coverage fix also removes a false mid-sweep optimum at very low sun. Defaults to 0 m (prior behaviour). → [Oscillating Awning](Configuration-Oscillating-Awning#pivot-offset-standoff-from-the-glass)

### [v2.28.0](https://github.com/jrhubott/adaptive-cover-pro/releases/tag/v2.28.0) — 2026-06-21
- **Force Override merged into Custom Positions** — Force Override is no longer a separate config step. Any custom position slot set to priority 100 inherits the same safety semantics: commands fire outside the schedule window and bypass all send gates. Existing Force Override config migrates automatically into slot 5, and each slot now accepts a list of binary sensors (any one active triggers it) plus an optional Jinja2 condition template with OR/AND combine mode. → [Custom Position](Configuration-Custom-Position#safety-priority-the-force-override-replacement)
- **Templates in threshold fields** — nine numeric threshold fields (comfort temperatures, outdoor threshold, lux, irradiance, cloud coverage, wind speed, rain rate, wind direction tolerance) accept a Jinja2 template instead of a fixed number, rendered once per cycle with a safe fallback when a template fails. An optional occupancy template on Motion Override counts as presence when it renders truthy. The Configuration Summary shows `[template]` instead of the raw expression. → [Templated Thresholds](Templated-Thresholds)
- **Generate FOV from measurements** — the two-mode "Define field of view by" selector is replaced with a single "Generate field of view from measurements" button. Tick it and submit to fill the left/right FOV angles from your window width and reveal depth; the toggle then clears so you can fine-tune either angle directly. The sliders stay visible and editable. A formula fix corrects `fov_from_reveal` to use `atan(width / depth)` rather than `atan(half_width / depth)` — re-verify any Measurements-mode FOV after upgrading. → [Sun Tracking](Configuration-Sun-Tracking)
- **Position matching is now opt-in** — a new "Enable position matching" toggle (default off) controls whether a cover that settles off-target is re-commanded. With it off, the cover is commanded once; a noticeable delta engages manual override instead of retrying. The tolerance slider moves to the Position Settings step. Existing covers keep matching enabled through the upgrade. → [Position Matching](Configuration-Position-Matching)
- **Climate status sensor exposes setpoints and a typed reason** — `sensor.climate_status` now always reports `temp_low`, `temp_high`, `temp_summer_outside`, and an `inactive_reason` slug (`active`, `mode_off`, `outside_time_window`, `thresholds_not_met`, `other_mode_active`, `readings_unavailable`), even when the climate handler is inactive. → [Diagnostic Sensors](Diagnostic-Sensors)
- **Solar-tracking forecast in diagnostics dump** — the downloaded diagnostics now include a `position_forecast` section: a solar-tracking-only projection for the rest of today that holds window geometry constant and walks the sun forward, for validating sun/FOV geometry and timing. It carries a `description` field so it is never mistaken for the live decision (read `decision_trace` for that). → [Diagnostic Sensors](Diagnostic-Sensors)
- **Held position in the manual override trace** — the manual override sensor's `decision_trace` now includes the position the cover is being held at, so you can read what it's locked to without opening diagnostics. → [Diagnostic Sensors](Diagnostic-Sensors)
- **Oscillating awning vertical-drop model** — oscillating (drop-arm) awnings compute shading with a vertical-drop model, and the arm-length range now reaches 6.0 m to match larger installations. → [Oscillating Awning](Configuration-Oscillating-Awning)
- **Configuration Summary in your language** — the narrative summary in the config and options flow renders in English, German, or French to match your Home Assistant UI language. → [Summary Screen](Configuration-Summary-Screen)

### [v2.27.0](https://github.com/jrhubott/adaptive-cover-pro/releases/tag/v2.27.0) — 2026-06-08
- **Minimize movements** — opt-in sun tracking that snaps to a few fixed coverage levels instead of following the sun continuously, cutting motor movements while never letting in more direct sun. → [Sun Tracking](Configuration-Sun-Tracking#minimize-movements)
- **Sun-state classification** — the `decision_trace` sensor (and downloaded diagnostics) now expose a one-word `sun_state` — `hitting`, `in_fov_not_valid`, or `outside_fov` — so dashboards and automations can read at a glance why solar tracking is or isn't engaging. → [Diagnostic Sensors](Diagnostic-Sensors)
- **Forecast matches runtime** — the position forecast now runs through the same position primitives as the live pipeline, so its samples honour min/max limits, the 1% floor, rounding, and minimize-movements quantization exactly as the cover will. → [Diagnostic Sensors](Diagnostic-Sensors)

### [v2.26.0](https://github.com/jrhubott/adaptive-cover-pro/releases/tag/v2.26.0) — 2026-06-07
- **Oscillating (drop-arm) awning cover type** — a new cover type with arm-sweep geometry, appearing automatically in the cover-type picker. → [Oscillating Awning](Configuration-Oscillating-Awning)
- **Schedule window exposed** — `schedule_start` and `schedule_end` are now published as attributes on the control-status sensor, so the active automation window is visible to dashboards and automations. → [Diagnostic Sensors](Diagnostic-Sensors)

### [v2.25.1](https://github.com/jrhubott/adaptive-cover-pro/releases/tag/v2.25.1) — 2026-06-03
- **Venetian tilt-only custom positions** — a custom-position slot can adjust just the slat tilt and leave the carriage position under pipeline control. → [Custom Position](Configuration-Custom-Position#tilt-only-mode-venetian)

### [v2.25.0](https://github.com/jrhubott/adaptive-cover-pro/releases/tag/v2.25.0) — 2026-06-02
- **Configurable position-match tolerance** — set how close a cover's reported position must be to its target before it counts as "matched", silencing redundant commands from covers that report slightly off. → [Position](Configuration-Position)
- **Full-day position forecast** — the forecast sensor now spans the whole calendar day (00:00 → 24:00) on a midnight-aligned axis, so the companion card's forecast strip lines up cleanly. → [Diagnostic Sensors](Diagnostic-Sensors)

### [v2.23.0](https://github.com/jrhubott/adaptive-cover-pro/releases/tag/v2.23.0) — 2026-05-26
- **Position forecast sensor** — a new diagnostic sensor projecting today's solar-tracked position forward, consumed by the companion card. → [Diagnostic Sensors](Diagnostic-Sensors)
- **`adaptive_cover_pro.stop` service** — stop a cover through the ACP stack so the stop is ACP-stamped instead of read as a manual override. → [Runtime Configuration Services](Runtime-Configuration-Services)
- **`manual_ignore_external` option** — limit manual-override detection to ACP-issued commands so RF remotes and external automations don't pause control. → [Automation](Configuration-Automation)
- **Custom-position slot enable/disable** — silence a configured custom-position slot with a per-slot toggle without losing its settings. → [Custom Position](Configuration-Custom-Position)
- **My-preset entities gated by a toggle** — the Somfy "My" button and number entities are now opt-in via a config toggle (existing entries are migrated automatically). → [My Position Support (Somfy RTS)](My-Position-Support-Somfy-RTS)
- **Home Assistant unit system in the UI** — geometry config displays in your configured unit system and sensors carry unit attributes. → [v2.23.0 release notes](https://github.com/jrhubott/adaptive-cover-pro/releases/tag/v2.23.0)

### [v2.22.0](https://github.com/jrhubott/adaptive-cover-pro/releases/tag/v2.22.0) — 2026-05-22
- **My Position (Somfy "My") button + number entities** — a pipeline-aware button to send the motor's programmed "My" preset, plus a runtime-configurable number for its value. → [My Position Support (Somfy RTS)](My-Position-Support-Somfy-RTS)
- **Custom sunrise/sunset time entities** — supply seasonally-adjusted sunrise/sunset boundaries from your own entities (e.g. Sun2). → [Sun Tracking](Configuration-Sun-Tracking)

### [v2.21.0](https://github.com/jrhubott/adaptive-cover-pro/releases/tag/v2.21.0) — 2026-05-17
- **Configurable venetian post-settle hold** — the delay between carriage settle and tilt dispatch is now a setting (0–10 s) instead of a hard-coded constant, for actuators with slow tilt re-assert. → [Tilt](Configuration-Tilt)
- **`adaptive_cover_pro.set_position` service** — move a cover to a position while respecting custom-position minimum-mode floors (use this instead of `cover.set_cover_position`). → [Runtime Configuration Services](Runtime-Configuration-Services)

---

## Companion Card

The companion [Lovelace card](Dashboard-Cards) ships separately with its own release cycle.

### [v2.13.0](https://github.com/jrhubott/adaptive-cover-pro-card/releases/tag/v2.13.0) — 2026-07-13
- **Tile reads like a native HA tile** — cover icons and their colors now derive from each cover's `device_class` and current state, the same logic HA's own cards use, instead of one fixed icon for every cover; the detailed tile's icon placement, spacing, and control row now follow HA's stock tile layout too. → [Tile Card](Tile-Card)
- **Localized Opening/Closing/Unavailable text** — the tile shows Opening or Closing while a cover is mid-move, including covers that report motion but never publish a live position, and Unavailable when a cover goes offline — instead of a blank tile or a stale position. → [Tile Card](Tile-Card)
- **Position prefers `linear_position`; "Motion" and "FOV" renamed** — position displays now prefer the integration's `linear_position` sensor over the plain position value when both are available. Card-wide, "Motion" is renamed "Occupancy" and "FOV" is renamed "Sun acceptance angle" (SAA) across the UI and translations. → [Tile Card](Tile-Card)

This release also shows the Climate badge on the compact tile when climate is matched but not driving the cover, and keeps the "Show controls" down arrow consistent across locales. See the [full release notes](https://github.com/jrhubott/adaptive-cover-pro-card/releases/tag/v2.13.0).

### [v2.12.0](https://github.com/jrhubott/adaptive-cover-pro-card/releases/tag/v2.12.0) — 2026-07-10
- **Cards suggested in Home Assistant's "By entity" picker** — when you add a card through HA's *Add card → By entity* flow and select an Adaptive Cover Pro cover, all five ACP cards now appear as suggestions pre-filled with the right instance, instead of the picker offering nothing. The suggestion resolves the owning ACP config entry from the full entity registry, so it works whether you pick a managed cover or a direct ACP entity and doesn't depend on the cover and the ACP instance sharing a device. → [Dashboard Cards](Dashboard-Cards#adding-a-card-from-an-entity)
- **Open the more-info dialog from the panel header and cover names** — on the full panel card, tapping the header (cover icon + instance title) or any cover name in the COVERS section now opens the same diagnostic more-info dialog the tile card uses. The cover's position track still sets position on click and the header pills still toggle — only the header identity and the cover names open the dialog. → [Panel Card](Panel-Card#more-info-dialog)

This release also keeps the climate panel's indoor/outdoor temperature tiles visible when climate isn't the pipeline winner (they're sensor readings, independent of which handler is in control), and stops the more-info dialog's Resume button from showing when a custom-position slot legitimately wins under automatic control. See the [full release notes](https://github.com/jrhubott/adaptive-cover-pro-card/releases/tag/v2.12.0).

### [v2.11.0](https://github.com/jrhubott/adaptive-cover-pro-card/releases/tag/v2.11.0) — 2026-07-09
- **Cover Group entry type support** — point the panel, tile, or more-info dialog at an Adaptive Cover Pro Cover Group entry and each renders a dedicated group view instead of trying to show sun geometry a group doesn't have: aggregate position and state, the scene picker, lock/automation toggles, and a member roster with who-won badges. Requires integration v2.28.0+, which introduced the group entry type. → [Panel Card](Panel-Card#cover-group-entries) · [Tile Card](Tile-Card#cover-group-tile)
- **Multi-axis cover discovery** — tilt control now reads its axis list from the integration's `cover_discovery` payload and drives it through the new `set_axes` service instead of the card hardcoding a single tilt check, so a future secondary axis beyond tilt would render and drive with no card update; older integrations keep working through the original tilt-only detection. → [Panel Card](Panel-Card#cover-positions)
- **Secondary-axis forecast track** — the forecast strip draws a second dashed line for a cover's tilt projection alongside the primary position curve, so a venetian's projected slat angle sits on the same timeline as its projected position. → [Panel Card](Panel-Card#secondary-axis-tilt-forecast-track)
- **Actual-vs-forecast position history overlay** — opening the more-info dialog now overlays where a cover actually sat today, pulled from Home Assistant's recorder, directly on the forecast strip next to the projected curve, so a manual override or a stuck motor that made the cover lag the forecast shows up on the chart instead of only in the decision trace. Needs HA's recorder enabled and retaining history for the managed cover entities. → [Panel Card](Panel-Card#actual-vs-forecast-overlay)
- **Standalone Solar Chart card** — a fifth card (`custom:adaptive-cover-pro-solar-chart-card`) renders just the sun-elevation-vs-time chart, with its own visual editor and the same multi-entry FOV overlay the Sky Compass card uses, for dashboards that want the sun curve without the compass or the rest of the pipeline UI. → [Solar Chart Card](Solar-Chart-Card)
- **Climate panel grays out when climate isn't the pipeline winner** — the panel now reflects the decision trace's actual winner instead of always rendering at full opacity, so it stops implying more influence over the cover than it currently has. → [Panel Card](Panel-Card)

### [v2.10.0](https://github.com/jrhubott/adaptive-cover-pro-card/releases/tag/v2.10.0) — 2026-06-28
- **Venetian dual-axis tilt control** — venetian covers gain a live slat-angle track beneath the position row in the panel cover bar, the tile card, and the more-info dialog. It reads each cover's `current_tilt_position` and commands the angle through the integration's `set_tilt` service; click or drag to set. The track self-hides unless the integration exposes a tilt sensor (`sensor.*_cover_tilt`), so single-axis covers see nothing new. The tile card adds a `show_tilt` option (default on) to suppress it. → [Tile Card](Tile-Card#tilt-bar-venetian) · [Panel Card](Panel-Card#cover-positions)
- **German UI language** — the card UI now renders in German alongside English and French, resolved automatically from your Home Assistant language with no card config required. → [Dashboard Cards](Dashboard-Cards)

### [v2.9.0](https://github.com/jrhubott/adaptive-cover-pro-card/releases/tag/v2.9.0) — 2026-06-26
- **Standalone Decision Strip card** — a new card (`custom:adaptive-cover-pro-decision-card`) that renders just the decision pipeline for one instance, with its own visual editor and a compact mode — handy when you want the *why* on a dashboard but the full panel is too much. → [Decision Strip Card](Decision-Strip-Card)
- **Solar Calculation diagnostic section** — renders the integration's `solar_calculation` sensor as an inputs → intermediate geometry → output trace per cover type, with a curated field view and a "show all" toggle. Opt-in `solar` section on the panel card and in the tile dialog's Advanced section; self-hides on integrations that don't expose the sensor. → [Panel Card](Panel-Card#solar-calculation-section)
- **Travel-limit buttons on the tile** — the tile card's open/close buttons disable themselves when the cover is already fully open or closed, preventing redundant commands at the extremes. → [Tile Card](Tile-Card)

### v2.8.0 — 2026-06-16
- **Throttle countdown in decision strip** — when the integration rate-limits consecutive adjustments, the decision-strip section shows a live countdown banner ("Next adjustment allowed in …") that ticks every second. → [Panel Card](Panel-Card#decision-strip)
- **Clarified target labels and marker fixes** — during a manual-override divergence, the covers bar labels the solar would-be position distinctly instead of sharing a plain "Target" label; the target marker is clamped so it no longer overflows the rail at 0%/100%; the sky-compass legend gains a second "held" row when the actual cover position differs from the target. → [Panel Card](Panel-Card#cover-positions) · [Sky Compass Card](Sky-Compass-Card#what-you-see)

### [v2.7.0](https://github.com/jrhubott/adaptive-cover-pro-card/releases/tag/v2.7.0) — 2026-06-15
- **Interactive sky-compass legend** — the legend now draws live SVG glyphs instead of static color swatches: the sun glyph glows gold only while the sun is inside the field of view, the moon glyph renders its real current phase, and the window entry shows a slim arrow matching the plotted window line. "Window normal" is renamed "Window azimuth", and Sun + Moon sit at the top of the multi-entry legend. → [Sky Compass Card](Sky-Compass-Card)
- **Solar target in the covers bar** — during a manual override the covers bar labels "Target" with the position the integration *would* have sent (matching the sky compass), while each cover's fill and number stay at the held position. The mismatch badge is suppressed when the divergence is an intentional override, and its column is reserved so toggling it no longer reflows the bar. → [Dashboard Cards](Dashboard-Cards)
- **Pipeline view held position** — the decision-strip shows a handler's held position as its primary position when the integration supplies one, with the solar would-be inline as secondary context. Lights up with a companion integration build that exposes the field; degrades gracefully on older builds. → [Dashboard Cards](Dashboard-Cards)

### [v2.6.2](https://github.com/jrhubott/adaptive-cover-pro-card/releases/tag/v2.6.2) — 2026-06-15
- **Forecast strip "now" cursor tooltip** — the vertical line marking the current time on the forecast strip now shows the current local time in a floating tooltip on hover, matching the elevation chart. A wider invisible hit area makes the thin cursor easy to hover. → [Dashboard Cards](Dashboard-Cards)

### [v2.6.1](https://github.com/jrhubott/adaptive-cover-pro-card/releases/tag/v2.6.1) — 2026-06-13
- **Custom floating tooltips across all cards** — hover tooltips no longer use the browser's native SVG `title` pop-ups, which clip at viewport edges and ignore your theme. The card now draws its own cursor-following bubble that flips when it would overflow the screen and matches the HA theme. Tune it per card with a `tooltips` block, or set `tooltips: { enabled: false }` to go back to native tooltips. → [Dashboard Cards](Dashboard-Cards#tooltips)

### [v2.6.0](https://github.com/jrhubott/adaptive-cover-pro-card/releases/tag/v2.6.0) — 2026-06-13
- **Climate thresholds and inactive reason in the panel** — the climate panel now shows the configured indoor/outdoor temperature thresholds and, when climate control is idle, spells out why it isn't acting. → [Panel Card](Panel-Card)
- **Force-override custom-position (slot 5) display** — the card reflects the integration's v2.28.0 force-override-into-custom-position behaviour, with badge visibility to match; requires integration v2.28.0 or newer and degrades gracefully on older builds. → [Tile Card](Tile-Card)
- **Tile controls reflow on mobile** — override tile controls collapse onto a full-width row at phone widths instead of overflowing. → [Tile Card](Tile-Card)
- **Shared registry fetch and re-render throttling** — all three cards now share a single entity-registry fetch and throttle re-renders, so the dashboard stays responsive without re-querying Home Assistant on every state update. → [Dashboard Cards](Dashboard-Cards)

### [v2.5.0](https://github.com/jrhubott/adaptive-cover-pro-card/releases/tag/v2.5.0) — 2026-06-08
- **Three-state sun dot** — the compass and elevation-chart sun dot reads warm by day and grey at night: gold (with a glow when actively hitting, flat when in-FOV-not-valid), light yellow when above the horizon but outside every FOV, and dim grey below the horizon — reading the integration's `decision_trace.sun_state` with a graceful fallback on older builds. → [Sky Compass Card](Sky-Compass-Card)
- **Sections layout sizing** — all three cards advertise grid options so the Home Assistant Sections view sizes and resizes them correctly. → [Dashboard Cards](Dashboard-Cards#sections-layout)
- **Narrow-column tile reflow** — the tile card measures its own width and drops the controls onto their own row in narrow Sections columns instead of truncating. → [Tile Card](Tile-Card)
- **Cover-bar / compass color match** — cover-bar fill colors now align with the sky-compass palette, and the compass override wedge matches the window color. → [Dashboard Cards](Dashboard-Cards)

### [v2.4.0](https://github.com/jrhubott/adaptive-cover-pro-card/releases/tag/v2.4.0) — 2026-06-07
- **Actual-vs-target cover wedge** — the sky compass draws a second wedge showing the gap between where a cover is commanded and where it physically sits. → [Sky Compass Card](Sky-Compass-Card)
- **Multi-window FOV ribbon** — each window contributes its own stacked field-of-view row inside the elevation chart grid. → [Sky Compass Card](Sky-Compass-Card)
- **Schedule window across all cards** — the automation schedule window is shaded on the elevation chart and shown as an off-schedule badge on the decision strip and tile card. → [Dashboard Cards](Dashboard-Cards)

### [v2.3.0](https://github.com/jrhubott/adaptive-cover-pro-card/releases/tag/v2.3.0) — 2026-06-02
- **Live card-picker previews** — all three cards now render a live preview in the Lovelace card picker using a real config entry from your install. → [Dashboard Cards](Dashboard-Cards)

### [v2.2.0](https://github.com/jrhubott/adaptive-cover-pro-card/releases/tag/v2.2.0) — 2026-05-31
- **Sun Today elevation chart** — a 24-hour sun-elevation curve clipped to the window's FOV and elevation limits, on both the sky compass and the tile more-info dialog. → [Sky Compass Card](Sky-Compass-Card)

### [v2.1.0](https://github.com/jrhubott/adaptive-cover-pro-card/releases/tag/v2.1.0) — 2026-05-31
- **Tile badge overhaul** — the contextual badge moves inline onto the state row, the Resume action folds into a tappable badge, a "Cloudy" cloud-suppression badge is added, and every badge kind becomes individually toggleable (grouped in the editor). → [Tile Card](Tile-Card)

### [v2.0.0](https://github.com/jrhubott/adaptive-cover-pro-card/releases/tag/v2.0.0) — 2026-05-26
- **Tile card** — a new compact single-row card: icon, name, position, ↑■↓ controls, a contextual badge, and an inline Resume button. → [Tile Card](Tile-Card)
- **ACP more-info dialog** — a card-rendered dialog with the plain-English decision sentence, target position, per-cover bars, forecast strip, control toggles, and a collapsible advanced section. → [Panel Card](Panel-Card)
- **Forecast strip** — a hand-drawn SVG strip plotting today's projected position with hover snapping and sunrise/sunset/FOV event markers. → [Panel Card](Panel-Card#forecast-strip)
- **Full localization (EN/FR)** — every card surface routes through a translation layer, with the locale read from Home Assistant. → [v2.0.0 release notes](https://github.com/jrhubott/adaptive-cover-pro-card/releases/tag/v2.0.0)

### [v1.7.0](https://github.com/jrhubott/adaptive-cover-pro-card/releases/tag/v1.7.0) — 2026-04-30
- **FOV wedge respects elevation limits** — when `min_elevation`/`max_elevation` are set, the sky-compass wedge becomes an annular sector instead of a full pie slice. → [Sky Compass Card](Sky-Compass-Card)

### [v1.6.0](https://github.com/jrhubott/adaptive-cover-pro-card/releases/tag/v1.6.0) — 2026-04-29
- **Sky Compass legend toggle** — click a legend row to hide or show that cover's overlays (session-only). → [Sky Compass Card](Sky-Compass-Card)

### [v1.5.0](https://github.com/jrhubott/adaptive-cover-pro-card/releases/tag/v1.5.0) — 2026-04-24
- **Configurable north offset** — rotate the entire compass (sun, wedges, labels) with a `north_offset` setting while readouts stay in true degrees. → [Sky Compass Card](Sky-Compass-Card)
- **Per-cover color overrides** — give each cover an explicit color on the standalone sky compass, merged over the auto-assigned palette. → [Sky Compass Card](Sky-Compass-Card)

### [v1.4.0](https://github.com/jrhubott/adaptive-cover-pro-card/releases/tag/v1.4.0) — 2026-04-23
- **Sky Compass card** — a new standalone card overlaying multiple windows' FOV, blind spot, and cover position on a shared sun compass. → [Sky Compass Card](Sky-Compass-Card)
