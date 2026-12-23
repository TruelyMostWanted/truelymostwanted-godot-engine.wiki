# Measuring code

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#942](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/942)

A `Stopwatch` tells you how long your code takes. On this page a level loads slowly, and you find out why. Every name is explained in [[Class-Stopwatch]], the result in [[Class-TimeSpan]].

<!-- toc -->
**Contents**

1\. [Where you see it](#where-you-see-it)<br>
2\. [Data model and files](#data-model-and-files)<br>
3\. [Use it](#use-it)<br>
&emsp;3.1\. [1. How long does the level take?](#1-how-long-does-the-level-take)<br>
&emsp;3.2\. [2. Which part is slow?](#2-which-part-is-slow)<br>
&emsp;3.3\. [3. Measure only one call in a loop](#3-measure-only-one-call-in-a-loop)<br>
&emsp;3.4\. [4. Measure very short code](#4-measure-very-short-code)<br>
&emsp;3.5\. [5. Compare two ways](#5-compare-two-ways)<br>
&emsp;3.6\. [6. Measure only when asked](#6-measure-only-when-asked)<br>
&emsp;3.7\. [7. Show it in the game](#7-show-it-in-the-game)<br>
&emsp;3.8\. [8. Work next to .NET in C#](#8-work-next-to-net-in-c)<br>
&emsp;3.9\. [When something goes wrong](#when-something-goes-wrong)<br>
&emsp;3.10\. [C++ (GDExtension)](#c-gdextension)<br>
4\. [Example](#example)<br>
5\. [Further](#further)<br>
6\. [Measurements](#measurements)
<!-- /toc -->

## Where you see it

The script editor suggests the calls and explains each one in its tooltip:

![Script editor: the list of calls, the tooltip of elapsed and the error for a time set by mistake](images/Measuring-Code/final-script-editor.png)

Read the time in the Output panel:

![Drawing of the Output panel with the lines of a real run: the level, build_map and place_enemies, the paths of a loop and a stopwatch that never started](images/Measuring-Code/final-output-panel.png)

At a breakpoint, the inspector shows the time of a stopwatch:

![Inspector at a breakpoint: elapsed of three stopwatches, gray because it is read-only](images/Measuring-Code/final-inspector-breakpoint.png)

## Data model and files

A `Stopwatch` lives in memory only. It is not saved in scenes or files. The result is a `TimeSpan`, and you can save that.

## Use it

### 1. How long does the level take?

**GDScript**
```gdscript
# level.gd
func _ready() -> void:
	var stopwatch := Stopwatch.start_new()
	build_map()
	place_enemies()
	stopwatch.stop()
	print("Level: ", stopwatch)  # Level: 00:00:00.223400
```

**C#**
```csharp
// Level.cs
public override void _Ready()
{
    Godot.Stopwatch stopwatch = Godot.Stopwatch.StartNew();
    BuildMap();
    PlaceEnemies();
    stopwatch.Stop();
    GD.Print("Level: ", stopwatch);  // Level: 00:00:00.223400
}
```

### 2. Which part is slow?

Read `elapsed` in between. The stopwatch runs on.

**GDScript**
```gdscript
var stopwatch := Stopwatch.start_new()
build_map()
var map_time := stopwatch.elapsed
place_enemies()
var enemy_time := stopwatch.elapsed - map_time
print("Map: %.1f ms" % map_time.total_milliseconds)        # Map: 182.4 ms
print("Enemies: %.1f ms" % enemy_time.total_milliseconds)  # Enemies: 41.0 ms
```

**C#**
```csharp
Godot.Stopwatch stopwatch = Godot.Stopwatch.StartNew();
BuildMap();
Godot.TimeSpan mapTime = stopwatch.Elapsed;
PlaceEnemies();
Godot.TimeSpan enemyTime = stopwatch.Elapsed - mapTime;
GD.Print($"Map: {mapTime.TotalMilliseconds:F1} ms");        // Map: 182.4 ms
GD.Print($"Enemies: {enemyTime.TotalMilliseconds:F1} ms");  // Enemies: 41.0 ms
```

### 3. Measure only one call in a loop

Start and stop around the call. The intervals add up.

**GDScript**
```gdscript
var stopwatch := Stopwatch.new()
for enemy in enemies:
	stopwatch.start()
	enemy.find_path()
	stopwatch.stop()
	enemy.draw_path()  # not measured
print("All paths: ", stopwatch)
```

**C#**
```csharp
var stopwatch = new Godot.Stopwatch();
foreach (Enemy enemy in _enemies)
{
    stopwatch.Start();
    enemy.FindPath();
    stopwatch.Stop();
    enemy.DrawPath();  // not measured
}
GD.Print("All paths: ", stopwatch);
```

A call too many, such as a second `stop()`, changes nothing and gives no error. Several stopwatches can run at the same time.

### 4. Measure very short code

One microsecond is the smallest step, in a browser up to 0.1 ms. Run the code many times and divide.

**GDScript**
```gdscript
const RUNS = 10000

var stopwatch := Stopwatch.start_new()
for i in RUNS:
	get_damage()
stopwatch.stop()
print(stopwatch.elapsed.total_microseconds / float(RUNS), " microseconds per call")
```

**C#**
```csharp
const int Runs = 10000;

Godot.Stopwatch stopwatch = Godot.Stopwatch.StartNew();
for (int i = 0; i < Runs; i++)
{
    GetDamage();
}
stopwatch.Stop();
GD.Print(stopwatch.Elapsed.TotalMicroseconds / (double)Runs, " microseconds per call");
```

The loop itself is part of the time.

### 5. Compare two ways

`restart()` sets the time to zero and runs on.

**GDScript**
```gdscript
var stopwatch := Stopwatch.start_new()
find_path_old()
var old_time := stopwatch.elapsed
stopwatch.restart()
find_path_new()
var new_time := stopwatch.elapsed
if new_time < old_time:
	print("Faster by ", old_time - new_time)
```

**C#**
```csharp
Godot.Stopwatch stopwatch = Godot.Stopwatch.StartNew();
FindPathOld();
Godot.TimeSpan oldTime = stopwatch.Elapsed;
stopwatch.Restart();
FindPathNew();
Godot.TimeSpan newTime = stopwatch.Elapsed;
if (newTime < oldTime)
{
    GD.Print("Faster by ", oldTime - newTime);
}
```

The first run is often slower, because files and memory are not ready yet. Run both ways once before you measure.

### 6. Measure only when asked

`is_running()` tells you whether a measurement is open. Here a key starts and ends it, and `reset()` cancels it.

**GDScript**
```gdscript
var stopwatch := Stopwatch.new()

func _unhandled_key_input(event: InputEvent) -> void:
	if event.is_action_pressed("measure"):
		if stopwatch.is_running():
			stopwatch.stop()
			print("Measured: ", stopwatch)
		else:
			stopwatch.restart()
	elif event.is_action_pressed("ui_cancel"):
		stopwatch.reset()  # stopped, 00:00:00
```

**C#**
```csharp
private readonly Godot.Stopwatch _stopwatch = new();

public override void _UnhandledKeyInput(InputEvent @event)
{
    if (@event.IsActionPressed(action: "measure"))
    {
        if (_stopwatch.IsRunning())
        {
            _stopwatch.Stop();
            GD.Print("Measured: ", _stopwatch);
        }
        else
        {
            _stopwatch.Restart();
        }
    }
    else if (@event.IsActionPressed(action: "ui_cancel"))
    {
        _stopwatch.Reset();  // stopped, 00:00:00
    }
}
```

A paused game does not stop the stopwatch. Slow motion or a new clock time on the computer does not change it.

### 7. Show it in the game

Give the player or a tester a line of text:

![The example game: the time of the path search, with a good and a slow value](images/Measuring-Code/final-game-overlay.png)

**GDScript**
```gdscript
func _process(_delta: float) -> void:
	stopwatch.restart()
	find_paths()
	stopwatch.stop()
	label.text = "Path search: %.1f ms" % stopwatch.elapsed.total_milliseconds
```

**C#**
```csharp
public override void _Process(double delta)
{
    _stopwatch.Restart();
    FindPaths();
    _stopwatch.Stop();
    _label.Text = $"Path search: {_stopwatch.Elapsed.TotalMilliseconds:F1} ms";
}
```

### 8. Work next to .NET in C#

`System.Diagnostics` has a `Stopwatch` too. If a file uses both namespaces, say once which one you mean:

```csharp
using Godot;
using System.Diagnostics;
using Stopwatch = Godot.Stopwatch;
```

The other one stays reachable with its full name, `System.Diagnostics.Stopwatch`.

### When something goes wrong

| You see | Why | What to do |
|---|---|---|
| `00:00:00` | `start()` was never called, or the code is shorter than one step of the clock. | Use `Stopwatch.start_new()`, or run the code many times (step 4). |
| The time gets larger with every measurement | `start()` goes on from the old time. | Use `restart()`. |
| `Class "Stopwatch" hides a native class.` | Your project has its own class with this name. | Rename your class. |
| `Cannot assign a new value to a read-only property.` | Nobody can set `elapsed`. | Copy it into a variable first. |
| The time at a breakpoint is far too long | The stopwatch runs on while the game stands still. | Set the breakpoint after `stop()`. |

### C++ (GDExtension)

Create the stopwatch by its class name and use `call()` and `get()`:

```cpp
// Needs <godot_cpp/classes/class_db_singleton.hpp> and <godot_cpp/variant/utility_functions.hpp>.
Ref<RefCounted> stopwatch = ClassDBSingleton::get_singleton()->instantiate("Stopwatch");
stopwatch->call("start");
build_map();
stopwatch->call("stop");
Variant elapsed = stopwatch->get("elapsed"); // A TimeSpan.
UtilityFunctions::print("Map: ", elapsed.get("total_milliseconds"), " ms");
```

## Example

In GDScript and C#: [`minimal-test-projects/measuring-code`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/measuring-code)

A level that loads slowly, with the steps of this guide in order.

## Further

- Measure in an exported release build. The editor and debug builds are slower.
- For a countdown or a race time that pauses with the game, see [[Class-Timer]] and [[Class-TimerInfo]].
- For a graph over time, hand the number to `Performance.add_custom_monitor()`.
- Platforms: all, also the web. If the device sleeps meanwhile, the sleep counts on Windows, but not on Linux and Android.
- Issue: [#942](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/942)

## Measurements

AMD Ryzen 9 9900X, Windows 11, editor build with C#. 100,000 rounds. Expected is the same work timed by hand with ticks.

| 100,000 rounds | Expected | Measured |
|---|---|---|
| GDScript | 18,188 us | 15,701 us: 0.86 times |
| C# | 6,223 us | 6,273 us: 1.01 times |
