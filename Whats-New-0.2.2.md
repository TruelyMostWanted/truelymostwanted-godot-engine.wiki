# What's New in Truely 0.2.2

*2026-11-28 · Godot 4.8 RC 1 · commit [`a9982b1cc2`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/commit/a9982b1cc2)*

![The Subtitles dock with a waveform timeline, buttons for editing and a segment table.](images/Whats-New/0.2.2/cover-subtitles-dock.png)

Truely 0.2.2 adds timers, scene transitions, subtitle display and a subtitles dock, a language menu, an INI dock and data tools. The fixes of the 0.2.1 playtest are listed in [0.2.1](Whats-New-0.2.1). `Engine.get_version_info()["truely_version"]` returns `0.2.2`. Jump to the [Downloads](#downloads) section.

<!-- toc -->
**Contents**

1\. [Highlights](#highlights)<br>
&emsp;1.1\. [Core: Timers](#core-timers)<br>
&emsp;1.2\. [GUI: Scene transitions](#gui-scene-transitions)<br>
&emsp;1.3\. [GUI: Subtitle display](#gui-subtitle-display)<br>
&emsp;1.4\. [Editor: Subtitles dock](#editor-subtitles-dock)<br>
&emsp;1.5\. [GUI: Locale option button](#gui-locale-option-button)<br>
&emsp;1.6\. [Editor: INI dock](#editor-ini-dock)<br>
&emsp;1.7\. [Data: Schema from a resource and CSV columns](#data-schema-from-a-resource-and-csv-columns)<br>
&emsp;1.8\. [And more!](#and-more)<br>
2\. [Upgrade notes](#upgrade-notes)<br>
3\. [Measurements](#measurements)<br>
4\. [Changelog](#changelog)<br>
5\. [Downloads](#downloads)<br>
6\. [Bug reports](#bug-reports)
<!-- /toc -->

## Highlights

### Core: Timers

Godot's `Timer` node counts down one wait time and has no pause, stopwatch or alerts. `TimerInfo` describes a countdown or stopwatch with loop, ticks, alerts, time scale and clock; `TimerServer` runs them and `TimerInstance` gives code a timer without a node. The `Timer` node gains `timer_info`, `pause()`, `resume()`, `restart()`, `add_time()` and signals. 100,000 idle `Timer` nodes cost 6.2 ms per frame on Godot's path and 0.3 µs on `TimerServer`. Turn on the project setting `application/run/timer_nodes_use_timer_server` (off by default) to run `Timer` nodes on the server.

![A TimerInfo resource in the Inspector with tick mode, total time and alerts.](images/Whats-New/0.2.2/timer-info.png)

Wiki: [Timers](Timers)  
Issue: [#379](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/379)  
PR: [#447](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/447)

### GUI: Scene transitions

Changing a scene in Godot is an instant cut, and loading screens and splash screens are written per project. `TransitionScreen`, `LoadingScreen` and `SplashScreen` are ready scenes, and `SceneTree.change_scene_with_transition()` plays them around the change. Set the boot splash scene in `application/boot_splash/scene`.

![A LoadingScreen node in the Inspector.](images/Whats-New/0.2.2/loading-screen.png)

Wiki: [Scene-Transitions](Scene-Transitions)  
Issue: [#399](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/399)  
PR: [#432](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/432)

### GUI: Subtitle display

Subtitle files had a player but nothing on screen. `SubtitleLabel` shows the lines of a `SubtitlePlayer` and follows `AccessibilitySettings` (`captions_enabled`); subtitle texts follow the `subtitles` locale channel and POT files can be made from subtitles. Add a `SubtitleLabel` and set its player.

![A SubtitleLabel in the Inspector.](images/Whats-New/0.2.2/subtitle-label.png)

Wiki: [Subtitle-Display](Subtitle-Display)  
Issue: [#323](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/323), [#324](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/324)  
PR: [#430](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/430)

### Editor: Subtitles dock

Timing subtitles meant editing numbers in a text file. The dock shows a segment table and a waveform timeline, supports drag and trim, spotting with keyboard shortcuts and undo/redo. With 2000 segments, spotting takes 104 ms (was 268 ms) and adding a segment 42 ms (was 226 ms). Open a subtitle file in the editor.

Wiki: [Subtitles-Dock](Subtitles-Dock)  
Issue: [#325](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/325)  
PR: [#431](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/431)

### GUI: Locale option button

Every game builds its own language menu. `LocaleOptionButton` lists languages with native names for the interface, voice or subtitles channel. Add the node and choose the channel.

Wiki: [Locale-Option-Button](Locale-Option-Button)  
Issue: [#414](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/414)  
PR: [#429](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/429)

### Editor: INI dock

INI files were edited as plain text. The dock shows sections and a typed Key / Type / Value table; edits change only the touched lines, so comments and formatting stay. 1000 sections × 10 keys: opens in 31.6 ms, an edit takes 35.9 ms, undo 7.4 ms. Open an `.ini` file.

![The INI dock with sections and a typed key table.](images/Whats-New/0.2.2/ini-dock.png)

Wiki: [INI-Dock](INI-Dock)  
Issue: [#424](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/424)  
PR: [#433](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/433)

### Data: Schema from a resource and CSV columns

`DataSchema.create_from_resource()` and *Generate from Resource...* in the Inspector build a schema from an existing resource; `CSV.insert_column()` and `CSV.remove_column()` change the columns of a CSV from code.

Wiki: [Data-Schemas](Data-Schemas), [CSV](CSV)  
Issue: [#397](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/397), [#421](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/421)  
PR: [#428](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/428), [#427](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/427)

### And more!

- Core: names without the container type: `AudioCommands`, `Preloads` ([#423](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/423)).
- Editor: data file inspector and localization catalog fixes after 0.2.1 ([#361](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/361), [#346](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/346)).
- Build: CI sanitizer job fixes ([#448](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/448), [#449](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/449)).

## Upgrade notes

- **Renames** ([#423](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/423)): `AudioCommandList` → `AudioCommands`, `PreloadList` → `Preloads`, `execute_list` → `execute_commands`, `preload_from_list` → `preload_from`, setting `filesystem/resources/preloads`. Files with the old type names still load, and the old methods and setting stay as deprecated aliases; **scripts (GDScript and C#) must use the new class names**.
- **Timer:** scripts that extend `Timer` and declare a member named like a new one (`pause`, `resume`, `restart`, `add_time`, `get_time_text`, `get_timer_rid`, `started`, `stopped`, `pause_changed`, `ticked`, `alert_reached`, `tick_mode`, `current_time`, `timer_info`) must rename it. ([#379](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/379))

## Measurements

- 100,000 idle `Timer` nodes: 6.2 ms per frame on Godot's path, 0.3 µs on `TimerServer`.
- Subtitles dock, 2000 segments: spotting 104 ms (was 268 ms), adding a segment 42 ms (was 226 ms).
- INI dock, 1000 sections × 10 keys: opens in 31.6 ms, an edit takes 35.9 ms, undo 7.4 ms.
- Numbers as stated in the 0.2.2 release post; machine and build type are not recorded there.

## Changelog

**11 issues** were closed with **12 pull requests** for this release. Full list: [f5b22b58ed...truely-v0.2.2-godot4.8-rc1](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/compare/f5b22b58ed...truely-v0.2.2-godot4.8-rc1).

## Downloads

Files are on the [Releases page](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/releases); the file names are explained on the [Releases](Releases) wiki page.

## Bug reports

Please report problems on the [issues page](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues).

← [Version 0.2.1](Whats-New-0.2.1) · [Version 0.3.0](Whats-New-0.3.0) →
