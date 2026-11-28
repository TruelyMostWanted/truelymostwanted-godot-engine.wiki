# Timers

Count down, count up, tick and alert without writing a countdown yourself. `TimerServer` is a singleton that owns timers by RID and does no work per timer and frame while nothing happens. The `Timer` node you know keeps working exactly as in Godot and gains new members; with the project setting `application/run/timer_nodes_use_timer_server` it runs on `TimerServer` too. A `TimerInfo` resource describes a timer once and can be shared; `TimerInstance` gives the same timer in code, without a scene.

To follow along, open the folder `timers/` of the [test project](https://github.com/TruelyMostWanted/godot-custom-build-project/tree/main/godot-project/timers): `scenes/example_gd.tscn` (and `example_cs.tscn`) runs the snippets of this page in order.

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Quick start with a Timer node](#quick-start-with-a-timer-node)<br>
3\. [Countdown and stopwatch](#countdown-and-stopwatch)<br>
4\. [Describe a timer with TimerInfo](#describe-a-timer-with-timerinfo)<br>
5\. [Pause and resume](#pause-and-resume)<br>
6\. [Ticks and alerts](#ticks-and-alerts)<br>
7\. [Show the time as text](#show-the-time-as-text)<br>
8\. [Code timers](#code-timers)<br>
9\. [Use the RID API from GDExtension](#use-the-rid-api-from-gdextension)<br>
10\. [Pause menu: pause, resume and stop all](#pause-menu-pause-resume-and-stop-all)<br>
11\. [Clocks](#clocks)<br>
12\. [Timer nodes: Godot's path or TimerServer](#timer-nodes-godots-path-or-timerserver)<br>
13\. [Further](#further)<br>
14\. [Measurements](#measurements)
<!-- /toc -->

## How it works

Every timer is an RID in `TimerServer`. A timer does not count down each frame. Instead it stores where it started on its clock, and the server keeps one min-heap per clock with the time of each running timer's next event (end, next tick, next alert). Per frame and clock, the server compares the top of the heap with the clock, so a frame in which nothing fires costs O(1) per clock, however many timers run. Only an event costs O(log N). The time you read (`time_left`, `current_time`) is computed when you ask.

`TimerInstance` objects, and `Timer` nodes while `application/run/timer_nodes_use_timer_server` is on, hold an RID and turn the server's events into signals. The server runs on the main thread, from the same place as `SceneTreeTimer`s, after all `_process` callbacks of the frame. A timer started while the tree processes nodes does not count that frame's delta, and timers that end in the same frame fire in the order they were started.

## Quick start with a Timer node

Nothing changes for existing scenes and scripts: `wait_time`, `one_shot`, `autostart`, `paused`, `time_left`, `process_callback`, `ignore_time_scale`, `start()`, `stop()`, `is_stopped()` and `timeout` work as before. By default the node even runs on Godot's own code path; see [Timer nodes: Godot's path or TimerServer](#timer-nodes-godots-path-or-timerserver) for what the setting changes.

**GDScript**
```gdscript
var timer := Timer.new()
timer.wait_time = 3.0
timer.one_shot = true
timer.timeout.connect(_on_timeout)
add_child(timer)
timer.start()

func _on_timeout() -> void:
	print("Three seconds passed.")
```

**C#**
```csharp
var timer = new Timer { WaitTime = 3.0, OneShot = true };
timer.Timeout += OnTimeout;
AddChild(timer);
timer.Start();

private void OnTimeout() => GD.Print("Three seconds passed.");
```

**C++ (GDExtension)**
```cpp
Timer *timer = memnew(Timer);
timer->set_wait_time(3.0);
timer->set_one_shot(true);
timer->connect("timeout", callable_mp(this, &MyNode::_on_timeout));
add_child(timer);
timer->start();
```

New on the node: the signals `started`, `stopped`, `pause_changed(paused)`, `ticked(time)` and `alert_reached(time)`, the methods `pause()`, `resume()`, `restart()`, `add_time()` and `get_time_text()`, and the properties `timer_info`, `tick_mode` and `current_time`.

## Countdown and stopwatch

`tick_mode` sets what `current_time` shows. A countdown (`TICK_MODE_COUNTDOWN`, the default) shows the time left and ends at 0. A stopwatch (`TICK_MODE_STOPWATCH`) shows the time passed. With `wait_time` (or `TimerInfo.total_time`) above 0 a stopwatch ends there, and with 0 it never ends.

**GDScript**
```gdscript
var clock := Timer.new()
clock.tick_mode = TimerInfo.TICK_MODE_STOPWATCH
clock.wait_time = 0.0 # Counts up without an end.
add_child(clock)
clock.start()
await get_tree().create_timer(2.5).timeout
print(clock.current_time) # About 2.5
```

**C#**
```csharp
var clock = new Timer { TickMode = TimerInfo.TimerTickMode.Stopwatch, WaitTime = 0.0 };
AddChild(clock);
clock.Start();
await ToSignal(GetTree().CreateTimer(2.5), SceneTreeTimer.SignalName.Timeout);
GD.Print(clock.CurrentTime); // About 2.5
```

**C++ (GDExtension)**
```cpp
Timer *clock = memnew(Timer);
clock->set_tick_mode(TimerInfo::TICK_MODE_STOPWATCH);
clock->set_wait_time(0.0);
add_child(clock);
clock->start();
double passed = clock->get_current_time();
```

`current_time` can be set, and `add_time()` adds to the shown time (a countdown gets more time left, a stopwatch counts further). `restart()` unpauses and starts again from the beginning. With `loop` (`one_shot` off on a node) the timer starts over at its end and keeps the remainder, like Godot's `Timer`.

## Describe a timer with TimerInfo

![A TimerInfo in the Inspector: name, countdown of 90 s, tick interval, alerts; the Clock group holds time scale and process mode](images/Timers/timer-info-inspector.png)

A `TimerInfo` holds everything that describes a timer: **Timer Name**, **Description**, **Tick Mode**, **Total Time**, **Loop**, **Tick Interval**, **Alerts** and, under **Clock**, **Time Scale**, **Ignore Time Scale**, **Process Mode** and **Process Callback**.

1. Select a `Timer` node and open **Timer Info** in the Inspector. Choose **New TimerInfo**, or load a saved `.tres`.
2. Set the values. **Total Time** replaces **Wait Time**, and **Loop** replaces **One Shot** (inverted).
3. Save the resource to share it: any number of timers can use one `.tres`.

While a `timer_info` is set, the node fields it provides (**Wait Time**, **One Shot**, **Tick Mode**, **Ignore Time Scale**, **Process Callback**) are read-only in the Inspector. **Process Mode** is ignored on nodes, because a `Timer` node follows `Node.process_mode`. Edits of the resource apply live, also to running timers, so changing `total_time` in the Inspector or in code reaches every timer that shares it.

**GDScript**
```gdscript
var info := TimerInfo.new()
info.timer_name = &"round"
info.total_time = 90.0
info.tick_interval = 1.0
info.alerts = PackedFloat64Array([30.0, 10.0])

$RoundTimer.timer_info = info
info.total_time = 120.0 # Applies to $RoundTimer at once.
```

**C#**
```csharp
var info = new TimerInfo
{
    TimerName = "round",
    TotalTime = 90.0,
    TickInterval = 1.0,
    Alerts = new double[] { 30.0, 10.0 },
};

GetNode<Timer>("RoundTimer").TimerInfo = info;
info.TotalTime = 120.0; // Applies to RoundTimer at once.
```

**C++ (GDExtension)**
```cpp
Ref<TimerInfo> info;
info.instantiate();
info->set_timer_name("round");
info->set_total_time(90.0);
info->set_tick_interval(1.0);
PackedFloat64Array alerts;
alerts.push_back(30.0);
alerts.push_back(10.0);
info->set_alerts(alerts);

Object::cast_to<Timer>(get_node<Node>("RoundTimer"))->set_timer_info(info);
info->set_total_time(120.0); // Applies to RoundTimer at once.
```

## Pause and resume

`pause()` and `resume()` (or `paused = true`) freeze and continue a timer; the time already passed is kept. `pause_changed(paused)` is emitted on every change.

A `Timer` node also stops by itself, exactly as before, while `can_process()` is false (tree pause together with `Node.process_mode`, `DISABLED`, `WHEN_PAUSED`, a suspended tree, or outside the tree). That does not change the `paused` property, so a `pause()` of your own stays separate from it.

**GDScript**
```gdscript
$RoundTimer.pause_changed.connect(func(paused): print("paused: ", paused))
$RoundTimer.pause()
$RoundTimer.resume()
```

**C#**
```csharp
var timer = GetNode<Timer>("RoundTimer");
timer.PauseChanged += paused => GD.Print("paused: ", paused);
timer.Pause();
timer.Resume();
```

**C++ (GDExtension)**
```cpp
Timer *timer = Object::cast_to<Timer>(get_node<Node>("RoundTimer"));
timer->connect("pause_changed", callable_mp(this, &MyNode::_on_pause_changed));
timer->pause();
timer->resume();
```

## Ticks and alerts

**Tick Interval** above 0 emits `ticked(time)` every interval, with the shown time: the time left for a countdown, the time passed for a stopwatch. **Alerts** are times, also in shown time, at which `alert_reached(time)` is emitted once per run: `[30.0, 10.0]` means "30 s left" and "10 s left" on a countdown, and "30 s passed" and "10 s passed" on a stopwatch.

In one frame a timer emits its alerts first, then one tick, then `timeout`. It emits at most one tick and one timeout per frame; a long frame does not flood you with signals.

**GDScript**
```gdscript
$RoundTimer.ticked.connect(func(time): $Label.text = str(ceili(time)))
$RoundTimer.alert_reached.connect(func(time): print("%d seconds left!" % time))
$RoundTimer.start()
```

**C#**
```csharp
var timer = GetNode<Timer>("RoundTimer");
timer.Ticked += time => GetNode<Label>("Label").Text = Mathf.CeilToInt(time).ToString();
timer.AlertReached += time => GD.Print($"{time} seconds left!");
timer.Start();
```

**C++ (GDExtension)**
```cpp
timer->connect("ticked", callable_mp(this, &MyNode::_on_ticked));
timer->connect("alert_reached", callable_mp(this, &MyNode::_on_alert_reached));
timer->start();
```

## Show the time as text

`get_time_text(format)` fills the placeholders below from `current_time`. The default is `{mm}:{ss}`. The static `TimerServer.format_time(seconds, format, round_up)` does the same for any number.

| Placeholder | Meaning | Example for 3723.456 s |
|---|---|---|
| `{h}` | Hours | `1` |
| `{hh}` | Hours, two digits | `01` |
| `{m}` | Minutes | `2` |
| `{mm}` | Minutes, two digits | `02` |
| `{s}` | Seconds | `3` |
| `{ss}` | Seconds, two digits | `03` |
| `{ds}` | Tenths of a second | `4` |
| `{cs}` | Hundredths, two digits | `45` |
| `{ms}` | Milliseconds, three digits | `456` |

The largest unit in the format carries the full amount: 4503 s as `{mm}:{ss}` is `75:03`, and 3723.456 s as `{s}.{ms}` is `3723.456`. Smaller units are cut off, never rounded. A countdown (`get_time_text()` of a countdown, or `round_up = true`) rounds up to the smallest unit in the format, so the display never shows `00:00` before the timer has ended. Negative times show as 0.

**GDScript**
```gdscript
$Label.text = $RoundTimer.get_time_text()                 # "01:30"
$Label.text = $RoundTimer.get_time_text("{m}:{ss}.{cs}")  # "1:30.00"
print(TimerServer.format_time(4503.0, "{mm}:{ss}"))       # "75:03"
```

**C#**
```csharp
var round = GetNode<Timer>("RoundTimer");
GetNode<Label>("Label").Text = round.GetTimeText();
GetNode<Label>("Label").Text = round.GetTimeText("{m}:{ss}.{cs}");
GD.Print(TimerServer.FormatTime(4503.0, "{mm}:{ss}")); // "75:03"
```

**C++ (GDExtension)**
```cpp
String text = timer->get_time_text("{m}:{ss}.{cs}");
String long_text = TimerServer::format_time(4503.0, "{mm}:{ss}"); // "75:03"
```

## Code timers

`TimerServer.create_timer(info)` returns a `TimerInstance`: the same methods and signals as `Timer`, no node needed. A running instance is kept alive by the server, like a `SceneTreeTimer`, so you can drop the reference and still get the signal. After `start()` you can `await` its `timeout`.

**GDScript**
```gdscript
var info := TimerInfo.new()
info.total_time = 2.0

var cooldown := TimerServer.create_timer(info)
cooldown.start()
await cooldown.timeout
print("Ready again.")
```

**C#**
```csharp
var info = new TimerInfo { TotalTime = 2.0 };

var cooldown = TimerServer.CreateTimer(info);
cooldown.Start();
await ToSignal(cooldown, TimerInstance.SignalName.Timeout);
GD.Print("Ready again.");
```

**C++ (GDExtension)**
```cpp
Ref<TimerInfo> info;
info.instantiate();
info->set_total_time(2.0);

Ref<TimerInstance> cooldown = TimerServer::get_singleton()->create_timer(info);
cooldown->connect("timeout", callable_mp(this, &MyNode::_on_ready_again));
cooldown->start();
```

A timer that is not running is freed with its last reference. A timer that ends (and does not loop) or is stopped is released by the server. `TimerServer.get_timer(name)` finds a timer by its `timer_name`, and `get_timers()` lists all RIDs.

## Use the RID API from GDExtension

Everything the nodes do goes through RID calls that you can use directly, for example for a system of your own with many timers and no object per timer. The callback gets the event (`TimerServer.TimerEvent`) and the shown time.

**GDScript**
```gdscript
var rid := TimerServer.timer_create()
TimerServer.timer_set_total_time(rid, 5.0)
TimerServer.timer_set_callback(rid, func(event, time):
	if event == TimerServer.TIMER_EVENT_TIMEOUT:
		print("RID timer ended"))
TimerServer.timer_start(rid)
# Later:
TimerServer.free_rid(rid)
```

**C#**
```csharp
Rid rid = TimerServer.TimerCreate();
TimerServer.TimerSetTotalTime(rid, 5.0);
TimerServer.TimerSetCallback(rid, Callable.From((int ev, double time) =>
{
    if (ev == (int)TimerServer.TimerEvent.Timeout)
        GD.Print("RID timer ended");
}));
TimerServer.TimerStart(rid);
// Later:
TimerServer.FreeRid(rid);
```

**C++ (GDExtension)**
```cpp
TimerServer *server = TimerServer::get_singleton();
RID rid = server->timer_create();
server->timer_set_total_time(rid, 5.0);
server->timer_set_callback(rid, callable_mp(this, &MyNode::_on_timer_event));
server->timer_start(rid);
// Later:
server->free_rid(rid);

void MyNode::_on_timer_event(int p_event, double p_time) {
	if (p_event == TimerServer::TIMER_EVENT_TIMEOUT) {
		// ...
	}
}
```

You own an RID you created: call `free_rid()` when you no longer need it. `timer_set_info(rid, info)` applies a whole `TimerInfo` in one call.

## Pause menu: pause, resume and stop all

`pause_all()`, `resume_all()` and `stop_all()` act on every timer, through the same paths as `pause()`, `resume()` and `stop()`: signals are emitted and `is_paused()` is correct. `resume_all()` resumes every paused timer, also ones you paused yourself.

**GDScript**
```gdscript
func _on_pause_menu_opened() -> void:
	TimerServer.pause_all()

func _on_pause_menu_closed() -> void:
	TimerServer.resume_all()

func _on_level_exit() -> void:
	TimerServer.stop_all()
```

**C#**
```csharp
private void OnPauseMenuOpened() => TimerServer.PauseAll();
private void OnPauseMenuClosed() => TimerServer.ResumeAll();
private void OnLevelExit() => TimerServer.StopAll();
```

**C++ (GDExtension)**
```cpp
TimerServer::get_singleton()->pause_all();
TimerServer::get_singleton()->resume_all();
TimerServer::get_singleton()->stop_all();
```

## Clocks

A timer runs on one of 8 clocks: idle or physics, pausable or always, scaled or unscaled (`Engine.time_scale`).

| Choice | Timer node | Code timer (`TimerInfo`) |
|---|---|---|
| Idle or physics | `process_callback` | `process_callback` |
| Scaled or unscaled | `ignore_time_scale` | `ignore_time_scale` |
| Pausable or always | `Node.process_mode` | `process_mode` |

A code timer is not a node, so it has no `process_mode` of a node: `PROCESS_MODE_PAUSABLE` stops it while `SceneTree.paused` is true, `PROCESS_MODE_ALWAYS` does not. `time_scale` of a `TimerInfo` speeds a timer up or slows it down on top of the clock.

**GDScript**
```gdscript
var info := TimerInfo.new()
info.total_time = 5.0
info.process_mode = TimerInfo.PROCESS_MODE_ALWAYS # Runs while the game is paused.
info.ignore_time_scale = true # Ignores Engine.time_scale.
info.process_callback = TimerInfo.PROCESS_CALLBACK_PHYSICS
TimerServer.create_timer(info).start()
```

**C#**
```csharp
var info = new TimerInfo
{
    TotalTime = 5.0,
    ProcessMode = TimerInfo.TimerProcessMode.Always,
    IgnoreTimeScale = true,
    ProcessCallback = TimerInfo.TimerProcessCallback.Physics,
};
TimerServer.CreateTimer(info).Start();
```

**C++ (GDExtension)**
```cpp
Ref<TimerInfo> info;
info.instantiate();
info->set_total_time(5.0);
info->set_process_mode(TimerInfo::PROCESS_MODE_ALWAYS);
info->set_ignore_time_scale(true);
info->set_process_callback(TimerInfo::PROCESS_CALLBACK_PHYSICS);
TimerServer::get_singleton()->create_timer(info)->start();
```

## Timer nodes: Godot's path or TimerServer

The project setting `application/run/timer_nodes_use_timer_server` (Project Settings > Application > Run, default off, read at startup) decides how `Timer` nodes run. `TimerServer` and `TimerInstance` work in both cases.

| | Off (default) | On |
|---|---|---|
| Code path | Godot's own (internal processing), unchanged | `TimerServer`, the node is not processed |
| `timeout` | during the node's `_process`/`_physics_process` step, in tree and `process_priority` order | after all `_process` callbacks of the frame; equal end times in start order |
| Ends when | `time_left < 0` | the end is reached (`<=`) |
| `started`, `stopped`, `pause_changed`, `pause()`, `resume()`, `restart()`, `current_time`, `add_time()`, `get_time_text()`, `tick_mode` | work | work |
| `ticked`, `alert_reached`, TimerInfo ticks, alerts, time scale, `timer_name` | no effect | work |
| `get_timer_rid()`, `TimerServer.pause_all()`/`stop_all()`/`get_timers()` | empty RID, not reached | reached (internal and editor timers are skipped by `pause_all`, `resume_all`, `stop_all`) |
| Calls from other threads | as in Godot | run deferred on the main thread |

On both paths a timer started during the node pass skips that frame's delta, and a new `wait_time` keeps the time left of the running cycle and applies from the next one, as in Godot. A `Timer` node follows `Node.process_mode`; `TimerInfo.process_mode` is ignored on nodes.

A script that extends `Timer` and defines a member named `pause`, `resume`, `restart`, `add_time`, `started`, `stopped`, `pause_changed`, `current_time`, `tick_mode` or `timer_info` collides with the new members (GDScript reports "Member redefined"). Rename yours.

## Further

**Platforms.** All features work on all platforms, including the Web export: the server runs on the main thread inside the main loop, uses no threads and no files, and needs about 120 bytes per timer.

**Limits**

- `TimerServer` and `TimerInstance` are main thread only (calls from other threads fail with an error); a `Timer` node defers such calls itself.
- At most one tick and one timeout per timer and frame. A loop keeps the remainder, but a 10 ms loop in a 100 ms frame emits one `timeout`, not ten.

Class reference: [TimerServer](Class-TimerServer), [TimerInfo](Class-TimerInfo), [TimerInstance](Class-TimerInstance), [Timer](Class-Timer).


## Measurements

AMD Ryzen 9 9900X, Windows 11, editor build, `godot --headless --fixed-fps 60`, test project `timers/bench/bench_timers.tscn`, wall time per frame (µs) minus a baseline. *Setting off*: `Timer` nodes on Godot's own code path; *on*: `application/run/timer_nodes_use_timer_server`.

| variant | N | setting off | setting on |
|---|---|---|---|
| Timer nodes, idle | 1000 | 10.9 | 0.0 |
| Timer nodes, firing | 1000 | 11.6 | 7.9 |
| TimerInstance, idle | 1000 | -0.3 | 0.1 |
| TimerInstance, firing | 1000 | 4.6 | 9.4 |
| Timer nodes, idle | 10000 | 120.2 | 0.1 |
| Timer nodes, firing | 10000 | 126.9 | 57.1 |
| TimerInstance, idle | 10000 | -0.3 | 0.4 |
| TimerInstance, firing | 10000 | 61.7 | 61.7 |
| Timer nodes, idle | 100000 | 6156.2 | 0.3 |
| Timer nodes, firing | 100000 | 6259.6 | 1733.6 |
| TimerInstance, idle | 100000 | -0.3 | 3.1 |
| TimerInstance, firing | 100000 | 2139.8 | 2119.0 |

Second run (setting off) within ±5 %. Firing 100k ≈ 4300 events/frame → ~0.5 µs per event incl. signal emission.

Memory per timer:

| object | bytes |
|---|---|
| RefCounted (reference) | 465 |
| TimerInfo | 661 |
| TimerInstance, shared TimerInfo | 951 |
| TimerInstance, own TimerInfo (bench) | 2167 |
| Timer node in tree | 1087 |

The bench gives every TimerInstance its own TimerInfo (Resource, 661 B) plus its `changed` connection (~550 B); the TimerInstance itself is a RefCounted (465 B) plus ~490 B server data and callables. Sharing one TimerInfo for timers with the same settings halves the memory. Not reduced further: the cost is Object/Resource/signal overhead of the API, not the server.

Issue: #379
