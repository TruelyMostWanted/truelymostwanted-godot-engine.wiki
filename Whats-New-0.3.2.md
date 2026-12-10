# What's New in Truely 0.3.2

*2026-12-09 · Godot 4.8 RC 3 · commit [`0dcf9683d2`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/commit/0dcf9683d2) · [Release post](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/releases/tag/truely-0.3.2-godot4.8-rc3)*

![Banner of Truely 0.3.2](images/Whats-New/0.3.2/banner.png)

Truely 0.3.2 adds TimeServer with named clocks, LocalePicker, Trail2D and readable path graph exits. It is based on Godot 4.8 RC 3.

Jump to the [Downloads](#downloads) section.

**Contents**

1\. [Highlights](#highlights)<br>
2\. [Upgrade notes](#upgrade-notes)<br>
3\. [Measurements](#measurements)<br>
4\. [Changelog](#changelog)<br>
5\. [Downloads](#downloads)<br>
6\. [Bug reports](#bug-reports)

<!-- toc -->
**Contents**

1\. [Highlights](#highlights)<br>
&emsp;1.1\. [Time: TimeServer with named clocks, timers and time labels](#time-timeserver-with-named-clocks-timers-and-time-labels)<br>
&emsp;1.2\. [Localization: LocalePicker and LocaleDialog](#localization-localepicker-and-localedialog)<br>
&emsp;1.3\. [2D: Trail2D](#2d-trail2d)<br>
&emsp;1.4\. [Editor: Readable path graph exits](#editor-readable-path-graph-exits)<br>
&emsp;1.5\. [Editor: Subtitles dock on DataTableContainer](#editor-subtitles-dock-on-datatablecontainer)<br>
&emsp;1.6\. [And more!](#and-more)<br>
2\. [Upgrade notes](#upgrade-notes)<br>
3\. [Changelog](#changelog)<br>
4\. [Downloads](#downloads)<br>
5\. [Bug reports](#bug-reports)<br>
6\. [Measurements](#measurements)
<!-- /toc -->

## Highlights

### Time: TimeServer with named clocks, timers and time labels

Games had no single place for real time, session time, play time and an in-game date. `TimeServer` (the former `TimerServer`) keeps named clocks side by side: real time, session time, play time (pausable, saved) and simulation time with its own speed and calendar. `Timer` nodes can run on any clock. New nodes: `ClockLabel`, `TimerLabel`, `ClockAlarm`, `ClockSchedule`, `ClockCycle`. The Debugger has a Time tab.

Add a `Clock` with `TimeServer.add_clock()` and pick it in a timer or label.

![The Time tab of the Debugger lists the named clocks of TimeServer with their kind, time and paused state.](images/Whats-New/0.3.2/time-debugger.png)

Wiki: [Time](Time), [Timers](Timers)  
Issue: [#790](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/790)  
PR: [#799](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/799)

### Localization: LocalePicker and LocaleDialog

Games had no ready-made language choice. `LocalePicker` offers language and country lists with a filter, with native names such as "Deutsch", and can be limited to the locales of the project. `LocaleDialog` puts it in a popup. Keyboard and gamepad work.

Add a `LocalePicker` to a settings scene, or call `LocaleDialog.popup_locale_dialog()`.

![A LocalePicker in a running settings menu, with a filter field above the language list and native names such as Deutsch.](images/Whats-New/0.3.2/locale-picker.png)

Wiki: [Locale Picker](Locale-Picker)  
Issue: [#789](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/789)  
PR: [#796](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/796)

### 2D: Trail2D

Sword swings, projectiles and dashes needed a custom `Line2D` script. `Trail2D` follows its parent and keeps the last points by count or lifetime, with width and color along the trail. It is the 2D counterpart of `Trail3D`.

Add a `Trail2D` as child of a moving node.

![A Trail2D behind a moving sprite, fading out along the last points of its path.](images/Whats-New/0.3.2/trail-2d.png)

Wiki: [Trail 2D](Trail-2D)  
Issue: [#788](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/788)  
PR: [#795](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/795)

### Editor: Readable path graph exits

Path graph arrows were hard to read at small tile sizes. Exits are now sized from the on-screen tile size, walkable cells are green and blocked cells red. Three exit styles (Arrows, Edges, Points) are picked in the path graph options menu of the TileSet and TileMap editors.

Open the path graph options in the TileMap or TileSet editor.

![The path graph overlay on a tile map with arrow exits: walkable cells are green, blocked cells are red.](images/Tile-Map-Path-Graph-Debug/tilemap-path-graph-neighbors-arrows.png)

Wiki: [Tile Map Path Graph Debug](Tile-Map-Path-Graph-Debug)  
Issue: [#785](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/785)  
PR: [#793](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/793)

### Editor: Subtitles dock on DataTableContainer

The Subtitles dock now uses the shared table: one Undo step per edit, times like the timeline, warning tint for rows with problems, paste, and a toolbar that wraps in narrow docks. `Subtitle` gets `to_data_table()` and `set_from_data_table()`.

Open a subtitle file in the Subtitles dock.

![The Subtitles dock shows intro.srt as a timeline with segments, above a table with start, end, text, kind and speaker.](images/Subtitles-Dock/subtitles-dock.png)

Wiki: [Subtitles Dock](Subtitles-Dock)  
Issue: [#533](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/533)  
PR: [#794](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/794)

### And more!

- Docs: The test project is now [truelymostwanted-godot-engine-testing](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing) with four top-level folders; docs and wiki point to it ([#792](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/792), PR [#800](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/800)). See [How To Test And Check](How-To-Test-And-Check).

## Upgrade notes

- `TimerServer` is now `TimeServer` ([#790](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/790)). No migration: scripts need the new name.
- Project setting `application/run/timer_nodes_use_timer_server` is now `application/run/timer_nodes_use_time_server`. No migration: set it again.
- `ClockAlarm` and `ClockSchedule` enums are renamed to `RepeatMode` and `EffectMode`.
- `search_visible` of `DataTableContainer` now hides together with `toolbar_visible` ([#533](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/533)).
- The test project repository was renamed to `truelymostwanted-godot-engine-testing`; GitHub redirects the old URL ([#792](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/792)).

## Changelog

**7 issues** were closed with **9 pull requests** for this release. Full range: [truely-0.3.1-godot4.8-rc3...truely-0.3.2-godot4.8-rc3](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/compare/truely-0.3.1-godot4.8-rc3...truely-0.3.2-godot4.8-rc3).

## Downloads

Files are listed in the [Release post](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/releases/tag/truely-0.3.2-godot4.8-rc3); file names are explained on the [Releases](Releases) page.

## Bug reports

Report bugs on the [issues page](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues).

## Measurements

Measured in the PRs of this release. Machine for all: AMD Ryzen 9 9900X, Windows 11.

**Path graph exits and Subtitles dock** (PR [#793](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/793), PR [#794](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/794)). Build: editor, debug (dev), NVIDIA RTX 3080, Mono for #793.

| Check | Expected | Measured |
|---|---|---|
| Subtitles dock, side panel shown, minimum width (px) | <= 519 | 431 (was 519) |
| Subtitles dock, side panel hidden, minimum width (px) | < 236 | 160 (was 236) |
| Data Tree dock, width (px) | ~386 | 386 (was 693) |
| Bottom panel, Data Tree open (px) | 526 | 526 (was 701) |
| Editor layout, Data Tree open (px) | 1029 | 1029 (was 1105) |
| Isometric 64x32 arrows in TileMap and TileSet editor | readable, not misclassified | readable at 100 %, crowded at 50 %, not misclassified |

**TimeServer** (PR [#799](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/799)). Build: editor build, Mono, RTX not stated. Wall time per frame, median of 5 runs. Expected `baseline first` where no baseline existed.

| Case | Expected | Measured |
|---|---|---|
| `node_pass_plain_labels_200` | baseline first | 4.87 us/frame |
| `node_pass_clock_labels_200` | 4.87 us/frame (plain labels) | 4.92 us/frame (+1.0 %) |
| `node_pass_timer_labels_running_200` | baseline first | 962 us/frame (4.8 us per label) |
| `clock_labels_200_unit_signal` | baseline first | 1814 us per second change (9.1 us per label) |
| `call_baseline_get_ticks_ns` | 100 ns/call | 97.16 ns/call |
| `call_clock_get_time` | 100 ns/call | 106.1 ns/call (+6.1 %) |
| `call_timer_get_time_left_ns` | 100 ns/call | 83 ns/call |

Trail2D (PR [#795](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/795)) and LocalePicker (PR [#796](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/796)) have no measurements: `baseline first`.

← [Version 0.3.1](Whats-New-0.3.1) · [Planned: Version 0.4.0](Planned-Version-0.4.0) →
