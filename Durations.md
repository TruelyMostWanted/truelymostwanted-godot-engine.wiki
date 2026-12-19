# Durations

> **Status:** 🟡 Planned · Docs: [#974](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/974) · Version: 0.4.0

A `TimeSpan` holds one duration, such as 4 hours or 2.4 ms. This page builds a chest that opens after 4 hours. Every name is explained in [[Class-TimeSpan]].

<!-- toc -->
**Contents**

1\. [Where you see it](#where-you-see-it)<br>
2\. [Data model and files](#data-model-and-files)<br>
3\. [Use it](#use-it)<br>
&emsp;3.1\. [1. Give the chest a duration](#1-give-the-chest-a-duration)<br>
&emsp;3.2\. [2. Count down and compare](#2-count-down-and-compare)<br>
&emsp;3.3\. [3. Change the duration of another node](#3-change-the-duration-of-another-node)<br>
&emsp;3.4\. [4. Show it to the player](#4-show-it-to-the-player)<br>
&emsp;3.5\. [5. Save it as text](#5-save-it-as-text)<br>
&emsp;3.6\. [6. Measure a function](#6-measure-a-function)<br>
&emsp;3.7\. [7. Work with .NET in C#](#7-work-with-net-in-c)<br>
&emsp;3.8\. [When something goes wrong](#when-something-goes-wrong)<br>
&emsp;3.9\. [C++ (GDExtension)](#c-gdextension)<br>
4\. [Example](#example)<br>
5\. [Further](#further)<br>
6\. [Measurements](#measurements)
<!-- /toc -->

## Where you see it

Export a `TimeSpan` and the inspector shows one row with five fields: days, hours, minutes, seconds and milliseconds. Type 90 minutes and it becomes 1 hour and 30 minutes.

```
Wait Time   d [ 0 ]  h [ 4 ]  m [ 0 ]  s [ 0 ]  ms [ 0.0 ]
```

<!-- chapter 3: screenshot images/Durations/inspector.png -->

## Data model and files

A `TimeSpan` is one whole number of microseconds. Every variable has its own copy, like `Vector2`. Two chests never share a duration.

A scene file stores it like the constructor, with days, hours, minutes, seconds and milliseconds:

```
wait_time = TimeSpan(0, 4, 0, 0, 0)
```

## Use it

### 1. Give the chest a duration

**GDScript**
```gdscript
# chest.gd
class_name Chest
extends Node

@export var wait_time := TimeSpan.from_hours(4)
```

**C#**
```csharp
// Chest.cs
using Godot;

public partial class Chest : Node
{
    [Export] public Godot.TimeSpan WaitTime { get; set; } = Godot.TimeSpan.FromHours(4);
}
```

Use the constructor for several units at once. 1 hour and 30 minutes:

```gdscript
var big_chest := TimeSpan(0, 1, 30, 0, 0)
```

```csharp
var bigChest = new Godot.TimeSpan(0, 1, 30, 0, 0);
```

### 2. Count down and compare

```gdscript
var left := TimeSpan.from_hours(4)

func _process(delta: float) -> void:
	if left <= TimeSpan():
		return  # The chest is open.
	left.subtract_seconds(delta)
```

```csharp
private Godot.TimeSpan _left = Godot.TimeSpan.FromHours(4);

public override void _Process(double delta)
{
    if (_left <= new Godot.TimeSpan())
    {
        return;  // The chest is open.
    }
    _left.SubtractSeconds(delta);
}
```

`add_` and `subtract_` change the variable itself and take only positive numbers. `+` and `-` give a new duration.

### 3. Change the duration of another node

`chest.wait_time` gives you a copy. Use `+=` or `-=`:

```gdscript
chest.wait_time -= TimeSpan.from_minutes(10)  # works
chest.wait_time.subtract_minutes(10)          # script editor warns: changes only a copy
```

```csharp
chest.WaitTime -= Godot.TimeSpan.FromMinutes(10);  // works
```

### 4. Show it to the player

`minutes` is one part, `total_minutes` is the whole duration.

```gdscript
var left := TimeSpan.from_minutes(90)
print(left)                                        # 01:30:00
print("%d h %d min" % [left.hours, left.minutes])  # 1 h 30 min
print(left.total_minutes)                          # 90.0
print(left.format("hh:mm"))                        # 01:30
print(TimeSpan(0, 0, 1, 23, 456).format("mm:ss.fff"))  # 01:23.456
```

```csharp
var left = Godot.TimeSpan.FromMinutes(90);
GD.Print(left);                                    // 01:30:00
GD.Print($"{left.Hours} h {left.Minutes} min");    // 1 h 30 min
GD.Print(left.TotalMinutes);                       // 90
GD.Print(left.ToString("hh:mm"));                  // 01:30
GD.Print(new Godot.TimeSpan(0, 0, 1, 23, 456).ToString("mm:ss.fff"));  // 01:23.456
```

The letters are the ones of C#. A backslash before `:` and `.` is allowed, so a format copied from C# works. A negative duration gets a minus in front: 2 hours late with `"hh:mm"` gives `-02:00`.

The fixed text of `print()` looks like this:

| Duration | Text |
|---|---|
| 90 minutes | `01:30:00` |
| 2 days, 3 hours and 30 minutes | `2.03:30:00` |
| 2.4 ms | `00:00:00.002400` |
| 2 hours ago | `-02:00:00` |

### 5. Save it as text

Scenes and resources save a `TimeSpan` on their own. For JSON files, tables and input fields, turn it into text and back:

```gdscript
var json := JSON.stringify({"wait_time": chest.wait_time.to_text()})  # {"wait_time":"04:00:00"}
var data: Dictionary = JSON.parse_string(json)
chest.wait_time = TimeSpan.from_text(data["wait_time"])
```

```csharp
string text = chest.WaitTime.ToString();          // 04:00:00
chest.WaitTime = Godot.TimeSpan.Parse(text);
```

### 6. Measure a function

```gdscript
var start := Time.get_ticks_usec()
load_level()
var took := TimeSpan.from_microseconds(Time.get_ticks_usec() - start)
print(took.total_milliseconds)  # 2.4
```

```csharp
ulong start = Time.GetTicksUsec();
LoadLevel();
var took = Godot.TimeSpan.FromMicroseconds((long)(Time.GetTicksUsec() - start));
GD.Print(took.TotalMilliseconds);  // 2.4
```

### 7. Work with .NET in C#

Assign it directly, in both directions:

```csharp
System.TimeSpan netTime = chest.WaitTime;
Godot.TimeSpan godotTime = netTime;
```

### When something goes wrong

The console shows an error and the game goes on.

| Input | Result |
|---|---|
| A duration that is too large or too small | stays at the largest or smallest value |
| `add_minutes(-10)` | changes nothing |
| `from_minutes(NAN)` | zero |
| `from_text("4 hours")` | zero |
| `format("hh:xx")` | the fixed text, such as `04:00:00` |

### C++ (GDExtension)

<!-- chapter 3: C++ example -->

## Example

<!-- chapter 3: link to the chest scene in the test project -->

## Further

- Works the same on Windows, Linux, macOS, Android, iOS and the web.
- Range: about 292,000 years in both directions, exact to one microsecond.
- For a point in time, see `DateTime` ([#920](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/920)). To measure with start and stop, see `Stopwatch` ([#942](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/942)). Both are planned.
- Issue: [#974](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/974)

## Measurements

<!-- chapter 3: measurements -->
