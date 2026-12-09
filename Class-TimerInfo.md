# TimerInfo

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A shareable description of a timer.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Enumerations](#enumerations)<br>
&emsp;3.1\. [enum TimerTickMode](#enum-timertickmode)<br>
&emsp;3.2\. [enum TimerProcessMode](#enum-timerprocessmode)<br>
&emsp;3.3\. [enum TimerProcessCallback](#enum-timerprocesscallback)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [alerts](#alerts)<br>
&emsp;4.2\. [description](#description-1)<br>
&emsp;4.3\. [ignore_time_scale](#ignore_time_scale)<br>
&emsp;4.4\. [loop](#loop)<br>
&emsp;4.5\. [process_callback](#process_callback)<br>
&emsp;4.6\. [process_mode](#process_mode)<br>
&emsp;4.7\. [tick_interval](#tick_interval)<br>
&emsp;4.8\. [tick_mode](#tick_mode)<br>
&emsp;4.9\. [time_scale](#time_scale)<br>
&emsp;4.10\. [timer_name](#timer_name)<br>
&emsp;4.11\. [total_time](#total_time)
<!-- /toc -->

## Description

`TimerInfo` describes a timer: countdown or stopwatch, length, looping, tick interval, alerts and clock. Assign it to [`Timer.timer_info`](Class-Timer#timer_info) or pass it to [`TimerServer.create_timer()`](Class-TimerServer#create_timer). It holds no running state; that lives in [TimerServer](Class-TimerServer). Changes to the resource apply live to the timers that use it.

The shown time is the time left for a countdown and the elapsed time for a stopwatch. `alerts` and the time passed with [`Timer.ticked`](Class-Timer#tickedtime-float) are in shown time.

**GDScript**
```gdscript
var info = TimerInfo.new()
info.tick_mode = TimerInfo.TICK_MODE_STOPWATCH
info.tick_interval = 1.0
info.alerts = PackedFloat64Array([30.0, 60.0])
var timer = TimerServer.create_timer(info)
timer.start()
```

**C#**
```csharp
var info = new TimerInfo();
info.TickMode = TimerInfo.TimerTickMode.Stopwatch;
info.TickInterval = 1.0;
info.Alerts = new double[] { 30.0, 60.0 };
TimerInstance timer = TimerServer.CreateTimer(info);
timer.Start();
```

## Properties

| Type | Name | Default |
|---|---|---|
| `PackedFloat64Array` | [alerts](#alerts) | `PackedFloat64Array()` |
| `String` | [description](#description) | `""` |
| `bool` | [ignore_time_scale](#ignore_time_scale) | `false` |
| `bool` | [loop](#loop) | `false` |
| `TimerProcessCallback` | [process_callback](#process_callback) | `0` |
| `TimerProcessMode` | [process_mode](#process_mode) | `0` |
| `float` | [tick_interval](#tick_interval) | `0.0` |
| `TimerTickMode` | [tick_mode](#tick_mode) | `0` |
| `float` | [time_scale](#time_scale) | `1.0` |
| `StringName` | [timer_name](#timer_name) | `&""` |
| `float` | [total_time](#total_time) | `1.0` |

## Enumerations

### enum TimerTickMode

| Constant | Value | Description |
|---|---|---|
| `TICK_MODE_COUNTDOWN` | 0 | The timer counts down from `total_time` to `0`. The shown time is the time left. |
| `TICK_MODE_STOPWATCH` | 1 | The timer counts up from `0`. The shown time is the elapsed time. If `total_time` is greater than `0`, the timer ends there. |

### enum TimerProcessMode

| Constant | Value | Description |
|---|---|---|
| `PROCESS_MODE_PAUSABLE` | 0 | The timer stops while the [SceneTree](Class-SceneTree) is paused. |
| `PROCESS_MODE_ALWAYS` | 1 | The timer keeps running while the [SceneTree](Class-SceneTree) is paused. |

### enum TimerProcessCallback

| Constant | Value | Description |
|---|---|---|
| `PROCESS_CALLBACK_IDLE` | 0 | Update the timer every process (rendered) frame. |
| `PROCESS_CALLBACK_PHYSICS` | 1 | Update the timer every physics process frame. |

## Property Descriptions

### alerts
`PackedFloat64Array` **alerts** = `PackedFloat64Array()`
- `void set_alerts(value: PackedFloat64Array)`
- `PackedFloat64Array get_alerts()`

Times at which [`Timer.alert_reached`](Class-Timer#alert_reachedtime-float) is emitted, once per run. The times are in shown time: the time left for a countdown (for example `10.0` for "10 seconds left"), the elapsed time for a stopwatch.

### description
`String` **description** = `""`
- `void set_description(value: String)`
- `String get_description()`

A free text describing the timer. It is not used by the engine.

### ignore_time_scale
`bool` **ignore_time_scale** = `false`
- `void set_ignore_time_scale(value: bool)`
- `bool is_ignoring_time_scale()`

If `true`, the timer ignores [`Engine.time_scale`](https://docs.godotengine.org/en/latest/classes/class_engine.html#class-engine-property-time-scale) and updates with the real elapsed time.

### loop
`bool` **loop** = `false`
- `void set_loop(value: bool)`
- `bool is_loop()`

If `true`, the timer restarts when it reaches `total_time`. The remainder of the frame carries over. On a [Timer](Class-Timer) node this is the opposite of [`Timer.one_shot`](https://docs.godotengine.org/en/latest/classes/class_timer.html#class-timer-property-one-shot).

### process_callback
`TimerProcessCallback` **process_callback** = `0`
- `void set_process_callback(value: TimerProcessCallback)`
- `TimerProcessCallback get_process_callback()`

Specifies when the timer is updated during the main loop.

### process_mode
`TimerProcessMode` **process_mode** = `0`
- `void set_process_mode(value: TimerProcessMode)`
- `TimerProcessMode get_process_mode()`

Specifies whether the timer keeps running while the [SceneTree](Class-SceneTree) is paused.

**Note:** This is ignored by [Timer](Class-Timer) nodes, which follow [`Node.process_mode`](https://docs.godotengine.org/en/latest/classes/class_node.html#class-node-property-process-mode).

### tick_interval
`float` **tick_interval** = `0.0`
- `void set_tick_interval(value: float)`
- `float get_tick_interval()`

The interval in seconds between [`Timer.ticked`](Class-Timer#tickedtime-float) signals. `0` disables ticks.

### tick_mode
`TimerTickMode` **tick_mode** = `0`
- `void set_tick_mode(value: TimerTickMode)`
- `TimerTickMode get_tick_mode()`

Whether the timer counts down or up.

### time_scale
`float` **time_scale** = `1.0`
- `void set_time_scale(value: float)`
- `float get_time_scale()`

The speed of this timer relative to its clock. `2.0` runs twice as fast, `0.0` freezes it.

### timer_name
`StringName` **timer_name** = `&""`
- `void set_timer_name(value: StringName)`
- `StringName get_timer_name()`

The name of the timer, used by [`TimerServer.get_timer()`](Class-TimerServer#get_timer). If empty, a [Timer](Class-Timer) node uses its node name.

### total_time
`float` **total_time** = `1.0`
- `void set_total_time(value: float)`
- `float get_total_time()`

The time in seconds the timer takes to end. For a stopwatch, `0` means it has no end. On a [Timer](Class-Timer) node a value greater than `0` replaces [`Timer.wait_time`](https://docs.godotengine.org/en/latest/classes/class_timer.html#class-timer-property-wait-time).
