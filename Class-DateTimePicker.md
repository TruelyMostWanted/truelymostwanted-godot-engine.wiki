# DateTimePicker

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#920](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/920)

**Inherits:** [VBoxContainer](https://docs.godotengine.org/en/stable/classes/class_vboxcontainer.html) < [BoxContainer](https://docs.godotengine.org/en/stable/classes/class_boxcontainer.html) < [Container](https://docs.godotengine.org/en/stable/classes/class_container.html) < [Control](https://docs.godotengine.org/en/stable/classes/class_control.html)

A control with a calendar and a clock, for the player to pick a date and a time.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Signals](#signals)<br>
&emsp;5.1\. [value_changed(value: `DateTime`)](#value_changedvalue-datetime)<br>
6\. [Theme Properties](#theme-properties)<br>
7\. [Property Descriptions](#property-descriptions)<br>
&emsp;7.1\. [clear_button_visible](#clear_button_visible)<br>
&emsp;7.2\. [date_visible](#date_visible)<br>
&emsp;7.3\. [editable](#editable)<br>
&emsp;7.4\. [first_weekday](#first_weekday)<br>
&emsp;7.5\. [max_value](#max_value)<br>
&emsp;7.6\. [min_value](#min_value)<br>
&emsp;7.7\. [now_button_visible](#now_button_visible)<br>
&emsp;7.8\. [offset_minutes](#offset_minutes)<br>
&emsp;7.9\. [seconds_visible](#seconds_visible)<br>
&emsp;7.10\. [time_visible](#time_visible)<br>
&emsp;7.11\. [twelve_hour_clock](#twelve_hour_clock)<br>
&emsp;7.12\. [value](#value)<br>
8\. [Method Descriptions](#method-descriptions)<br>
&emsp;8.1\. [focus_first_field](#focus_first_field)<br>
9\. [Decisions](#decisions)<br>
10\. [Example](#example)<br>
11\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** lets a player pick one date and time within limits, and reports each change.
- **Does not:** store, calculate or format a date (that is [DateTime](Class-DateTime)), set a duration (that is [TimeSpanPicker](Class-TimeSpanPicker)) or open itself in a popup or dialog (that is [DateTimePickerButton](Class-DateTimePickerButton) and [DateTimeDialog](Class-DateTimeDialog)).
- **Used by:** game menus, the user's scripts, `DateTimePickerButton` and `DateTimeDialog`.
- **Data model:** none of its own. It holds three `DateTime` values: the value and its two limits.

## Description

Use `DateTimePicker` in a menu where the player picks a moment, such as the start of an event. To save room, take [DateTimePickerButton](Class-DateTimePickerButton), which opens the same calendar in a popup, or [DateTimeDialog](Class-DateTimeDialog), which reports the date only on OK. The sketch is in [#982](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/982).

- **Empty:** without a date, no day is marked and the time shows `--`. A picked day starts at 00:00. A time without a day means today.
- **Calendar:** the arrows, the month and the year only change the page. The date changes when the player picks a day. Days of the months before and after can be picked too.
- **Carry over:** 90 in the minutes field is 1 hour and 30 minutes later. The up arrow at 23:59 goes to the next day. With the calendar hidden, the day stays.
- **Limits:** a time outside the limits jumps to the limit, and a line below says so until the next change: "Earliest: 24 December 2026, 18:00" or "Latest: ...". Days and arrows that would leave the limits are grey. The line appears only if the player sees a difference.
- **Wrong text:** letters, a minus, a fraction or an empty field bring the old number back, without an error in the console.
- **Clock changes:** 02:30 in the night when the clock jumps to 03:00 becomes 03:30.
- **Input:** mouse, touch, keyboard and gamepad. Arrow keys or D-pad go through the days, Enter or A picks one, Page Up and Page Down or L1 and R1 change the month. The time fields work as in `TimeSpanPicker`. A screen reader reads the whole date of a day.
- **Languages:** all words are English and go through the translations of the game, also "December" and "Mo". From right to left, the calendar is mirrored, 18:30 stays 18:30.

Like every control in the scene tree, use it only on the main thread. From another thread, use `call_deferred()`. It works the same on all platforms and on the web.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `bool` | [clear_button_visible](#clear_button_visible) = `false` |
| 0.4.0 | `bool` | [date_visible](#date_visible) = `true` |
| 0.4.0 | `bool` | [editable](#editable) = `true` |
| 0.4.0 | `Time.Weekday` | [first_weekday](#first_weekday) = `1` |
| 0.4.0 | `DateTime` | [max_value](#max_value) = `DateTime()` |
| 0.4.0 | `DateTime` | [min_value](#min_value) = `DateTime()` |
| 0.4.0 | `bool` | [now_button_visible](#now_button_visible) = `true` |
| 0.4.0 | `int` | [offset_minutes](#offset_minutes) = `DateTime.LOCAL_TIME` |
| 0.4.0 | `bool` | [seconds_visible](#seconds_visible) = `false` |
| 0.4.0 | `bool` | [time_visible](#time_visible) = `true` |
| 0.4.0 | `bool` | [twelve_hour_clock](#twelve_hour_clock) = `false` |
| 0.4.0 | `DateTime` | [value](#value) = `DateTime()` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `void` | [focus_first_field](#focus_first_field)() |

## Signals

### value_changed(value: `DateTime`)

Emitted each time the player changes the date: on a picked day, on every arrow step, also while an arrow is held, when a typed number is confirmed, and by the buttons AM/PM, Now and Clear. `value` is the new date, already within the limits, and empty after Clear. Not emitted when only the page of the calendar changes, when a script sets a property, or when the date stays the same.

## Theme Properties

| Version | Type | Name | Description |
|---|---|---|---|
| 0.4.0 | `int` | buttons_height = `24` | Minimum height of days, arrows and the buttons of the month in pixels, as in `TimeSpanPicker`. Use 44 for touch. On invalid input: a negative number counts as 0, the buttons are then as high as their text needs. |
| 0.4.0 | `int` | weekday_font_size = `13` | Font size of the weekdays above the days. |
| 0.4.0 | `StyleBox` | day_picked | Background of the picked day. |
| 0.4.0 | `Color` | day_picked_font_color | Color of the number of the picked day. |
| 0.4.0 | `StyleBox` | day_today | Frame of the current day. |

Colors, fonts and icons come from the theme of `Button`, `OptionButton`, `SpinBox` and `Label`.

## Property Descriptions

### clear_button_visible
`bool` **clear_button_visible** = `false`
- `void set_clear_button_visible(visible: bool)`
- `bool is_clear_button_visible()`

Shows a Clear button, with which the player goes back to "no date", for example for a birthday. No input is invalid.

### date_visible
`bool` **date_visible** = `true`
- `void set_date_visible(visible: bool)`
- `bool is_date_visible()`

Shows the calendar. Hidden, the player sets only a time, for example an alarm: the day stays as it is, and 23:59 plus one minute is 00:00 of the same day. An empty date becomes today when the player sets the time. No input is invalid. With date and time hidden, the player cannot change anything and the scene dock shows a warning.

### editable
`bool` **editable** = `true`
- `void set_editable(editable: bool)`
- `bool is_editable()`

If `false`, all days, fields and buttons are grey and take no focus. The date stays readable, and a script can still set it. No input is invalid.

### first_weekday
`Time.Weekday` **first_weekday** = `1`
- `void set_first_weekday(weekday: Time.Weekday)`
- `Time.Weekday get_first_weekday()`

The first column of the calendar. The default is `Time.WEEKDAY_MONDAY`, use `Time.WEEKDAY_SUNDAY` for players in the USA. On invalid input: a number outside 0 to 6 changes nothing, with an error.

### max_value
`DateTime` **max_value** = `DateTime()`
- `void set_max_value(max_value: DateTime)`
- `DateTime get_max_value()`

The latest date the player can pick. Empty means no limit. If `value` is later, `value` becomes `max_value`, an empty `value` stays empty. On invalid input: a date before `min_value` gives `min_value`, without an error, as in `Range`.

### min_value
`DateTime` **min_value** = `DateTime()`
- `void set_min_value(min_value: DateTime)`
- `DateTime get_min_value()`

The earliest date the player can pick. Empty means no limit. If `value` is earlier, `value` becomes `min_value`, an empty `value` stays empty. On invalid input: a date after `max_value` also raises `max_value` to it, without an error, as in `Range`.

### now_button_visible
`bool` **now_button_visible** = `true`
- `void set_now_button_visible(visible: bool)`
- `bool is_now_button_visible()`

Shows the Now button, which takes the current date and time, within the limits. Without the time it is called Today. No input is invalid.

### offset_minutes
`int` **offset_minutes** = `DateTime.LOCAL_TIME`
- `void set_offset_minutes(offset_minutes: int)`
- `int get_offset_minutes()`

The time zone the player sees, as in [DateTime](Class-DateTime#description). Set `DateTime.UTC` for a birthday, so it is the same day for everybody. The inspector offers Local Time and UTC, a script can set any other offset. `value` stays the same moment when you change it. On invalid input: an offset that no zone has changes nothing, with an error.

### seconds_visible
`bool` **seconds_visible** = `false`
- `void set_seconds_visible(visible: bool)`
- `bool are_seconds_visible()`

Shows a third field for the seconds. Has no effect while `time_visible` is `false`. No input is invalid.

### time_visible
`bool` **time_visible** = `true`
- `void set_time_visible(visible: bool)`
- `bool is_time_visible()`

Shows the fields for hour and minute. Hidden, the player picks only a day, and the time becomes 00:00. No input is invalid. With date and time hidden: see `date_visible`.

### twelve_hour_clock
`bool` **twelve_hour_clock** = `false`
- `void set_twelve_hour_clock(enabled: bool)`
- `bool is_twelve_hour_clock()`

Shows 6:30 PM instead of 18:30, with a button for AM and PM. A typed 18 also becomes 6 PM. No input is invalid.

### value
`DateTime` **value** = `DateTime()`
- `void set_value(value: DateTime)`
- `DateTime get_value()`

The picked date, or an empty one. Setting it does not emit `value_changed`, and the calendar shows its month. Set the limits first, then the value.

A value from a script is kept exactly, even if the fields cannot show all of it. When the player changes something, everything smaller than the smallest visible field becomes zero.

On invalid input: a date outside `min_value` and `max_value` jumps to the nearer limit, without an error and without the limit line. That line is only for the player.

## Method Descriptions

### focus_first_field
`void` **focus_first_field**()

Gives the keyboard and gamepad focus to the picked day. Without a date it goes to today, with the calendar hidden to the hour. Call it when the menu opens, so a player with a gamepad can start at once. Takes no input, so nothing can be invalid. If the picker is hidden, not editable, outside the scene tree or shows nothing, nothing happens.

## Decisions

| Question | Decision | Example |
|---|---|---|
| Can the date be empty? (question 1 of #982) | Yes, with an empty `DateTime`. The player gets a Clear button only if the game wants it. (decided by the agent, 2026-12-19) | `picker.clear_button_visible = true` for a birthday. |
| One picker for date, time and both? (question 2) | Yes, with `date_visible`, `time_visible` and `seconds_visible`, as the fields of `TimeSpanPicker`. (decided by the agent, 2026-12-19) | `picker.time_visible = false` |
| Who decides about Monday and 18:30? (question 3) | The game, with `first_weekday` and `twelve_hour_clock`. The default is Monday and 24 hours, as in ISO 8601. (decided by the agent, 2026-12-19) | `picker.first_weekday = Time.WEEKDAY_SUNDAY` |
| Who translates December? (question 4) | The translation files of the game. The engine has the English words as keys. (decided by the agent, 2026-12-19) | `December,Dezember` in a CSV file. |
| Limits, steps, touch size? (question 5) | As in `TimeSpanPicker`, with the same names. (decided by the agent, 2026-12-19) | `picker.min_value = DateTime.now()` |
| Does Arabic turn the picker around? (question 6) | The calendar yes, the number fields no. (decided by the agent, 2026-12-19) | 18:30 stays 18:30. |
| Does the up arrow at 23:59 change the day? | Yes, it carries over as in `TimeSpanPicker`. Only with the calendar hidden the day stays, because the player cannot see it. (decided by the agent, 2026-12-19) | 24 December 23:59 becomes 25 December 00:00. |
| Does `<` change the date? | No, only the page. A player who looks at January has not picked January. (decided by the agent, 2026-12-19) | The marked day stays in December. |
| How is "no limit" written? | With an empty date, so `min_value` and `max_value` need no extra switches. (decided by the agent, 2026-12-19) | `picker.max_value = DateTime()` |
| Are calendar and number field public classes? | No. They stay internal. The number field is the one of `TimeSpanPicker`. (decided by the agent, 2026-12-19) | `PickerCalendar` is not in the list of nodes. |

## Example

**GDScript**
```gdscript
@onready var picker: DateTimePicker = $DateTimePicker

func _ready() -> void:
	picker.min_value = DateTime.now()
	picker.value = DateTime(2026, 12, 24, 18, 30, 0)
	picker.value_changed.connect(_on_picker_value_changed)

func _on_picker_value_changed(value: DateTime) -> void:
	print(value)  # 2026-12-24T18:31:00+01:00 after one click on the up arrow of the minutes
```

**C#**
```csharp
public override void _Ready()
{
    var picker = GetNode<DateTimePicker>(path: "DateTimePicker");
    picker.MinValue = Godot.DateTime.Now();
    picker.Value = new Godot.DateTime(year: 2026, month: 12, day: 24, hour: 18, minute: 30, second: 0);
    picker.ValueChanged += OnPickerValueChanged;
}

private void OnPickerValueChanged(Godot.DateTime value)
{
    GD.Print(value);  // 2026-12-24T18:31:00+01:00 after one click on the up arrow of the minutes
}
```

## Guides

- [Dates and Times](Dates-And-Times)
