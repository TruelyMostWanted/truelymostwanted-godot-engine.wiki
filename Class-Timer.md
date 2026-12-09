# Timer

**Inherits:** [Node](Class-Node) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A countdown timer.

> This page lists only what this engine adds to `Timer`. Everything else is described in the official [Timer](https://docs.godotengine.org/en/stable/classes/class_timer.html) class reference.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Signals](#signals)<br>
&emsp;4.1\. [alert_reached(time: `float`)](#alert_reachedtime-float)<br>
&emsp;4.2\. [pause_changed(paused: `bool`)](#pause_changedpaused-bool)<br>
&emsp;4.3\. [started()](#started)<br>
&emsp;4.4\. [stopped()](#stopped)<br>
&emsp;4.5\. [ticked(time: `float`)](#tickedtime-float)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [current_time](#current_time)<br>
&emsp;5.2\. [tick_mode](#tick_mode)<br>
&emsp;5.3\. [timer_info](#timer_info)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [add_time](#add_time)<br>
&emsp;6.2\. [get_time_text](#get_time_text)<br>
&emsp;6.3\. [get_timer_rid](#get_timer_rid)<br>
&emsp;6.4\. [pause](#pause)<br>
&emsp;6.5\. [restart](#restart)<br>
&emsp;6.6\. [resume](#resume)
<!-- /toc -->

## Description

In this engine, `Timer` nodes have two code paths, chosen at startup by `ProjectSettings.application/run/timer_nodes_use_timer_server`:

- Off (default): the node runs on Godot's own code path (internal processing) and behaves exactly as in Godot. `timeout` is emitted during the node's `_process` or `_physics_process` step once `time_left` drops below `0`. The new members work as well: `started`, `stopped`, `pause_changed`, `pause()`, `resume()`, `restart()`, `current_time`, `add_time()`, `get_time_text()`, `tick_mode` and the `timer_info` values that the node has itself. `ticked`, `alert_reached`, [`TimerInfo.tick_interval`](Class-TimerInfo#tick_interval), [`TimerInfo.alerts`](Class-TimerInfo#alerts), [`TimerInfo.time_scale`](Class-TimerInfo#time_scale) and [`TimerInfo.timer_name`](Class-TimerInfo#timer_name) have no effect, `get_timer_rid()` returns an empty [RID](https://docs.godotengine.org/en/stable/classes/class_rid.html), and [TimerServer](Class-TimerServer) does not see the node.
- On: the node is ticked by [TimerServer](Class-TimerServer) and is not processed itself ([`Node.is_processing_internal()`](https://docs.godotengine.org/en/latest/classes/class_node.html#class-node-method-is-processing-internal) is `false`). `timeout` is emitted after all `_process` callbacks of the frame, at the same point where a [SceneTreeTimer](https://docs.godotengine.org/en/stable/classes/class_scenetreetimer.html) fires, once the end is reached; timers that end in the same frame fire in the order they were started. [`Node.process_priority`](https://docs.godotengine.org/en/latest/classes/class_node.html#class-node-property-process-priority) and [`Node.process_thread_group`](https://docs.godotengine.org/en/latest/classes/class_node.html#class-node-property-process-thread-group) do not change when it fires. All new members work, and [`TimerServer.pause_all()`](Class-TimerServer#pause_all) pauses the node (internal and editor `Timer` nodes are skipped). Calls from another thread run deferred on the main thread.

On both paths, a timer started during the node pass does not count that frame's delta, and changing `wait_time` keeps the time left of the running cycle; the new value applies from the next cycle.

## Properties

| Type | Name | Default |
|---|---|---|
| `float` | [current_time](#current_time) |  |
| `TimerInfo.TimerTickMode` | [tick_mode](#tick_mode) | `0` |
| `TimerInfo` | [timer_info](#timer_info) |  |

## Methods

| Return | Signature |
|---|---|
| `void` | [add_time](#add_time)(time_sec: `float`) |
| `String` | [get_time_text](#get_time_text)(format: `String` = `"{mm}:{ss}"`) const |
| `RID` | [get_timer_rid](#get_timer_rid)() const |
| `void` | [pause](#pause)() |
| `void` | [restart](#restart)() |
| `void` | [resume](#resume)() |

## Signals

### alert_reached(time: `float`)

Emitted when a time from [`TimerInfo.alerts`](Class-TimerInfo#alerts) is reached. `time` is the alert in shown time. Only emitted while `ProjectSettings.application/run/timer_nodes_use_timer_server` is on.

### pause_changed(paused: `bool`)

Emitted when the timer is paused or resumed.

### started()

Emitted when the timer is started.

### stopped()

Emitted when the timer is stopped with `stop()`. Not emitted when a one-shot timer ends by itself.

### ticked(time: `float`)

Emitted every [`TimerInfo.tick_interval`](Class-TimerInfo#tick_interval). `time` is the shown time. Only emitted while `ProjectSettings.application/run/timer_nodes_use_timer_server` is on.

## Property Descriptions

### current_time
`float` **current_time**
- `void set_current_time(value: float)`
- `float get_current_time()`

The shown time: the time left for a countdown (always `0` while stopped), the elapsed time for a stopwatch (see `tick_mode`).

### tick_mode
`TimerInfo.TimerTickMode` **tick_mode** = `0`
- `void set_tick_mode(value: TimerInfo.TimerTickMode)`
- `TimerInfo.TimerTickMode get_tick_mode()`

Whether the timer counts down or up. A stopwatch counts up and ends at `wait_time`. If `timer_info` is set, its value is used.

### timer_info
`TimerInfo` **timer_info**
- `void set_timer_info(value: TimerInfo)`
- `TimerInfo get_timer_info()`

A [TimerInfo](Class-TimerInfo) that describes the timer. If set, its values replace `wait_time`, `one_shot`, `tick_mode`, `ignore_time_scale` and `process_callback`, which become read-only in the inspector, and add ticks, alerts and a time scale. [`TimerInfo.process_mode`](Class-TimerInfo#process_mode) is ignored: the timer follows [`Node.process_mode`](https://docs.godotengine.org/en/latest/classes/class_node.html#class-node-property-process-mode).

## Method Descriptions

### add_time
`void` **add_time**(time_sec: `float`)

Adds `time_sec` to the shown time (time left for a countdown, elapsed time for a stopwatch). Use a negative value to remove time.

### get_time_text
`String` **get_time_text**(format: `String` = `"{mm}:{ss}"`) const

Returns `current_time` formatted with [`TimerServer.format_time()`](Class-TimerServer#format_time). A countdown is rounded up to the smallest unit in `format`.

### get_timer_rid
`RID` **get_timer_rid**() const

Returns the [RID](https://docs.godotengine.org/en/stable/classes/class_rid.html) of the timer in [TimerServer](Class-TimerServer). It is invalid until the node entered the scene tree for the first time, and always invalid while `ProjectSettings.application/run/timer_nodes_use_timer_server` is off.

### pause
`void` **pause**()

Pauses the timer. Same as setting `paused` to `true`. Emits `pause_changed`.

### restart
`void` **restart**()

Resumes the timer if it is paused and starts it from the beginning.

### resume
`void` **resume**()

Resumes the timer if it is paused. Same as setting `paused` to `false`. Emits `pause_changed`.
