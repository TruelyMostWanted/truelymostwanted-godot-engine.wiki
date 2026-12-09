# What's New in 0.2.2

Only the changes of 0.2.2 since [0.2.1](Whats-New-0.2.1): timers, scene transitions, subtitle display and dock, a language menu, an INI dock and data tools. The fixes of the 0.2.1 playtest ([#389](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/389)) are listed in 0.2.1.

- **Godot base:** Godot 4.8 RC 1 (unchanged), commit [`a9982b1cc2`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/commit/a9982b1cc2).
- **Truely version:** `Engine.get_version_info()["truely_version"]` returns `0.2.2`; the editor shows `Truely v0.2.2 (Godot v4.8.rc1)`.
- **Versions:** Previous: [0.2.1](Whats-New-0.2.1) · Next: [0.3.0](Whats-New-0.3.0) · all versions in the [Features overview](Features-Overview).
- Symbols: ✨ new · 🔧 improved · 🐛 fixed · ⚠️ breaking · 🧪 experimental · 🛠️ editor · 📦 build/release.

<!-- toc -->
**Contents**

1\. [Upgrade notes](#upgrade-notes)<br>
2\. [What's new](#whats-new)<br>
&emsp;2.1\. [Timers and scenes](#timers-and-scenes)<br>
&emsp;2.2\. [Subtitles and language](#subtitles-and-language)<br>
&emsp;2.3\. [Data files](#data-files)<br>
3\. [Measurements](#measurements)
<!-- /toc -->

## Upgrade notes

- ⚠️ **Renames** (#423): `AudioCommandList` → `AudioCommands`, `PreloadList` → `Preloads`, `execute_list` → `execute_commands`, `preload_from_list` → `preload_from`, setting `filesystem/resources/preloads`. Files with the old type names still load, and the old methods and setting stay as deprecated aliases; **scripts (GDScript and C#) must use the new class names**.
- ⚠️ **Timer:** scripts that extend `Timer` and declare a member named like a new one (`pause`, `resume`, `restart`, `add_time`, `get_time_text`, `get_timer_rid`, `started`, `stopped`, `pause_changed`, `ticked`, `alert_reached`, `tick_mode`, `current_time`, `timer_info`) must rename it. (#379)

## What's new

### Timers and scenes

- ✨ **[Timers](Timers)**: `TimerServer`, `TimerInfo` (countdown or stopwatch, loop, ticks, alerts, time scale, clock) and `TimerInstance` for code timers; the `Timer` node gains `timer_info`, `pause()`, `resume()`, `restart()`, `add_time()` and signals. The project setting `application/run/timer_nodes_use_timer_server` (off by default) runs `Timer` nodes on the server. 100,000 idle `Timer` nodes: 6.2 ms per frame on Godot's path, 0.3 µs on `TimerServer`. (#379)
- ✨ **[Scene transitions](Scene-Transitions)**: `TransitionScreen`, `LoadingScreen`, `SplashScreen` and `SceneTree.change_scene_with_transition()`; the boot splash scene is set in `application/boot_splash/scene`. (#399)

### Subtitles and language

- ✨ **[Subtitle display](Subtitle-Display)**: `SubtitleLabel` shows the lines of a `SubtitlePlayer` and follows `AccessibilitySettings` (`captions_enabled`); subtitle texts follow the `subtitles` locale channel; POT files from subtitles. (#323, #324)
- 🛠️ **[Subtitles dock](Subtitles-Dock)**: segment table and waveform timeline, drag and trim, spotting with keyboard shortcuts, undo/redo. With 2000 segments, spotting takes 104 ms (was 268 ms) and adding a segment 42 ms (was 226 ms). (#325)
- ✨ **[LocaleOptionButton](Locale-Option-Button)**: a language menu with native names, for the interface, voice or subtitles channel. (#414)

### Data files

- 🛠️ **[INI dock](INI-Dock)**: sections and a typed Key / Type / Value table; edits change only the touched lines, so comments and formatting stay. 1000 sections × 10 keys: opens in 31.6 ms, an edit takes 35.9 ms, undo 7.4 ms. (#424)
- ✨ **[Data schema from a resource](Data-Schemas)**: `DataSchema.create_from_resource()` and *Generate from Resource...* in the inspector. (#397)
- ✨ **[CSV columns](CSV)**: `CSV.insert_column()` and `CSV.remove_column()`. (#421)

## Measurements

- 100,000 idle `Timer` nodes: 6.2 ms per frame on Godot's path, 0.3 µs on `TimerServer`.
- Subtitles dock, 2000 segments: spotting 104 ms (was 268 ms), adding a segment 42 ms (was 226 ms).
- INI dock, 1000 sections × 10 keys: opens in 31.6 ms, an edit takes 35.9 ms, undo 7.4 ms.
- Numbers as stated in the 0.2.2 release post; machine and build type are not recorded there.
