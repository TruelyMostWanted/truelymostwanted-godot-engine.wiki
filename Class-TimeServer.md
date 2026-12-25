# TimeServer

> [!IMPORTANT]
> **CREATED IN:** [0.3.2](Whats-New-0.3.2)<br>
> **LAST UPDATED IN:** [0.3.2](Whats-New-0.3.2)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#790](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/790) [!803](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/803) [!799](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/799)

**Inherits:** Object

Owns every timer (`Timer` nodes and `TimerInstance`s) and the named clocks they run on.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Signals](#signals)<br>
4\. [Enumerations](#enumerations)<br>
5\. [What Applies When](#what-applies-when)<br>
6\. [Property Descriptions](#property-descriptions)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [`add_clock(Clock clock)` -> void](#add_clockclock-clock---void)<br>
&emsp;7.2\. [`clock_format(StringName name, String format)` -> String](#clock_formatstringname-name-string-format---string)<br>
&emsp;7.3\. [`clock_get_datetime(StringName name)` -> Dictionary](#clock_get_datetimestringname-name---dictionary)<br>
&emsp;7.4\. [`clock_get_datetime_at(StringName name, float time)` -> Dictionary](#clock_get_datetime_atstringname-name-float-time---dictionary)<br>
&emsp;7.5\. [`clock_get_kind(StringName name)` -> int](#clock_get_kindstringname-name---int)<br>
&emsp;7.6\. [`clock_get_progress(StringName name, int unit)` -> float](#clock_get_progressstringname-name-int-unit---float)<br>
&emsp;7.7\. [`clock_get_time(StringName name)` -> float](#clock_get_timestringname-name---float)<br>
&emsp;7.8\. [`clock_get_time_scale(StringName name)` -> float](#clock_get_time_scalestringname-name---float)<br>
&emsp;7.9\. [`clock_is_paused(StringName name)` -> bool](#clock_is_pausedstringname-name---bool)<br>
&emsp;7.10\. [`clock_set_paused(StringName name, bool paused)` -> void](#clock_set_pausedstringname-name-bool-paused---void)<br>
&emsp;7.11\. [`clock_set_time(StringName name, float time_sec)` -> void](#clock_set_timestringname-name-float-time_sec---void)<br>
&emsp;7.12\. [`clock_set_time_scale(StringName name, float scale)` -> void](#clock_set_time_scalestringname-name-float-scale---void)<br>
&emsp;7.13\. [`create_timer(TimerInfo info)` -> TimerInstance](#create_timertimerinfo-info---timerinstance)<br>
&emsp;7.14\. [`format_time(float seconds, String format, bool round_up)` -> String](#format_timefloat-seconds-string-format-bool-round_up---string)<br>
&emsp;7.15\. [`free_rid(RID timer)` -> void](#free_ridrid-timer---void)<br>
&emsp;7.16\. [`get_clocks()` -> StringName[]](#get_clocks---stringname)<br>
&emsp;7.17\. [`get_state()` -> Dictionary](#get_state---dictionary)<br>
&emsp;7.18\. [`get_timer(StringName name)` -> RID](#get_timerstringname-name---rid)<br>
&emsp;7.19\. [`get_timer_count()` -> int](#get_timer_count---int)<br>
&emsp;7.20\. [`get_timers()` -> RID[]](#get_timers---rid)<br>
&emsp;7.21\. [`has_clock(StringName name)` -> bool](#has_clockstringname-name---bool)<br>
&emsp;7.22\. [`pause_all_timers()` -> void](#pause_all_timers---void)<br>
&emsp;7.23\. [`remove_clock(StringName name)` -> void](#remove_clockstringname-name---void)<br>
&emsp;7.24\. [`resume_all_timers()` -> void](#resume_all_timers---void)<br>
&emsp;7.25\. [`set_state(Dictionary state)` -> void](#set_statedictionary-state---void)<br>
&emsp;7.26\. [`stop_all_timers()` -> void](#stop_all_timers---void)<br>
&emsp;7.27\. [`timer_add_time(RID timer, float time_sec)` -> void](#timer_add_timerid-timer-float-time_sec---void)<br>
&emsp;7.28\. [`timer_create()` -> RID](#timer_create---rid)<br>
&emsp;7.29\. [`timer_get_clock(RID timer)` -> StringName](#timer_get_clockrid-timer---stringname)<br>
&emsp;7.30\. [`timer_get_current_time(RID timer)` -> float](#timer_get_current_timerid-timer---float)<br>
&emsp;7.31\. [`timer_get_elapsed_time(RID timer)` -> float](#timer_get_elapsed_timerid-timer---float)<br>
&emsp;7.32\. [`timer_get_name(RID timer)` -> StringName](#timer_get_namerid-timer---stringname)<br>
&emsp;7.33\. [`timer_get_object(RID timer)` -> Object](#timer_get_objectrid-timer---object)<br>
&emsp;7.34\. [`timer_get_tick_mode(RID timer)` -> int](#timer_get_tick_moderid-timer---int)<br>
&emsp;7.35\. [`timer_get_time_left(RID timer)` -> float](#timer_get_time_leftrid-timer---float)<br>
&emsp;7.36\. [`timer_get_total_time(RID timer)` -> float](#timer_get_total_timerid-timer---float)<br>
&emsp;7.37\. [`timer_is_loop(RID timer)` -> bool](#timer_is_looprid-timer---bool)<br>
&emsp;7.38\. [`timer_is_paused(RID timer)` -> bool](#timer_is_pausedrid-timer---bool)<br>
&emsp;7.39\. [`timer_is_running(RID timer)` -> bool](#timer_is_runningrid-timer---bool)<br>
&emsp;7.40\. [`timer_is_valid(RID timer)` -> bool](#timer_is_validrid-timer---bool)<br>
&emsp;7.41\. [`timer_set_alerts(RID timer, PackedFloat64Array alerts)` -> void](#timer_set_alertsrid-timer-packedfloat64array-alerts---void)<br>
&emsp;7.42\. [`timer_set_callback(RID timer, Callable callback)` -> void](#timer_set_callbackrid-timer-callable-callback---void)<br>
&emsp;7.43\. [`timer_set_clock(RID timer, StringName clock)` -> void](#timer_set_clockrid-timer-stringname-clock---void)<br>
&emsp;7.44\. [`timer_set_current_time(RID timer, float time_sec)` -> void](#timer_set_current_timerid-timer-float-time_sec---void)<br>
&emsp;7.45\. [`timer_set_info(RID timer, TimerInfo info, bool include_clock)` -> void](#timer_set_inforid-timer-timerinfo-info-bool-include_clock---void)<br>
&emsp;7.46\. [`timer_set_loop(RID timer, bool enable)` -> void](#timer_set_looprid-timer-bool-enable---void)<br>
&emsp;7.47\. [`timer_set_name(RID timer, StringName name)` -> void](#timer_set_namerid-timer-stringname-name---void)<br>
&emsp;7.48\. [`timer_set_object(RID timer, Object object)` -> void](#timer_set_objectrid-timer-object-object---void)<br>
&emsp;7.49\. [`timer_set_paused(RID timer, bool paused)` -> void](#timer_set_pausedrid-timer-bool-paused---void)<br>
&emsp;7.50\. [`timer_set_suspended(RID timer, bool suspended)` -> void](#timer_set_suspendedrid-timer-bool-suspended---void)<br>
&emsp;7.51\. [`timer_set_tick_interval(RID timer, float interval_sec)` -> void](#timer_set_tick_intervalrid-timer-float-interval_sec---void)<br>
&emsp;7.52\. [`timer_set_tick_mode(RID timer, int mode)` -> void](#timer_set_tick_moderid-timer-int-mode---void)<br>
&emsp;7.53\. [`timer_set_time_scale(RID timer, float scale)` -> void](#timer_set_time_scalerid-timer-float-scale---void)<br>
&emsp;7.54\. [`timer_set_total_time(RID timer, float time_sec)` -> void](#timer_set_total_timerid-timer-float-time_sec---void)<br>
&emsp;7.55\. [`timer_start(RID timer)` -> void](#timer_startrid-timer---void)<br>
&emsp;7.56\. [`timer_stop(RID timer)` -> void](#timer_stoprid-timer---void)<br>
8\. [Example](#example)<br>
9\. [Guides](#guides)
<!-- /toc -->

## Description

`TimeServer` owns and ticks the timers of the project, each identified by an [RID].

- Timers: every `TimerInstance`. A `Timer` node only while `application/run/timer_nodes_use_time_server` is on.
- Ticked once per process and physics frame, after all `_process` callbacks.
- Every timer runs on a named clock: a built-in one, or your own, added with `add_clock` or with `time/clocks`.
- A timer is either a countdown or a stopwatch (see `TimerTickMode`).
- `TimeServer` keeps the running game time; `Time` stays the stateless system clock and date converter.

## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.2 | void | `add_clock(Clock clock)` |
| 0.3.2 | String | `clock_format(StringName name, String format = "{dd}:{hh}:{mm}:{ss}")` |
| 0.3.2 | Dictionary | `clock_get_datetime(StringName name)` |
| 0.3.2 | Dictionary | `clock_get_datetime_at(StringName name, float time)` |
| 0.3.2 | int | `clock_get_kind(StringName name)` |
| 0.3.2 | float | `clock_get_progress(StringName name, int unit)` |
| 0.3.2 | float | `clock_get_time(StringName name)` |
| 0.3.2 | float | `clock_get_time_scale(StringName name)` |
| 0.3.2 | bool | `clock_is_paused(StringName name)` |
| 0.3.2 | void | `clock_set_paused(StringName name, bool paused)` |
| 0.3.2 | void | `clock_set_time(StringName name, float time_sec)` |
| 0.3.2 | void | `clock_set_time_scale(StringName name, float scale)` |
| 0.3.2 | TimerInstance | `create_timer(TimerInfo info = null)` |
| 0.3.2 | String | `format_time(float seconds, String format = "{mm}:{ss}", bool round_up = false)` |
| 0.3.2 | void | `free_rid(RID timer)` |
| 0.3.2 | StringName[] | `get_clocks()` |
| 0.3.2 | Dictionary | `get_state()` |
| 0.3.2 | RID | `get_timer(StringName name)` |
| 0.3.2 | int | `get_timer_count()` |
| 0.3.2 | RID[] | `get_timers()` |
| 0.3.2 | bool | `has_clock(StringName name)` |
| 0.3.2 | void | `pause_all_timers()` |
| 0.3.2 | void | `remove_clock(StringName name)` |
| 0.3.2 | void | `resume_all_timers()` |
| 0.3.2 | void | `set_state(Dictionary state)` |
| 0.3.2 | void | `stop_all_timers()` |
| 0.3.2 | void | `timer_add_time(RID timer, float time_sec)` |
| 0.3.2 | RID | `timer_create()` |
| 0.3.2 | StringName | `timer_get_clock(RID timer)` |
| 0.3.2 | float | `timer_get_current_time(RID timer)` |
| 0.3.2 | float | `timer_get_elapsed_time(RID timer)` |
| 0.3.2 | StringName | `timer_get_name(RID timer)` |
| 0.3.2 | Object | `timer_get_object(RID timer)` |
| 0.3.2 | int | `timer_get_tick_mode(RID timer)` |
| 0.3.2 | float | `timer_get_time_left(RID timer)` |
| 0.3.2 | float | `timer_get_total_time(RID timer)` |
| 0.3.2 | bool | `timer_is_loop(RID timer)` |
| 0.3.2 | bool | `timer_is_paused(RID timer)` |
| 0.3.2 | bool | `timer_is_running(RID timer)` |
| 0.3.2 | bool | `timer_is_valid(RID timer)` |
| 0.3.2 | void | `timer_set_alerts(RID timer, PackedFloat64Array alerts)` |
| 0.3.2 | void | `timer_set_callback(RID timer, Callable callback)` |
| 0.3.2 | void | `timer_set_clock(RID timer, StringName clock)` |
| 0.3.2 | void | `timer_set_current_time(RID timer, float time_sec)` |
| 0.3.2 | void | `timer_set_info(RID timer, TimerInfo info, bool include_clock = true)` |
| 0.3.2 | void | `timer_set_loop(RID timer, bool enable)` |
| 0.3.2 | void | `timer_set_name(RID timer, StringName name)` |
| 0.3.2 | void | `timer_set_object(RID timer, Object object)` |
| 0.3.2 | void | `timer_set_paused(RID timer, bool paused)` |
| 0.3.2 | void | `timer_set_suspended(RID timer, bool suspended)` |
| 0.3.2 | void | `timer_set_tick_interval(RID timer, float interval_sec)` |
| 0.3.2 | void | `timer_set_tick_mode(RID timer, int mode)` |
| 0.3.2 | void | `timer_set_time_scale(RID timer, float scale)` |
| 0.3.2 | void | `timer_set_total_time(RID timer, float time_sec)` |
| 0.3.2 | void | `timer_start(RID timer)` |
| 0.3.2 | void | `timer_stop(RID timer)` |

## Signals

- `clock_paused_changed(StringName clock, bool paused)`: Emitted when `clock_set_paused` or `set_state` pauses or resumes `clock`.
- `clock_time_set(StringName clock)`: Emitted when the time of `clock` was set with `clock_set_time` or `set_state`.
- `clock_unit_changed(StringName clock, int unit, int value)`: Emitted when `unit` of `clock` changes, for the units in `notify_units`: at most once per unit, clock and frame, with the newest `value`, after the timer events of the frame. `value` is the second, minute or hour of the day, the day of the month, the month or the year; on a session or play clock the day counts the days passed and months and years are not emitted. Built-in clocks emit the signal for all units, so a `ClockLabel` works on `real` and `game`; the date of `real` is local time.
- `timer_registered(RID timer)`: Emitted when a timer is created.
- `timer_unregistered(RID timer)`: Emitted when a timer is freed.

## Enumerations

**enum TimerEvent**

- `TIMER_EVENT_STARTED` = 0: The timer was started. The shown time is the one at the start.
- `TIMER_EVENT_STOPPED` = 1: The timer was stopped.
- `TIMER_EVENT_PAUSED` = 2: The timer was paused.
- `TIMER_EVENT_RESUMED` = 3: The timer was resumed.
- `TIMER_EVENT_TICKED` = 4: A tick interval has passed. The shown time is passed along.
- `TIMER_EVENT_ALERT_REACHED` = 5: An alert time was reached. The alert time is passed along.
- `TIMER_EVENT_TIMEOUT` = 6: The timer reached its end. At most one timeout is emitted per timer and frame.

## What Applies When

| When | What applies |
|---|---|
| `application/run/timer_nodes_use_time_server` is off (the default) | `Timer` nodes run on Godot's own code path and are not timers of this server. |
| The server is ticked | Once per process and per physics frame by the [SceneTree] after all `_process` callbacks, so a timer fires at the same point as a [SceneTreeTimer]. |
| A timer is started while the [SceneTree] processes nodes | It does not count that frame's delta, as a `Timer` node in Godot. |
| Timers end in the same frame | They fire in the order they were scheduled. |
| Clock `game` | Process frames, stops while the tree is paused, follows `time_scale`. |
| Clock `physics` | The same in physics frames. |
| Clocks `always` and `physics_always` | Keep running while the tree is paused. |
| Clocks `game_unscaled`, `physics_unscaled`, `always_unscaled` and `physics_always_unscaled` | Ignore `time_scale`. |
| Clock `real` | The system time, see `get_unix_time_from_system`. |
| A built-in clock (all of the above) | It cannot be removed or changed. |
| Your own clock | Added with `add_clock` or with `time/clocks`; see `Clock` for their kinds. |
| A timer on any clock | All times of a timer (total time, tick interval, alerts) are in seconds of its clock, so a timer of 10800 seconds on a simulation clock that runs 60 times faster ends after 3 in-game hours. |
| A countdown | The shown time is the time left. Ticks and alerts are given in shown time. |
| A stopwatch | The shown time is the elapsed time. Ticks and alerts are given in shown time. |
| A frame without events | It costs O(1) per clock regardless of how many timers run: the server does not count down every timer each frame. A running timer stores only where it started on its clock. Each clock has one heap of event times (end, next tick, next alert). Per frame and clock the server compares the top of the heap with the clock. |
| An event | It costs O(log N). |
| A change from another thread | It fails with an error: the server and its timers must only be changed from the main thread. `Timer` nodes defer such calls to the main thread themselves. |

## Property Descriptions


## Method Descriptions

### `add_clock(Clock clock)` -> void

Adds a clock with the values of `clock`. The server copies the values: later changes of the resource do not reach the clock. The name must be new and must not be one of the built-in clocks. A `CLOCK_KIND_REAL` clock reads the system time; the other kinds start at `start_time`.

### `clock_format(StringName name, String format)` -> String

Returns the time of the clock `name` as text. A session or play clock is formatted as a duration with `format_time`. A real or simulation clock is formatted as a date: `format` may use the keys of `clock_get_datetime` (for example `{year}`, `{month_name}`, `{weekday_name}`) and `{d}`, `{dd}`, `{h}`, `{hh}`, `{m}`, `{mm}`, `{s}`, `{ss}` for the day of the month, hour, minute and second (`dd`, `hh`, `mm` and `ss` zero-padded).

### `clock_get_datetime(StringName name)` -> Dictionary

Returns the time of the clock `name` as a [Dictionary] with the keys `year`, `month`, `day`, `weekday`, `hour`, `minute`, `second`, `month_name`, `weekday_name` and `weekday_count` (the days of a week: `7`, or the length of `weekday_names` of a simulation clock). A real clock uses the Gregorian calendar in the time zone of the system (local time); a simulation clock without `calendar` uses the Gregorian calendar as `get_datetime_dict_from_unix_time` (with English names); a simulation clock with a `ClockCalendar` uses its days, months and names. A session or play clock has no date: `day` counts the days passed, `year`, `month` and `weekday` are `0` and the names are empty.

### `clock_get_datetime_at(StringName name, float time)` -> Dictionary

Like `clock_get_datetime`, but for the clock time `time` (in seconds, as `clock_get_time`) instead of the current time. Use it to ask what date the clock will show later, for example `clock_get_datetime_at("world", clock_get_time("world") + 86400.0)`.

### `clock_get_kind(StringName name)` -> int

Returns the kind of the clock `name`. The built-in clocks are `CLOCK_KIND_SESSION` clocks, except `real`.

### `clock_get_progress(StringName name, int unit)` -> float

Returns how far the clock `name` is through its current `unit`, from `0.0` to `1.0`: `0.5` for `CLOCK_UNIT_DAY` at noon. Use it for things that follow the time of day smoothly, such as the sun, without building a date each frame (`ClockCycle` does exactly that). Months and years are only available on real and simulation clocks; on a session or play clock they return `0.0`. A real clock uses local time.  var day_progress = TimeServer.clock_get_progress(&"world", Clock.CLOCK_UNIT_DAY) $Sun.rotation_degrees.x = day_progress * 360.0 

### `clock_get_time(StringName name)` -> float

Returns the time of the clock `name` in seconds: the system time for a real clock, the seconds since the Unix epoch for a simulation clock without `calendar`, the seconds since year 1 of a `ClockCalendar`, and the counted seconds for the other kinds.

### `clock_get_time_scale(StringName name)` -> float

Returns the speed of the clock `name` (see `clock_set_time_scale`).

### `clock_is_paused(StringName name)` -> bool

Returns `true` if the clock `name` was paused with `clock_set_paused`. Tree pause and focus loss do not change it.

### `clock_set_paused(StringName name, bool paused)` -> void

Pauses or resumes the clock `name` and emits `clock_paused_changed`. Timers on a paused clock make no progress and emit no events, but stay running: `timer_is_running` stays `true` and `timer_is_paused` `false`. Built-in clocks and real clocks can't be paused.

### `clock_set_time(StringName name, float time_sec)` -> void

Sets the time of the clock `name` and emits `clock_time_set`. Timers on the clock keep their elapsed time, so nothing fires for the jump, and no `clock_unit_changed` is emitted for it. Built-in clocks and real clocks can't be set.

### `clock_set_time_scale(StringName name, float scale)` -> void

Sets the speed of the clock `name`: `60.0` makes one real second one minute of the clock. Only session and simulation clocks can be scaled; play clocks and real clocks run at real speed, built-in clocks follow `time_scale`.

### `create_timer(TimerInfo info)` -> TimerInstance

Creates a `TimerInstance` from `info` and returns it. The instance is stopped; call `start` to run it. A running instance is kept alive by the server, so `await TimeServer.create_timer(info).timeout` works after `start` was called on it. A running instance that never ends (a looping countdown, or a stopwatch without `total_time`) stays alive until it is stopped, also when no reference to it is left.

### `format_time(float seconds, String format, bool round_up)` -> String

Formats `seconds` with the placeholders `{d}`, `{dd}` (days), `{h}`, `{hh}`, `{m}`, `{mm}`, `{s}`, `{ss}`, `{ds}`, `{cs}` and `{ms}` (`dd`, `hh`, `mm`, `ss`, `cs` and `ms` are zero-padded; `ds`, `cs` and `ms` are tenths, hundredths and thousandths of a second). The largest unit in `format` carries the full amount, so `"{mm}:{ss}"` shows `75:03` for 4503 seconds. If `round_up` is `true`, the value is rounded up to the smallest unit in the format, as a countdown display expects.

### `free_rid(RID timer)` -> void

Frees `timer`. Emits `timer_unregistered`. `Timer` nodes and `TimerInstance`s free their timers themselves.

### `get_clocks()` -> StringName[]

Returns the names of all clocks, the built-in clocks first.

### `get_state()` -> Dictionary

Returns the state of the play and simulation clocks for your save file: `{"version": 1, "clocks": {name: {"time": float, "paused": bool, "time_scale": float}}}` (`time_scale` only for simulation clocks). Real, session and built-in clocks are never saved, and neither are timers: restart them after loading. Restore it with `set_state`.

### `get_timer(StringName name)` -> RID

Returns the first timer with the name `name`, or an invalid [RID] if there is none. `Timer` nodes use their node name unless `timer_name` is set.

### `get_timer_count()` -> int

Returns the number of timers.

### `get_timers()` -> RID[]

Returns the [RID]s of all timers, including those of `Timer` nodes (also internal and editor ones) and `TimerInstance`s.

### `has_clock(StringName name)` -> bool

Returns `true` if a clock named `name` exists, built-in or added.

### `pause_all_timers()` -> void

Pauses every running timer; clocks are not paused (see `clock_set_paused`). The timers emit their `pause_changed` signal and report `timer_is_paused` as `true`. Timers that are not running are not paused. Engine-owned timers (internal `Timer` nodes such as those of GUI controls, and the editor's own `Timer` nodes) are skipped; the timeout timer of [HTTPRequest] is a regular child and is paused too. See also `resume_all_timers`.

### `remove_clock(StringName name)` -> void

Removes the clock `name`. Timers on it are stopped (they emit `stopped`) and moved to the clock `game`, with one warning. Built-in clocks can't be removed.

### `resume_all_timers()` -> void

Resumes every paused timer, except engine-owned ones (see `pause_all_timers`).

### `set_state(Dictionary state)` -> void

Restores a state returned by `get_state`: the time, pause and speed of each named play or simulation clock. Timers on these clocks keep their elapsed time, and `clock_time_set` is emitted for each clock whose time was restored. Unknown names are skipped with a warning; clocks missing in `state` keep their time. A `state` whose `version` is not `1` fails without changes.

### `stop_all_timers()` -> void

Stops every timer, as if `timer_stop` was called on each of them, except engine-owned ones (see `pause_all_timers`). The timers emit their `stopped` signal.

### `timer_add_time(RID timer, float time_sec)` -> void

Adds `time_sec` to the shown time of `timer` (time left for a countdown, elapsed time for a stopwatch). Use a negative value to remove time.

### `timer_create()` -> RID

Creates a stopped timer and returns its [RID]. Emits `timer_registered`. Free it with `free_rid`.

### `timer_get_clock(RID timer)` -> StringName

Returns the name of the clock `timer` runs on.

### `timer_get_current_time(RID timer)` -> float

Returns the shown time of `timer`: the time left for a countdown (its full time before the first start, `0.0` after a stop or the end), the elapsed time for a stopwatch.

### `timer_get_elapsed_time(RID timer)` -> float

Returns the time that has passed since `timer` was started, in seconds, scaled by its time scale.

### `timer_get_name(RID timer)` -> StringName

Returns the name of `timer`.

### `timer_get_object(RID timer)` -> Object

Returns the object set with `timer_set_object`, or `null` if there is none or it was freed.

### `timer_get_tick_mode(RID timer)` -> int

Returns the tick mode of `timer`.

### `timer_get_time_left(RID timer)` -> float

Returns the time until `timer` ends, in seconds. A countdown that has not been started yet returns its full time. This is `0.0` after a stop or the end, and for a stopwatch that is not running or has no total time.

### `timer_get_total_time(RID timer)` -> float

Returns the total time of `timer`.

### `timer_is_loop(RID timer)` -> bool

Returns `true` if `timer` restarts after it ended.

### `timer_is_paused(RID timer)` -> bool

Returns `true` if `timer` is paused.

### `timer_is_running(RID timer)` -> bool

Returns `true` if `timer` was started and has not ended or been stopped. A paused timer is still running.

### `timer_is_valid(RID timer)` -> bool

Returns `true` if `timer` is a timer of this server.

### `timer_set_alerts(RID timer, PackedFloat64Array alerts)` -> void

Sets the alerts of `timer`, in shown time: the time left for a countdown, the elapsed time for a stopwatch. Each alert emits an alert event once per run.

### `timer_set_callback(RID timer, Callable callback)` -> void

Sets the callable that receives the events of `timer`. It is called with the event (`TimerEvent`) and the shown time as arguments, only when something happens. Per frame and timer the order is alerts, tick, timeout. Events reach the owner of a timer through this one [Callable]; `Timer` and `TimerInstance` turn the events into signals.

### `timer_set_clock(RID timer, StringName clock)` -> void

Moves `timer` to the clock `clock`, keeping its elapsed time. From then on its times are seconds of that clock.

### `timer_set_current_time(RID timer, float time_sec)` -> void

Sets the shown time of `timer`. A countdown may get more time left than its total time; a stopwatch does not go below zero.

### `timer_set_info(RID timer, TimerInfo info, bool include_clock)` -> void

Applies all values of `info` to `timer`. The timer moves to `clock`, or, if it is empty, to the built-in clock of `process_callback`, `process_mode` and `ignore_time_scale`. If `include_clock` is `false`, the clock is not changed; `Timer` nodes use this because they follow `process_mode`.

### `timer_set_loop(RID timer, bool enable)` -> void

If `enable` is `true`, `timer` restarts when it ends, carrying over the remainder of the frame.

### `timer_set_name(RID timer, StringName name)` -> void

Sets the name of `timer`, used by `get_timer`.

### `timer_set_object(RID timer, Object object)` -> void

Sets the object that owns `timer`. If it is a [RefCounted], the server keeps it alive while the timer is running.

### `timer_set_paused(RID timer, bool paused)` -> void

Pauses or resumes `timer` and emits the matching event.

### `timer_set_suspended(RID timer, bool suspended)` -> void

Suspends or unsuspends `timer` without changing its paused state. `Timer` nodes use this while they cannot process (outside the tree, `process_mode`, tree pause).

### `timer_set_tick_interval(RID timer, float interval_sec)` -> void

Sets the interval of the tick events of `timer`. `0` disables ticks.

### `timer_set_tick_mode(RID timer, int mode)` -> void

Sets the tick mode of `timer`.

### `timer_set_time_scale(RID timer, float scale)` -> void

Sets the speed of `timer` relative to its clock. `2.0` runs twice as fast.

### `timer_set_total_time(RID timer, float time_sec)` -> void

Sets the total time of `timer`, in seconds. For a stopwatch, `0` means it has no end.

### `timer_start(RID timer)` -> void

Starts `timer` from the beginning and emits the started event.

### `timer_stop(RID timer)` -> void

Stops `timer` and emits the stopped event. This does not emit a timeout.

## Example

**GDScript**
```gdscript
func _ready():
	var world = Clock.new()
	world.name = &"world"
	world.kind = Clock.CLOCK_KIND_SIMULATION
	world.time_scale = 60.0 # One real second is one in-game minute.
	TimeServer.add_clock(world)
	TimeServer.clock_unit_changed.connect(_on_clock_unit_changed)

func _on_clock_unit_changed(clock, unit, value):
	if clock == &"world" and unit == Clock.CLOCK_UNIT_HOUR:
		print(TimeServer.clock_format(&"world", "{hh}:{mm}"))

func _on_pause_menu_opened():
	TimeServer.pause_all_timers()

func _on_pause_menu_closed():
	TimeServer.resume_all_timers()

func start_cooldown():
	var info = TimerInfo.new()
	info.total_time = 90.0
	info.alerts = PackedFloat64Array([10.0])
	var timer = TimeServer.create_timer(info)
	timer.start()
	await timer.timeout
	print(TimeServer.format_time(90.0)) # Prints "01:30".
```

**C#**
```csharp
public override void _Ready()
{
	var world = new Clock();
	world.Name = "world";
	world.Kind = Clock.ClockKind.Simulation;
	world.TimeScale = 60.0; // One real second is one in-game minute.
	TimeServer.AddClock(world);
	TimeServer.ClockUnitChanged += OnClockUnitChanged;
}

private void OnClockUnitChanged(StringName clock, Clock.ClockUnit unit, long value)
{
	if (clock == "world" && unit == Clock.ClockUnit.Hour)
	{
		GD.Print(TimeServer.ClockFormat("world", "{hh}:{mm}"));
	}
}

private void OnPauseMenuOpened()
{
	TimeServer.PauseAllTimers();
}

private void OnPauseMenuClosed()
{
	TimeServer.ResumeAllTimers();
}

private async void StartCooldown()
{
	var info = new TimerInfo();
	info.TotalTime = 90.0;
	info.Alerts = new double[] { 10.0 };
	TimerInstance timer = TimeServer.CreateTimer(info);
	timer.Start();
	await ToSignal(timer, TimerInstance.SignalName.Timeout);
	GD.Print(TimeServer.FormatTime(90.0)); // Prints "01:30".
}
```

## Guides

- [How to add a Server (singleton)](How-To-Add-A-Server)
