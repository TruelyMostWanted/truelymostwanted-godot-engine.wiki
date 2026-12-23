# DateTime

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#920](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/920)

**Inherits:** none, `DateTime` is a Variant type like [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html)

One moment, such as 24 December 2026 at 18:30, or no date yet.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Constructors](#constructors)<br>
4\. [Properties](#properties)<br>
5\. [Methods](#methods)<br>
6\. [Operators](#operators)<br>
7\. [Constants](#constants)<br>
8\. [Property Descriptions](#property-descriptions)<br>
&emsp;8.1\. [day](#day)<br>
&emsp;8.2\. [hour](#hour)<br>
&emsp;8.3\. [microsecond](#microsecond)<br>
&emsp;8.4\. [millisecond](#millisecond)<br>
&emsp;8.5\. [minute](#minute)<br>
&emsp;8.6\. [month](#month)<br>
&emsp;8.7\. [second](#second)<br>
&emsp;8.8\. [unix_microseconds](#unix_microseconds)<br>
&emsp;8.9\. [unix_time](#unix_time)<br>
&emsp;8.10\. [weekday](#weekday)<br>
&emsp;8.11\. [year](#year)<br>
9\. [Method Descriptions](#method-descriptions)<br>
&emsp;9.1\. [add_days](#add_days)<br>
&emsp;9.2\. [add_hours](#add_hours)<br>
&emsp;9.3\. [add_microseconds](#add_microseconds)<br>
&emsp;9.4\. [add_milliseconds](#add_milliseconds)<br>
&emsp;9.5\. [add_minutes](#add_minutes)<br>
&emsp;9.6\. [add_months](#add_months)<br>
&emsp;9.7\. [add_seconds](#add_seconds)<br>
&emsp;9.8\. [add_years](#add_years)<br>
&emsp;9.9\. [change_date](#change_date)<br>
&emsp;9.10\. [days_in_month](#days_in_month)<br>
&emsp;9.11\. [format](#format)<br>
&emsp;9.12\. [from_parts](#from_parts)<br>
&emsp;9.13\. [from_text](#from_text)<br>
&emsp;9.14\. [from_unix_microseconds](#from_unix_microseconds)<br>
&emsp;9.15\. [from_unix_time](#from_unix_time)<br>
&emsp;9.16\. [is_empty](#is_empty)<br>
&emsp;9.17\. [now](#now)<br>
&emsp;9.18\. [start_of_day](#start_of_day)<br>
&emsp;9.19\. [subtract_days](#subtract_days)<br>
&emsp;9.20\. [subtract_hours](#subtract_hours)<br>
&emsp;9.21\. [subtract_microseconds](#subtract_microseconds)<br>
&emsp;9.22\. [subtract_milliseconds](#subtract_milliseconds)<br>
&emsp;9.23\. [subtract_minutes](#subtract_minutes)<br>
&emsp;9.24\. [subtract_months](#subtract_months)<br>
&emsp;9.25\. [subtract_seconds](#subtract_seconds)<br>
&emsp;9.26\. [subtract_years](#subtract_years)<br>
&emsp;9.27\. [to_dictionary](#to_dictionary)<br>
&emsp;9.28\. [to_text](#to_text)<br>
10\. [Decisions](#decisions)<br>
&emsp;10.1\. [How do I create a date?](#how-do-i-create-a-date)<br>
&emsp;10.2\. [Does it work with `const` and as a default?](#does-it-work-with-const-and-as-a-default)<br>
&emsp;10.3\. [How do I ask for UTC or another zone?](#how-do-i-ask-for-utc-or-another-zone)<br>
&emsp;10.4\. [Why is `true` not UTC?](#why-is-true-not-utc)<br>
&emsp;10.5\. [What is "no date"?](#what-is-no-date)<br>
&emsp;10.6\. [What is tomorrow at the same time?](#what-is-tomorrow-at-the-same-time)<br>
&emsp;10.7\. [What is 31 January plus 1 month?](#what-is-31-january-plus-1-month)<br>
&emsp;10.8\. [How do I change a date?](#how-do-i-change-a-date)<br>
&emsp;10.9\. [Why is `minute = 90` an error?](#why-is-minute--90-an-error)<br>
&emsp;10.10\. [How do I change the whole day?](#how-do-i-change-the-whole-day)<br>
&emsp;10.11\. [What if the new time does not exist, or comes twice?](#what-if-the-new-time-does-not-exist-or-comes-twice)<br>
&emsp;10.12\. [How do I change the date of another object?](#how-do-i-change-the-date-of-another-object)<br>
&emsp;10.13\. [How do I save a birthday?](#how-do-i-save-a-birthday)<br>
&emsp;10.14\. [How do I use a DateTime of .NET in C#?](#how-do-i-use-a-datetime-of-net-in-c)<br>
&emsp;10.15\. [Which letters does my own format take?](#which-letters-does-my-own-format-take)<br>
11\. [Example](#example)<br>
12\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** holds one moment: create, calculate, compare, read, change, show as text.
- **Does not:** hold a duration (that is [TimeSpan](Class-TimeSpan)), measure (`Stopwatch`, [#942](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/942)), run the calendar of a game world ([ClockCalendar](Class-ClockCalendar)) or let a player pick a date ([DateTimePicker](Class-DateTimePicker)).
- **Used by:** scripts, the inspector, `DateTimePicker`, `DateTimePickerButton`, `DateTimeDialog`.
- **Data model:** [#996](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/996), one `int64_t` with microseconds in UTC and one `bool`.

## Description

Use `DateTime` instead of the dictionaries of `Time`: an event starts on 24 December at 18:30, a player was here yesterday. It is a value like `Vector2`: every variable has its own copy. It is exact to one microsecond. It works the same on all platforms and on the web, and from any thread.

- **One moment:** inside it is UTC. The same event is 18:30 in Berlin and 12:30 in New York.
- **Local time:** parts, text and the constructor with numbers use the time zone of the device. The summer time of that date counts, not the one of today.
- **Another zone:** `offset_minutes` is the distance to UTC: `DateTime.UTC` or `60` for +01:00. Possible are -840 to 840 in steps of 15, anything else is an offset that no zone has.
- **Clock changes:** 02:30 in the night when the clock jumps from 02:00 to 03:00 becomes 03:30. A clock time that comes twice means the first one.
- **No date:** a new `DateTime()` is empty, like a birthday nobody filled in. Its parts are 0, its text is `""`, and it comes before every other date.
- **Range:** 1 January of year 1 to 31 December 9999 in UTC. A date out of range stays at the earliest or latest one, with an error. If local time would leave this range, the first and last day show UTC.

Every part from `year` to `microsecond` can be read and set: `opens_at.hour = 20`. `weekday`, `unix_time` and `unix_microseconds` are read-only.

`to_text()` gives a fixed text, and `print()` shows the same: `2026-12-24T18:30:00+01:00`.

## Constructors

| Signature | Description |
|---|---|
| DateTime() | An empty date. Takes no input, so nothing can be invalid. |
| DateTime(from: `DateTime`) | A copy of `from`. Every `DateTime` is valid, so no input is invalid. |
| DateTime(text: `String`) | The same as `from_text(text)`. Scene files use it: `DateTime("2026-12-24T17:30:00Z")`. On invalid input: an empty date, with an error. |
| DateTime(year: `int`, month: `int`, day: `int`) | That day at 00:00 in local time. On invalid input such as 30 February: an empty date, with an error. |
| DateTime(year: `int`, month: `int`, day: `int`, hour: `int`, minute: `int`, second: `int`) | That moment in local time. In another zone: `from_parts()`. On invalid input such as hour 25: an empty date, with an error. |

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `int` | [day](#day) = `0` |
| 0.4.0 | `int` | [hour](#hour) = `0` |
| 0.4.0 | `int` | [microsecond](#microsecond) = `0` |
| 0.4.0 | `int` | [millisecond](#millisecond) = `0` |
| 0.4.0 | `int` | [minute](#minute) = `0` |
| 0.4.0 | `int` | [month](#month) = `0` |
| 0.4.0 | `int` | [second](#second) = `0` |
| 0.4.0 | `int` | [unix_microseconds](#unix_microseconds) = `0` |
| 0.4.0 | `float` | [unix_time](#unix_time) = `0.0` |
| 0.4.0 | `int` | [weekday](#weekday) = `0` |
| 0.4.0 | `int` | [year](#year) = `0` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `void` | [add_days](#add_days)(days: `int`, offset_minutes: `int` = DateTime.LOCAL_TIME) |
| 0.4.0 | `void` | [add_hours](#add_hours)(hours: `float`) |
| 0.4.0 | `void` | [add_microseconds](#add_microseconds)(microseconds: `int`) |
| 0.4.0 | `void` | [add_milliseconds](#add_milliseconds)(milliseconds: `float`) |
| 0.4.0 | `void` | [add_minutes](#add_minutes)(minutes: `float`) |
| 0.4.0 | `void` | [add_months](#add_months)(months: `int`, offset_minutes: `int` = DateTime.LOCAL_TIME) |
| 0.4.0 | `void` | [add_seconds](#add_seconds)(seconds: `float`) |
| 0.4.0 | `void` | [add_years](#add_years)(years: `int`, offset_minutes: `int` = DateTime.LOCAL_TIME) |
| 0.4.0 | `void` | [change_date](#change_date)(year: `int`, month: `int`, day: `int`, offset_minutes: `int` = DateTime.LOCAL_TIME) |
| 0.4.0 | `int` | [days_in_month](#days_in_month)(year: `int`, month: `int`) static |
| 0.4.0 | `String` | [format](#format)(format: `String`, offset_minutes: `int` = DateTime.LOCAL_TIME) const |
| 0.4.0 | `DateTime` | [from_parts](#from_parts)(year: `int`, month: `int`, day: `int`, hour: `int` = 0, minute: `int` = 0, second: `int` = 0, offset_minutes: `int` = DateTime.LOCAL_TIME) static |
| 0.4.0 | `DateTime` | [from_text](#from_text)(text: `String`, offset_minutes: `int` = DateTime.LOCAL_TIME) static |
| 0.4.0 | `DateTime` | [from_unix_microseconds](#from_unix_microseconds)(unix_microseconds: `int`) static |
| 0.4.0 | `DateTime` | [from_unix_time](#from_unix_time)(unix_time: `float`) static |
| 0.4.0 | `bool` | [is_empty](#is_empty)() const |
| 0.4.0 | `DateTime` | [now](#now)() static |
| 0.4.0 | `DateTime` | [start_of_day](#start_of_day)(offset_minutes: `int` = DateTime.LOCAL_TIME) const |
| 0.4.0 | `void` | [subtract_days](#subtract_days)(days: `int`, offset_minutes: `int` = DateTime.LOCAL_TIME) |
| 0.4.0 | `void` | [subtract_hours](#subtract_hours)(hours: `float`) |
| 0.4.0 | `void` | [subtract_microseconds](#subtract_microseconds)(microseconds: `int`) |
| 0.4.0 | `void` | [subtract_milliseconds](#subtract_milliseconds)(milliseconds: `float`) |
| 0.4.0 | `void` | [subtract_minutes](#subtract_minutes)(minutes: `float`) |
| 0.4.0 | `void` | [subtract_months](#subtract_months)(months: `int`, offset_minutes: `int` = DateTime.LOCAL_TIME) |
| 0.4.0 | `void` | [subtract_seconds](#subtract_seconds)(seconds: `float`) |
| 0.4.0 | `void` | [subtract_years](#subtract_years)(years: `int`, offset_minutes: `int` = DateTime.LOCAL_TIME) |
| 0.4.0 | `Dictionary` | [to_dictionary](#to_dictionary)(offset_minutes: `int` = DateTime.LOCAL_TIME) const |
| 0.4.0 | `String` | [to_text](#to_text)(offset_minutes: `int` = DateTime.LOCAL_TIME) const |

## Operators

| Version | Return | Signature | Description |
|---|---|---|---|
| 0.4.0 | `DateTime` | operator +(right: `TimeSpan`) | That much later, exact: 24 hours are 24 hours. Out of range: stays at the latest or earliest date, with an error. An empty date stays empty, with an error. |
| 0.4.0 | `DateTime` | operator -(right: `TimeSpan`) | That much earlier, exact. Out of range and empty: as with `+`. |
| 0.4.0 | `TimeSpan` | operator -(right: `DateTime`) | The duration between two dates, negative if this one is earlier. If one of them is empty: a duration of zero, with an error. |
| 0.4.0 | `bool` | operator ==(right: `DateTime`) | `true` if both are the same moment, or both are empty. |
| 0.4.0 | `bool` | operator !=(right: `DateTime`) | `true` if the moments differ, or only one is empty. |
| 0.4.0 | `bool` | operator <(right: `DateTime`) | `true` if this date is earlier. An empty date is earlier than every other date, so arrays can be sorted. |
| 0.4.0 | `bool` | operator <=(right: `DateTime`) | `true` if this date is earlier or the same. |
| 0.4.0 | `bool` | operator >(right: `DateTime`) | `true` if this date is later. |
| 0.4.0 | `bool` | operator >=(right: `DateTime`) | `true` if this date is later or the same. |

## Constants

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.4.0 | `LOCAL_TIME` | -2147483648 | For `offset_minutes`: the time zone of the device. In C#: `LocalTime`. |
| 0.4.0 | `UTC` | 0 | For `offset_minutes`: UTC. In C#: `Utc`. |

## Property Descriptions

### day
`int` **day** = `0`

The day of the month in local time, 1 to 31. 0 if the date is empty. In another zone: `to_dictionary(DateTime.UTC)["day"]`.

Setting it replaces only this part: `day = 26` makes 26 December of 24 December. On invalid input: a day the month does not have, such as 31 in April, `NAN` or an empty date changes nothing, with an error. For a date kept in UTC, such as a birthday, use `change_date()` with `DateTime.UTC`.

### hour
`int` **hour** = `0`

The hour in local time, 0 to 23. 0 if the date is empty. In another zone: `to_dictionary(DateTime.UTC)["hour"]`.

Setting it replaces only this part: `hour = 20` makes 20:30 of 18:30. On invalid input: a number outside 0 to 23, `NAN` or an empty date changes nothing, with an error.

### microsecond
`int` **microsecond** = `0`

The microseconds part, 0 to 999. For fractions of a second, read `millisecond` first. 0 if the date is empty.

Setting it replaces only this part: `microsecond = 0` drops the microseconds. On invalid input: a number outside 0 to 999, `NAN` or an empty date changes nothing, with an error.

### millisecond
`int` **millisecond** = `0`

The milliseconds part, 0 to 999. 0 if the date is empty.

Setting it replaces only this part: `millisecond = 500` is half a second. On invalid input: a number outside 0 to 999, `NAN` or an empty date changes nothing, with an error.

### minute
`int` **minute** = `0`

The minute in local time, 0 to 59. 0 if the date is empty. In another zone: `to_dictionary(DateTime.UTC)["minute"]`.

Setting it replaces only this part: `minute = 45` makes 18:45 of 18:30. On invalid input: a number outside 0 to 59, `NAN` or an empty date changes nothing, with an error. To go on by 90 minutes, use `add_minutes(90)`.

### month
`int` **month** = `0`

The month in local time, 1 to 12, as in [Time.Month](https://docs.godotengine.org/en/stable/classes/class_time.html#enum-time-month): `Time.MONTH_DECEMBER` is 12. 0 if the date is empty. In another zone: `to_dictionary(DateTime.UTC)["month"]`.

Setting it replaces only this part: `month = 3` makes 24 March of 24 December. If the month is too short, the last day counts: 31 January with `month = 2` gives 28 or 29 February. On invalid input: a number outside 1 to 12, `NAN` or an empty date changes nothing, with an error. To go on by months, use `add_months()`.

### second
`int` **second** = `0`

The second, 0 to 59. Leap seconds do not exist here. 0 if the date is empty.

Setting it replaces only this part: `second = 0` makes 18:30:00 of 18:30:12. On invalid input: a number outside 0 to 59, `NAN` or an empty date changes nothing, with an error.

### unix_microseconds
`int` **unix_microseconds** = `0`

The whole value: microseconds since 1 January 1970, 00:00 UTC, negative before that. This is the stored number, so it is exact. An empty date also gives `0`, ask `is_empty()` first. Read-only.

### unix_time
`float` **unix_time** = `0.0`

Seconds since 1 January 1970, 00:00 UTC, with fractions, as in `Time.get_unix_time_from_system()`. An empty date also gives `0.0`, ask `is_empty()` first. Read-only.

### weekday
`int` **weekday** = `0`

The day of the week in local time, as in [Time.Weekday](https://docs.godotengine.org/en/stable/classes/class_time.html#enum-time-weekday): `Time.WEEKDAY_SUNDAY` is 0, `Time.WEEKDAY_THURSDAY` is 4. An empty date also gives 0, ask `is_empty()` first. Read-only. In another zone: `to_dictionary(DateTime.UTC)["weekday"]`.

### year
`int` **year** = `0`

The year in local time, 1 to 9999. 0 if the date is empty. In another zone: `to_dictionary(DateTime.UTC)["year"]`.

Setting it replaces only this part: `year = 2027` makes 24 December 2027 of 24 December 2026. 29 February gives 28 February if the year has none. On invalid input: a number outside 1 to 9999, `NAN` or an empty date changes nothing, with an error.

## Method Descriptions

### add_days
`void` **add_days**(days: int, offset_minutes: int = DateTime.LOCAL_TIME)

Adds days to this date itself, only positive numbers. 18:30 today plus `add_days(1)` is 18:30 tomorrow, also in the night when the clocks change. For exactly 24 hours, use `add_hours(24)`. The clock time stays the same in local time, or in the zone of `offset_minutes`. On invalid input: a negative number, an offset that no zone has or an empty date changes nothing, a result out of range stays at the latest date, all with an error.

### add_hours
`void` **add_hours**(hours: float)

Adds hours to this date itself, only positive numbers. 18:30 plus `add_hours(2)` is 20:30. On invalid input: a negative number or `NAN` or an empty date changes nothing, a result out of range stays at the latest date, all with an error.

### add_microseconds
`void` **add_microseconds**(microseconds: int)

Adds microseconds to this date itself, only positive numbers. `add_microseconds(400)` is 400 µs later. On invalid input: a negative number or an empty date changes nothing, a result out of range stays at the latest date, all with an error.

### add_milliseconds
`void` **add_milliseconds**(milliseconds: float)

Adds milliseconds to this date itself, only positive numbers. `add_milliseconds(2.4)` is 2.4 ms later. On invalid input: a negative number or `NAN` or an empty date changes nothing, a result out of range stays at the latest date, all with an error.

### add_minutes
`void` **add_minutes**(minutes: float)

Adds minutes to this date itself, only positive numbers. 18:30 plus `add_minutes(45)` is 19:15. On invalid input: a negative number or `NAN` or an empty date changes nothing, a result out of range stays at the latest date, all with an error.

### add_months
`void` **add_months**(months: int, offset_minutes: int = DateTime.LOCAL_TIME)

Adds months to this date itself, only positive numbers. 24 December plus `add_months(1)` is 24 January. If the month is too short, the last day counts: 31 January gives 28 or 29 February. Use one call for several months: `add_months(2)` on 31 January gives 31 March, two single steps give 28 March. The clock time stays the same in local time, or in the zone of `offset_minutes`. On invalid input: a negative number, an offset that no zone has or an empty date changes nothing, a result out of range stays at the latest date, all with an error.

### add_seconds
`void` **add_seconds**(seconds: float)

Adds seconds to this date itself, only positive numbers. 18:30:00 plus `add_seconds(30)` is 18:30:30. On invalid input: a negative number or `NAN` or an empty date changes nothing, a result out of range stays at the latest date, all with an error.

### add_years
`void` **add_years**(years: int, offset_minutes: int = DateTime.LOCAL_TIME)

Adds years to this date itself, only positive numbers. 24 December 2026 plus `add_years(1)` is 24 December 2027. 29 February gives 28 February if the year has none. The clock time stays the same in local time, or in the zone of `offset_minutes`. On invalid input: a negative number, an offset that no zone has or an empty date changes nothing, a result out of range stays at the latest date, all with an error.

### change_date
`void` **change_date**(year: int, month: int, day: int, offset_minutes: int = DateTime.LOCAL_TIME)

Changes the day of this date itself in one step, the clock time stays: 18:30 on 24 December and `change_date(2027, 3, 31)` give 18:30 on 31 March 2027. The clock time stays the same in local time, or in the zone of `offset_minutes`. An empty date becomes that day at 00:00. On invalid input such as 30 February or an offset that no zone has: changes nothing, with an error.

### days_in_month
`int` **days_in_month**(year: int, month: int) static

How many days the month has: `days_in_month(2028, 2)` gives 29. On invalid input: a month outside 1 to 12 or a year outside 1 to 9999 gives 0, with an error.

### format
`String` **format**(format: String, offset_minutes: int = DateTime.LOCAL_TIME) const

The date as text in your own format, with the letters of C#: `"d MMMM yyyy, HH:mm"` gives `24 December 2026, 18:30`.

| Letters | Meaning | Example |
|---|---|---|
| `yyyy`, `yy` | year | 2026, 26 |
| `MMMM`, `MMM`, `MM`, `M` | month | December, Dec, 12, 12 |
| `dddd`, `ddd` | weekday | Thursday, Thu |
| `dd`, `d` | day | 24, 24 |
| `HH`, `H` | hour, 0 to 23 | 18, 18 |
| `hh`, `h` | hour, 1 to 12 | 06, 6 |
| `tt` | half of the day | PM |
| `mm`, `m` | minute | 30, 30 |
| `ss`, `s` | second | 00, 0 |
| `f` to `ffffff` | fraction of a second | 5, 500000 |
| `zzz` | offset | +01:00 |
| `'Uhr'` or `\U\h\r` | text as it is | `"HH 'Uhr'"` gives 18 Uhr |

`MM` is the month and `mm` the minute. `hh` counts to 12, unlike in `TimeSpan`: 18:30 needs `"HH:mm"`. Names and AM/PM go through the translations of the game, the keys are the English words. All other signs stay as they are. An empty date gives `""`.

On invalid input: an unknown letter such as in `"HH:xx"` shows an error in the console and returns the fixed text of `to_text()` in the zone of `offset_minutes`. An offset that no zone has shows an error too and returns the fixed text in local time.

In C#: `ToString(format: "d MMMM yyyy, HH:mm")`. Unlike in .NET, a single letter such as `"d"` is the day, not a whole format.

### from_parts
`DateTime` **from_parts**(year: int, month: int, day: int, hour: int = 0, minute: int = 0, second: int = 0, offset_minutes: int = DateTime.LOCAL_TIME) static

Creates a date from its parts in any zone: `from_parts(2026, 12, 31, 23, 0, 0, DateTime.UTC)` is the same moment for all players. Without `offset_minutes` it is the same as the constructor. On invalid input such as 30 February, hour 25 or an offset that no zone has: an empty date, with an error.

### from_text
`DateTime` **from_text**(text: String, offset_minutes: int = DateTime.LOCAL_TIME) static

Creates a date from ISO 8601 text, as `to_text()` gives it. Use it for JSON files, tables and input fields.

| Text | Meaning |
|---|---|
| `"2026-12-24T18:30:00+01:00"` | One moment, the same on every device. |
| `"2026-12-24T17:30:00Z"` | The same moment in UTC. |
| `"2026-12-24T18:30"` or `"2026-12-24 18:30:00.5"` | No offset: local time, or the zone of `offset_minutes`. |
| `"2026-12-24"` | The same at 00:00. |
| `""` | An empty date, without an error. |

The texts of `Time.get_datetime_string_from_system(true)` are in UTC but do not say so: pass `DateTime.UTC`. Digits after the sixth one of a second are cut. On invalid input such as `"24.12.2026"`, `"2026-02-30"` or an offset that no zone has in `offset_minutes`: an error in the console, returns an empty date. A moment out of range gives the earliest or latest date, with an error.

In C#: `Parse(text: "2026-12-24T18:30:00+01:00")`, or the constructor `new Godot.DateTime(text: "2026-12-24T18:30:00+01:00")`.

### from_unix_microseconds
`DateTime` **from_unix_microseconds**(unix_microseconds: int) static

Creates a date from microseconds since 1 January 1970, 00:00 UTC, the exact way back from `unix_microseconds`. `0` is 1 January 1970, not an empty date. On invalid input: a value out of range gives the earliest or latest date, with an error.

### from_unix_time
`DateTime` **from_unix_time**(unix_time: float) static

Creates a date from seconds since 1 January 1970, 00:00 UTC, as `FileAccess.get_modified_time()` and most servers give them. On invalid input: a value out of range gives the earliest or latest date, `NAN` gives an empty date, both with an error.

### is_empty
`bool` **is_empty**() const

Returns `true` if there is no date: a new `DateTime()`, or the result of a wrong date. `if birthday:` asks the same the other way round. Takes no input, so nothing can be invalid.

### now
`DateTime` **now**() static

The current date and time of the device. It is the same moment in every zone. The player can change the clock of the device, so ask a server when a reward depends on it. To measure code, use `Time.get_ticks_usec()`: this clock can jump. Takes no input, so nothing can be invalid.

### start_of_day
`DateTime` **start_of_day**(offset_minutes: int = DateTime.LOCAL_TIME) const

The first moment of the day, usually 00:00. `DateTime.now().start_of_day()` is today. Compare two of them to find out if they are the same day. An empty date stays empty, without an error. On invalid input: an offset that no zone has gives an empty date, with an error.

### subtract_days
`void` **subtract_days**(days: int, offset_minutes: int = DateTime.LOCAL_TIME)

Subtracts days from this date itself, only positive numbers. 18:30 today and `subtract_days(1)` give 18:30 yesterday. The clock time stays the same in local time, or in the zone of `offset_minutes`. On invalid input: a negative number, an offset that no zone has or an empty date changes nothing, a result out of range stays at the earliest date, all with an error.

### subtract_hours
`void` **subtract_hours**(hours: float)

Subtracts hours from this date itself, only positive numbers. 18:30 and `subtract_hours(2)` give 16:30. On invalid input: a negative number or `NAN` or an empty date changes nothing, a result out of range stays at the earliest date, all with an error.

### subtract_microseconds
`void` **subtract_microseconds**(microseconds: int)

Subtracts microseconds from this date itself, only positive numbers. `subtract_microseconds(400)` is 400 µs earlier. On invalid input: a negative number or an empty date changes nothing, a result out of range stays at the earliest date, all with an error.

### subtract_milliseconds
`void` **subtract_milliseconds**(milliseconds: float)

Subtracts milliseconds from this date itself, only positive numbers. `subtract_milliseconds(2.4)` is 2.4 ms earlier. On invalid input: a negative number or `NAN` or an empty date changes nothing, a result out of range stays at the earliest date, all with an error.

### subtract_minutes
`void` **subtract_minutes**(minutes: float)

Subtracts minutes from this date itself, only positive numbers. 18:30 and `subtract_minutes(45)` give 17:45. On invalid input: a negative number or `NAN` or an empty date changes nothing, a result out of range stays at the earliest date, all with an error.

### subtract_months
`void` **subtract_months**(months: int, offset_minutes: int = DateTime.LOCAL_TIME)

Subtracts months from this date itself, only positive numbers. 24 December and `subtract_months(1)` give 24 November. 31 March gives 28 or 29 February. The clock time stays the same in local time, or in the zone of `offset_minutes`. On invalid input: a negative number, an offset that no zone has or an empty date changes nothing, a result out of range stays at the earliest date, all with an error.

### subtract_seconds
`void` **subtract_seconds**(seconds: float)

Subtracts seconds from this date itself, only positive numbers. 18:30:30 and `subtract_seconds(30)` give 18:30:00. On invalid input: a negative number or `NAN` or an empty date changes nothing, a result out of range stays at the earliest date, all with an error.

### subtract_years
`void` **subtract_years**(years: int, offset_minutes: int = DateTime.LOCAL_TIME)

Subtracts years from this date itself, only positive numbers. 24 December 2026 and `subtract_years(1)` give 24 December 2025. The clock time stays the same in local time, or in the zone of `offset_minutes`. On invalid input: a negative number, an offset that no zone has or an empty date changes nothing, a result out of range stays at the earliest date, all with an error.

### to_dictionary
`Dictionary` **to_dictionary**(offset_minutes: int = DateTime.LOCAL_TIME) const

All parts at once, in local time or another zone: `year`, `month`, `day`, `weekday`, `hour`, `minute`, `second`, `millisecond` and `microsecond`. The methods of `Time` take this dictionary. An empty date gives an empty dictionary. On invalid input: an offset that no zone has also gives an empty dictionary, with an error.

### to_text
`String` **to_text**(offset_minutes: int = DateTime.LOCAL_TIME) const

The date in the fixed format, ISO 8601 in local time with its offset: `2026-12-24T18:30:00+01:00`. With `DateTime.UTC`: `2026-12-24T17:30:00Z`. Fractions of a second only when there are some: `18:30:00.002400`. An empty date gives `""`. `from_text()` reads it back on every device. On invalid input: an offset that no zone has gives local time, with an error. For your own format, use `format()`.

In C#: `ToString()` and `ToString(offsetMinutes: Godot.DateTime.Utc)`.

## Decisions

### How do I create a date?

Like on a calendar, in local time. UTC is one parameter away. (decided by the agent, 2026-12-19)

```gdscript
var event := DateTime(2026, 12, 24, 18, 30, 0)
var season_end := DateTime.from_parts(2026, 12, 31, 23, 0, 0, DateTime.UTC)  # the same moment for all players
```

The constructor has no seventh number. In .NET that one is milliseconds, so a 0 would silently mean UTC.

### Does it work with `const` and as a default?

Yes, as with `Vector2`. The numbers mean the local time of the device that loads the script. For the same moment everywhere, write the text with its zone. (decided by the agent, 2026-12-19)

```gdscript
const OPENING := DateTime(2026, 12, 24, 18, 30, 0)         # 18:30 on every device
@export var starts_at := DateTime("2026-12-24T17:30:00Z")  # the same moment everywhere
```

### How do I ask for UTC or another zone?

With `offset_minutes`, everywhere a zone matters. It is one parameter for local time, UTC and fixed offsets. (decided by the agent, 2026-12-19)

```gdscript
print(event.format("HH:mm"))                # 18:30
print(event.format("HH:mm", DateTime.UTC))  # 17:30
print(event.format("HH:mm", 540))           # 02:30, the time in Tokyo
```

### Why is `true` not UTC?

`Time` asks `utc: bool`. Here `true` would count as 1 minute. No zone is 1 minute away from UTC, so it gives an error instead of a wrong time. (decided by the agent, 2026-12-19)

```gdscript
print(event.format("HH:mm", true))  # error, then the fixed text in local time
```

### What is "no date"?

A new `DateTime()`. The start of 1970 stays a real date. (decided by the agent, 2026-12-19)

```gdscript
@export var birthday: DateTime

func _ready() -> void:
	if birthday.is_empty():
		label.text = "No birthday yet"
```

### What is tomorrow at the same time?

`add_days(1)`. It keeps the clock time when the clocks change. `+ TimeSpan.from_days(1)` is exactly 24 hours. (decided by the agent, 2026-12-19)

```gdscript
var daily := DateTime(2026, 3, 28, 18, 30, 0)  # the night before the clocks change
print(daily + TimeSpan.from_days(1))           # 2026-03-29T19:30:00+02:00
daily.add_days(1)
print(daily)                                   # 2026-03-29T18:30:00+02:00
```

### What is 31 January plus 1 month?

The last day of February, as in C#. (decided by the agent, 2026-12-19)

```gdscript
var payday := DateTime(2026, 1, 31)
payday.add_months(1)
print(payday.format("d MMMM"))  # 28 February
```

### How do I change a date?

Set a part, or use the `add_` and `subtract_` methods. Both change the date itself. 31 January with `month = 2` becomes 28 February, `month = 13` is an error and changes nothing. `weekday` is read-only. (2026-12-19)

```gdscript
var event := DateTime(2026, 1, 31, 18, 30, 0)
event.hour = 20   # 31 January, 20:30
event.month = 2   # 28 February, 20:30
event.month = 13  # error, still 28 February
```

`unix_time` and `unix_microseconds` are read-only too: for a new moment there is `from_unix_time()`. Setting a read-only property gives an error. A fraction is cut off, as with `Vector2i`. (decided by the agent, 2026-12-19)

### Why is `minute = 90` an error?

In a [TimeSpan](Class-TimeSpan) 90 minutes carry over, because a duration can have them. A clock never shows minute 90, and 31 April is most likely a mistake. To go on by 90 minutes, calculate. (decided by the agent, 2026-12-19)

```gdscript
event.minute = 90      # error, nothing changes
event.add_minutes(90)  # 1 hour and 30 minutes later
```

### How do I change the whole day?

With `change_date()`. Part by part it can fail on the way: 31 February does not exist. (decided by the agent, 2026-12-19)

```gdscript
var event := DateTime(2026, 2, 15, 18, 30, 0)
event.day = 31                  # error, February has no 31
event.change_date(2026, 3, 31)  # 31 March, 18:30
```

### What if the new time does not exist, or comes twice?

A skipped time moves on, as everywhere: `hour = 2` on 29 March 2026 in Berlin gives 03:30. In the night when 02:30 comes twice, a date stays in its half: only the minute changes, not the hour behind it. Setting a part to the number it already has changes nothing. (decided by the agent, 2026-12-19)

```gdscript
var second := DateTime("2026-10-25T02:30:00+01:00")  # the second 02:30 in Berlin
second.minute = 45                                   # 2026-10-25T02:45:00+01:00
```

### How do I change the date of another object?

In GDScript, setting a part changes the chest, as with `position.x = 5`. Otherwise `chest.opens_at` gives a copy, and the script editor warns. For a duration use `+=`, for days, months and years a variable. (decided by the agent, 2026-12-19)

```gdscript
chest.opens_at.hour = 20                    # works
chest.opens_at.add_days(1)                  # warning: the chest keeps its date
chest.opens_at += TimeSpan.from_hours(2)    # works
var opens_at := chest.opens_at
opens_at.add_days(1)
chest.opens_at = opens_at                   # works
```

In C#, a part can be set only on an own variable. `chest.OpensAt.Hour = 20` does not compile, as with `Position.X`. The methods change only the copy too, without the warning.

```csharp
Godot.DateTime opensAt = chest.OpensAt;
opensAt.Hour = 20;
chest.OpensAt = opensAt;
```

### How do I save a birthday?

In UTC, for picking, saving and showing. In local time, 24 December at 00:00 in Berlin is still 23 December in New York. (decided by the agent, 2026-12-19)

```gdscript
var birthday := DateTime.from_parts(2000, 12, 24, 0, 0, 0, DateTime.UTC)
print(birthday.format("d MMMM", DateTime.UTC))  # 24 December, on every device
birthday.change_date(2000, 12, 25, DateTime.UTC)  # not birthday.day = 25, that is local time
```

### How do I use a DateTime of .NET in C#?

Assign it directly, in both directions (implicit conversion). To .NET it is always UTC. From .NET, `Utc` stays, `Local` and `Unspecified` count as local time, as in `ToUniversalTime()`. .NET counts in 100 ns, so a rest below 1 microsecond is lost. An empty date becomes `default(System.DateTime)` and back. (decided by the agent, 2026-12-19)

```csharp
System.DateTime netDate = OpensAt;               // 24.12.2026 17:30:00, Kind Utc
Godot.DateTime godotDate = System.DateTime.Now;  // the same moment
```

With `using System;` and `using Godot;` in one file, write `Godot.DateTime`, or add `using DateTime = Godot.DateTime;`.

### Which letters does my own format take?

The ones of C#. An unknown letter is an error, as in `TimeSpan`, so a typing mistake is noticed. Put words into quotes. (decided by the agent, 2026-12-19)

```gdscript
print(event.format("dddd, h:mm tt"))     # Thursday, 6:30 PM
print(event.format("d.M.yyyy, HH 'Uhr'"))  # 24.12.2026, 18 Uhr
```

## Example

**GDScript**
```gdscript
@export var opens_at := DateTime(2026, 12, 24, 18, 30, 0)

func _ready() -> void:
	print(opens_at)                               # 2026-12-24T18:30:00+01:00
	print(opens_at.format("d MMMM yyyy, HH:mm"))  # 24 December 2026, 18:30
	if DateTime.now() < opens_at:
		var left := opens_at - DateTime.now()     # a TimeSpan
		print("%d days" % left.days)
```

**C#**
```csharp
[Export] public Godot.DateTime OpensAt { get; set; } = new Godot.DateTime(year: 2026, month: 12, day: 24, hour: 18, minute: 30, second: 0);

public override void _Ready()
{
    GD.Print(OpensAt);                                         // 2026-12-24T18:30:00+01:00
    GD.Print(OpensAt.ToString(format: "d MMMM yyyy, HH:mm"));  // 24 December 2026, 18:30
    if (Godot.DateTime.Now() < OpensAt)
    {
        Godot.TimeSpan left = OpensAt - Godot.DateTime.Now();
        GD.Print($"{left.Days} days");
    }
}
```

## Guides

- [Dates and Times](Dates-And-Times)
