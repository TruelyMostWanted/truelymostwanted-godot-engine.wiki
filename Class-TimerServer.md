# TimerServer

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Owns every timer: [Timer](Class-Timer) nodes and [TimerInstance](Class-TimerInstance)s.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Signals](#signals)<br>
&emsp;3.1\. [timer_registered(timer: `RID`)](#timer_registeredtimer-rid)<br>
&emsp;3.2\. [timer_unregistered(timer: `RID`)](#timer_unregisteredtimer-rid)<br>
4\. [Enumerations](#enumerations)<br>
&emsp;4.1\. [enum TimerEvent](#enum-timerevent)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [create_timer](#create_timer)<br>
&emsp;5.2\. [format_time](#format_time)<br>
&emsp;5.3\. [free_rid](#free_rid)<br>
&emsp;5.4\. [get_timer](#get_timer)<br>
&emsp;5.5\. [get_timer_count](#get_timer_count)<br>
&emsp;5.6\. [get_timers](#get_timers)<br>
&emsp;5.7\. [pause_all](#pause_all)<br>
&emsp;5.8\. [resume_all](#resume_all)<br>
&emsp;5.9\. [stop_all](#stop_all)<br>
&emsp;5.10\. [timer_add_time](#timer_add_time)<br>
&emsp;5.11\. [timer_create](#timer_create)<br>
&emsp;5.12\. [timer_get_current_time](#timer_get_current_time)<br>
&emsp;5.13\. [timer_get_elapsed_time](#timer_get_elapsed_time)<br>
&emsp;5.14\. [timer_get_name](#timer_get_name)<br>
&emsp;5.15\. [timer_get_object](#timer_get_object)<br>
&emsp;5.16\. [timer_get_tick_mode](#timer_get_tick_mode)<br>
&emsp;5.17\. [timer_get_time_left](#timer_get_time_left)<br>
&emsp;5.18\. [timer_get_total_time](#timer_get_total_time)<br>
&emsp;5.19\. [timer_is_loop](#timer_is_loop)<br>
&emsp;5.20\. [timer_is_paused](#timer_is_paused)<br>
&emsp;5.21\. [timer_is_running](#timer_is_running)<br>
&emsp;5.22\. [timer_is_valid](#timer_is_valid)<br>
&emsp;5.23\. [timer_set_alerts](#timer_set_alerts)<br>
&emsp;5.24\. [timer_set_callback](#timer_set_callback)<br>
&emsp;5.25\. [timer_set_current_time](#timer_set_current_time)<br>
&emsp;5.26\. [timer_set_ignore_time_scale](#timer_set_ignore_time_scale)<br>
&emsp;5.27\. [timer_set_info](#timer_set_info)<br>
&emsp;5.28\. [timer_set_loop](#timer_set_loop)<br>
&emsp;5.29\. [timer_set_name](#timer_set_name)<br>
&emsp;5.30\. [timer_set_object](#timer_set_object)<br>
&emsp;5.31\. [timer_set_paused](#timer_set_paused)<br>
&emsp;5.32\. [timer_set_process_always](#timer_set_process_always)<br>
&emsp;5.33\. [timer_set_process_in_physics](#timer_set_process_in_physics)<br>
&emsp;5.34\. [timer_set_suspended](#timer_set_suspended)<br>
&emsp;5.35\. [timer_set_tick_interval](#timer_set_tick_interval)<br>
&emsp;5.36\. [timer_set_tick_mode](#timer_set_tick_mode)<br>
&emsp;5.37\. [timer_set_time_scale](#timer_set_time_scale)<br>
&emsp;5.38\. [timer_set_total_time](#timer_set_total_time)<br>
&emsp;5.39\. [timer_start](#timer_start)<br>
&emsp;5.40\. [timer_stop](#timer_stop)
<!-- /toc -->

## Description

`TimerServer` owns the timers of the project: [TimerInstance](Class-TimerInstance)s, and [Timer](Class-Timer) nodes while `ProjectSettings.application/run/timer_nodes_use_timer_server` is on (off by default: then [Timer](Class-Timer) nodes run on Godot's own code path and are not timers of this server). Each timer is identified by an [RID](https://docs.godotengine.org/en/stable/classes/class_rid.html). The server is ticked once per process and per physics frame by the [SceneTree](Class-SceneTree) after all `_process` callbacks, so a timer fires at the same point as a [SceneTreeTimer](https://docs.godotengine.org/en/stable/classes/class_scenetreetimer.html). A timer started while the [SceneTree](Class-SceneTree) processes nodes does not count that frame's delta, as a [Timer](Class-Timer) node in Godot. Timers that end in the same frame fire in the order they were scheduled.

The server does not count down every timer each frame. It keeps eight clocks (idle or physics, pausable or always, scaled or unscaled), and a running timer stores only where it started on its clock. Each clock has one heap of event times (end, next tick, next alert). Per frame and clock the server compares the top of the heap with the clock, so a frame without events costs O(1) per clock regardless of how many timers run, and an event costs O(log N).

A timer is either a countdown or a stopwatch (see `TimerInfo.TimerTickMode`). The shown time is the time left for a countdown and the elapsed time for a stopwatch. Ticks and alerts are given in shown time.

Events reach the owner of a timer through one [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html) (see `timer_set_callback()`), which receives the `TimerEvent` and the shown time. [Timer](Class-Timer) and [TimerInstance](Class-TimerInstance) turn the events into signals. If the owner set with `timer_set_object()` is a [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html), the server keeps it alive while the timer is running.

**Note:** The server and its timers must only be changed from the main thread; changes from other threads fail with an error. [Timer](Class-Timer) nodes defer such calls to the main thread themselves.

**GDScript**
```gdscript
func _on_pause_menu_opened():
	TimerServer.pause_all()

func _on_pause_menu_closed():
	TimerServer.resume_all()

func start_cooldown():
	var info = TimerInfo.new()
	info.total_time = 90.0
	info.alerts = PackedFloat64Array([10.0])
	var timer = TimerServer.create_timer(info)
	timer.start()
	await timer.timeout
	print(TimerServer.format_time(90.0)) # Prints "01:30".
```

**C#**
```csharp
private void OnPauseMenuOpened()
{
	TimerServer.PauseAll();
}

private void OnPauseMenuClosed()
{
	TimerServer.ResumeAll();
}

private async void StartCooldown()
{
	var info = new TimerInfo();
	info.TotalTime = 90.0;
	info.Alerts = new double[] { 10.0 };
	TimerInstance timer = TimerServer.CreateTimer(info);
	timer.Start();
	await ToSignal(timer, TimerInstance.SignalName.Timeout);
	GD.Print(TimerServer.FormatTime(90.0)); // Prints "01:30".
}
```

## Methods

| Return | Signature |
|---|---|
| `TimerInstance` | [create_timer](#create_timer)(info: `TimerInfo` = `null`) |
| `String` | [format_time](#format_time)(seconds: `float`, format: `String` = `"{mm}:{ss}"`, round_up: `bool` = `false`) static |
| `void` | [free_rid](#free_rid)(timer: `RID`) |
| `RID` | [get_timer](#get_timer)(name: `StringName`) const |
| `int` | [get_timer_count](#get_timer_count)() const |
| `RID[]` | [get_timers](#get_timers)() const |
| `void` | [pause_all](#pause_all)() |
| `void` | [resume_all](#resume_all)() |
| `void` | [stop_all](#stop_all)() |
| `void` | [timer_add_time](#timer_add_time)(timer: `RID`, time_sec: `float`) |
| `RID` | [timer_create](#timer_create)() |
| `float` | [timer_get_current_time](#timer_get_current_time)(timer: `RID`) const |
| `float` | [timer_get_elapsed_time](#timer_get_elapsed_time)(timer: `RID`) const |
| `StringName` | [timer_get_name](#timer_get_name)(timer: `RID`) const |
| `Object` | [timer_get_object](#timer_get_object)(timer: `RID`) const |
| `TimerInfo.TimerTickMode` | [timer_get_tick_mode](#timer_get_tick_mode)(timer: `RID`) const |
| `float` | [timer_get_time_left](#timer_get_time_left)(timer: `RID`) const |
| `float` | [timer_get_total_time](#timer_get_total_time)(timer: `RID`) const |
| `bool` | [timer_is_loop](#timer_is_loop)(timer: `RID`) const |
| `bool` | [timer_is_paused](#timer_is_paused)(timer: `RID`) const |
| `bool` | [timer_is_running](#timer_is_running)(timer: `RID`) const |
| `bool` | [timer_is_valid](#timer_is_valid)(timer: `RID`) const |
| `void` | [timer_set_alerts](#timer_set_alerts)(timer: `RID`, alerts: `PackedFloat64Array`) |
| `void` | [timer_set_callback](#timer_set_callback)(timer: `RID`, callback: `Callable`) |
| `void` | [timer_set_current_time](#timer_set_current_time)(timer: `RID`, time_sec: `float`) |
| `void` | [timer_set_ignore_time_scale](#timer_set_ignore_time_scale)(timer: `RID`, ignore: `bool`) |
| `void` | [timer_set_info](#timer_set_info)(timer: `RID`, info: `TimerInfo`, include_clock: `bool` = `true`) |
| `void` | [timer_set_loop](#timer_set_loop)(timer: `RID`, enable: `bool`) |
| `void` | [timer_set_name](#timer_set_name)(timer: `RID`, name: `StringName`) |
| `void` | [timer_set_object](#timer_set_object)(timer: `RID`, object: `Object`) |
| `void` | [timer_set_paused](#timer_set_paused)(timer: `RID`, paused: `bool`) |
| `void` | [timer_set_process_always](#timer_set_process_always)(timer: `RID`, enable: `bool`) |
| `void` | [timer_set_process_in_physics](#timer_set_process_in_physics)(timer: `RID`, enable: `bool`) |
| `void` | [timer_set_suspended](#timer_set_suspended)(timer: `RID`, suspended: `bool`) |
| `void` | [timer_set_tick_interval](#timer_set_tick_interval)(timer: `RID`, interval_sec: `float`) |
| `void` | [timer_set_tick_mode](#timer_set_tick_mode)(timer: `RID`, mode: `TimerInfo.TimerTickMode`) |
| `void` | [timer_set_time_scale](#timer_set_time_scale)(timer: `RID`, scale: `float`) |
| `void` | [timer_set_total_time](#timer_set_total_time)(timer: `RID`, time_sec: `float`) |
| `void` | [timer_start](#timer_start)(timer: `RID`) |
| `void` | [timer_stop](#timer_stop)(timer: `RID`) |

## Signals

### timer_registered(timer: `RID`)

Emitted when a timer is created.

### timer_unregistered(timer: `RID`)

Emitted when a timer is freed.

## Enumerations

### enum TimerEvent

| Constant | Value | Description |
|---|---|---|
| `TIMER_EVENT_STARTED` | 0 | The timer was started. The shown time is the one at the start. |
| `TIMER_EVENT_STOPPED` | 1 | The timer was stopped. |
| `TIMER_EVENT_PAUSED` | 2 | The timer was paused. |
| `TIMER_EVENT_RESUMED` | 3 | The timer was resumed. |
| `TIMER_EVENT_TICKED` | 4 | A tick interval has passed. The shown time is passed along. |
| `TIMER_EVENT_ALERT_REACHED` | 5 | An alert time was reached. The alert time is passed along. |
| `TIMER_EVENT_TIMEOUT` | 6 | The timer reached its end. At most one timeout is emitted per timer and frame. |

## Method Descriptions

### create_timer
`TimerInstance` **create_timer**(info: `TimerInfo` = `null`)

Creates a [TimerInstance](Class-TimerInstance) from `info` and returns it. The instance is stopped; call [`TimerInstance.start()`](Class-TimerInstance#start) to run it. A running instance is kept alive by the server, so `await TimerServer.create_timer(info).timeout` works after [`TimerInstance.start()`](Class-TimerInstance#start) was called on it. A running instance that never ends (a looping countdown, or a stopwatch without [`TimerInfo.total_time`](Class-TimerInfo#total_time)) stays alive until it is stopped, also when no reference to it is left.

### format_time
`String` **format_time**(seconds: `float`, format: `String` = `"{mm}:{ss}"`, round_up: `bool` = `false`) static

Formats `seconds` with the placeholders `{h}`, `{hh}`, `{m}`, `{mm}`, `{s}`, `{ss}`, `{ds}`, `{cs}` and `{ms}` (`hh`, `mm`, `ss`, `cs` and `ms` are zero-padded; `ds`, `cs` and `ms` are tenths, hundredths and thousandths of a second). The largest unit in `format` carries the full amount, so `"{mm}:{ss}"` shows `75:03` for 4503 seconds. If `round_up` is `true`, the value is rounded up to the smallest unit in the format, as a countdown display expects.

### free_rid
`void` **free_rid**(timer: `RID`)

Frees `timer`. Emits `timer_unregistered`. [Timer](Class-Timer) nodes and [TimerInstance](Class-TimerInstance)s free their timers themselves.

### get_timer
`RID` **get_timer**(name: `StringName`) const

Returns the first timer with the name `name`, or an invalid [RID](https://docs.godotengine.org/en/stable/classes/class_rid.html) if there is none. [Timer](Class-Timer) nodes use their node name unless [`TimerInfo.timer_name`](Class-TimerInfo#timer_name) is set.

### get_timer_count
`int` **get_timer_count**() const

Returns the number of timers.

### get_timers
`RID[]` **get_timers**() const

Returns the [RID](https://docs.godotengine.org/en/stable/classes/class_rid.html)s of all timers, including those of [Timer](Class-Timer) nodes (also internal and editor ones) and [TimerInstance](Class-TimerInstance)s.

### pause_all
`void` **pause_all**()

Pauses every running timer. The timers emit their `pause_changed` signal and report `timer_is_paused()` as `true`. Timers that are not running are not paused. Engine-owned timers (internal [Timer](Class-Timer) nodes such as those of GUI controls, and the editor's own [Timer](Class-Timer) nodes) are skipped; the timeout timer of [HTTPRequest](Class-HTTPRequest) is a regular child and is paused too. See also `resume_all()`.

### resume_all
`void` **resume_all**()

Resumes every paused timer, except engine-owned ones (see `pause_all()`).

### stop_all
`void` **stop_all**()

Stops every timer, as if `timer_stop()` was called on each of them, except engine-owned ones (see `pause_all()`). The timers emit their `stopped` signal.

### timer_add_time
`void` **timer_add_time**(timer: `RID`, time_sec: `float`)

Adds `time_sec` to the shown time of `timer` (time left for a countdown, elapsed time for a stopwatch). Use a negative value to remove time.

### timer_create
`RID` **timer_create**()

Creates a stopped timer and returns its [RID](https://docs.godotengine.org/en/stable/classes/class_rid.html). Emits `timer_registered`. Free it with `free_rid()`.

### timer_get_current_time
`float` **timer_get_current_time**(timer: `RID`) const

Returns the shown time of `timer`: the time left for a countdown (always `0.0` while stopped), the elapsed time for a stopwatch.

### timer_get_elapsed_time
`float` **timer_get_elapsed_time**(timer: `RID`) const

Returns the time that has passed since `timer` was started, in seconds, scaled by its time scale.

### timer_get_name
`StringName` **timer_get_name**(timer: `RID`) const

Returns the name of `timer`.

### timer_get_object
`Object` **timer_get_object**(timer: `RID`) const

Returns the object set with `timer_set_object()`, or `null` if there is none or it was freed.

### timer_get_tick_mode
`TimerInfo.TimerTickMode` **timer_get_tick_mode**(timer: `RID`) const

Returns the tick mode of `timer`.

### timer_get_time_left
`float` **timer_get_time_left**(timer: `RID`) const

Returns the time until `timer` ends, in seconds. This is `0.0` if the timer is stopped or a stopwatch without a total time.

### timer_get_total_time
`float` **timer_get_total_time**(timer: `RID`) const

Returns the total time of `timer`.

### timer_is_loop
`bool` **timer_is_loop**(timer: `RID`) const

Returns `true` if `timer` restarts after it ended.

### timer_is_paused
`bool` **timer_is_paused**(timer: `RID`) const

Returns `true` if `timer` is paused.

### timer_is_running
`bool` **timer_is_running**(timer: `RID`) const

Returns `true` if `timer` was started and has not ended or been stopped. A paused timer is still running.

### timer_is_valid
`bool` **timer_is_valid**(timer: `RID`) const

Returns `true` if `timer` is a timer of this server.

### timer_set_alerts
`void` **timer_set_alerts**(timer: `RID`, alerts: `PackedFloat64Array`)

Sets the alerts of `timer`, in shown time: the time left for a countdown, the elapsed time for a stopwatch. Each alert emits an alert event once per run.

### timer_set_callback
`void` **timer_set_callback**(timer: `RID`, callback: `Callable`)

Sets the callable that receives the events of `timer`. It is called with the event (`TimerEvent`) and the shown time as arguments, only when something happens. Per frame and timer the order is alerts, tick, timeout.

### timer_set_current_time
`void` **timer_set_current_time**(timer: `RID`, time_sec: `float`)

Sets the shown time of `timer`. A countdown may get more time left than its total time; a stopwatch does not go below zero.

### timer_set_ignore_time_scale
`void` **timer_set_ignore_time_scale**(timer: `RID`, ignore: `bool`)

If `ignore` is `true`, `timer` ignores [`Engine.time_scale`](https://docs.godotengine.org/en/latest/classes/class_engine.html#class-engine-property-time-scale).

### timer_set_info
`void` **timer_set_info**(timer: `RID`, info: `TimerInfo`, include_clock: `bool` = `true`)

Applies all values of `info` to `timer`. If `include_clock` is `false`, [`TimerInfo.process_mode`](Class-TimerInfo#process_mode) is not applied; [Timer](Class-Timer) nodes use this because they follow [`Node.process_mode`](https://docs.godotengine.org/en/latest/classes/class_node.html#class-node-property-process-mode).

### timer_set_loop
`void` **timer_set_loop**(timer: `RID`, enable: `bool`)

If `enable` is `true`, `timer` restarts when it ends, carrying over the remainder of the frame.

### timer_set_name
`void` **timer_set_name**(timer: `RID`, name: `StringName`)

Sets the name of `timer`, used by `get_timer()`.

### timer_set_object
`void` **timer_set_object**(timer: `RID`, object: `Object`)

Sets the object that owns `timer`. If it is a [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html), the server keeps it alive while the timer is running.

### timer_set_paused
`void` **timer_set_paused**(timer: `RID`, paused: `bool`)

Pauses or resumes `timer` and emits the matching event.

### timer_set_process_always
`void` **timer_set_process_always**(timer: `RID`, enable: `bool`)

If `enable` is `true`, `timer` keeps running while the [SceneTree](Class-SceneTree) is paused.

### timer_set_process_in_physics
`void` **timer_set_process_in_physics**(timer: `RID`, enable: `bool`)

If `enable` is `true`, `timer` is updated every physics frame instead of every process frame.

### timer_set_suspended
`void` **timer_set_suspended**(timer: `RID`, suspended: `bool`)

Suspends or unsuspends `timer` without changing its paused state. [Timer](Class-Timer) nodes use this while they cannot process (outside the tree, [`Node.process_mode`](https://docs.godotengine.org/en/latest/classes/class_node.html#class-node-property-process-mode), tree pause).

### timer_set_tick_interval
`void` **timer_set_tick_interval**(timer: `RID`, interval_sec: `float`)

Sets the interval of the tick events of `timer`. `0` disables ticks.

### timer_set_tick_mode
`void` **timer_set_tick_mode**(timer: `RID`, mode: `TimerInfo.TimerTickMode`)

Sets the tick mode of `timer`.

### timer_set_time_scale
`void` **timer_set_time_scale**(timer: `RID`, scale: `float`)

Sets the speed of `timer` relative to its clock. `2.0` runs twice as fast.

### timer_set_total_time
`void` **timer_set_total_time**(timer: `RID`, time_sec: `float`)

Sets the total time of `timer`, in seconds. For a stopwatch, `0` means it has no end.

### timer_start
`void` **timer_start**(timer: `RID`)

Starts `timer` from the beginning and emits the started event.

### timer_stop
`void` **timer_stop**(timer: `RID`)

Stops `timer` and emits the stopped event. This does not emit a timeout.
