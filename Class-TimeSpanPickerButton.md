# TimeSpanPickerButton

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#966](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/966)

**Inherits:** [Button](https://docs.godotengine.org/en/stable/classes/class_button.html) < [BaseButton](https://docs.godotengine.org/en/stable/classes/class_basebutton.html) < [Control](https://docs.godotengine.org/en/stable/classes/class_control.html)

A button that shows a duration and opens a [TimeSpanPicker](Class-TimeSpanPicker) in a popup.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Signals](#signals)<br>
&emsp;5.1\. [popup_closed()](#popup_closed)<br>
&emsp;5.2\. [value_changed(value: `TimeSpan`)](#value_changedvalue-timespan)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [days_visible](#days_visible)<br>
&emsp;6.2\. [hours_visible](#hours_visible)<br>
&emsp;6.3\. [max_value](#max_value)<br>
&emsp;6.4\. [milliseconds_visible](#milliseconds_visible)<br>
&emsp;6.5\. [min_value](#min_value)<br>
&emsp;6.6\. [minutes_visible](#minutes_visible)<br>
&emsp;6.7\. [seconds_visible](#seconds_visible)<br>
&emsp;6.8\. [value](#value)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [get_picker](#get_picker)<br>
&emsp;7.2\. [get_popup](#get_popup)<br>
8\. [Decisions](#decisions)<br>
9\. [Example](#example)<br>
10\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** shows one duration as text and opens a popup to change it.
- **Does not:** have fields of its own (that is [TimeSpanPicker](Class-TimeSpanPicker)), wait for OK (that is [TimeSpanDialog](Class-TimeSpanDialog)) or calculate and format a duration (that is [TimeSpan](Class-TimeSpan)).
- **Used by:** game menus and the user's scripts.
- **Data model:** none of its own. It holds three `TimeSpan` values ([#972](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/972)): the value and its two limits.

## Description

Use `TimeSpanPickerButton` where five number fields take too much room, such as a row in a settings menu. It relates to `TimeSpanPicker` as `ColorPickerButton` to `ColorPicker`. The sketch is in [#980](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/980).

- **Text:** the button writes `text` itself, with `TimeSpan.to_text()`: `00:25:00`. It does so each time `value` changes, before `value_changed`. `text` is therefore not in the inspector, as with `OptionButton`. For your own words, set `text` after you set `value`, and again in `value_changed`.
- **Popup:** opens below the button, or above it if there is no room. The first visible field gets the focus. If the window is narrower than the picker, the fields scroll sideways.
- **Keep the duration:** Enter, gamepad A or a click outside closes the popup. After a jump to a limit, Enter and A leave it open once, so the player sees the line with the limit.
- **Take it back:** Esc or gamepad B closes the popup and brings back the duration from before it opened.
- **Gamepad:** in the popup, Up and Down change the number at once and Left and Right go to the next field. On the minus button, A switches the sign.
- **Switch off:** `disabled`, as with every button.

Like every control in the scene tree, use it only on the main thread. From another thread, use `call_deferred()`. It works the same on all platforms and on the web.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `bool` | [days_visible](#days_visible) = `true` |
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
| 0.4.0 | `TimeSpanPicker` | [get_picker](#get_picker)() |
| 0.4.0 | `PopupPanel` | [get_popup](#get_popup)() |

## Signals

### popup_closed()

Emitted when the popup closes, whether the player kept the duration or took it back. Use it to save once instead of on every step.

### value_changed(value: `TimeSpan`)

Emitted each time the player changes the duration in the popup, see [TimeSpanPicker.value_changed](Class-TimeSpanPicker#value_changedvalue-timespan). Also emitted when Esc or gamepad B brings back another duration, before `popup_closed`. Not emitted when a script sets a property.

## Property Descriptions

### days_visible
`bool` **days_visible** = `true`
- `void set_days_visible(visible: bool)`
- `bool are_days_visible()`

Shows the days field, see [TimeSpanPicker.days_visible](Class-TimeSpanPicker#days_visible). No input is invalid.

### hours_visible
`bool` **hours_visible** = `true`
- `void set_hours_visible(visible: bool)`
- `bool are_hours_visible()`

Shows the hours field, see [TimeSpanPicker.hours_visible](Class-TimeSpanPicker#hours_visible). No input is invalid.

### max_value
`TimeSpan` **max_value** = `TimeSpan(999, 23, 59, 59, 999)`
- `void set_max_value(max_value: TimeSpan)`
- `TimeSpan get_max_value()`

The longest duration the player can set, see [TimeSpanPicker.max_value](Class-TimeSpanPicker#max_value). If `value` is above it, `value` becomes `max_value`. On invalid input: a duration below `min_value` gives `min_value`, without an error.

### milliseconds_visible
`bool` **milliseconds_visible** = `true`
- `void set_milliseconds_visible(visible: bool)`
- `bool are_milliseconds_visible()`

Shows the milliseconds field, see [TimeSpanPicker.milliseconds_visible](Class-TimeSpanPicker#milliseconds_visible). No input is invalid.

### min_value
`TimeSpan` **min_value** = `TimeSpan(0, 0, 0, 0, 0)`
- `void set_min_value(min_value: TimeSpan)`
- `TimeSpan get_min_value()`

The shortest duration the player can set, see [TimeSpanPicker.min_value](Class-TimeSpanPicker#min_value). Below zero, the player can also set negative durations. On invalid input: a duration above `max_value` also raises `max_value` to it, without an error.

### minutes_visible
`bool` **minutes_visible** = `true`
- `void set_minutes_visible(visible: bool)`
- `bool are_minutes_visible()`

Shows the minutes field, see [TimeSpanPicker.minutes_visible](Class-TimeSpanPicker#minutes_visible). No input is invalid.

### seconds_visible
`bool` **seconds_visible** = `true`
- `void set_seconds_visible(visible: bool)`
- `bool are_seconds_visible()`

Shows the seconds field, see [TimeSpanPicker.seconds_visible](Class-TimeSpanPicker#seconds_visible). No input is invalid.

### value
`TimeSpan` **value** = `TimeSpan(0, 0, 0, 0, 0)`
- `void set_value(value: TimeSpan)`
- `TimeSpan get_value()`

The duration on the button. Setting it changes the text and does not emit `value_changed`. If the popup is open, its fields follow. Esc still brings back the duration from before the popup opened.

On invalid input: a duration outside `min_value` and `max_value` jumps to the nearer limit, without an error.

## Method Descriptions

### get_picker
`TimeSpanPicker` **get_picker**()

Returns the `TimeSpanPicker` in the popup, for example to set its theme. The button creates it on the first call or the first click. It belongs to the button: do not free it. Set the duration, the limits and the fields on the button, not on the picker: the button overwrites them. Takes no input, so nothing can be invalid.

### get_popup
`PopupPanel` **get_popup**()

Returns the popup, for example to close it with `get_popup().hide()`, which keeps the duration. It belongs to the button: do not free it. Takes no input, so nothing can be invalid.

## Decisions

| Question | Decision | Example |
|---|---|---|
| Why an own class? (question 8 of #980) | As `ColorPickerButton`: the most common place for a picker is one row in a menu. (decided by the agent, 2026-12-19) | `00:25:00` in a settings row. |
| Are limits and fields on the button too? | Yes, so they can be set in the inspector without a script. (decided by the agent, 2026-12-19) | `button.days_visible = false` |
| How do I show my own text? | Write `text` yourself. No format property: `"mm:ss"` would show 90 minutes as 30:00, because `mm` is only one part. (decided by the agent, 2026-12-19) | `button.text = "%d min" % button.value.total_minutes` |
| When does the game get the duration? (question 5 of #980) | On every step, as with `ColorPickerButton`. `popup_closed` tells the end. (decided by the agent, 2026-12-19) | Save in `popup_closed`. |
| How does a player with a gamepad finish? | A closes and keeps, B closes and takes back. So A does not start a change here, the number can be changed at once. (decided by the agent, 2026-12-19) | A, Up, Up, A: two minutes more. |
| Is there a signal when the picker is created, as `picker_created`? | No. `get_picker()` creates it when you need it. (decided by the agent, 2026-12-19) | `button.get_picker().theme = my_theme` |

## Example

**GDScript**
```gdscript
@onready var button: TimeSpanPickerButton = $TimeSpanPickerButton

func _ready() -> void:
	button.max_value = TimeSpan.from_hours(2)
	button.value = TimeSpan.from_minutes(25)
	button.days_visible = false
	button.milliseconds_visible = false
	button.value_changed.connect(_on_button_value_changed)

func _on_button_value_changed(value: TimeSpan) -> void:
	print(value)  # 00:26:00 after one click on the up arrow of the minutes
```

**C#**
```csharp
public override void _Ready()
{
    var button = GetNode<TimeSpanPickerButton>(path: "TimeSpanPickerButton");
    button.MaxValue = Godot.TimeSpan.FromHours(hours: 2);
    button.Value = Godot.TimeSpan.FromMinutes(minutes: 25);
    button.DaysVisible = false;
    button.MillisecondsVisible = false;
    button.ValueChanged += OnButtonValueChanged;
}

private void OnButtonValueChanged(Godot.TimeSpan value)
{
    GD.Print(value);  // 00:26:00 after one click on the up arrow of the minutes
}
```

## Guides

- [Durations](Durations)
