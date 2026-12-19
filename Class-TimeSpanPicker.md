# TimeSpanPicker

> **Status:** 🟡 Planned · Contract: [#973](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/973) · Version: 0.4.0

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
10\. [Open Names](#open-names)<br>
&emsp;10.1\. [Names](#names)<br>
&emsp;10.2\. [Behaviour](#behaviour)
<!-- /toc -->

## Responsibility

- **Does:** lets a player set one duration within limits, and reports each change.
- **Does not:** store, calculate or format a duration (that is [TimeSpan](Class-TimeSpan)), pick a date or a time of day (`DateTimePicker`, [#920](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/920)), count down (`Timer`) or open itself in a popup or dialog (see [Open Names](#open-names)).
- **Used by:** game menus and the user's scripts.
- **Data model:** none of its own. It holds three `TimeSpan` values ([#972](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/972)): the value and its two limits.

## Description

Use `TimeSpanPicker` in a menu where the player sets a duration, such as a timer of 25 minutes or the length of a match. It has fields for days, hours, minutes, seconds and milliseconds, each with an arrow above and below. The sketch is in [#980](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/980).

Everything on this page is a proposal, except the answers under [Decisions](#decisions). "Question 2" means question 2 of #980.

- **Carry over:** 90 in the minutes field becomes 1 hour and 30 minutes. The up arrow at 59 minutes goes to the next hour.
- **Limits:** a typed number outside the limits jumps to the limit, and a line below says so: "Longest: 02:00:00". An arrow that would leave the limits is grey.
- **Hidden fields:** a hidden unit counts in the next smaller visible field. If there is none, it is not shown. With only minutes and seconds, 1 hour and 30 minutes show as 90 minutes.
- **Wrong text:** letters, a minus or an empty field bring the old number back.
- **Negative:** a button with a minus sign is in front of the fields, only if `min_value` is below zero. The arrows change the number you see: up makes -2 hours to -3 hours.
- **Languages:** unit names, tooltips and the limit line are English and go through the translations of the game. The fields keep their order in languages written from right to left.

Like every control in the scene tree, use it only on the main thread. From another thread, use `call_deferred()`. It works the same on all platforms and on the web.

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
    var picker = GetNode<TimeSpanPicker>("TimeSpanPicker");
    picker.MinValue = Godot.TimeSpan.FromMinutes(1);
    picker.MaxValue = Godot.TimeSpan.FromHours(2);
    picker.Value = Godot.TimeSpan.FromMinutes(25);
    picker.DaysVisible = false;
    picker.MillisecondsVisible = false;
    picker.ValueChanged += OnPickerValueChanged;
}

private void OnPickerValueChanged(Godot.TimeSpan value)
{
    GD.Print(value);  // 00:26:00 after one click on the up arrow of the minutes
}
```

## Properties

| Type | Name | Default |
|---|---|---|
| `bool` | [days_visible](#days_visible) | `true` |
| `bool` | [editable](#editable) | `true` |
| `bool` | [hours_visible](#hours_visible) | `true` |
| `TimeSpan` | [max_value](#max_value) | `TimeSpan(999, 23, 59, 59, 999)` |
| `bool` | [milliseconds_visible](#milliseconds_visible) | `true` |
| `TimeSpan` | [min_value](#min_value) | `TimeSpan(0, 0, 0, 0, 0)` |
| `bool` | [minutes_visible](#minutes_visible) | `true` |
| `bool` | [seconds_visible](#seconds_visible) | `true` |
| `TimeSpan` | [value](#value) | `TimeSpan(0, 0, 0, 0, 0)` |

## Methods

| Return | Signature |
|---|---|
| `void` | [focus_first_field](#focus_first_field)() |

## Signals

### value_changed(value: `TimeSpan`)

Emitted each time the player changes the duration: on every arrow step, also while an arrow is held, and when a typed number is confirmed with Enter or by leaving the field. `value` is the new duration, already within the limits. Not emitted when a script sets a property, or when the duration stays the same.

## Theme Properties

| Type | Name | Default | Description |
|---|---|---|---|
| `int` | buttons_height | `32` | Minimum height of the arrow buttons in pixels. Use 44 for touch. On invalid input: a negative number counts as 0, the buttons are then as high as their icon needs. |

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

## Open Names

Every name and behaviour below waits for my confirmation.

### Names

| Proposal | Alternative | Why, and what it depends on |
|---|---|---|
| `value` | `time_span`, like `color` in `ColorPicker` and `locale` in `LocalePicker` | As in `Range` and `SpinBox`. It fits `min_value` and `max_value`, and the type is not repeated in the name. `DateTimePicker` (#920) should use the same name. |
| `value_changed` | `time_span_changed`, like `color_changed` | As in `Range`. Follows the name of `value`. Question 5. |
| `min_value` | `min_time_span` | As in `Range`. Questions 1 and 4. |
| `max_value` | `max_time_span` | As in `Range`. Question 4. |
| `editable` | `disabled`, as in `BaseButton` | As in `SpinBox` and `LineEdit`. |
| `focus_first_field()` | no method, `grab_focus()` passes the focus on | As `focus_language_list()` in `LocalePicker`. Not in the mockup yet. |
| `buttons_height` | `button_size` | Fits `buttons_width` in `SpinBox`. Question 6. |

### Behaviour

| Question | Recommendation | Example |
|---|---|---|
| What does the up arrow do on a negative duration? (not in the mockup) | It raises the number the player sees. | -2 hours become -3 hours, not -1 hour. |
| What happens to a hidden unit between two visible ones? (not in the mockup) | It counts in the next smaller visible field. | Hours and seconds visible: 90 minutes show as 1 h 1800 s. |
| What happens to a rest the player cannot see? (not in the mockup) | Kept until the player changes a field, then zero. The player gets what the fields show. | Seconds and milliseconds hidden, 00:25:30: one step up gives 00:26:00. |
| What happens outside the limits? (question 4) | Jump to the limit. The player sees the line "Longest", or "Shortest" at the lower limit. "Shortest" is not in the mockup yet. | 3 hours with a limit of 2 hours give 2 hours. |
| How large is the default of `max_value`? (not in the mockup) | Just under 1000 days, so the days field needs only 3 digits. Alternative: the largest `TimeSpan`, about 292,000 years. | A cooldown of 1200 days needs a higher `max_value`. |
| Does the game get every step? (question 5) | Yes. Only changes by the player, as in `ColorPicker`. In `Range`, a script also triggers the signal. | `picker.value = saved_time` while loading does not save again. |
| Do the fields turn around in Arabic? (question 7) | No. | Days stay on the left. |
| Are the button and the dialog own classes? (question 8) | Yes, as `ColorPickerButton` and `LocaleDialog` are. They would join this contract: `TimeSpanPickerButton` and `TimeSpanDialog`. No pages until question 8 is answered. | A button shows `00:25:00` and opens this picker. |
| Is the number field with its arrows a public class? (not in the mockup) | No, it stays internal. `DateTimePicker` uses the same one. | `PickerNumberField` is not in the list of nodes. |
