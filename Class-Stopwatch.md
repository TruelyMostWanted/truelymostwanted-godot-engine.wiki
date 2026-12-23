# Stopwatch

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#942](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/942)

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html)

Measures how long code takes.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Constructors](#constructors)<br>
4\. [Properties](#properties)<br>
5\. [Methods](#methods)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [elapsed](#elapsed)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [is_running](#is_running)<br>
&emsp;7.2\. [reset](#reset)<br>
&emsp;7.3\. [restart](#restart)<br>
&emsp;7.4\. [start](#start)<br>
&emsp;7.5\. [start_new](#start_new)<br>
&emsp;7.6\. [stop](#stop)<br>
8\. [Decisions](#decisions)<br>
&emsp;8.1\. [Why these names?](#why-these-names)<br>
&emsp;8.2\. [Where are the milliseconds and ticks of C#?](#where-are-the-milliseconds-and-ticks-of-c)<br>
&emsp;8.3\. [What happens when I start it again?](#what-happens-when-i-start-it-again)<br>
&emsp;8.4\. [What happens on a call too many?](#what-happens-on-a-call-too-many)<br>
&emsp;8.5\. [How do I take a lap?](#how-do-i-take-a-lap)<br>
&emsp;8.6\. [How do I use it next to the one of .NET?](#how-do-i-use-it-next-to-the-one-of-net)<br>
9\. [Example](#example)<br>
10\. [Guides](#guides)
<!-- /toc -->

## Responsibility


- **Does:** measures real time between `start()` and `stop()` and adds the intervals up.
- **Does not:** hold or format a duration (that is [TimeSpan](Class-TimeSpan)), or count time in a game with pause and alerts (that is [Timer](Class-Timer) with [TimerInfo](Class-TimerInfo)).
- **Used by:** scripts, the debugger.
- **Data model:** [#1029](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1029), two numbers and a flag.

## Description


Use `Stopwatch` to find out which part of your code is slow. Start it, run your code, stop it and read `elapsed`. The result is a `TimeSpan`, so the unit is always clear.

It measures real time. It runs on while the game is paused, at a breakpoint and in slow motion. The time of day on the computer does not matter.

It is exact to one microsecond. In a browser the clock moves in steps of up to 0.1 ms, so shorter code shows `0`. Run such code many times and divide. If the device sleeps meanwhile, the sleep counts on Windows, but not on Linux and Android.

`print()` shows the measured time, such as `00:00:00.002400`. The stopwatch itself is never saved. Save `elapsed` instead.

Every thread can use its own stopwatch. Do not share one between threads.

In C#, `System.Diagnostics` has a class with the same name. If a file uses both namespaces, add `using Stopwatch = Godot.Stopwatch;`. A script of your project with `class_name Stopwatch` needs another name, the editor shows an error.



## Constructors


| Signature | Description |
|---|---|
| Stopwatch() | A stopped stopwatch at zero, with `Stopwatch.new()`. Takes no input, so nothing can be invalid. To start it at once, use `start_new()`. |

## Properties


| Version | Type | Name |
|---|---|---|
| 0.4.0 | `TimeSpan` | [elapsed](#elapsed) = `TimeSpan(0, 0, 0, 0, 0)` |

## Methods


| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `bool` | [is_running](#is_running)() const |
| 0.4.0 | `void` | [reset](#reset)() |
| 0.4.0 | `void` | [restart](#restart)() |
| 0.4.0 | `void` | [start](#start)() |
| 0.4.0 | `Stopwatch` | [start_new](#start_new)() static |
| 0.4.0 | `void` | [stop](#stop)() |

## Property Descriptions


### elapsed
`TimeSpan` **elapsed** = `TimeSpan(0, 0, 0, 0, 0)`
- `TimeSpan get_elapsed()`

The measured time of all intervals together. While the stopwatch runs, every read gives the time up to now. Before the first `start()` it is zero. It is never negative.

Read-only. `stopwatch.elapsed = ...` and `stopwatch.elapsed.hours = 4` are errors in the script editor. You get a copy: it stays as it is while the stopwatch runs on. The debugger shows this property, scene files do not store it.

## Method Descriptions


### is_running
`bool` **is_running**() const

Returns `true` between `start()` and `stop()`. Takes no input, so nothing can be invalid.

### reset
`void` **reset**()

Stops the stopwatch and sets `elapsed` to zero. Invalid input is not possible: on a new or stopped stopwatch it only sets the time to zero. To run on at once, use `restart()`.

### restart
`void` **restart**()

Sets `elapsed` to zero and starts, whether it was running or not. Takes no input, so nothing can be invalid. To keep the time, use `start()`.

### start
`void` **start**()

Starts the stopwatch. After `stop()` it goes on from the old time: 2 ms and another 3 ms give 5 ms. Invalid input is not possible: if it runs already, nothing changes and there is no error.

### start_new
`Stopwatch` **start_new**() static

Creates a stopwatch and starts it. The same as `Stopwatch.new()` and `start()`, in one line. Takes no input, so nothing can be invalid.

In C#: `Stopwatch.StartNew()`.

### stop
`void` **stop**()

Stops the stopwatch. `elapsed` keeps its value until the next `start()`, `restart()` or `reset()`. Invalid input is not possible: if it does not run, nothing changes and there is no error.

## Decisions


### Why these names?

They are the names of `Stopwatch` in C#, written as in GDScript. Who knows one knows the other. `is_running()` is a method, as in `Tween`, so it is `IsRunning()` in C#. (decided by the agent, 2026-12-19)

```gdscript
var stopwatch := Stopwatch.new()
stopwatch.start()
print(stopwatch.is_running())  # true
```

### Where are the milliseconds and ticks of C#?

In `elapsed`. A `TimeSpan` has every unit, so the stopwatch needs no second way. A tick has a different length on every computer, a microsecond has not. (decided by the agent, 2026-12-19)

```gdscript
print(stopwatch.elapsed.total_milliseconds)  # 2.4
print(stopwatch.elapsed.total_microseconds)  # 2400
```

### What happens when I start it again?

The time adds up, as in C#. For a new measurement, use `restart()`. (decided by the agent, 2026-12-19)

```gdscript
for enemy in enemies:
	stopwatch.start()
	enemy.find_path()
	stopwatch.stop()
	enemy.draw_path()           # not measured
print(stopwatch)              # find_path() of all enemies together
```

### What happens on a call too many?

Nothing, and no error. A second `start()` does not begin anew, so the first one counts. (decided by the agent, 2026-12-19)

```gdscript
var stopwatch := Stopwatch.new()
stopwatch.stop()      # nothing to stop, still 00:00:00
stopwatch.start()
stopwatch.start()     # runs already, nothing changes
```

### How do I take a lap?

Read `elapsed` while it runs. There is no method for it. (decided by the agent, 2026-12-19)

```gdscript
var stopwatch := Stopwatch.start_new()
build_map()
var map_time := stopwatch.elapsed
place_enemies()
var enemy_time := stopwatch.elapsed - map_time
```

### How do I use it next to the one of .NET?

With one line at the top of the file. Without it, C# reports an ambiguous name when a file uses both namespaces. (decided by the agent, 2026-12-19)

```csharp
using Godot;
using System.Diagnostics;
using Stopwatch = Godot.Stopwatch;
```

## Example

**GDScript**

```gdscript
func _ready() -> void:
	var stopwatch := Stopwatch.start_new()
	build_map()
	stopwatch.stop()
	print(stopwatch.elapsed.total_milliseconds)  # 182.4
```

**C#**

```csharp
public override void _Ready()
{
    Godot.Stopwatch stopwatch = Godot.Stopwatch.StartNew();
    BuildMap();
    stopwatch.Stop();
    GD.Print(stopwatch.Elapsed.TotalMilliseconds);  // 182.4
}
```

## Guides


- [Measuring code](Measuring-Code)
