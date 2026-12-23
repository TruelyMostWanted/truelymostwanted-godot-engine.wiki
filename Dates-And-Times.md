# Dates and Times

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#920](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/920)

A `DateTime` holds one moment, such as 24 December 2026 at 18:30. This page builds a guild event: it has a start, a countdown and a menu where the player picks the date. Every name is explained in [[Class-DateTime]], [[Class-DateTimePicker]], [[Class-DateTimePickerButton]] and [[Class-DateTimeDialog]]. For durations, see [[Durations]].

<!-- toc -->
**Contents**

1\. [Where you see it](#where-you-see-it)<br>
2\. [Data model and files](#data-model-and-files)<br>
3\. [Use it](#use-it)<br>
&emsp;3.1\. [1. Give the event a start](#1-give-the-event-a-start)<br>
&emsp;3.2\. [2. Compare and count down](#2-compare-and-count-down)<br>
&emsp;3.3\. [3. Show it to the player](#3-show-it-to-the-player)<br>
&emsp;3.4\. [4. Move it or repeat it](#4-move-it-or-repeat-it)<br>
&emsp;3.5\. [5. Give a daily reward](#5-give-a-daily-reward)<br>
&emsp;3.6\. [6. Save it as text](#6-save-it-as-text)<br>
&emsp;3.7\. [7. Work with Unix time and .NET](#7-work-with-unix-time-and-net)<br>
&emsp;3.8\. [8. Let the player pick a date](#8-let-the-player-pick-a-date)<br>
&emsp;3.9\. [9. Save room with a button](#9-save-room-with-a-button)<br>
&emsp;3.10\. [10. Ask in a dialog](#10-ask-in-a-dialog)<br>
&emsp;3.11\. [11. Ask for a birthday](#11-ask-for-a-birthday)<br>
&emsp;3.12\. [When something goes wrong](#when-something-goes-wrong)<br>
&emsp;3.13\. [C++ (GDExtension)](#c-gdextension)<br>
4\. [Example](#example)<br>
5\. [Further](#further)<br>
6\. [Measurements](#measurements)
<!-- /toc -->

## Where you see it

Export a `DateTime` and the inspector shows one row. A click opens a calendar. The row shows your local time, as much of it as fits: `24 December 2026, 18:30`, `2026-12-24 18:30` or `2026-12-24`. The tooltip shows all of it, and what is saved.

![The inspector: rows with a date, without a date and read-only, the open calendar, and the row in a wider dock](images/Dates-And-Times/inspector-date-row.png)

In a game, the player picks a date with a `DateTimePicker`:

![The DateTimePicker: filled, empty, disabled, at the earliest limit, at the latest limit and with a Clear button](images/Dates-And-Times/date-time-picker-states.png)

## Data model and files

A `DateTime` is one moment in UTC, or empty. Every variable has its own copy, like `Vector2`. A scene file stores UTC, so the event is the same moment on every device:

```ini
starts_at = DateTime("2026-12-24T17:30:00Z")
```

## Use it

### 1. Give the event a start

**GDScript**
```gdscript
# guild_event.gd
class_name GuildEvent
extends Node

@export var starts_at := DateTime(2026, 12, 24, 18, 30, 0)
```

**C#**
```csharp
// GuildEvent.cs
using Godot;

public partial class GuildEvent : Node
{
    [Export] public Godot.DateTime StartsAt { get; set; } = new Godot.DateTime(year: 2026, month: 12, day: 24, hour: 18, minute: 30, second: 0);
}
```

The numbers mean the local time of whoever runs the game: everybody gets 18:30 on the own clock. For the same moment all over the world, say the zone:

```gdscript
var season_end := DateTime.from_parts(2026, 12, 31, 23, 0, 0, DateTime.UTC)
```

```csharp
var seasonEnd = Godot.DateTime.FromParts(year: 2026, month: 12, day: 31, hour: 23, minute: 0, second: 0, offsetMinutes: Godot.DateTime.Utc);
```

A date set in the inspector is one moment, the same on every device. One exception: if it equals the default in the script, the scene does not save it, and every device works out the default in its own local time. If that matters, write the default as text with its zone: `@export var starts_at := DateTime("2026-12-24T17:30:00Z")`.

### 2. Compare and count down

```gdscript
func _process(_delta: float) -> void:
	var left := starts_at - DateTime.now()  # a TimeSpan
	if left <= TimeSpan():
		return  # The event has started.
	label.text = "%d days, %s" % [left.days, left.format("hh:mm:ss")]
```

```csharp
public override void _Process(double delta)
{
    Godot.TimeSpan left = StartsAt - Godot.DateTime.Now();
    if (left <= new Godot.TimeSpan())
    {
        return;  // The event has started.
    }
    _label.Text = $"{left.Days} days, {left.ToString(format: "hh:mm:ss")}";
}
```

### 3. Show it to the player

Parts and text are local time.

```gdscript
print(starts_at)                                        # 2026-12-24T18:30:00+01:00
print(starts_at.hour)                                   # 18
print(starts_at.weekday == Time.WEEKDAY_THURSDAY)       # true
print(starts_at.format("dddd, d MMMM yyyy, HH:mm"))     # Thursday, 24 December 2026, 18:30
print(starts_at.format("MMMM d, h:mm tt"))              # December 24, 6:30 PM
print(starts_at.format("HH:mm", DateTime.UTC))          # 17:30
```

```csharp
GD.Print(StartsAt);                                                               // 2026-12-24T18:30:00+01:00
GD.Print(StartsAt.Hour);                                                          // 18
GD.Print(StartsAt.Weekday == (int)Time.Weekday.Thursday);                         // True
GD.Print(StartsAt.ToString(format: "dddd, d MMMM yyyy, HH:mm"));                  // Thursday, 24 December 2026, 18:30
GD.Print(StartsAt.ToString(format: "MMMM d, h:mm tt"));                           // December 24, 6:30 PM
GD.Print(StartsAt.ToString(format: "HH:mm", offsetMinutes: Godot.DateTime.Utc));  // 17:30
```

- `HH` is 18, `hh` is 06. `MM` is the month, `mm` the minute.
- "December" and "Thursday" are keys for the translations of your game.

### 4. Move it or repeat it

Change one part, or the whole day at once. The rest stays.

```gdscript
starts_at.hour = 20                 # 24 December, 20:30
starts_at.change_date(2027, 3, 31)  # 31 March 2027, 20:30
```

```csharp
Godot.DateTime moved = StartsAt;
moved.Hour = 20;                                  // 24 December, 20:30
moved.ChangeDate(year: 2027, month: 3, day: 31);  // 31 March 2027, 20:30
StartsAt = moved;
```

A part that does not exist, such as `month = 13`, is an error and changes nothing. To go on from a date, add to it:

```gdscript
starts_at.add_days(1)    # tomorrow, 18:30, also when the clocks change
starts_at.add_months(1)  # 31 January becomes 28 or 29 February
starts_at += TimeSpan.from_hours(24)  # exactly 24 hours
```

```csharp
Godot.DateTime next = StartsAt;
next.AddDays(days: 1);      // tomorrow, 18:30, also when the clocks change
next.AddMonths(months: 1);  // 31 January becomes 28 or 29 February
StartsAt = next + Godot.TimeSpan.FromHours(hours: 24);  // exactly 24 hours
```

In GDScript, `event.starts_at.hour = 20` also changes the event of another object. A method such as `add_days()` changes only a copy: put the date into a variable, change it, write it back. In C#, do this for a part too. The script editor warns if you forget:

![Drawing of the script editor and the console with the texts of a real run: the hour of a date is changed, the warning for a change to a copy, and the error for month 13](images/Dates-And-Times/final-script-editor-date.png)

### 5. Give a daily reward

```gdscript
var last_visit: DateTime  # empty on the first visit

func give_daily_reward() -> void:
	var today := DateTime.now().start_of_day()
	if last_visit.start_of_day() < today:
		coins += 100
	last_visit = DateTime.now()
```

```csharp
private Godot.DateTime _lastVisit;  // empty on the first visit

public void GiveDailyReward()
{
    Godot.DateTime today = Godot.DateTime.Now().StartOfDay();
    if (_lastVisit.StartOfDay() < today)
    {
        _coins += 100;
    }
    _lastVisit = Godot.DateTime.Now();
}
```

An empty date is before every other date, so the first visit counts. A player can change the clock of the device. If that matters, take the time from your server with `from_unix_time()`.

### 6. Save it as text

Scenes and resources save a `DateTime` on their own. For JSON files, tables and servers, turn it into text and back:

```gdscript
var json := JSON.stringify({"starts_at": starts_at.to_text(DateTime.UTC)})  # such as {"starts_at":"2026-12-24T17:30:00Z"}
var data: Dictionary = JSON.parse_string(json)
starts_at = DateTime.from_text(data["starts_at"])
```

```csharp
string text = StartsAt.ToString(offsetMinutes: Godot.DateTime.Utc);  // such as 2026-12-24T17:30:00Z
StartsAt = Godot.DateTime.Parse(text: text);
```

A text without "Z" or "+01:00" means local time.

### 7. Work with Unix time and .NET

```gdscript
var changed := DateTime.from_unix_time(FileAccess.get_modified_time("user://save.dat"))
print(changed.unix_time)  # seconds since 1970, such as 1798133400.0
```

```csharp
var changed = Godot.DateTime.FromUnixTime(unixTime: FileAccess.GetModifiedTime(file: "user://save.dat"));
System.DateTime netDate = changed;               // UTC
Godot.DateTime godotDate = System.DateTime.Now;  // the same moment
```

`user://save.dat` is your save file. If it does not exist yet, `get_modified_time()` gives 0 with an error, and the date is 1 January 1970.

### 8. Let the player pick a date

Add a `DateTimePicker` to your menu. Set the limits first, then the value. All of this is in the inspector too.

![A game menu: a guild event with the DateTimePicker in the page and a second date as a button](images/Dates-And-Times/game-event-date.png)

```gdscript
@onready var picker: DateTimePicker = $DateTimePicker

func _ready() -> void:
	picker.min_value = DateTime.now()
	picker.value = event.starts_at
	picker.value_changed.connect(func(value: DateTime) -> void: event.starts_at = value)
	picker.focus_first_field()  # for players with a gamepad
```

```csharp
public override void _Ready()
{
    var picker = GetNode<DateTimePicker>(path: "DateTimePicker");
    picker.MinValue = Godot.DateTime.Now();
    picker.Value = guildEvent.StartsAt;
    picker.ValueChanged += (value) => guildEvent.StartsAt = value;
    picker.FocusFirstField();  // for players with a gamepad
}
```

If the event has already started, the picker shows the current time: a `value` before `min_value` jumps to it, and `value_changed` does not come. The event keeps its old date.

![The settings: only a date, 12 hours with Sunday first, German, Arabic, only a time, with seconds](images/Dates-And-Times/date-time-picker-variants.png)

- Only a day: `time_visible = false`. Only a time: `date_visible = false`.
- Players in the USA: `first_weekday = Time.WEEKDAY_SUNDAY` and `twelve_hour_clock = true`.
- `value_changed` comes only from the player, not from your script.
- On a phone, make days and arrows larger: `picker.add_theme_constant_override("buttons_height", 44)`.

### 9. Save room with a button

`DateTimePickerButton` shows `24 December 2026, 18:30` and opens the same calendar in a popup. Esc or gamepad B brings the old date back.

![The DateTimePickerButton: closed, empty, disabled, with focus and with the open popup](images/Dates-And-Times/date-time-picker-button.png)

```gdscript
@onready var start_button: DateTimePickerButton = $StartButton

start_button.text_format = "d MMM, HH:mm"  # 24 Dec, 18:30
start_button.value = event.starts_at
start_button.value_changed.connect(func(value: DateTime) -> void: event.starts_at = value)
start_button.popup_closed.connect(save_game)  # once, not on every step
```

```csharp
var startButton = GetNode<DateTimePickerButton>(path: "StartButton");
startButton.TextFormat = "d MMM, HH:mm";  // 24 Dec, 18:30
startButton.Value = guildEvent.StartsAt;
startButton.ValueChanged += (value) => guildEvent.StartsAt = value;
startButton.PopupClosed += SaveGame;  // once, not on every step
```

### 10. Ask in a dialog

With `DateTimeDialog`, your game gets the date only on OK. Cancel changes nothing.

![The DateTimeDialog: with a date, and empty with a grey OK button](images/Dates-And-Times/date-time-dialog.png)

```gdscript
dialog.value = event.starts_at
dialog.value_selected.connect(func(value: DateTime) -> void: event.starts_at = value)
dialog.popup_centered()
```

```csharp
dialog.Value = guildEvent.StartsAt;
dialog.ValueSelected += (value) => guildEvent.StartsAt = value;
dialog.PopupCentered();
```

### 11. Ask for a birthday

A birthday is a day, not a moment. Use UTC for picking and showing, so nobody sees the day before. It may stay empty. This is a second button, next to the one of step 9.

```gdscript
@onready var birthday_button: DateTimePickerButton = $BirthdayButton

birthday_button.time_visible = false
birthday_button.clear_button_visible = true
birthday_button.offset_minutes = DateTime.UTC
birthday_button.placeholder_text = "Your birthday"

func show_birthday(birthday: DateTime) -> void:
	label.text = "Unknown" if birthday.is_empty() else birthday.format("d MMMM", DateTime.UTC)
```

```csharp
var birthdayButton = GetNode<DateTimePickerButton>(path: "BirthdayButton");
birthdayButton.TimeVisible = false;
birthdayButton.ClearButtonVisible = true;
birthdayButton.OffsetMinutes = Godot.DateTime.Utc;
birthdayButton.PlaceholderText = "Your birthday";

private void ShowBirthday(Godot.DateTime birthday)
{
    _label.Text = birthday.IsEmpty() ? "Unknown" : birthday.ToString(format: "d MMMM", offsetMinutes: Godot.DateTime.Utc);
}
```

### When something goes wrong

In a script, the console shows an error and the game goes on.

| Input | Result |
|---|---|
| `DateTime(2026, 2, 30)` | an empty date |
| `from_text("24.12.2026")` | an empty date |
| `month = 13`, `minute = 90`, or 31 as a day in April | changes nothing |
| `format("HH:xx")` | the fixed text, such as `2026-12-24T18:30:00+01:00` |
| `add_days(-1)` | changes nothing, use `subtract_days(1)` |
| adding to an empty date, or setting one part of it | stays empty |
| a date after the year 9999 | stays at the latest date |

What a player types never gives an error in the console:

| Typed into a field | Result |
|---|---|
| letters, `-5`, `1.5` or nothing | the old number comes back |
| a time outside the limits | the limit, with a line that names it |

### C++ (GDExtension)

An extension uses a date through `Variant`, the same way as a duration: the table and the limits are in [Durations](Durations#c-gdextension). Only the name of the type is another one, `GDEXTENSION_VARIANT_TYPE_DATE_TIME`:

```cpp
Variant opens_at = Variant::call_static(Variant::Type(GDEXTENSION_VARIANT_TYPE_DATE_TIME), "now");
opens_at.call("add_days", 1);
UtilityFunctions::print(opens_at.get("year"), " ", opens_at.call("to_text"));
```

## Example

In GDScript and C#: [`minimal-test-projects/dates-and-times`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/dates-and-times)

The guild event of steps 1 to 7, and a menu with the pickers of steps 8 to 11.

## Further

- Works the same on Windows, Linux, macOS, Android, iOS and the web. The zone of the device comes from the system, on the web from the browser.
- Summer time follows the rules the device knows. On 32-bit Android, years after 2037 use the rule of an earlier year.
- Range: year 1 to 9999, exact to one microsecond. On Windows and the web, the clock itself is only exact to about one millisecond.
- No names of time zones such as "Europe/Berlin", only the zone of the device and fixed offsets.
- On a phone held sideways, the time moves beside the calendar.
- For the calendar of a game world, see [[Class-ClockCalendar]].
- Issue: [#920](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/920)

![The picker on a phone: upright, as a popup, and sideways](images/Dates-And-Times/date-time-picker-touch.png)

## Measurements

AMD Ryzen 9 9900X, Windows 11, editor build with C#. 10,000 calls, one run. No number was planned before. `Time.get_datetime_string_from_unix_time()` writes UTC without a format.

| 10,000 dates to text | Expected | Measured |
|---|---|---|
| GDScript, `format()` | baseline first | 10,918 us, `Time` 6,573 us: 1.66 times |
| C#, `ToString(format)` | baseline first | 5,355 us, `Time` 8,069 us: 0.66 times |
