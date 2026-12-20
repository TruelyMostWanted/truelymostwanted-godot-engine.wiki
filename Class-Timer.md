# Timer

> [!IMPORTANT]
> **CREATED IN:** Godot<br>
> **LAST UPDATED IN:** [0.2.2](Whats-New-0.2.2)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#790](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/790) [!803](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/803) [!799](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/799)

**Inherits:** Node

A countdown timer.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Signals](#signals)<br>
6\. [Enumerations](#enumerations)<br>
7\. [Property descriptions](#property-descriptions)<br>
&emsp;7.1\. [`autostart`](#autostart)<br>
&emsp;7.2\. [`current_time`](#current_time)<br>
&emsp;7.3\. [`ignore_time_scale`](#ignore_time_scale)<br>
&emsp;7.4\. [`one_shot`](#one_shot)<br>
&emsp;7.5\. [`paused`](#paused)<br>
&emsp;7.6\. [`process_callback`](#process_callback)<br>
&emsp;7.7\. [`tick_mode`](#tick_mode)<br>
&emsp;7.8\. [`time_left`](#time_left)<br>
&emsp;7.9\. [`timer_info`](#timer_info)<br>
&emsp;7.10\. [`wait_time`](#wait_time)<br>
8\. [Method descriptions](#method-descriptions)<br>
&emsp;8.1\. [`add_time(float time_sec)` -> void](#add_timefloat-time_sec---void)<br>
&emsp;8.2\. [`get_time_text(String format)` -> String](#get_time_textstring-format---string)<br>
&emsp;8.3\. [`get_timer_rid()` -> RID](#get_timer_rid---rid)<br>
&emsp;8.4\. [`is_stopped()` -> bool](#is_stopped---bool)<br>
&emsp;8.5\. [`pause()` -> void](#pause---void)<br>
&emsp;8.6\. [`restart()` -> void](#restart---void)<br>
&emsp;8.7\. [`resume()` -> void](#resume---void)<br>
&emsp;8.8\. [`start(float time_sec)` -> void](#startfloat-time_sec---void)<br>
&emsp;8.9\. [`stop()` -> void](#stop---void)
<!-- /toc -->

## Description

The `Timer` node is a countdown timer and is the simplest way to handle time-based logic in the engine. When a timer reaches the end of its `wait_time`, it will emit the `timeout` signal. After a timer enters the scene tree, it can be manually started with `start`. A timer node is also started automatically if `autostart` is `true`. Without requiring much code, a timer node can be added and configured in the editor. The `timeout` signal it emits can also be connected through the Signals dock in the editor:  func _on_timer_timeout(): print("Time to attack!")  **Note:** To create a one-shot timer without instantiating a node, use `create_timer`. **Note:** Timers are affected by `time_scale` unless `ignore_time_scale` is `true`. The higher the time scale, the sooner timers will end. How often a timer processes may depend on the framerate or `physics_ticks_per_second`. In this engine, `Timer` nodes have two code paths, chosen at startup by `application/run/timer_nodes_use_time_server`: - Off (default): the node runs on Godot's own code path (internal processing) and behaves exactly as in Godot. `timeout` is emitted during the node's `_process` or `_physics_process` step once `time_left` drops below `0`. The new members work as well: `started`, `stopped`, `pause_changed`, `pause`, `resume`, `restart`, `current_time`, `add_time`, `get_time_text`, `tick_mode` and the `timer_info` values that the node has itself. `ticked`, `alert_reached`, `tick_interval`, `alerts`, `time_scale` and `timer_name` have no effect, `get_timer_rid` returns an empty [RID], and `TimeServer` does not see the node. - On: the node is ticked by `TimeServer` and is not processed itself (`is_processing_internal` is `false`). `timeout` is emitted after all `_process` callbacks of the frame, at the same point where a [SceneTreeTimer] fires, once the end is reached; timers that end in the same frame fire in the order they were started. `process_priority` and `process_thread_group` do not change when it fires. All new members work, and `pause_all_timers` pauses the node (internal and editor `Timer` nodes are skipped). Calls from another thread run deferred on the main thread. A `Timer` whose `clock` names a clock added with `add_clock` (not a built-in clock) always uses the second path, without the project setting. Set the clock while the node is not running. On both paths, a timer started during the node pass does not count that frame's delta, and changing `wait_time` keeps the time left of the running cycle; the new value applies from the next cycle.

## Tutorials

- https://store.godotengine.org/asset/godot-foundation/dodge-the-creeps-demo/

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| Godot | bool | `autostart` | `false` |
| 0.2.2 | float | `current_time` | `` |
| Godot | bool | `ignore_time_scale` | `false` |
| Godot | bool | `one_shot` | `false` |
| Godot | bool | `paused` | `` |
| Godot | int | `process_callback` | `1` |
| 0.2.2 | int | `tick_mode` | `0` |
| Godot | float | `time_left` | `` |
| 0.2.2 | TimerInfo | `timer_info` | `` |
| Godot | float | `wait_time` | `1.0` |

## Methods

| Version | Return | Method |
|---|---|---|
| 0.2.2 | void | `add_time(float time_sec)` |
| 0.2.2 | String | `get_time_text(String format = "{mm}:{ss}")` |
| 0.2.2 | RID | `get_timer_rid()` |
| Godot | bool | `is_stopped()` |
| 0.2.2 | void | `pause()` |
| 0.2.2 | void | `restart()` |
| 0.2.2 | void | `resume()` |
| Godot | void | `start(float time_sec = -1)` |
| Godot | void | `stop()` |

## Signals

- `alert_reached(float time)`: Emitted when a time from `alerts` is reached. `time` is the alert in shown time. Only emitted while the node runs on the `TimeServer` path (see the class description).
- `pause_changed(bool paused)`: Emitted when the timer is paused or resumed.
- `started()`: Emitted when the timer is started.
- `stopped()`: Emitted when the timer is stopped with `stop`. Not emitted when a one-shot timer ends by itself.
- `ticked(float time)`: Emitted every `tick_interval`. `time` is the shown time. Only emitted while the node runs on the `TimeServer` path (see the class description).
- `timeout()`: Emitted when the timer reaches the end.

## Enumerations

**enum TimerProcessCallback**

- `TIMER_PROCESS_PHYSICS` = 0: Update the timer every physics process frame (see `NOTIFICATION_INTERNAL_PHYSICS_PROCESS`).
- `TIMER_PROCESS_IDLE` = 1: Update the timer every process (rendered) frame (see `NOTIFICATION_INTERNAL_PROCESS`).

## Property descriptions

### `autostart`

bool = `false`

If `true`, the timer will start immediately when it enters the scene tree. **Note:** After the timer enters the tree, this property is automatically set to `false`. **Note:** This property does nothing when the timer is running in the editor.

### `current_time`

float = ``

The shown time: the time left for a countdown (see `time_left`), the elapsed time for a stopwatch (see `tick_mode`).

### `ignore_time_scale`

bool = `false`

If `true`, the timer will ignore `time_scale` and update with the real, elapsed time.

### `one_shot`

bool = `false`

If `true`, the timer will stop after reaching the end. Otherwise, as by default, the timer will automatically restart.

### `paused`

bool = ``

If `true`, the timer is paused. A paused timer does not process until this property is set back to `false`, even when `start` is called. See also `stop`.

### `process_callback`

int = `1`

Specifies when the timer is updated during the main loop.

### `tick_mode`

int = `0`

Whether the timer counts down or up. A stopwatch counts up and ends at `wait_time`, or counts up without an end if `wait_time` is `0`. If `timer_info` is set, its value is used.

### `time_left`

float = ``

The timer's remaining time in seconds. This is always `0` if the timer is stopped, with one exception: with a `timer_info`, a countdown that has not been started yet shows its full time (`wait_time`), like a round timer before the round. After `stop` or its end, it is `0` again. **Note:** This property is read-only and cannot be modified. It is based on `wait_time`.

### `timer_info`

TimerInfo = ``

A `TimerInfo` that describes the timer. If set, its values replace `wait_time`, `one_shot`, `tick_mode`, `ignore_time_scale` and `process_callback`, which become read-only in the inspector, and add ticks, alerts and a time scale. `process_mode` is ignored: the timer follows `process_mode`.

### `wait_time`

float = `1.0`

The time required for the timer to end, in seconds. This property can also be set every time `start` is called. A stopwatch (see `tick_mode`) also accepts `0`: it then counts up without an end and never emits `timeout`. Set `tick_mode` before setting `wait_time` to `0`; a countdown requires a time greater than zero. **Note:** Timers can only process once per physics or process frame (depending on the `process_callback`). An unstable framerate may cause the timer to end inconsistently, which is especially noticeable if the wait time is lower than roughly `0.05` seconds. For very short timers, it is recommended to write your own code instead of using a `Timer` node. Timers are also affected by `time_scale`.

## Method descriptions

### `add_time(float time_sec)` -> void

Adds `time_sec` to the shown time (time left for a countdown, elapsed time for a stopwatch). Use a negative value to remove time.

### `get_time_text(String format)` -> String

Returns `current_time` formatted with `format_time`. A countdown is rounded up to the smallest unit in `format`.

### `get_timer_rid()` -> RID

Returns the [RID] of the timer in `TimeServer`. It is invalid until the node entered the scene tree for the first time, and invalid while the node runs on Godot's own code path: the project setting `application/run/timer_nodes_use_time_server` is off and `clock` names no user clock.

### `is_stopped()` -> bool

Returns `true` if the timer is stopped or has not started.

### `pause()` -> void

Pauses the timer. Same as setting `paused` to `true`. Emits `pause_changed`.

### `restart()` -> void

Resumes the timer if it is paused and starts it from the beginning.

### `resume()` -> void

Resumes the timer if it is paused. Same as setting `paused` to `false`. Emits `pause_changed`.

### `start(float time_sec)` -> void

Starts the timer, or resets the timer if it was started already. Fails if the timer is not inside the scene tree. If `time_sec` is greater than `0`, this value is used for the `wait_time`. **Note:** This method does not resume a paused timer. See `paused`.

### `stop()` -> void

Stops the timer. See also `paused`. Unlike `start`, this can safely be called if the timer is not inside the scene tree. **Note:** Calling `stop` does not emit the `timeout` signal, as the timer is not considered to have timed out. If this is desired, use `$Timer.timeout.emit()` after calling `stop` to manually emit the signal.
