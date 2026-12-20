# Time

> [!IMPORTANT]
> **VERSION:** [0.3.2](Whats-New-0.3.2)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#790](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/790) [!799](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/799)

Time in your game: real time, session time, play time and an in-game clock, all on one server (`TimeServer`). Timers run on these clocks too. Related: [[Class-TimeServer]], [[Class-Clock]], [[Class-ClockLabel]], [[Class-Timer]], [[Timers]] (moved here).

<!-- toc -->
**Contents**

1\. [Where you see it](#where-you-see-it)<br>
2\. [Data model and files](#data-model-and-files)<br>
3\. [Use it](#use-it)<br>
&emsp;3.1\. [GDScript](#gdscript)<br>
&emsp;3.2\. [C#](#c)<br>
&emsp;3.3\. [C++ (GDExtension)](#c-gdextension)<br>
4\. [Example](#example)<br>
5\. [Further](#further)<br>
6\. [Measurements](#measurements)
<!-- /toc -->

## Where you see it
- Project Settings > `time/clocks`: pick a `ClockSet` file once; its clocks exist when the game starts.
- Project Settings > `application/run/timer_nodes_use_time_server`: off by default. Timer nodes with a project clock run on the server without it.
- Inspector: every `clock` property is a drop-down (built-in clocks, a separator, then your clocks). `Clock` and `ClockCalendar` show a read-only preview of their time (a `ClockCalendar` with a different number of month names and months shows a warning line). The start time of a simulation clock is edited as year, month, day, hour and minute. A `ClockLabel` shows a sample time in the editor so you can place it.
- Bottom panel > Debugger > Time: live clocks (name, kind, date in the same text as the Inspector, time scale, state) with the timers of the selected clock below them, while the game runs (desktop editor only). "Set time..." takes year, month, day, hour and minute for a simulation clock and seconds for a session clock; it does not work on the built-in clocks and the real clock.

![Inspector of the world.tres Clock resource: start time, time scale, notify units and calendar](images/Time/clock-inspector.png)

## Data model and files
- `Clock` (resource): `name`, `kind`, `start_time`, `time_scale`, `notify_units`, `pause_unfocused`, `process_mode`, `process_callback`, `calendar`.
- `ClockKind`: `CLOCK_KIND_REAL` (system time, never saved), `CLOCK_KIND_SESSION` (this session, never saved), `CLOCK_KIND_PLAY` (play time, saved), `CLOCK_KIND_SIMULATION` (in-game date, saved).
- `ClockCalendar` (resource): `hours_per_day`, `days_per_month`, `month_names`, `weekday_names`.
- `ClockSet` (resource): `clocks: Array[Clock]`. Saved as `.tres` or `.res`, packed into the PCK, works on Web.
- Built-in clocks (always there, read-only): `game`, `game_unscaled`, `always`, `always_unscaled`, `physics`, `physics_unscaled`, `physics_always`, `physics_always_unscaled`, `real`. They follow the engine frame and cannot be paused, set or removed. Use `SceneTree.paused` and `Engine.time_scale` for them.
- On a physics tick the unscaled physics clocks (`physics_unscaled`, `physics_always_unscaled`) count one physics step, `1 / physics_ticks_per_second`, as the other unscaled clocks count their step at time scale 1. In the Debugger Time tab the **Left** column is no longer cut off.
- `TimeServer.get_state()` returns a Dictionary for your save file; `TimeServer.set_state()` loads it. Saved state: version 1.

## Use it
### GDScript
<!-- embed: minimal-test-projects/clocks/scripts/gd/Example.gd#L12-L17 -->
<!-- embed: minimal-test-projects/clocks/scripts/gd/Example.gd#L19-L45 -->
<!-- embed: minimal-test-projects/clocks/scripts/gd/Example.gd#L47-L71 -->
### C#
<!-- embed: minimal-test-projects/clocks/scripts/cs/Example.cs#L15-L20 -->
<!-- embed: minimal-test-projects/clocks/scripts/cs/Example.cs#L22-L49 -->
<!-- embed: minimal-test-projects/clocks/scripts/cs/Example.cs#L50-L82 -->
### C++ (GDExtension)
Missing: no GDExtension example for clocks exists in the test project yet (see Open Questions in the issue).

## Example
The test project folder [clocks](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/clocks) runs the snippets above in order: `scenes/example_gd.tscn` and `scenes/example_cs.tscn`.

<!-- embed: minimal-test-projects/clocks/scripts/gd/Example.gd#L82-L84 -->

![ClockLabel in the editor showing 09:41, with Clock world, Format {hh}:{mm} and Refresh Second](images/Time/clock-label.png)

## Further
- Nodes (no `_process()` except `ClockCycle`): `ClockLabel` (shows a clock with `format`), `TimerLabel` (shows a timer; works without `tick_interval` and without the server), `ClockAlarm` (fires at a moment: `repeat`, `day`, `hour`, `minute`; signal `triggered`), `ClockSchedule` (active between two times; `effect` NONE, VISIBLE or PROCESS; signals `activated` and `deactivated`), `ClockCycle` (seeks an `AnimationPlayer` through the day; `get_progress()`).
- Renamed: `TimerServer` is now `TimeServer` (no alias). Project setting `application/run/timer_nodes_use_timer_server` is now `application/run/timer_nodes_use_time_server` (no migration: rename the key in your project).
- Old page [Timers](Timers) moved here.
- Limits: a fast clock (several minutes per frame) can skip a moment inside one skipped minute for `ClockAlarm`. Real time uses the current time zone bias; DST handling is open (see the issue).
- Platforms: nodes, Controls and the setting work on Windows, Linux, macOS, Android, iOS and Web (main thread, files only in the PCK). The debugger tab exists only in the desktop editor.
- Issue: #790 (concept #791)

## Measurements
Machine: AMD Ryzen 9 9900X 12-Core Processor, 24 cores, 62 GB RAM, Windows-11-10.0.26200-SP0. Build: editor, mono (`bin/godot.windows.editor.x86_64.mono`), target editor (dev), no optimization flags known. Commit: b2db9d7fd (as recorded in measurements.md).

Expected values are "baseline first" where no measured baseline exists. Note: `Performance.TIME_PROCESS` is the maximum frame of the last second, not a mean. The old `proc_*label*` rows measured that maximum (the frame of the second change, with 200 label updates) and were wrong as per-frame costs. The rows below use wall time with `bench/meas.gd` (node pass: first to last node of the frame; signal: all handlers of one `clock_unit_changed`).

| Case | Expected | Measured | Delta |
|---|---|---|---|
| proc_base_0 | 105 us/frame | 85.6 us/frame (median of 5) | -19.4 us/frame (-18.5 %) |
| proc_nodes_idle_10000 | 1143 us/frame | 1374 us/frame (median of 5) | +231.4 us/frame (+20.2 %) |
| proc_server_idle_10000 | 110 us/frame | 66.86 us/frame (median of 5) | -43.14 us/frame (-39.2 %) |
| proc_ts_nodes_idle_10000 | 110 us/frame | 70.99 us/frame (median of 5) | -39.01 us/frame (-35.5 %) |
| proc_nodes_fire_1000 | 450 us/frame | 240 us/frame (median of 5) | -210 us/frame (-46.7 %) |
| proc_server_fire_1000 | 450 us/frame | 212.1 us/frame (median of 5) | -237.9 us/frame (-52.9 %) |
| proc_ts_nodes_fire_1000 | 450 us/frame | 514.4 us/frame (median of 5) | +64.44 us/frame (+14.3 %) |
| proc_user_clocks_100 | 115 us/frame | 80.38 us/frame (median of 5) | -34.62 us/frame (-30.1 %) |
| proc_plain_labels_200 | 110 us/frame | 86.57 us/frame (median of 5) | -23.43 us/frame (-21.3 %) |
| node_pass_plain_labels_200 | baseline first | 4.87 us/frame (median of 5) | - |
| node_pass_clock_labels_200 | 4.87 us/frame (plain labels) | 4.92 us/frame (median of 5) | +0.05 us/frame (+1.0 %) |
| clock_labels_200_unit_signal | baseline first | 1814 us per second change, 200 labels (median of 5) = 9.1 us per label per second | - |
| node_pass_timer_labels_running_200 | baseline first | 962 us/frame = 4.8 us per label (text with {ms} changes every frame; median of 5) | - |
| proc_timer_labels_static_200 | 250 us/frame | 87.36 us/frame (median of 5) | -162.6 us/frame (-65.1 %) |
| call_clock_get_time_ns | 100 ns/call | 106.1 ns/call (median of 5) | +6.06 ns/call (+6.1 %) |
| call_baseline_get_ticks_ns | 100 ns/call | 97.16 ns/call (median of 5) | -2.84 ns/call (-2.8 %) |
| call_timer_get_time_left_ns | 100 ns/call | 83 ns/call (median of 5) | -17 ns/call (-17.0 %) |
| phys_base_0 | baseline first | 151.5 us/frame (median of 5) | - |
| frame_base_0 | baseline first | 7895 us/frame (median of 5) | - |
| phys_nodes_idle_10000 | baseline first | 195.8 us/frame (median of 5) | - |
| frame_nodes_idle_10000 | baseline first | 7880 us/frame (median of 5) | - |
| phys_server_idle_10000 | baseline first | 152.1 us/frame (median of 5) | - |
| frame_server_idle_10000 | baseline first | 7878 us/frame (median of 5) | - |
| phys_ts_nodes_idle_10000 | baseline first | 187.6 us/frame (median of 5) | - |
| frame_ts_nodes_idle_10000 | baseline first | 7886 us/frame (median of 5) | - |
| phys_nodes_fire_1000 | baseline first | 164.8 us/frame (median of 5) | - |
| frame_nodes_fire_1000 | baseline first | 7892 us/frame (median of 5) | - |
| phys_server_fire_1000 | baseline first | 183.4 us/frame (median of 5) | - |
| frame_server_fire_1000 | baseline first | 7884 us/frame (median of 5) | - |
| phys_ts_nodes_fire_1000 | baseline first | 175.3 us/frame (median of 5) | - |
| frame_ts_nodes_fire_1000 | baseline first | 7906 us/frame (median of 5) | - |
| phys_user_clocks_100 | baseline first | 160.3 us/frame (median of 5) | - |
| frame_user_clocks_100 | baseline first | 7889 us/frame (median of 5) | - |
| phys_plain_labels_200 | baseline first | 1063 us/frame (median of 5) | - |
| frame_plain_labels_200 | baseline first | 7874 us/frame (median of 5) | - |
| phys_timer_labels_200 | baseline first | 1022 us/frame (median of 5) | - |
| frame_timer_labels_200 | baseline first | 7295 us/frame (median of 5) | - |
| phys_timer_labels_static_200 | baseline first | 1255 us/frame (median of 5) | - |
| frame_timer_labels_static_200 | baseline first | 7867 us/frame (median of 5) | - |
| phys_clock_labels_200 | baseline first | 918 us/frame (median of 5) | - |
| frame_clock_labels_200 | baseline first | 7876 us/frame (median of 5) | - |
