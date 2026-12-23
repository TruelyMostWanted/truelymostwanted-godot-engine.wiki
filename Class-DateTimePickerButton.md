# DateTimePickerButton

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#920](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/920)

**Inherits:** [Button](https://docs.godotengine.org/en/stable/classes/class_button.html) < [BaseButton](https://docs.godotengine.org/en/stable/classes/class_basebutton.html) < [Control](https://docs.godotengine.org/en/stable/classes/class_control.html)

A button that shows a date and opens a [DateTimePicker](Class-DateTimePicker) in a popup.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Signals](#signals)<br>
&emsp;5.1\. [popup_closed()](#popup_closed)<br>
&emsp;5.2\. [value_changed(value: `DateTime`)](#value_changedvalue-datetime)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [clear_button_visible](#clear_button_visible)<br>
&emsp;6.2\. [date_visible](#date_visible)<br>
&emsp;6.3\. [first_weekday](#first_weekday)<br>
&emsp;6.4\. [max_value](#max_value)<br>
&emsp;6.5\. [min_value](#min_value)<br>
&emsp;6.6\. [now_button_visible](#now_button_visible)<br>
&emsp;6.7\. [offset_minutes](#offset_minutes)<br>
&emsp;6.8\. [placeholder_text](#placeholder_text)<br>
&emsp;6.9\. [seconds_visible](#seconds_visible)<br>
&emsp;6.10\. [text_format](#text_format)<br>
&emsp;6.11\. [time_visible](#time_visible)<br>
&emsp;6.12\. [twelve_hour_clock](#twelve_hour_clock)<br>
&emsp;6.13\. [value](#value)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [get_picker](#get_picker)<br>
&emsp;7.2\. [get_popup](#get_popup)<br>
8\. [Decisions](#decisions)<br>
9\. [Example](#example)<br>
10\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** shows one date as text and opens a popup to change it.
- **Does not:** have a calendar of its own (that is [DateTimePicker](Class-DateTimePicker)), wait for OK (that is [DateTimeDialog](Class-DateTimeDialog)) or calculate and format a date (that is [DateTime](Class-DateTime)).
- **Used by:** game menus, the user's scripts and the inspector.
- **Data model:** none of its own. It holds three `DateTime` values: the value and its two limits.

## Description

Use `DateTimePickerButton` where a calendar takes too much room, such as one row in a menu. It relates to `DateTimePicker` as `ColorPickerButton` to `ColorPicker`. The sketch is in [#982](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/982).

- **Text:** the button writes `text` itself each time `value` changes, before `value_changed`. Choose the format with `text_format`. `text` is therefore not in the inspector, as with `OptionButton`.
- **Popup:** opens below the button, or above it if there is no room. The picked day gets the focus. If the window is too small, the picker scrolls.
- **Keep the date:** a click outside closes the popup, and so does Enter or gamepad A on the picked day or in a time field. Enter or A on another day picks it first. With the time hidden, picking a day closes at once. After a jump to a limit, Enter and A leave it open once, so the player sees the line with the limit.
- **Take it back:** Esc or gamepad B closes the popup and brings back the date from before it opened.
- **Gamepad:** in the time fields, Up and Down change the number at once and Left and Right go to the next field, as in `TimeSpanPickerButton`.
- **Switch off:** `disabled`, as with every button.

Like every control in the scene tree, use it only on the main thread. From another thread, use `call_deferred()`. It works the same on all platforms and on the web.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `HorizontalAlignment` | alignment = `0` (left, overrides `Button`) |
| 0.4.0 | `bool` | [clear_button_visible](#clear_button_visible) = `false` |
| 0.4.0 | `bool` | [date_visible](#date_visible) = `true` |
| 0.4.0 | `Time.Weekday` | [first_weekday](#first_weekday) = `1` |
| 0.4.0 | `HorizontalAlignment` | icon_alignment = `2` (right, overrides `Button`) |
| 0.4.0 | `DateTime` | [max_value](#max_value) = `DateTime()` |
| 0.4.0 | `DateTime` | [min_value](#min_value) = `DateTime()` |
| 0.4.0 | `bool` | [now_button_visible](#now_button_visible) = `true` |
| 0.4.0 | `int` | [offset_minutes](#offset_minutes) = `DateTime.LOCAL_TIME` |
| 0.4.0 | `String` | [placeholder_text](#placeholder_text) = `"Pick a date"` |
| 0.4.0 | `bool` | [seconds_visible](#seconds_visible) = `false` |
| 0.4.0 | `String` | [text_format](#text_format) = `""` |
| 0.4.0 | `bool` | [time_visible](#time_visible) = `true` |
| 0.4.0 | `bool` | toggle_mode = `true` (overrides `BaseButton`) |
| 0.4.0 | `bool` | [twelve_hour_clock](#twelve_hour_clock) = `false` |
| 0.4.0 | `DateTime` | [value](#value) = `DateTime()` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `DateTimePicker` | [get_picker](#get_picker)() |
| 0.4.0 | `PopupPanel` | [get_popup](#get_popup)() |

## Signals

### popup_closed()

Emitted when the popup closes, whether the player kept the date or took it back. Use it to save once instead of on every step.

### value_changed(value: `DateTime`)

Emitted each time the player changes the date in the popup, see [DateTimePicker.value_changed](Class-DateTimePicker#value_changedvalue-datetime). Also emitted when Esc or gamepad B brings back another date, before `popup_closed`. Not emitted when a script sets a property.

## Property Descriptions

### clear_button_visible
`bool` **clear_button_visible** = `false`
- `void set_clear_button_visible(visible: bool)`
- `bool is_clear_button_visible()`

Shows a Clear button, with which the player goes back to "no date", for example for a birthday, see [DateTimePicker.clear_button_visible](Class-DateTimePicker#clear_button_visible). No input is invalid.

### date_visible
`bool` **date_visible** = `true`
- `void set_date_visible(visible: bool)`
- `bool is_date_visible()`

Shows the calendar, see [DateTimePicker.date_visible](Class-DateTimePicker#date_visible). No input is invalid.

### first_weekday
`Time.Weekday` **first_weekday** = `1`
- `void set_first_weekday(weekday: Time.Weekday)`
- `Time.Weekday get_first_weekday()`

The first column of the calendar, see [DateTimePicker.first_weekday](Class-DateTimePicker#first_weekday). On invalid input: a number outside 0 to 6 changes nothing, with an error.

### max_value
`DateTime` **max_value** = `DateTime()`
- `void set_max_value(max_value: DateTime)`
- `DateTime get_max_value()`

The latest date the player can pick, see [DateTimePicker.max_value](Class-DateTimePicker#max_value). Empty means no limit. On invalid input: a date before `min_value` gives `min_value`, without an error.

### min_value
`DateTime` **min_value** = `DateTime()`
- `void set_min_value(min_value: DateTime)`
- `DateTime get_min_value()`

The earliest date the player can pick, see [DateTimePicker.min_value](Class-DateTimePicker#min_value). Empty means no limit. On invalid input: a date after `max_value` also raises `max_value` to it, without an error.

### now_button_visible
`bool` **now_button_visible** = `true`
- `void set_now_button_visible(visible: bool)`
- `bool is_now_button_visible()`

Shows the Now button, which takes the current date and time, within the limits, see [DateTimePicker.now_button_visible](Class-DateTimePicker#now_button_visible). No input is invalid.

### offset_minutes
`int` **offset_minutes** = `DateTime.LOCAL_TIME`
- `void set_offset_minutes(offset_minutes: int)`
- `int get_offset_minutes()`

The time zone the player sees, as in [DateTime](Class-DateTime#description), see [DateTimePicker.offset_minutes](Class-DateTimePicker#offset_minutes). The text uses it too. On invalid input: an offset that no zone has changes nothing, with an error.

### placeholder_text
`String` **placeholder_text** = `"Pick a date"`
- `void set_placeholder_text(text: String)`
- `String get_placeholder_text()`

The text while there is no date. Goes through the translations of the game. No input is invalid.

### seconds_visible
`bool` **seconds_visible** = `false`
- `void set_seconds_visible(visible: bool)`
- `bool are_seconds_visible()`

Shows a third field for the seconds, see [DateTimePicker.seconds_visible](Class-DateTimePicker#seconds_visible). No input is invalid.

### text_format
`String` **text_format** = `""`
- `void set_text_format(format: String)`
- `String get_text_format()`

The format of the text on the button, with the letters of [DateTime.format](Class-DateTime#format). Empty means automatic: `24 December 2026, 18:30`, only the visible parts, and `6:30 PM` with `twelve_hour_clock`. On invalid input such as `"HH:xx"`: an error, the button shows the fixed text of `to_text()` in the zone of `offset_minutes`.

### time_visible
`bool` **time_visible** = `true`
- `void set_time_visible(visible: bool)`
- `bool is_time_visible()`

Shows the fields for hour and minute, see [DateTimePicker.time_visible](Class-DateTimePicker#time_visible). No input is invalid.

### twelve_hour_clock
`bool` **twelve_hour_clock** = `false`
- `void set_twelve_hour_clock(enabled: bool)`
- `bool is_twelve_hour_clock()`

Shows 6:30 PM instead of 18:30, with a button for AM and PM, see [DateTimePicker.twelve_hour_clock](Class-DateTimePicker#twelve_hour_clock). No input is invalid.

### value
`DateTime` **value** = `DateTime()`
- `void set_value(value: DateTime)`
- `DateTime get_value()`

The date on the button, or an empty one. Setting it changes the text and does not emit `value_changed`. If the popup is open, its calendar follows. Esc still brings back the date from before the popup opened.

On invalid input: a date outside `min_value` and `max_value` jumps to the nearer limit, without an error.

## Method Descriptions

### get_picker
`DateTimePicker` **get_picker**()

Returns the `DateTimePicker` in the popup, for example to set its theme. The button creates it on the first call or the first click. It belongs to the button: do not free it. Set the date, the limits and the visible parts on the button, not on the picker: the button overwrites them. Takes no input, so nothing can be invalid.

### get_popup
`PopupPanel` **get_popup**()

Returns the popup, for example to close it with `get_popup().hide()`, which keeps the date. It belongs to the button: do not free it. Takes no input, so nothing can be invalid.

## Decisions

| Question | Decision | Example |
|---|---|---|
| Why an own class? (question 5 of #982) | As `ColorPickerButton` and `TimeSpanPickerButton`: the most common place is one row in a menu. (decided by the agent, 2026-12-19) | `24 December 2026, 18:30` in a row. |
| How do I choose the text? | With `text_format`. `TimeSpanPickerButton` has none, because a part of a duration would mislead. A date is written differently in every country. (decided by the agent, 2026-12-19) | `button.text_format = "MMMM d, yyyy, h:mm tt"` |
| What does an empty button say? | `placeholder_text`, named as in `LineEdit`. (decided by the agent, 2026-12-19) | `button.placeholder_text = "Your birthday"` |
| When does the popup close by itself? | With the time hidden, on the picked day. Otherwise the player still needs the clock. (decided by the agent, 2026-12-19) | A birthday needs one click. |
| When does the game get the date? | On every step, as with `TimeSpanPickerButton`. `popup_closed` tells the end. (decided by the agent, 2026-12-19) | Save in `popup_closed`. |

## Example

**GDScript**
```gdscript
@onready var button: DateTimePickerButton = $DateTimePickerButton

func _ready() -> void:
	button.min_value = DateTime.now()
	button.text_format = "d MMM, HH:mm"
	button.value = DateTime(2026, 12, 24, 18, 30, 0)  # the button shows "24 Dec, 18:30"
	button.value_changed.connect(func(value: DateTime) -> void: print(value))
```

**C#**
```csharp
public override void _Ready()
{
    var button = GetNode<DateTimePickerButton>(path: "DateTimePickerButton");
    button.MinValue = Godot.DateTime.Now();
    button.TextFormat = "d MMM, HH:mm";
    button.Value = new Godot.DateTime(year: 2026, month: 12, day: 24, hour: 18, minute: 30, second: 0);  // the button shows "24 Dec, 18:30"
    button.ValueChanged += (value) => GD.Print(value);
}
```

## Guides

- [Dates and Times](Dates-And-Times)
