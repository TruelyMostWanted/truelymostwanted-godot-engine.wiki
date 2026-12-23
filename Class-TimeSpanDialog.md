# TimeSpanDialog

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#966](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/966)

**Inherits:** [ConfirmationDialog](https://docs.godotengine.org/en/stable/classes/class_confirmationdialog.html) < [AcceptDialog](https://docs.godotengine.org/en/stable/classes/class_acceptdialog.html) < [Window](https://docs.godotengine.org/en/stable/classes/class_window.html) < [Viewport](https://docs.godotengine.org/en/stable/classes/class_viewport.html) < [Node](Class-Node) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A dialog with a [TimeSpanPicker](Class-TimeSpanPicker) that reports the duration on OK.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Signals](#signals)<br>
&emsp;5.1\. [value_selected(value: `TimeSpan`)](#value_selectedvalue-timespan)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [days_visible](#days_visible)<br>
&emsp;6.2\. [hours_visible](#hours_visible)<br>
&emsp;6.3\. [max_value](#max_value)<br>
&emsp;6.4\. [milliseconds_visible](#milliseconds_visible)<br>
&emsp;6.5\. [min_value](#min_value)<br>
&emsp;6.6\. [minutes_visible](#minutes_visible)<br>
&emsp;6.7\. [seconds_visible](#seconds_visible)<br>
&emsp;6.8\. [title](#title)<br>
&emsp;6.9\. [value](#value)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [get_picker](#get_picker)<br>
8\. [Decisions](#decisions)<br>
9\. [Example](#example)<br>
10\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** asks the player for one duration and reports it on OK.
- **Does not:** have fields of its own (that is [TimeSpanPicker](Class-TimeSpanPicker)), report single steps (that is [TimeSpanPickerButton](Class-TimeSpanPickerButton)) or calculate and format a duration (that is [TimeSpan](Class-TimeSpan)).
- **Used by:** game menus, editor plugins and the user's scripts.
- **Data model:** none of its own. It holds three `TimeSpan` values ([#972](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/972)): the value and its two limits.

## Description

Use `TimeSpanDialog` when the game must not react before the player is done, such as the length of an online match. It relates to `TimeSpanPicker` as `LocaleDialog` to `LocalePicker`. The sketch is in [#980](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/980).

- **Open:** with `popup_centered()` or any other popup method of `Window`. The first visible field gets the focus.
- **OK:** emits `value_selected` and closes the dialog. Enter in a field does the same. After a jump to a limit, Enter leaves the dialog open once, so the player sees the line with the limit.
- **Cancel, Esc, gamepad B, the cross:** close the dialog. `value` stays as it was and the fields go back to it.
- **Small windows:** if the window is narrower than the picker, the fields scroll sideways.

Like every window in the scene tree, use it only on the main thread. From another thread, use `call_deferred()`. It works the same on all platforms and on the web.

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
| 0.4.0 | `String` | [title](#title) = `"Set a Duration"` |
| 0.4.0 | `TimeSpan` | [value](#value) = `TimeSpan(0, 0, 0, 0, 0)` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `TimeSpanPicker` | [get_picker](#get_picker)() const |

## Signals

### value_selected(value: `TimeSpan`)

Emitted when the player confirms with OK or Enter, also if the duration is the same as before. `value` is within the limits. Not emitted on Cancel and not when a script sets a property.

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

### title
`String` **title** = `"Set a Duration"`
- `void set_title(title: String)`
- `String get_title()`

The title of the dialog. Overrides `Window`. The default goes through the translations of the game. No input is invalid.

### value
`TimeSpan` **value** = `TimeSpan(0, 0, 0, 0, 0)`
- `void set_value(value: TimeSpan)`
- `TimeSpan get_value()`

The duration the dialog opens with, after OK the new one. While the dialog is open it keeps the old duration, the number in the fields is `get_picker().value`. Setting it changes the fields and does not emit `value_selected`.

On invalid input: a duration outside `min_value` and `max_value` jumps to the nearer limit, without an error.

## Method Descriptions

### get_picker
`TimeSpanPicker` **get_picker**() const

Returns the `TimeSpanPicker` of the dialog, for example to set its theme or to show a preview with its `value_changed`. It belongs to the dialog: do not free it. Set the duration, the limits and the fields on the dialog, not on the picker: the dialog overwrites them when it opens. Takes no input, so nothing can be invalid.

## Decisions

| Question | Decision | Example |
|---|---|---|
| Why an own class? (question 8 of #980) | As `LocaleDialog`: Cancel must change nothing, and that needs a second duration. (decided by the agent, 2026-12-19) | 25 minutes, player types 40, Cancel: 25 minutes. |
| Why `value_selected` and not `value_changed`? | It comes once, on OK, like `file_selected` and `locale_selected`. (decided by the agent, 2026-12-19) | `dialog.value_selected.connect(start_match)` |
| Are limits and fields on the dialog too? | Yes, so they can be set in the inspector without a script. (decided by the agent, 2026-12-19) | `dialog.days_visible = false` |
| Is there an own popup method, as `popup_locale_dialog()`? | No. The picker knows its size, so `popup_centered()` is enough. (decided by the agent, 2026-12-19) | `dialog.popup_centered()` |
| What does `value` hold while the player types? | The old duration. A game that reads it too early gets no half-typed number. (decided by the agent, 2026-12-19) | `dialog.get_picker().value` for a preview. |

## Example

**GDScript**
```gdscript
var dialog := TimeSpanDialog.new()
dialog.max_value = TimeSpan.from_hours(2)
dialog.value = TimeSpan.from_minutes(25)
dialog.value_selected.connect(func(value: TimeSpan) -> void: print(value))  # 00:25:00
add_child(dialog)
dialog.popup_centered()
```

**C#**
```csharp
var dialog = new TimeSpanDialog();
dialog.MaxValue = Godot.TimeSpan.FromHours(hours: 2);
dialog.Value = Godot.TimeSpan.FromMinutes(minutes: 25);
dialog.ValueSelected += (value) => GD.Print(value);  // 00:25:00
AddChild(node: dialog);
dialog.PopupCentered();
```

## Guides

- [Durations](Durations)
