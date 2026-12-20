# TimerInstance

> [!IMPORTANT]
> **CREATED IN:** [0.2.2](Whats-New-0.2.2)<br>
> **LAST UPDATED IN:** [0.2.2](Whats-New-0.2.2)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#379](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/379)

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A timer created in code, without a scene.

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
&emsp;4.6\. [timeout()](#timeout)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [current_time](#current_time)<br>
&emsp;5.2\. [paused](#paused)<br>
&emsp;5.3\. [timer_info](#timer_info)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [add_time](#add_time)<br>
&emsp;6.2\. [get_elapsed_time](#get_elapsed_time)<br>
&emsp;6.3\. [get_rid](#get_rid)<br>
&emsp;6.4\. [get_time_left](#get_time_left)<br>
&emsp;6.5\. [get_time_text](#get_time_text)<br>
&emsp;6.6\. [is_running](#is_running)<br>
&emsp;6.7\. [is_stopped](#is_stopped)<br>
&emsp;6.8\. [pause](#pause)<br>
&emsp;6.9\. [restart](#restart)<br>
&emsp;6.10\. [resume](#resume)<br>
&emsp;6.11\. [start](#start)<br>
&emsp;6.12\. [stop](#stop)<br>
7\. [Example](#example)<br>
8\. [Guides](#guides)
<!-- /toc -->

## Description

A `TimerInstance` is a timer of [TimeServer](Class-TimeServer) that is created in code with [`TimeServer.create_timer()`](Class-TimeServer#create_timer). It has the same methods and signals as the [Timer](Class-Timer) node, but needs no node in the scene tree. It is stopped until `start()` is called.

A running instance is kept alive by [TimeServer](Class-TimeServer), so you do not have to store a reference to it. Its timer is freed when the instance is freed.

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.2.2 | `float` | [current_time](#current_time) |  |
| 0.2.2 | `bool` | [paused](#paused) |  |
| 0.2.2 | `TimerInfo` | [timer_info](#timer_info) |  |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.2.2 | `void` | [add_time](#add_time)(time_sec: `float`) |
| 0.2.2 | `float` | [get_elapsed_time](#get_elapsed_time)() const |
| 0.2.2 | `RID` | [get_rid](#get_rid)() const |
| 0.2.2 | `float` | [get_time_left](#get_time_left)() const |
| 0.2.2 | `String` | [get_time_text](#get_time_text)(format: `String` = `"{mm}:{ss}"`) const |
| 0.2.2 | `bool` | [is_running](#is_running)() const |
| 0.2.2 | `bool` | [is_stopped](#is_stopped)() const |
| 0.2.2 | `void` | [pause](#pause)() |
| 0.2.2 | `void` | [restart](#restart)() |
| 0.2.2 | `void` | [resume](#resume)() |
| 0.2.2 | `void` | [start](#start)() |
| 0.2.2 | `void` | [stop](#stop)() |

## Signals

### alert_reached(time: `float`)

Emitted when a time from [`TimerInfo.alerts`](Class-TimerInfo#alerts) is reached. `time` is the alert in shown time.

### pause_changed(paused: `bool`)

Emitted when the timer is paused or resumed.

### started()

Emitted when the timer is started.

### stopped()

Emitted when the timer is stopped.

### ticked(time: `float`)

Emitted every [`TimerInfo.tick_interval`](Class-TimerInfo#tick_interval). `time` is the shown time.

### timeout()

Emitted when the timer reaches its end.

## Property Descriptions

### current_time
`float` **current_time**
- `void set_current_time(value: float)`
- `float get_current_time()`

The shown time: the time left for a countdown (always `0` while stopped), the elapsed time for a stopwatch.

### paused
`bool` **paused**
- `void set_paused(value: bool)`
- `bool is_paused()`

If `true`, the timer is paused. A paused timer does not advance until this is set back to `false`.

### timer_info
`TimerInfo` **timer_info**
- `void set_timer_info(value: TimerInfo)`
- `TimerInfo get_timer_info()`

The [TimerInfo](Class-TimerInfo) that describes this timer. Changes to the resource apply live.

## Method Descriptions

### add_time
`void` **add_time**(time_sec: `float`)

Adds `time_sec` to the shown time (time left for a countdown, elapsed time for a stopwatch). Use a negative value to remove time.

### get_elapsed_time
`float` **get_elapsed_time**() const

Returns the time that has passed since the timer was started, in seconds.

### get_rid
`RID` **get_rid**() const

Returns the [RID](https://docs.godotengine.org/en/stable/classes/class_rid.html) of the timer in [TimeServer](Class-TimeServer).

### get_time_left
`float` **get_time_left**() const

Returns the time until the timer ends, in seconds. This is `0.0` if the timer is stopped or a stopwatch without [`TimerInfo.total_time`](Class-TimerInfo#total_time).

### get_time_text
`String` **get_time_text**(format: `String` = `"{mm}:{ss}"`) const

Returns `current_time` formatted with [`TimeServer.format_time()`](Class-TimeServer#format_time). A countdown is rounded up to the smallest unit in `format`.

### is_running
`bool` **is_running**() const

Returns `true` if the timer was started and has not ended or been stopped. A paused timer is still running.

### is_stopped
`bool` **is_stopped**() const

Returns `true` if the timer is stopped or has not started.

### pause
`void` **pause**()

Pauses the timer. Emits `pause_changed`.

### restart
`void` **restart**()

Resumes the timer if it is paused and starts it from the beginning.

### resume
`void` **resume**()

Resumes the timer if it is paused. Emits `pause_changed`.

### start
`void` **start**()

Starts the timer from the beginning, or resets it if it was started already. Emits `started`. This does not resume a paused timer; see `resume()`. While running, the instance is kept alive by [TimeServer](Class-TimeServer); one that never ends (looping, or a stopwatch without [`TimerInfo.total_time`](Class-TimerInfo#total_time)) must be stopped to be freed.

### stop
`void` **stop**()

Stops the timer. Emits `stopped`, but not `timeout`.

## Example

**GDScript**
```gdscript
var info = TimerInfo.new()
info.total_time = 2.5
var timer = TimeServer.create_timer(info)
timer.start()
await timer.timeout
print("Done")
```

**C#**
```csharp
var info = new TimerInfo();
info.TotalTime = 2.5;
TimerInstance timer = TimeServer.CreateTimer(info);
timer.Start();
await ToSignal(timer, TimerInstance.SignalName.Timeout);
GD.Print("Done");
```

## Guides

- No guide yet.
