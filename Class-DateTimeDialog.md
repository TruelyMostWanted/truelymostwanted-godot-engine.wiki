# DateTimeDialog

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#920](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/920)

**Inherits:** [ConfirmationDialog](https://docs.godotengine.org/en/stable/classes/class_confirmationdialog.html) < [AcceptDialog](https://docs.godotengine.org/en/stable/classes/class_acceptdialog.html) < [Window](https://docs.godotengine.org/en/stable/classes/class_window.html) < [Viewport](https://docs.godotengine.org/en/stable/classes/class_viewport.html) < [Node](Class-Node) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A dialog with a [DateTimePicker](Class-DateTimePicker) that reports the date on OK.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Signals](#signals)<br>
&emsp;5.1\. [value_selected(value: `DateTime`)](#value_selectedvalue-datetime)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [clear_button_visible](#clear_button_visible)<br>
&emsp;6.2\. [date_visible](#date_visible)<br>
&emsp;6.3\. [first_weekday](#first_weekday)<br>
&emsp;6.4\. [max_value](#max_value)<br>
&emsp;6.5\. [min_value](#min_value)<br>
&emsp;6.6\. [now_button_visible](#now_button_visible)<br>
&emsp;6.7\. [offset_minutes](#offset_minutes)<br>
&emsp;6.8\. [seconds_visible](#seconds_visible)<br>
&emsp;6.9\. [time_visible](#time_visible)<br>
&emsp;6.10\. [title](#title)<br>
&emsp;6.11\. [twelve_hour_clock](#twelve_hour_clock)<br>
&emsp;6.12\. [value](#value)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [get_picker](#get_picker)<br>
8\. [Decisions](#decisions)<br>
9\. [Example](#example)<br>
10\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** asks the player for one date and reports it on OK.
- **Does not:** have a calendar of its own (that is [DateTimePicker](Class-DateTimePicker)), report single steps (that is [DateTimePickerButton](Class-DateTimePickerButton)) or calculate and format a date (that is [DateTime](Class-DateTime)).
- **Used by:** game menus, editor plugins and the user's scripts.
- **Data model:** none of its own. It holds three `DateTime` values: the value and its two limits.

## Description

Use `DateTimeDialog` when the game must not react before the player is done, such as moving an event that others already see. It relates to `DateTimePicker` as `LocaleDialog` to `LocalePicker`. The sketch is in [#982](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/982).

- **Open:** with `popup_centered()` or any other popup method of `Window`. The picked day gets the focus.
- **OK:** emits `value_selected` and closes the dialog. Enter on the picked day or in a time field does the same. After a jump to a limit, Enter leaves the dialog open once, so the player sees the line with the limit.
- **Empty:** OK is grey until a date is picked. With the Clear button, OK also takes the empty date.
- **Cancel, Esc, gamepad B, the cross:** close the dialog. `value` stays as it was and the calendar goes back to it.
- **Small windows:** if the window is smaller than the picker, the picker scrolls.

Like every window in the scene tree, use it only on the main thread. From another thread, use `call_deferred()`. It works the same on all platforms and on the web.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `bool` | [clear_button_visible](#clear_button_visible) = `false` |
| 0.4.0 | `bool` | [date_visible](#date_visible) = `true` |
| 0.4.0 | `Time.Weekday` | [first_weekday](#first_weekday) = `1` |
| 0.4.0 | `DateTime` | [max_value](#max_value) = `DateTime()` |
| 0.4.0 | `Vector2i` | min_size = `Vector2i(174, 70)` (overrides `Window`) |
| 0.4.0 | `DateTime` | [min_value](#min_value) = `DateTime()` |
| 0.4.0 | `bool` | [now_button_visible](#now_button_visible) = `true` |
| 0.4.0 | `int` | [offset_minutes](#offset_minutes) = `DateTime.LOCAL_TIME` |
| 0.4.0 | `bool` | [seconds_visible](#seconds_visible) = `false` |
| 0.4.0 | `bool` | [time_visible](#time_visible) = `true` |
| 0.4.0 | `String` | [title](#title) = `"Pick a Date and Time"` |
| 0.4.0 | `bool` | [twelve_hour_clock](#twelve_hour_clock) = `false` |
| 0.4.0 | `DateTime` | [value](#value) = `DateTime()` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `DateTimePicker` | [get_picker](#get_picker)() const |

## Signals

### value_selected(value: `DateTime`)

Emitted when the player confirms with OK or Enter, also if the date is the same as before. `value` is within the limits, or empty after Clear. Not emitted on Cancel and not when a script sets a property.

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

The time zone the player sees, as in [DateTime](Class-DateTime#description), see [DateTimePicker.offset_minutes](Class-DateTimePicker#offset_minutes). On invalid input: an offset that no zone has changes nothing, with an error.

### seconds_visible
`bool` **seconds_visible** = `false`
- `void set_seconds_visible(visible: bool)`
- `bool are_seconds_visible()`

Shows a third field for the seconds, see [DateTimePicker.seconds_visible](Class-DateTimePicker#seconds_visible). No input is invalid.

### time_visible
`bool` **time_visible** = `true`
- `void set_time_visible(visible: bool)`
- `bool is_time_visible()`

Shows the fields for hour and minute, see [DateTimePicker.time_visible](Class-DateTimePicker#time_visible). No input is invalid.

### title
`String` **title** = `"Pick a Date and Time"`
- `void set_title(title: String)`
- `String get_title()`

The title of the dialog. Overrides `Window`. The default goes through the translations of the game and follows the visible parts: "Pick a Date", "Pick a Time". No input is invalid.

### twelve_hour_clock
`bool` **twelve_hour_clock** = `false`
- `void set_twelve_hour_clock(enabled: bool)`
- `bool is_twelve_hour_clock()`

Shows 6:30 PM instead of 18:30, with a button for AM and PM, see [DateTimePicker.twelve_hour_clock](Class-DateTimePicker#twelve_hour_clock). No input is invalid.

### value
`DateTime` **value** = `DateTime()`
- `void set_value(value: DateTime)`
- `DateTime get_value()`

The date the dialog opens with, after OK the new one. While the dialog is open it keeps the old date, the picked one is `get_picker().value`. Setting it changes the calendar and does not emit `value_selected`.

On invalid input: a date outside `min_value` and `max_value` jumps to the nearer limit, without an error.

## Method Descriptions

### get_picker
`DateTimePicker` **get_picker**() const

Returns the `DateTimePicker` of the dialog, for example to set its theme or to show a preview with its `value_changed`. It belongs to the dialog: do not free it. Set the date, the limits and the visible parts on the dialog, not on the picker: the dialog overwrites them when it opens. Takes no input, so nothing can be invalid.

## Decisions

| Question | Decision | Example |
|---|---|---|
| Why an own class? (question 5 of #982) | As `LocaleDialog` and `TimeSpanDialog`: Cancel must change nothing, and that needs a second date. (decided by the agent, 2026-12-19) | 24 December, player picks 25, Cancel: 24 December. |
| Why `DateTimeDialog` and not `DateTimePickerDialog`? | Short, as `TimeSpanDialog` next to `TimeSpanPicker`. (decided by the agent, 2026-12-19) | `DateTimeDialog.new()` |
| What does OK do without a date? | It is grey. The game asked for a date, so it gets one. Only with the Clear button an empty answer is allowed. (decided by the agent, 2026-12-19) | `dialog.clear_button_visible = true` |
| Why `value_selected`? | It comes once, on OK, as in `TimeSpanDialog`. (decided by the agent, 2026-12-19) | `dialog.value_selected.connect(move_event)` |

## Example

**GDScript**
```gdscript
var dialog := DateTimeDialog.new()
dialog.min_value = DateTime.now()
dialog.value = DateTime(2026, 12, 24, 18, 30, 0)
dialog.value_selected.connect(func(value: DateTime) -> void: print(value))  # 2026-12-24T18:30:00+01:00
add_child(dialog)
dialog.popup_centered()
```

**C#**
```csharp
var dialog = new DateTimeDialog();
dialog.MinValue = Godot.DateTime.Now();
dialog.Value = new Godot.DateTime(year: 2026, month: 12, day: 24, hour: 18, minute: 30, second: 0);
dialog.ValueSelected += (value) => GD.Print(value);  // 2026-12-24T18:30:00+01:00
AddChild(node: dialog);
dialog.PopupCentered();
```

## Guides

- [Dates and Times](Dates-And-Times)
