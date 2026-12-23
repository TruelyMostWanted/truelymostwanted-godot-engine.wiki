# Durations

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#966](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/966)

A `TimeSpan` holds one duration, such as 4 hours or 2.4 ms. This page builds a chest that opens after 4 hours, and a menu where the player changes that time. Every name is explained in [[Class-TimeSpan]], [[Class-TimeSpanPicker]], [[Class-TimeSpanPickerButton]] and [[Class-TimeSpanDialog]].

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
&emsp;3.8\. [8. Let the player set a duration](#8-let-the-player-set-a-duration)<br>
&emsp;3.9\. [9. Save room with a button](#9-save-room-with-a-button)<br>
&emsp;3.10\. [10. Ask in a dialog](#10-ask-in-a-dialog)<br>
&emsp;3.11\. [When something goes wrong](#when-something-goes-wrong)<br>
&emsp;3.12\. [C++ (GDExtension)](#c-gdextension)<br>
4\. [Example](#example)<br>
5\. [Further](#further)<br>
6\. [Measurements](#measurements)
<!-- /toc -->

## Where you see it

Export a `TimeSpan` and the inspector shows one row with five fields: days, hours, minutes, seconds and milliseconds. Type 90 minutes and it becomes 1 hour and 30 minutes.

![Sketch of the inspector: TimeSpan rows with the fields d, h, m, s and ms, filled, zero, negative and read-only, and 90 minutes that become 1 hour and 30 minutes](images/Pickers/time-span-inspector-row.png)

A negative duration shows a minus in each field that is not zero: 2 hours and 30 minutes ago are `h -2` and `m -30`, the same numbers as `hours` and `minutes` in a script.

In a game, the player sets a duration with the number fields of a `TimeSpanPicker`:

![Sketch of the TimeSpanPicker: filled, empty, disabled, at the upper limit, at the lower limit and negative](images/Pickers/time-span-picker-states.png)

The same in the engine: first the inspector, then a game menu.

![Inspector with four TimeSpan rows: 4 hours, zero, minus 2 hours and 30 minutes, and a read-only one](images/Durations/inspector.png)

![Game menu with a TimeSpanPicker for minutes and seconds](images/Durations/game-menu.png)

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
    [Export] public Godot.TimeSpan WaitTime { get; set; } = Godot.TimeSpan.FromHours(hours: 4);
}
```

Use the constructor for several units at once. 1 hour and 30 minutes:

```gdscript
var big_chest := TimeSpan(0, 1, 30, 0, 0)
```

```csharp
var bigChest = new Godot.TimeSpan(days: 0, hours: 1, minutes: 30, seconds: 0, milliseconds: 0);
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
private Godot.TimeSpan _left = Godot.TimeSpan.FromHours(hours: 4);

public override void _Process(double delta)
{
    if (_left <= new Godot.TimeSpan())
    {
        return;  // The chest is open.
    }
    _left.SubtractSeconds(seconds: delta);
}
```

`add_` and `subtract_` change the variable itself and take only positive numbers. `+` and `-` give a new duration.

You can also set one part. Too large a number carries over:

```gdscript
var left := TimeSpan(0, 1, 10, 0, 0)  # 01:10:00
left.minutes = 90                     # 02:30:00
left.hours += 1                       # 03:30:00
```

```csharp
var left = new Godot.TimeSpan(days: 0, hours: 1, minutes: 10, seconds: 0, milliseconds: 0);  // 01:10:00
left.Minutes = 90;                              // 02:30:00
left.Hours += 1;                                // 03:30:00
```

`minutes = 90` replaces only the minutes. For a whole duration of 90 minutes, write `left = TimeSpan.from_minutes(90)`.

### 3. Change the duration of another node

In GDScript, set a part directly, as with `position.x = 5`. To add or subtract, use `+=` or `-=`:

```gdscript
chest.wait_time.hours = 4                     # works
chest.wait_time -= TimeSpan.from_minutes(10)  # works
chest.wait_time.subtract_minutes(10)          # script editor warns: changes only a copy
```

An `add_` or `subtract_` method changes only a copy here, because `chest.wait_time` gives you one.

In C#, set a part on an own variable and assign it back:

```csharp
Godot.TimeSpan waitTime = chest.WaitTime;
waitTime.Hours = 4;
chest.WaitTime = waitTime;

chest.WaitTime -= Godot.TimeSpan.FromMinutes(minutes: 10);  // works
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
var left = Godot.TimeSpan.FromMinutes(minutes: 90);
GD.Print(left);                                    // 01:30:00
GD.Print($"{left.Hours} h {left.Minutes} min");    // 1 h 30 min
GD.Print(left.TotalMinutes);                       // 90
GD.Print(left.ToString(format: "hh:mm"));                  // 01:30
GD.Print(new Godot.TimeSpan(days: 0, hours: 0, minutes: 1, seconds: 23, milliseconds: 456).ToString(format: "mm:ss.fff"));  // 01:23.456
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
chest.WaitTime = Godot.TimeSpan.Parse(text: text);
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
var took = Godot.TimeSpan.FromMicroseconds(microseconds: (long)(Time.GetTicksUsec() - start));
GD.Print(took.TotalMilliseconds);  // 2.4
```

### 7. Work with .NET in C#

Assign it directly, in both directions:

```csharp
System.TimeSpan netTime = chest.WaitTime;
Godot.TimeSpan godotTime = netTime;
```

### 8. Let the player set a duration

Add a `TimeSpanPicker` to your menu. It has one number field per unit, with an arrow above and below. Set the limits first, then the value, and hide the fields you do not need. All of this is in the inspector too.

```gdscript
@onready var picker: TimeSpanPicker = $TimeSpanPicker

func _ready() -> void:
	picker.min_value = TimeSpan.from_minutes(1)
	picker.max_value = TimeSpan.from_hours(8)
	picker.value = chest.wait_time
	picker.days_visible = false
	picker.seconds_visible = false
	picker.milliseconds_visible = false
	picker.value_changed.connect(func(value: TimeSpan) -> void: chest.wait_time = value)
	picker.focus_first_field()  # for players with a gamepad
```

```csharp
public override void _Ready()
{
    var picker = GetNode<TimeSpanPicker>(path: "TimeSpanPicker");
    picker.MinValue = Godot.TimeSpan.FromMinutes(minutes: 1);
    picker.MaxValue = Godot.TimeSpan.FromHours(hours: 8);
    picker.Value = chest.WaitTime;
    picker.DaysVisible = false;
    picker.SecondsVisible = false;
    picker.MillisecondsVisible = false;
    picker.ValueChanged += (value) => chest.WaitTime = value;
    picker.FocusFirstField();  // for players with a gamepad
}
```

- 90 in the minutes field becomes 1 hour and 30 minutes. With the hours hidden, it stays 90 minutes.
- 9 hours jump to 8 hours, and a line says "Longest: 08:00:00". At the lower limit it says "Shortest: 00:01:00".
- With a `min_value` below zero, a minus button appears in front of the fields.
- `value_changed` comes only from the player, not from your script.
- `editable = false` shows the duration, but the player cannot change it.
- On a phone, make the arrows larger: `picker.add_theme_constant_override("buttons_height", 44)`.
- The names of the units go through the translations of your game. The order of the fields stays the same in every language. A screen reader reads them with the number.

### 9. Save room with a button

`TimeSpanPickerButton` shows `04:00:00` and opens the same fields in a popup. It has the same limits and `_visible` properties. Enter, gamepad A or a click outside keeps the new duration, Esc or gamepad B brings the old one back.

![Sketch of the TimeSpanPickerButton: closed, empty, disabled, with focus, popup open and popup at the limit](images/Pickers/time-span-picker-buttons.png)

![TimeSpanPickerButton with its popup open at the limit of 2 hours](images/Durations/button.png)

```gdscript
button.value = chest.wait_time
button.value_changed.connect(func(value: TimeSpan) -> void: chest.wait_time = value)
button.popup_closed.connect(save_game)  # once, not on every step
```

```csharp
button.Value = chest.WaitTime;
button.ValueChanged += (value) => chest.WaitTime = value;
button.PopupClosed += SaveGame;  // once, not on every step
```

### 10. Ask in a dialog

With `TimeSpanDialog`, your game gets the duration only on OK. Cancel changes nothing.

![Sketch of the TimeSpanDialog: open and at the lower limit](images/Pickers/time-span-picker-dialogs.png)

![TimeSpanDialog at the shortest duration of 1 minute](images/Durations/dialog.png)

```gdscript
dialog.value = chest.wait_time
dialog.value_selected.connect(func(value: TimeSpan) -> void: chest.wait_time = value)
dialog.popup_centered()
```

```csharp
dialog.Value = chest.WaitTime;
dialog.ValueSelected += (value) => chest.WaitTime = value;
dialog.PopupCentered();
```

### When something goes wrong

In a script, the console shows an error and the game goes on.

| Input | Result |
|---|---|
| A duration that is too large or too small | stays at the largest or smallest value |
| `add_minutes(-10)` | changes nothing |
| `from_minutes(NAN)` | zero |
| `left.minutes = NAN` | changes nothing |
| `left.total_minutes = 90` | changes nothing, the `total_` properties are read-only |
| `from_text("4 hours")` | zero |
| `format("hh:xx")` | the fixed text, such as `04:00:00` |

What a player types never gives an error in the console:

| Typed into a field | Result |
|---|---|
| letters, `-5`, `1.5` or nothing | the old number comes back |
| a number outside the limits | the limit |

### C++ (GDExtension)

An extension uses a duration through `Variant`, with an unmodified godot-cpp. Build it with both dumps of this engine: `--dump-extension-api` and `--dump-gdextension-interface-json`. The second one brings the name `GDEXTENSION_VARIANT_TYPE_TIME_SPAN`.

| Wanted | C++ |
|---|---|
| Create | `Variant::call_static(Variant::Type(GDEXTENSION_VARIANT_TYPE_TIME_SPAN), "from_minutes", 90.0)` |
| Read and write members | `span.get("total_minutes")`, `span.set("days", 2)` |
| Call methods | `span.call("add_hours", 1.0)`, `span.call("to_text")` |
| Compare and calculate | `a < b`, `Variant::evaluate(Variant::OP_ADD, a, b, result, valid)` |
| Use the controls | `picker->set("value", span)`, `picker->get("value")`, `picker->call("get_value")` |

- **Not possible:** a C++ class `TimeSpan`, and typed methods such as `picker->set_value(span)`. The API dump leaves them out, because godot-cpp only compiles with the types of Godot itself ([#2639](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2639)).
- **Your own methods:** use `Variant` as the type of the argument or the return value. GDScript passes a `TimeSpan` and gets one back.
- **The number of the type can change** with a new version of the engine. Use the name and build the extension again.

## Example

- The chest of this page in GDScript and C#: [`minimal-test-projects/durations`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/durations)
- All checks: [`unit-test-projects/durations`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/unit-test-projects/durations)

## Further

- Works the same on Windows, Linux, macOS, Android, iOS and the web.
- On a screen of 360 px, all five fields of a picker just fit into the page. In a popup or dialog, hide some or they scroll sideways.
- Range: about 292,000 years in both directions, exact to one microsecond.
- For a point in time, see `DateTime` ([#920](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/920)). To measure with start and stop, see `Stopwatch` ([#942](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/942)). Both are planned.
- Issue: [#974](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/974)

## Measurements

AMD Ryzen 9 9900X, Windows 11, editor build with C#, GDScript. Median of 5, middle of 3 runs. No number was planned before.

| One million times | Expected | Measured |
|---|---|---|
| `a + b` | about as fast as with `int` | 68 ms, `int` 66 ms: 1.04 times |
| `total_microseconds` | a little slower than reading an `int` | 65 ms, `int` 52 ms: 1.26 times |
