# Clock

> [!IMPORTANT]
> **CREATED IN:** [0.3.2](Whats-New-0.3.2)<br>
> **LAST UPDATED IN:** [0.3.2](Whats-New-0.3.2)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#790](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/790) [!803](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/803) [!799](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/799)

**Inherits:** Resource

Describes a named clock of `TimeServer`: kind, start, speed and the unit signals it emits.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Enumerations](#enumerations)<br>
4\. [Property descriptions](#property-descriptions)<br>
&emsp;4.1\. [`calendar`](#calendar)<br>
&emsp;4.2\. [`ignore_time_scale`](#ignore_time_scale)<br>
&emsp;4.3\. [`kind`](#kind)<br>
&emsp;4.4\. [`name`](#name)<br>
&emsp;4.5\. [`notify_units`](#notify_units)<br>
&emsp;4.6\. [`pause_unfocused`](#pause_unfocused)<br>
&emsp;4.7\. [`process_callback`](#process_callback)<br>
&emsp;4.8\. [`process_mode`](#process_mode)<br>
&emsp;4.9\. [`start_time`](#start_time)<br>
&emsp;4.10\. [`time_scale`](#time_scale)<br>
5\. [Method descriptions](#method-descriptions)
<!-- /toc -->

## Description

A `Clock` describes one clock of `TimeServer`. Add it with `add_clock` or list it in a `ClockSet` resource set in `time/clocks`. The server copies the values when the clock is added; later changes of the resource do not reach the running clock. Timers run on it with `timer_set_clock` or `clock`. The `kind` decides how the clock advances: `CLOCK_KIND_REAL` reads the system time, `CLOCK_KIND_SESSION` counts this session, `CLOCK_KIND_PLAY` counts the play time over all sessions (saved with `get_state`), `CLOCK_KIND_SIMULATION` is an in-game date with its own speed and calendar (saved too).  [gdscript] var play = Clock.new() play.name = &"play" play.kind = Clock.CLOCK_KIND_PLAY TimeServer.add_clock(play) print(TimeServer.clock_format(&"play")) # Prints "00:00:00:00". [/gdscript] [csharp] var play = new Clock(); play.Name = "play"; play.Kind = Clock.ClockKind.Play; TimeServer.AddClock(play); GD.Print(TimeServer.ClockFormat("play")); // Prints "00:00:00:00". [/csharp] 

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.3.2 | ClockCalendar | `calendar` | `` |
| 0.3.2 | bool | `ignore_time_scale` | `false` |
| 0.3.2 | int | `kind` | `1` |
| 0.3.2 | StringName | `name` | `&""` |
| 0.3.2 | int | `notify_units` | `63` |
| 0.3.2 | bool | `pause_unfocused` | `true` |
| 0.3.2 | int | `process_callback` | `0` |
| 0.3.2 | int | `process_mode` | `0` |
| 0.3.2 | float | `start_time` | `0.0` |
| 0.3.2 | float | `time_scale` | `1.0` |

## Enumerations

**enum ClockKind**

- `CLOCK_KIND_REAL` = 0: Reads the system time (`get_unix_time_from_system`). It can't be paused, set or scaled and is never saved.
- `CLOCK_KIND_SESSION` = 1: Counts the time of this session from `start_time`, with `time_scale`. Never saved.
- `CLOCK_KIND_PLAY` = 2: Counts the play time at real speed, also while `time_scale` changes. It stops while the application has no focus (see `pause_unfocused`). Saved with `get_state`.
- `CLOCK_KIND_SIMULATION` = 3: An in-game date with its own speed (`time_scale`) and an optional `calendar`. Saved with `get_state`, including its speed and pause.

**enum ClockProcessMode**

- `PROCESS_MODE_PAUSABLE` = 0: The clock stops while the [SceneTree] is paused.
- `PROCESS_MODE_ALWAYS` = 1: The clock keeps running while the [SceneTree] is paused.

**enum ClockProcessCallback**

- `PROCESS_CALLBACK_IDLE` = 0: The clock advances in process frames.
- `PROCESS_CALLBACK_PHYSICS` = 1: The clock advances in physics frames.

**enum ClockUnit**

- `CLOCK_UNIT_SECOND` = 0: The second of the minute.
- `CLOCK_UNIT_MINUTE` = 1: The minute of the hour.
- `CLOCK_UNIT_HOUR` = 2: The hour of the day.
- `CLOCK_UNIT_DAY` = 3: The day of the month, or the days passed on a session or play clock.
- `CLOCK_UNIT_MONTH` = 4: The month of the year. Real and simulation clocks only.
- `CLOCK_UNIT_YEAR` = 5: The year. Real and simulation clocks only.

## Property descriptions

### `calendar`

ClockCalendar = ``

The calendar of an own world. Only used by `CLOCK_KIND_SIMULATION` clocks; without it, a simulation clock uses the Gregorian calendar and its time counts seconds since the Unix epoch.

### `ignore_time_scale`

bool = `false`

If `true`, the clock ignores `time_scale`. `time_scale` still applies. Not used by real and play clocks.

### `kind`

int = `1`

How the clock advances and whether it is saved. See `ClockKind`.

### `name`

StringName = `&""`

The name of the clock in `TimeServer`. It must be unique and must not be the name of a built-in clock such as `game` or `real`.

### `notify_units`

int = `63`

The units for which `clock_unit_changed` is emitted, as flags of `ClockUnit` (`1 << unit`). Session and play clocks have no months and years.

### `pause_unfocused`

bool = `true`

If `true`, a `CLOCK_KIND_PLAY` clock stops while the application has no focus or is paused by the system, so the play time counts only active play. Not used by the other kinds.

### `process_callback`

int = `0`

Whether the clock advances in process frames or in physics frames.

### `process_mode`

int = `0`

Whether the clock stops while the [SceneTree] is paused. Not used by real clocks.

### `start_time`

float = `0.0`

The time of the clock when it is added, in seconds. For a simulation clock without `calendar`, seconds since the Unix epoch (see `get_unix_time_from_datetime_dict`); with a `ClockCalendar`, seconds since year 1 of that calendar. Not used by real clocks.

### `time_scale`

float = `1.0`

The speed of the clock: `60.0` makes one real second one minute of the clock. Used by session and simulation clocks; change it at runtime with `clock_set_time_scale`.

## Method descriptions
