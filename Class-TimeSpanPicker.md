# TimeSpanPicker

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#966](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/966)

**Inherits:** [VBoxContainer](https://docs.godotengine.org/en/stable/classes/class_vboxcontainer.html) < [BoxContainer](https://docs.godotengine.org/en/stable/classes/class_boxcontainer.html) < [Container](https://docs.godotengine.org/en/stable/classes/class_container.html) < [Control](https://docs.godotengine.org/en/stable/classes/class_control.html)

A control with one number field per unit, for the player to set a duration.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Signals](#signals)<br>
&emsp;5.1\. [value_changed(value: `TimeSpan`)](#value_changedvalue-timespan)<br>
6\. [Theme Properties](#theme-properties)<br>
7\. [Property Descriptions](#property-descriptions)<br>
&emsp;7.1\. [days_visible](#days_visible)<br>
&emsp;7.2\. [editable](#editable)<br>
&emsp;7.3\. [hours_visible](#hours_visible)<br>
&emsp;7.4\. [max_value](#max_value)<br>
&emsp;7.5\. [milliseconds_visible](#milliseconds_visible)<br>
&emsp;7.6\. [min_value](#min_value)<br>
&emsp;7.7\. [minutes_visible](#minutes_visible)<br>
&emsp;7.8\. [seconds_visible](#seconds_visible)<br>
&emsp;7.9\. [value](#value)<br>
8\. [Method Descriptions](#method-descriptions)<br>
&emsp;8.1\. [focus_first_field](#focus_first_field)<br>
9\. [Decisions](#decisions)<br>
10\. [Example](#example)<br>
11\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** lets a player set one duration within limits, and reports each change.
- **Does not:** store, calculate or format a duration (that is [TimeSpan](Class-TimeSpan)), pick a date or a time of day (`DateTimePicker`, [#920](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/920)), count down (`Timer`) or open itself in a popup or dialog (that is [TimeSpanPickerButton](Class-TimeSpanPickerButton) and [TimeSpanDialog](Class-TimeSpanDialog)).
- **Used by:** game menus, the user's scripts, `TimeSpanPickerButton` and `TimeSpanDialog`.
- **Data model:** none of its own. It holds three `TimeSpan` values ([#972](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/972)): the value and its two limits.

## Description

Use `TimeSpanPicker` in a menu where the player sets a duration, such as a timer of 25 minutes or the length of a match. It has fields for days, hours, minutes, seconds and milliseconds, each with an arrow above and below. The sketch is in [#980](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/980).

To save room, take [TimeSpanPickerButton](Class-TimeSpanPickerButton), which opens the same fields in a popup, or [TimeSpanDialog](Class-TimeSpanDialog), which reports the duration only on OK. "Question 2" under [Decisions](#decisions) means question 2 of #980.

- **Carry over:** 90 in the minutes field becomes 1 hour and 30 minutes. The up arrow at 59 minutes goes to the next hour. It carries into the next larger visible field.
- **Limits:** a typed number outside the limits jumps to the limit, and a line below says so until the next change: "Longest: 02:00:00" or "Shortest: 00:01:00". A number too large for a `TimeSpan` does the same, without an error in the console. An arrow that would leave the limits is grey.
- **Hidden fields:** a hidden unit counts in the next smaller visible field. If there is none, it is not shown. With only minutes and seconds, 1 hour and 30 minutes show as 90 minutes.
- **Width:** a field is as wide as the largest number `max_value` allows, so nothing moves while the player types.
- **Wrong text:** letters, a minus, a fraction such as `1.5` or an empty field bring the old number back, without an error in the console.
- **Negative:** a button with a minus sign is in front of the fields, only if `min_value` is below zero. The arrows change the number you see: up makes -2 hours to -3 hours. At zero, the button only remembers the minus: the next number the player sets becomes negative. If switching would leave the limits, the duration jumps to the limit. If `max_value` is not above zero, every number is negative and the button is grey.
- **Input:** mouse, touch, keyboard and gamepad. Up and Down change the number, Tab goes to the next field. With a gamepad, A starts and ends the change of a number, so Up and Down can also leave the picker. A screen reader reads unit and number of a field.
- **Languages:** unit names, tooltips and the limit line are English and go through the translations of the game. The fields keep their order in languages written from right to left.

Like every control in the scene tree, use it only on the main thread. From another thread, use `call_deferred()`. It works the same on all platforms and on the web.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `bool` | [days_visible](#days_visible) = `true` |
| 0.4.0 | `bool` | [editable](#editable) = `true` |
| 0.4.0 | `bool` | [hours_visible](#hours_visible) = `true` |
| 0.4.0 | `TimeSpan` | [max_value](#max_value) = `TimeSpan(999, 23, 59, 59, 999)` |
| 0.4.0 | `bool` | [milliseconds_visible](#milliseconds_visible) = `true` |
| 0.4.0 | `TimeSpan` | [min_value](#min_value) = `TimeSpan(0, 0, 0, 0, 0)` |
| 0.4.0 | `bool` | [minutes_visible](#minutes_visible) = `true` |
| 0.4.0 | `bool` | [seconds_visible](#seconds_visible) = `true` |
| 0.4.0 | `TimeSpan` | [value](#value) = `TimeSpan(0, 0, 0, 0, 0)` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `void` | [focus_first_field](#focus_first_field)() |

## Signals

### value_changed(value: `TimeSpan`)

Emitted each time the player changes the duration: on every arrow step, also while an arrow is held, and when a typed number is confirmed with Enter or by leaving the field, and when the minus button changes the duration. `value` is the new duration, already within the limits. Not emitted when a script sets a property, or when the duration stays the same.

## Theme Properties

| Version | Type | Name | Description |
|---|---|---|---|
| 0.4.0 | `int` | buttons_height = `24` | Minimum height of the arrow buttons in pixels. Use 44 for touch. On invalid input: a negative number counts as 0, the buttons are then as high as their icon needs. |
| 0.4.0 | `int` | unit_font_size = `13` | Font size of the names below the numbers. |
| 0.4.0 | `StyleBox` | sign_pressed | Background of the minus button while the duration is negative. |
| 0.4.0 | `Color` | sign_pressed_font_color | Color of the minus sign while the duration is negative. |

Colors, fonts and icons come from the theme of `Button`, `SpinBox` and `Label`.

## Property Descriptions

### days_visible
`bool` **days_visible** = `true`
- `void set_days_visible(visible: bool)`
- `bool are_days_visible()`

Shows the days field. Hidden, the days count in the next smaller visible field: 2 days show as 48 hours. No input is invalid. With all five fields hidden, the player cannot change anything and the scene dock shows a warning.

### editable
`bool` **editable** = `true`
- `void set_editable(editable: bool)`
- `bool is_editable()`

If `false`, all fields and buttons are grey and take no focus. The duration stays readable, and a script can still set it. No input is invalid.

### hours_visible
`bool` **hours_visible** = `true`
- `void set_hours_visible(visible: bool)`
- `bool are_hours_visible()`

Shows the hours field. Hidden, the hours count in the next smaller visible field: 2 hours show as 120 minutes. No input is invalid. All fields hidden: see `days_visible`.

### max_value
`TimeSpan` **max_value** = `TimeSpan(999, 23, 59, 59, 999)`
- `void set_max_value(max_value: TimeSpan)`
- `TimeSpan get_max_value()`

The longest duration the player can set. If `value` is above it, `value` becomes `max_value`. On invalid input: a duration below `min_value` gives `min_value`, without an error, as in `Range`.

### milliseconds_visible
`bool` **milliseconds_visible** = `true`
- `void set_milliseconds_visible(visible: bool)`
- `bool are_milliseconds_visible()`

Shows the milliseconds field. Hidden, the milliseconds are not shown, because there is no smaller field. For what happens to them, see `value`. No input is invalid. All fields hidden: see `days_visible`.

### min_value
`TimeSpan` **min_value** = `TimeSpan(0, 0, 0, 0, 0)`
- `void set_min_value(min_value: TimeSpan)`
- `TimeSpan get_min_value()`

The shortest duration the player can set. Below zero, the player can also set negative durations. If `value` is below it, `value` becomes `min_value`. On invalid input: a duration above `max_value` also raises `max_value` to it, without an error, as in `Range`.

### minutes_visible
`bool` **minutes_visible** = `true`
- `void set_minutes_visible(visible: bool)`
- `bool are_minutes_visible()`

Shows the minutes field. Hidden, the minutes count in the next smaller visible field: 2 minutes show as 120 seconds. No input is invalid. All fields hidden: see `days_visible`.

### seconds_visible
`bool` **seconds_visible** = `true`
- `void set_seconds_visible(visible: bool)`
- `bool are_seconds_visible()`

Shows the seconds field. Hidden, the seconds count in the milliseconds field: 2 seconds show as 2000 milliseconds. If that field is hidden too, the seconds are not shown, see `value`. No input is invalid. All fields hidden: see `days_visible`.

### value
`TimeSpan` **value** = `TimeSpan(0, 0, 0, 0, 0)`
- `void set_value(value: TimeSpan)`
- `TimeSpan get_value()`

The duration in the fields. Setting it does not emit `value_changed`. Set the limits first, then the value.

A value from a script is kept exactly, even if the fields cannot show all of it. When the player changes a field, everything smaller than the smallest visible field becomes zero: 2.4 ms become 3 ms after one step up.

On invalid input: a duration outside `min_value` and `max_value` jumps to the nearer limit, without an error and without the limit line. That line is only for the player.

## Method Descriptions

### focus_first_field
`void` **focus_first_field**()

Gives the keyboard and gamepad focus to the first visible number field. Call it when the menu opens, so a player with a gamepad can start at once. Takes no input, so nothing can be invalid. If the picker is hidden, not editable, outside the scene tree or without a visible field, nothing happens.

## Decisions

| Question | Decision | Example |
|---|---|---|
| Can a player set a negative duration? (question 1, 2026-12-19) | Only if `min_value` is below zero. | `min_value = TimeSpan.from_hours(-2)` shows the minus button. |
| Can a field be hidden? (question 2, 2026-12-19) | Yes, each on its own: `days_visible`, `hours_visible`, `minutes_visible`, `seconds_visible`, `milliseconds_visible`. The largest visible field takes the rest. | Minutes and seconds visible: 1 hour and 30 minutes show as 90 minutes. |
| What happens with 90 in the minutes field, or the up arrow at 59? (question 3, 2026-12-19) | It carries over into the next larger field. | 90 minutes become 1 hour and 30 minutes, 0 h 59 min becomes 1 h 0 min. |
| What happens outside the limits? (question 4) | Jump to the limit. The player sees the line "Longest", or "Shortest" at the lower limit. (decided by the agent, 2026-12-19) | 3 hours with a limit of 2 hours give 2 hours. |
| Does the game get every step? (question 5) | Yes, but only changes by the player, as in `ColorPicker`. In `Range`, a script also triggers the signal. (decided by the agent, 2026-12-19) | `picker.value = saved_time` while loading does not save again. |
| Who sets the size of the arrows for touch? (question 6) | The theme constant `buttons_height`, like `buttons_width` in `SpinBox`. (decided by the agent, 2026-12-19) | `picker.add_theme_constant_override("buttons_height", 44)` |
| Do the fields turn around in Arabic? (question 7) | No. (decided by the agent, 2026-12-19) | Days stay on the left. |
| Are the button and the dialog own classes? (question 8) | Yes, as `ColorPickerButton` and `LocaleDialog` are: `TimeSpanPickerButton` and `TimeSpanDialog`. (decided by the agent, 2026-12-19) | A button shows `00:25:00` and opens this picker. |
| How is the duration called? | `value`, with `min_value`, `max_value` and `value_changed`, as in `Range` and `SpinBox`. Not `time_span`: the type is not repeated in the name. (decided by the agent, 2026-12-19) | `picker.value = TimeSpan.from_minutes(25)` |
| How is a picker switched off? | `editable = false`, as in `SpinBox` and `LineEdit`. (decided by the agent, 2026-12-19) | `picker.editable = false` while the timer runs. |
| How does a menu give the picker the focus? | `focus_first_field()`, like `focus_language_list()` in `LocalePicker`. (decided by the agent, 2026-12-19) | `picker.focus_first_field()` when the menu opens. |
| What does the up arrow do on a negative duration? | It raises the number the player sees. (decided by the agent, 2026-12-19) | -2 hours become -3 hours, not -1 hour. |
| What does the minus button do at zero? | It waits for the next number. A `TimeSpan` has no minus zero. (decided by the agent, 2026-12-19) | Minus, then 2 in the hours field: -2 hours. |
| What happens to a hidden unit between two visible ones? | It counts in the next smaller visible field. (decided by the agent, 2026-12-19) | Hours and seconds visible: 90 minutes show as 1 h 1800 s. |
| What happens to a rest the player cannot see? | Kept until the player changes a field, then zero. The player gets what the fields show. (decided by the agent, 2026-12-19) | Seconds and milliseconds hidden, 00:25:30: one step up gives 00:26:00. |
| What happens with 1.5 in a field? | The old number comes back. Fields take whole numbers, the next smaller field takes the rest. (decided by the agent, 2026-12-19) | 1 hour and 30 minutes are two fields. |
| How large is the default of `max_value`? | Just under 1000 days, so the days field needs only 3 digits. (decided by the agent, 2026-12-19) | A cooldown of 1200 days needs a higher `max_value`. |
| Is the number field with its arrows a public class? | No, it stays internal. `DateTimePicker` ([#920](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/920)) uses the same one. (decided by the agent, 2026-12-19) | `PickerNumberField` is not in the list of nodes. |

## Example

**GDScript**
```gdscript
@onready var picker: TimeSpanPicker = $TimeSpanPicker

func _ready() -> void:
	picker.min_value = TimeSpan.from_minutes(1)
	picker.max_value = TimeSpan.from_hours(2)
	picker.value = TimeSpan.from_minutes(25)
	picker.days_visible = false
	picker.milliseconds_visible = false
	picker.value_changed.connect(_on_picker_value_changed)

func _on_picker_value_changed(value: TimeSpan) -> void:
	print(value)  # 00:26:00 after one click on the up arrow of the minutes
```

**C#**
```csharp
public override void _Ready()
{
    var picker = GetNode<TimeSpanPicker>(path: "TimeSpanPicker");
    picker.MinValue = Godot.TimeSpan.FromMinutes(minutes: 1);
    picker.MaxValue = Godot.TimeSpan.FromHours(hours: 2);
    picker.Value = Godot.TimeSpan.FromMinutes(minutes: 25);
    picker.DaysVisible = false;
    picker.MillisecondsVisible = false;
    picker.ValueChanged += OnPickerValueChanged;
}

private void OnPickerValueChanged(Godot.TimeSpan value)
{
    GD.Print(value);  // 00:26:00 after one click on the up arrow of the minutes
}
```

## Guides

- [Durations](Durations)
