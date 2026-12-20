# TimerInfo

> [!IMPORTANT]
> **CREATED IN:** [0.2.2](Whats-New-0.2.2)<br>
> **LAST UPDATED IN:** [0.2.2](Whats-New-0.2.2)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#379](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/379)

**Inherits:** Resource

A shareable description of a timer.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Enumerations](#enumerations)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [`alerts`](#alerts)<br>
&emsp;4.2\. [`clock`](#clock)<br>
&emsp;4.3\. [`description`](#description-1)<br>
&emsp;4.4\. [`ignore_time_scale`](#ignore_time_scale)<br>
&emsp;4.5\. [`loop`](#loop)<br>
&emsp;4.6\. [`process_callback`](#process_callback)<br>
&emsp;4.7\. [`process_mode`](#process_mode)<br>
&emsp;4.8\. [`tick_interval`](#tick_interval)<br>
&emsp;4.9\. [`tick_mode`](#tick_mode)<br>
&emsp;4.10\. [`time_scale`](#time_scale)<br>
&emsp;4.11\. [`timer_name`](#timer_name)<br>
&emsp;4.12\. [`total_time`](#total_time)<br>
5\. [Method Descriptions](#method-descriptions)<br>
6\. [Guides](#guides)
<!-- /toc -->

## Description

`TimerInfo` describes a timer: countdown or stopwatch, length, looping, tick interval, alerts and clock. Assign it to `timer_info` or pass it to `create_timer`. It holds no running state; that lives in `TimeServer`. Changes to the resource apply live to the timers that use it. The shown time is the time left for a countdown and the elapsed time for a stopwatch. `alerts` and the time passed with `ticked` are in shown time.  [gdscript] var info = TimerInfo.new() info.tick_mode = TimerInfo.TICK_MODE_STOPWATCH info.tick_interval = 1.0 info.alerts = PackedFloat64Array([30.0, 60.0]) var timer = TimeServer.create_timer(info) timer.start() [/gdscript] [csharp] var info = new TimerInfo(); info.TickMode = TimerInfo.TimerTickMode.Stopwatch; info.TickInterval = 1.0; info.Alerts = new double[] { 30.0, 60.0 }; TimerInstance timer = TimeServer.CreateTimer(info); timer.Start(); [/csharp] 

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.2.2 | PackedFloat64Array | `alerts` | `PackedFloat64Array()` |
| 0.2.2 | StringName | `clock` | `&""` |
| 0.2.2 | String | `description` | `""` |
| 0.2.2 | bool | `ignore_time_scale` | `false` |
| 0.2.2 | bool | `loop` | `false` |
| 0.2.2 | int | `process_callback` | `0` |
| 0.2.2 | int | `process_mode` | `0` |
| 0.2.2 | float | `tick_interval` | `0.0` |
| 0.2.2 | int | `tick_mode` | `0` |
| 0.2.2 | float | `time_scale` | `1.0` |
| 0.2.2 | StringName | `timer_name` | `&""` |
| 0.2.2 | float | `total_time` | `1.0` |

## Enumerations

**enum TimerTickMode**

- `TICK_MODE_COUNTDOWN` = 0: The timer counts down from `total_time` to `0`. The shown time is the time left.
- `TICK_MODE_STOPWATCH` = 1: The timer counts up from `0`. The shown time is the elapsed time. If `total_time` is greater than `0`, the timer ends there.

**enum TimerProcessMode**

- `PROCESS_MODE_PAUSABLE` = 0: The timer stops while the [SceneTree] is paused.
- `PROCESS_MODE_ALWAYS` = 1: The timer keeps running while the [SceneTree] is paused.

**enum TimerProcessCallback**

- `PROCESS_CALLBACK_IDLE` = 0: Update the timer every process (rendered) frame.
- `PROCESS_CALLBACK_PHYSICS` = 1: Update the timer every physics process frame.

## Property Descriptions

### `alerts`

PackedFloat64Array = `PackedFloat64Array()`

Times at which `alert_reached` is emitted, once per run. The times are in shown time: the time left for a countdown (for example `10.0` for "10 seconds left"), the elapsed time for a stopwatch.

### `clock`

StringName = `&""`

The name of the `TimeServer` clock the timer runs on, for example `&"always_unscaled"` or a clock added with `add_clock`. All times of the timer are seconds of this clock. If empty, the timer runs on the built-in clock of `process_callback`, `process_mode` and `ignore_time_scale`. A clock that does not exist prints a warning and falls back to that built-in clock. A `Timer` node takes the frame type and time scale of a built-in clock, but follows its own `process_mode`; a user clock (not built-in) runs the `Timer` on `TimeServer` even while `application/run/timer_nodes_use_time_server` is off.

### `description`

String = `""`

A free text describing the timer. It is not used by the engine.

### `ignore_time_scale`

bool = `false`

If `true`, the timer ignores `time_scale` and updates with the real elapsed time.

### `loop`

bool = `false`

If `true`, the timer restarts when it reaches `total_time`. The remainder of the frame carries over. On a `Timer` node this is the opposite of `one_shot`.

### `process_callback`

int = `0`

Specifies when the timer is updated during the main loop.

### `process_mode`

int = `0`

Specifies whether the timer keeps running while the [SceneTree] is paused. **Note:** This is ignored by `Timer` nodes, which follow `process_mode`.

### `tick_interval`

float = `0.0`

The interval in seconds between `ticked` signals. `0` disables ticks.

### `tick_mode`

int = `0`

Whether the timer counts down or up.

### `time_scale`

float = `1.0`

The speed of this timer relative to its clock. `2.0` runs twice as fast, `0.0` freezes it.

### `timer_name`

StringName = `&""`

The name of the timer, used by `get_timer`. If empty, a `Timer` node uses its node name.

### `total_time`

float = `1.0`

The time in seconds the timer takes to end. For a stopwatch, `0` means it has no end. On a `Timer` node a value greater than `0` replaces `wait_time`.

## Method Descriptions


## Guides

- No guide yet.
