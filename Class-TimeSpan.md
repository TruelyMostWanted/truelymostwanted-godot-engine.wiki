# TimeSpan

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#966](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/966)

**Inherits:** none, `TimeSpan` is a Variant type like [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html)

One duration, such as 4 hours or 2.4 ms.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Constructors](#constructors)<br>
4\. [Properties](#properties)<br>
5\. [Methods](#methods)<br>
6\. [Operators](#operators)<br>
7\. [Property Descriptions](#property-descriptions)<br>
&emsp;7.1\. [days](#days)<br>
&emsp;7.2\. [hours](#hours)<br>
&emsp;7.3\. [microseconds](#microseconds)<br>
&emsp;7.4\. [milliseconds](#milliseconds)<br>
&emsp;7.5\. [minutes](#minutes)<br>
&emsp;7.6\. [seconds](#seconds)<br>
&emsp;7.7\. [total_days](#total_days)<br>
&emsp;7.8\. [total_hours](#total_hours)<br>
&emsp;7.9\. [total_microseconds](#total_microseconds)<br>
&emsp;7.10\. [total_milliseconds](#total_milliseconds)<br>
&emsp;7.11\. [total_minutes](#total_minutes)<br>
&emsp;7.12\. [total_seconds](#total_seconds)<br>
8\. [Method Descriptions](#method-descriptions)<br>
&emsp;8.1\. [add_days](#add_days)<br>
&emsp;8.2\. [add_hours](#add_hours)<br>
&emsp;8.3\. [add_microseconds](#add_microseconds)<br>
&emsp;8.4\. [add_milliseconds](#add_milliseconds)<br>
&emsp;8.5\. [add_minutes](#add_minutes)<br>
&emsp;8.6\. [add_seconds](#add_seconds)<br>
&emsp;8.7\. [format](#format)<br>
&emsp;8.8\. [from_days](#from_days)<br>
&emsp;8.9\. [from_hours](#from_hours)<br>
&emsp;8.10\. [from_microseconds](#from_microseconds)<br>
&emsp;8.11\. [from_milliseconds](#from_milliseconds)<br>
&emsp;8.12\. [from_minutes](#from_minutes)<br>
&emsp;8.13\. [from_seconds](#from_seconds)<br>
&emsp;8.14\. [from_text](#from_text)<br>
&emsp;8.15\. [subtract_days](#subtract_days)<br>
&emsp;8.16\. [subtract_hours](#subtract_hours)<br>
&emsp;8.17\. [subtract_microseconds](#subtract_microseconds)<br>
&emsp;8.18\. [subtract_milliseconds](#subtract_milliseconds)<br>
&emsp;8.19\. [subtract_minutes](#subtract_minutes)<br>
&emsp;8.20\. [subtract_seconds](#subtract_seconds)<br>
&emsp;8.21\. [to_text](#to_text)<br>
9\. [Decisions](#decisions)<br>
&emsp;9.1\. [How do I create a duration?](#how-do-i-create-a-duration)<br>
&emsp;9.2\. [How do I read a duration?](#how-do-i-read-a-duration)<br>
&emsp;9.3\. [How is the whole value called?](#how-is-the-whole-value-called)<br>
&emsp;9.4\. [How do I get my own text format?](#how-do-i-get-my-own-text-format)<br>
&emsp;9.5\. [What does my own format show for a negative duration?](#what-does-my-own-format-show-for-a-negative-duration)<br>
&emsp;9.6\. [How do I use a TimeSpan of .NET in C#?](#how-do-i-use-a-timespan-of-net-in-c)<br>
&emsp;9.7\. [How do I change a duration?](#how-do-i-change-a-duration)<br>
&emsp;9.8\. [Can I set a part to a negative number?](#can-i-set-a-part-to-a-negative-number)<br>
&emsp;9.9\. [What happens with a duration of another object?](#what-happens-with-a-duration-of-another-object)<br>
&emsp;9.10\. [What happens with an invalid number?](#what-happens-with-an-invalid-number)<br>
&emsp;9.11\. [How does a text become a duration again?](#how-does-a-text-become-a-duration-again)<br>
10\. [Example](#example)<br>
11\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** holds one duration: create, calculate, compare, read, change, show as text.
- **Does not:** hold a point in time (that is `DateTime`, [#920](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/920)), measure (`Stopwatch`, [#942](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/942)) or let a player pick a duration (`TimeSpanPicker`, [#966](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/966)).
- **Used by:** scripts, the inspector, `DateTime`, `Stopwatch`.
- **Data model:** [#972](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/972), one `int64_t` with microseconds.

## Description

Use `TimeSpan` instead of a loose number, so the unit is always clear: a chest opens after 4 hours, a function took 2.4 ms. It is a value like `Vector2`: every variable has its own copy. It can be negative and is exact to one microsecond. It works the same on all platforms and on the web.

Every part can be read and set: `wait_time.hours = 4`. The `total_` properties are read-only.

`to_text()` gives a fixed text, and `print()` shows the same: `01:30:00`, with days `2.03:30:00`, with fractions of a second `00:00:00.002400`, negative `-02:00:00`.

A duration that gets too large or too small stays at the largest or smallest value, about 292,000 years. The console shows an error and the game goes on.

A `float` is rounded to the nearest microsecond, a half away from zero: `from_milliseconds(2.4)` gives 2400 microseconds. Infinity counts as out of range. This is for the constructor, `from_`, `add_` and `subtract_`: a part you set, such as `microseconds = 1.5`, is cut off. 0 is allowed in every `add_` and `subtract_` method and changes nothing.

`typeof(wait_time)` gives `TYPE_TIME_SPAN`, in C# `Variant.Type.TimeSpan`. `type_string()` gives `"TimeSpan"`. Use the name, not its number: the number can change with a new Godot version.

Two durations of the same length are the same key in a `Dictionary`, and `in` finds them in an `Array`. `wait_time == null` is `false`, without an error. In an `if`, a duration of zero counts as `false`, every other one as `true`.

A C++ extension uses it through `Variant`, there is no C++ class `TimeSpan` in godot-cpp: see [Durations](Durations#c-gdextension).

## Constructors

| Signature | Description |
|---|---|
| TimeSpan() | A duration of zero. Takes no input, so nothing can be invalid. |
| TimeSpan(from: `TimeSpan`) | A copy of `from`. Every `TimeSpan` is valid, so no input is invalid. |
| TimeSpan(days: `int`, hours: `int`, minutes: `int`, seconds: `int`, milliseconds: `float`) | The sum of all units. 1 hour and 30 minutes are `TimeSpan(0, 1, 30, 0, 0)`, the same as `TimeSpan(0, 0, 90, 0, 0)`. On invalid input: a sum out of range stays at the largest or smallest value, `NAN` gives zero, both with an error. |

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `int` | [days](#days) = `0` |
| 0.4.0 | `int` | [hours](#hours) = `0` |
| 0.4.0 | `int` | [microseconds](#microseconds) = `0` |
| 0.4.0 | `int` | [milliseconds](#milliseconds) = `0` |
| 0.4.0 | `int` | [minutes](#minutes) = `0` |
| 0.4.0 | `int` | [seconds](#seconds) = `0` |
| 0.4.0 | `float` | [total_days](#total_days) = `0.0` |
| 0.4.0 | `float` | [total_hours](#total_hours) = `0.0` |
| 0.4.0 | `int` | [total_microseconds](#total_microseconds) = `0` |
| 0.4.0 | `float` | [total_milliseconds](#total_milliseconds) = `0.0` |
| 0.4.0 | `float` | [total_minutes](#total_minutes) = `0.0` |
| 0.4.0 | `float` | [total_seconds](#total_seconds) = `0.0` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `void` | [add_days](#add_days)(days: `float`) |
| 0.4.0 | `void` | [add_hours](#add_hours)(hours: `float`) |
| 0.4.0 | `void` | [add_microseconds](#add_microseconds)(microseconds: `int`) |
| 0.4.0 | `void` | [add_milliseconds](#add_milliseconds)(milliseconds: `float`) |
| 0.4.0 | `void` | [add_minutes](#add_minutes)(minutes: `float`) |
| 0.4.0 | `void` | [add_seconds](#add_seconds)(seconds: `float`) |
| 0.4.0 | `String` | [format](#format)(format: `String`) const |
| 0.4.0 | `TimeSpan` | [from_days](#from_days)(days: `float`) static |
| 0.4.0 | `TimeSpan` | [from_hours](#from_hours)(hours: `float`) static |
| 0.4.0 | `TimeSpan` | [from_microseconds](#from_microseconds)(microseconds: `int`) static |
| 0.4.0 | `TimeSpan` | [from_milliseconds](#from_milliseconds)(milliseconds: `float`) static |
| 0.4.0 | `TimeSpan` | [from_minutes](#from_minutes)(minutes: `float`) static |
| 0.4.0 | `TimeSpan` | [from_seconds](#from_seconds)(seconds: `float`) static |
| 0.4.0 | `TimeSpan` | [from_text](#from_text)(text: `String`) static |
| 0.4.0 | `void` | [subtract_days](#subtract_days)(days: `float`) |
| 0.4.0 | `void` | [subtract_hours](#subtract_hours)(hours: `float`) |
| 0.4.0 | `void` | [subtract_microseconds](#subtract_microseconds)(microseconds: `int`) |
| 0.4.0 | `void` | [subtract_milliseconds](#subtract_milliseconds)(milliseconds: `float`) |
| 0.4.0 | `void` | [subtract_minutes](#subtract_minutes)(minutes: `float`) |
| 0.4.0 | `void` | [subtract_seconds](#subtract_seconds)(seconds: `float`) |
| 0.4.0 | `String` | [to_text](#to_text)() const |

## Operators

| Version | Return | Signature | Description |
|---|---|---|---|
| 0.4.0 | `TimeSpan` | operator +(right: `TimeSpan`) | Adds two durations: 1 hour and 30 minutes give 90 minutes. Out of range: stays at the largest or smallest value, with an error. |
| 0.4.0 | `TimeSpan` | operator -(right: `TimeSpan`) | Subtracts: 1 hour minus 3 hours gives -2 hours. Out of range: stays at the largest or smallest value, with an error. |
| 0.4.0 | `TimeSpan` | operator unary-() | The same length with the other sign: `-wait_time` of 2 hours is -2 hours. The smallest value gives the largest one, with an error. |
| 0.4.0 | `bool` | operator ==(right: `TimeSpan`) | `true` if both have the same length. 60 minutes equal 1 hour. |
| 0.4.0 | `bool` | operator !=(right: `TimeSpan`) | `true` if the lengths differ. |
| 0.4.0 | `bool` | operator <(right: `TimeSpan`) | `true` if this duration is shorter. -2 hours are less than zero. |
| 0.4.0 | `bool` | operator <=(right: `TimeSpan`) | `true` if this duration is shorter or equal. |
| 0.4.0 | `bool` | operator >(right: `TimeSpan`) | `true` if this duration is longer. |
| 0.4.0 | `bool` | operator >=(right: `TimeSpan`) | `true` if this duration is longer or equal. |

## Property Descriptions

### days
`int` **days** = `0`

The days part of the duration. 2 days, 3 hours and 30 minutes give `2`. Range: any number in the range of the type, negative for a negative duration. For the whole duration, use `total_days`.

Setting it replaces only this part: `days = 4` makes 4 days, 3 hours and 30 minutes of it. On invalid input: a result out of range stays at the largest or smallest value, `NAN` changes nothing, both with an error.

### hours
`int` **hours** = `0`

The hours part of the duration. 2 days, 3 hours and 30 minutes give `3`. Range: -23 to 23, negative for a negative duration. For the whole duration, use `total_hours`.

Setting it replaces only this part, and too large a number carries over: `hours = 30` makes 3 days, 6 hours and 30 minutes of it. On invalid input: a result out of range stays at the largest or smallest value, `NAN` changes nothing, both with an error.

### microseconds
`int` **microseconds** = `0`

The microseconds part of the duration. 2.4 ms give `400`. Range: -999 to 999, negative for a negative duration. For the whole duration, use `total_microseconds`.

Setting it replaces only this part, and too large a number carries over: `microseconds = 1500` makes 3.5 ms of it. On invalid input: a result out of range stays at the largest or smallest value, `NAN` changes nothing, both with an error.

### milliseconds
`int` **milliseconds** = `0`

The milliseconds part of the duration. 2.4 ms give `2`. Range: -999 to 999, negative for a negative duration. For the whole duration, use `total_milliseconds`.

Setting it replaces only this part, and too large a number carries over: `milliseconds = 1500` makes 1.5004 seconds of it. On invalid input: a result out of range stays at the largest or smallest value, `NAN` changes nothing, both with an error.

### minutes
`int` **minutes** = `0`

The minutes part of the duration. 90 minutes give `30`. Range: -59 to 59, negative for a negative duration. For the whole duration, use `total_minutes`.

Setting it replaces only this part, and too large a number carries over: 1 hour and 10 minutes with `minutes = 90` give 2 hours and 30 minutes. On invalid input: a result out of range stays at the largest or smallest value, `NAN` changes nothing, both with an error.

### seconds
`int` **seconds** = `0`

The seconds part of the duration. 90 seconds give `30`. Range: -59 to 59, negative for a negative duration. For the whole duration, use `total_seconds`.

Setting it replaces only this part, and too large a number carries over: 1 minute and 10 seconds with `seconds = 90` give 2 minutes and 30 seconds. On invalid input: a result out of range stays at the largest or smallest value, `NAN` changes nothing, both with an error.

### total_days
`float` **total_days** = `0.0`

The whole duration in days, with fractions. 36 hours give `1.5`. Read-only. For one part, use `days`.

### total_hours
`float` **total_hours** = `0.0`

The whole duration in hours, with fractions. 90 minutes give `1.5`. Read-only. For one part, use `hours`.

### total_microseconds
`int` **total_microseconds** = `0`

The whole duration in microseconds. 2.4 ms give `2400`. This is the stored value, so it is exact. Read-only.

### total_milliseconds
`float` **total_milliseconds** = `0.0`

The whole duration in milliseconds, with fractions. 2.4 ms give `2.4`. Read-only. For one part, use `milliseconds`.

### total_minutes
`float` **total_minutes** = `0.0`

The whole duration in minutes, with fractions. 90 minutes give `90.0`. Read-only. For one part, use `minutes`.

### total_seconds
`float` **total_seconds** = `0.0`

The whole duration in seconds, with fractions. 90 minutes give `5400.0`. Read-only. For one part, use `seconds`.

## Method Descriptions

### add_days
`void` **add_days**(days: `float`)

Adds days to this duration itself, only positive numbers. 1 day plus `add_days(2)` gives 3 days. On invalid input: a negative number or `NAN` changes nothing, a result out of range stays at the largest value, both with an error.

### add_hours
`void` **add_hours**(hours: `float`)

Adds hours to this duration itself, only positive numbers. 30 minutes plus `add_hours(1)` gives 1 hour and 30 minutes. On invalid input: a negative number or `NAN` changes nothing, a result out of range stays at the largest value, both with an error.

### add_microseconds
`void` **add_microseconds**(microseconds: `int`)

Adds microseconds to this duration itself, only positive numbers. 2 ms plus `add_microseconds(400)` gives 2.4 ms. On invalid input: a negative number changes nothing, a result out of range stays at the largest value, both with an error.

### add_milliseconds
`void` **add_milliseconds**(milliseconds: `float`)

Adds milliseconds to this duration itself, only positive numbers. 1 second plus `add_milliseconds(500)` gives 1.5 seconds. On invalid input: a negative number or `NAN` changes nothing, a result out of range stays at the largest value, both with an error.

### add_minutes
`void` **add_minutes**(minutes: `float`)

Adds minutes to this duration itself, only positive numbers. 90 minutes plus `add_minutes(10)` gives 1 hour and 40 minutes. On invalid input: a negative number or `NAN` changes nothing, a result out of range stays at the largest value, both with an error.

### add_seconds
`void` **add_seconds**(seconds: `float`)

Adds seconds to this duration itself, only positive numbers. 1 minute plus `add_seconds(30)` gives 90 seconds. On invalid input: a negative number or `NAN` changes nothing, a result out of range stays at the largest value, both with an error.

### format
`String` **format**(format: `String`) const

The duration as text in your own format, with the letters of C#: 4 hours with `"hh:mm"` give `04:00`, a lap time with `"mm:ss.fff"` gives `01:23.456`. A backslash before `:` and `.` is allowed and changes nothing. A negative duration gets a minus in front: -2 hours with `"hh:mm"` give `-02:00`.

| Letters | Meaning | 2 days, 3 hours, 5 minutes, 7.0420 seconds |
|---|---|---|
| `d` to `dddddddd` | days, at least that many digits | `d`: `2`, `ddd`: `002` |
| `h`, `hh` | hours, 0 to 23 | `3`, `03` |
| `m`, `mm` | minutes, 0 to 59 | `5`, `05` |
| `s`, `ss` | seconds, 0 to 59 | `7`, `07` |
| `f` to `fffffff` | that many digits of the fraction | `fff`: `042` |
| `F` to `FFFFFFF` | the same, without zeros at the end | `FFF`: `042`, `FF`: `04` |

Text in `'single'` or `"double"` quotes and a character after a backslash stay as they are: `"h' h 'mm' min'"` gives `3 h 05 min`. Every character that is not a letter needs no quotes. A `%` in front of a single letter, as in C#, is allowed and changes nothing. `"c"` and an empty format give the fixed text.

A unit without its letter is left out: 2 days and 4 hours with `"hh:mm"` give `04:00`, as in C#. Nothing is rounded: 1.999 seconds with `"ss"` give `01`.

On invalid input, which is another letter (`"hh:xx"`), too many of one letter (`"hhh"`) or an open quote: an error in the console, returns the fixed text of `to_text()`.

In C#: `ToString(format: "hh:mm")`. Unlike `System.TimeSpan`, it keeps the minus.

### from_days
`TimeSpan` **from_days**(days: `float`) static

Creates a duration from days. `from_days(1.5)` gives 36 hours. On invalid input: a value out of range gives the largest or smallest value, `NAN` gives zero, both with an error.

### from_hours
`TimeSpan` **from_hours**(hours: `float`) static

Creates a duration from hours. `from_hours(4)` gives 4 hours. On invalid input: a value out of range gives the largest or smallest value, `NAN` gives zero, both with an error.

### from_microseconds
`TimeSpan` **from_microseconds**(microseconds: `int`) static

Creates a duration from microseconds. `from_microseconds(2400)` gives 2.4 ms. Every `int` is in range, so no input is invalid.

### from_milliseconds
`TimeSpan` **from_milliseconds**(milliseconds: `float`) static

Creates a duration from milliseconds. `from_milliseconds(2.4)` gives 2400 microseconds. On invalid input: a value out of range gives the largest or smallest value, `NAN` gives zero, both with an error.

### from_minutes
`TimeSpan` **from_minutes**(minutes: `float`) static

Creates a duration from minutes. `from_minutes(90)` gives 1 hour and 30 minutes. On invalid input: a value out of range gives the largest or smallest value, `NAN` gives zero, both with an error.

### from_seconds
`TimeSpan` **from_seconds**(seconds: `float`) static

Creates a duration from seconds. `from_seconds(0.5)` gives 500 ms. On invalid input: a value out of range gives the largest or smallest value, `NAN` gives zero, both with an error.

### from_text
`TimeSpan` **from_text**(text: `String`) static

Creates a duration from the fixed text that `to_text()` gives: `"04:00:00"`, `"2.03:30:00"`, `"-02:00:00"` or `"00:00:00.002400"`. Use it for JSON files, tables and input fields. The form is `[-][days.]hours:minutes:seconds[.fraction]`. Hours go from 0 to 23, minutes and seconds from 0 to 59, with one or two digits. The fraction has one to seven digits: `.5` is half a second, the seventh digit (from .NET) is dropped. Spaces around the text are ignored. On invalid input such as `"4 hours"`, `"04:00"`, `"24:00:00"` or an empty text: an error in the console, returns zero. A text out of range gives the largest or smallest value, with an error.

In C#: `Parse(text: "04:00:00")`.

### subtract_days
`void` **subtract_days**(days: `float`)

Subtracts days from this duration itself, only positive numbers. 3 days and `subtract_days(2)` give 1 day. On invalid input: a negative number or `NAN` changes nothing, a result out of range stays at the smallest value, both with an error.

### subtract_hours
`void` **subtract_hours**(hours: `float`)

Subtracts hours from this duration itself, only positive numbers. 1 hour and `subtract_hours(3)` give -2 hours. On invalid input: a negative number or `NAN` changes nothing, a result out of range stays at the smallest value, both with an error.

### subtract_microseconds
`void` **subtract_microseconds**(microseconds: `int`)

Subtracts microseconds from this duration itself, only positive numbers. 2.4 ms and `subtract_microseconds(400)` give 2 ms. On invalid input: a negative number changes nothing, a result out of range stays at the smallest value, both with an error.

### subtract_milliseconds
`void` **subtract_milliseconds**(milliseconds: `float`)

Subtracts milliseconds from this duration itself, only positive numbers. 1.5 seconds and `subtract_milliseconds(500)` give 1 second. On invalid input: a negative number or `NAN` changes nothing, a result out of range stays at the smallest value, both with an error.

### subtract_minutes
`void` **subtract_minutes**(minutes: `float`)

Subtracts minutes from this duration itself, only positive numbers. 90 minutes and `subtract_minutes(10)` give 1 hour and 20 minutes. On invalid input: a negative number or `NAN` changes nothing, a result out of range stays at the smallest value, both with an error.

### subtract_seconds
`void` **subtract_seconds**(seconds: `float`)

Subtracts seconds from this duration itself, only positive numbers. 90 seconds and `subtract_seconds(30)` give 1 minute. On invalid input: a negative number or `NAN` changes nothing, a result out of range stays at the smallest value, both with an error.

### to_text
`String` **to_text**() const

Returns the duration in the fixed format: `01:30:00`, with days `2.03:30:00`, with fractions of a second `00:00:00.002400`, negative `-02:00:00`. `from_text()` reads it back. Takes no input, so nothing can be invalid. For your own format, use `format()`.

In C#: `ToString()`.

## Decisions

### How do I create a duration?

Both ways: one call per unit, and a constructor for several units.

```gdscript
var chest := TimeSpan.from_hours(4)
var big_chest := TimeSpan(0, 1, 30, 0, 0)  # 1 hour and 30 minutes
```

### How do I read a duration?

As in C#: `minutes` is the part, `total_minutes` the whole duration. The same for every other unit.

```gdscript
var left := TimeSpan.from_minutes(90)
label.text = "%d h %d min" % [left.hours, left.minutes]  # 1 h 30 min
progress_bar.value = left.total_minutes                  # 90.0
```

### How is the whole value called?

`total_microseconds`. It fits `total_minutes`, and the name says the unit. A tick is 100 ns in C# and Unreal, so `ticks` would mislead.

```gdscript
print(TimeSpan.from_milliseconds(2.4).total_microseconds)  # 2400
```

### How do I get my own text format?

With `format()` and the letters of C#. In C# it is `ToString()`, as usual there.

```gdscript
var span := TimeSpan.from_hours(4)
print(span)                  # 04:00:00
print(span.format("hh:mm"))  # 04:00
```

```csharp
GD.Print(span.ToString(format: "hh:mm"));  // 04:00
```

### What does my own format show for a negative duration?

A minus in front, as in `to_text()`. `System.TimeSpan` leaves it out, so "2 hours late" would look like "2 hours left".

```gdscript
var late := TimeSpan.from_hours(-2)
print(late.format("hh:mm"))  # -02:00
```

### How do I use a TimeSpan of .NET in C#?

Assign it directly, in both directions (implicit conversion). .NET counts in 100 ns, so a rest below 1 microsecond is lost on the way to Godot. A duration too long for .NET (about 29,000 years) stays at its largest or smallest value, with an error.

```csharp
Godot.TimeSpan levelTime = stopwatch.Elapsed;  // from System.TimeSpan
System.TimeSpan netTime = levelTime;           // and back
```

### How do I change a duration?

Set a part, or use the `add_` and `subtract_` methods, one pair per unit. Both change the duration itself. The methods take only positive numbers. The operators `+` and `-` always give a new one.

Setting a part replaces it, the other parts stay. Too large a number carries over. The `total_` properties are read-only.

```gdscript
var lunch := TimeSpan(0, 1, 10, 0, 0)
lunch.minutes = 90                                    # lunch is 02:30:00

var wait_time := TimeSpan.from_minutes(90)
wait_time.subtract_minutes(10)                        # wait_time is 01:20:00
wait_time.add_minutes(5)                              # wait_time is 01:25:00
var shorter := wait_time - TimeSpan.from_minutes(10)  # 01:15:00, wait_time stays 01:25:00
```

### Can I set a part to a negative number?

Yes. The duration is the sum of its parts, as in the constructor, so a negative part counts backwards. The parts of a negative duration are negative too. Setting a part to the number it already has changes nothing. (decided by the agent, 2026-12-19)

```gdscript
var left := TimeSpan(0, 1, 10, 0, 0)
left.minutes -= 20  # 10 - 20 = -10, left is 00:50:00

var late := TimeSpan.from_minutes(-150)  # hours is -2, minutes is -30
late.hours = -3                          # -03:30:00
late.hours = 3                           # 02:30:00, 3 hours minus 30 minutes
```

### What happens with a duration of another object?

In GDScript, setting a part changes the chest, as with `position.x = 5`.

Otherwise `chest.wait_time` gives a copy, as with `Vector2`. An `add_` or `subtract_` method would change only this copy, so the script editor shows a warning. Use `+=` or `-=` instead.

```gdscript
chest.wait_time.hours = 4                     # works
chest.wait_time.subtract_minutes(10)          # warning: the chest keeps its value
chest.wait_time -= TimeSpan.from_minutes(10)  # works
```

In C#, a part can be set only on an own variable. `chest.WaitTime.Hours = 4` does not compile, as with `Position.X`. The methods change only the copy too, without the warning.

```csharp
Godot.TimeSpan waitTime = chest.WaitTime;
waitTime.Hours = 4;
chest.WaitTime = waitTime;
```

### What happens with an invalid number?

An error in the console, the game goes on. `add_` and `subtract_` change nothing on a negative number or `NAN`. `from_` methods and the constructor give zero on `NAN`. A negative number is fine there, because a duration can be negative.

Setting a part to `NAN` changes nothing, with an error. A fraction is cut off, as with `Vector2i`: `hours = 1.5` gives 1. For 1.5 hours, use `from_hours(1.5)` or `add_hours(1.5)`. Setting a `total_` property gives an error and changes nothing. (decided by the agent, 2026-12-19)

```gdscript
var wait_time := TimeSpan.from_minutes(90)
wait_time.add_minutes(-10)                 # error, stays 01:30:00
print(TimeSpan.from_minutes(NAN))          # error, 00:00:00
print(TimeSpan.from_minutes(-10))          # -00:10:00
```

### How does a text become a duration again?

With `from_text()`, the way back from `to_text()`. Scene files do not need it: they store `TimeSpan(0, 4, 0, 0, 0)`, like the constructor.

```gdscript
var text := chest.wait_time.to_text()  # "04:00:00"
chest.wait_time = TimeSpan.from_text(text)
```

## Example

**GDScript**
```gdscript
@export var wait_time := TimeSpan.from_hours(4)

func _ready() -> void:
	var longer := wait_time + TimeSpan(0, 1, 30, 0, 0)
	print(longer)                # 05:30:00
	print(longer.minutes)        # 30
	print(longer.total_minutes)  # 330.0
```

**C#**
```csharp
[Export] public Godot.TimeSpan WaitTime { get; set; } = Godot.TimeSpan.FromHours(hours: 4);

public override void _Ready()
{
    Godot.TimeSpan longer = WaitTime + new Godot.TimeSpan(days: 0, hours: 1, minutes: 30, seconds: 0, milliseconds: 0);
    GD.Print(longer);               // 05:30:00
    GD.Print(longer.Minutes);       // 30
    GD.Print(longer.TotalMinutes);  // 330
}
```

## Guides

- No guide yet.
