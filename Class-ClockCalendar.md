# ClockCalendar

> [!IMPORTANT]
> **CREATED IN:** [0.3.2](Whats-New-0.3.2)<br>
> **LAST UPDATED IN:** [0.3.2](Whats-New-0.3.2)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#790](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/790) [!803](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/803) [!799](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/799)

**Inherits:** Resource

The calendar of an own world for a simulation `Clock`.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Property descriptions](#property-descriptions)<br>
&emsp;3.1\. [`days_per_month`](#days_per_month)<br>
&emsp;3.2\. [`hours_per_day`](#hours_per_day)<br>
&emsp;3.3\. [`minutes_per_hour`](#minutes_per_hour)<br>
&emsp;3.4\. [`month_names`](#month_names)<br>
&emsp;3.5\. [`weekday_names`](#weekday_names)<br>
4\. [Method descriptions](#method-descriptions)
<!-- /toc -->

## Description

A `ClockCalendar` defines days, months and names of an own world for a `CLOCK_KIND_SIMULATION` clock (see `calendar`). There are no leap years. Time `0` is year 1, month 1, day 1, 00:00:00, and a second is always a second. `clock_get_datetime` and `clock_format` use it.  [gdscript] var calendar = ClockCalendar.new() calendar.hours_per_day = 20 calendar.days_per_month = PackedInt32Array([30, 30, 30, 30, 30, 30, 30, 30, 30, 30, 30, 30]) calendar.month_names = PackedStringArray(["Frostfall", "Seedmoon"]) # Months without a name show an empty name. var world = Clock.new() world.name = &"world" world.kind = Clock.CLOCK_KIND_SIMULATION world.calendar = calendar TimeServer.add_clock(world) [/gdscript] [csharp] var calendar = new ClockCalendar(); calendar.HoursPerDay = 20; calendar.DaysPerMonth = new int[] { 30, 30, 30, 30, 30, 30, 30, 30, 30, 30, 30, 30 }; calendar.MonthNames = new string[] { "Frostfall", "Seedmoon" }; // Months without a name show an empty name. var world = new Clock(); world.Name = "world"; world.Kind = Clock.ClockKind.Simulation; world.Calendar = calendar; TimeServer.AddClock(world); [/csharp] 

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.3.2 | PackedInt32Array | `days_per_month` | `PackedInt32Array(31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31)` |
| 0.3.2 | int | `hours_per_day` | `24` |
| 0.3.2 | int | `minutes_per_hour` | `60` |
| 0.3.2 | PackedStringArray | `month_names` | `PackedStringArray()` |
| 0.3.2 | PackedStringArray | `weekday_names` | `PackedStringArray()` |

## Property descriptions

### `days_per_month`

PackedInt32Array = `PackedInt32Array(31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31)`

The length of each month in days; the number of entries is the number of months. At least one month, each with at least one day.

### `hours_per_day`

int = `24`

The hours of a day.

### `minutes_per_hour`

int = `60`

The minutes of an hour. A minute always has 60 seconds.

### `month_names`

PackedStringArray = `PackedStringArray()`

The names of the months, in order. A month without an entry has an empty name.

### `weekday_names`

PackedStringArray = `PackedStringArray()`

The names of the weekdays; the number of entries is the length of a week. Empty: a week of 7 days without names. Day 1 of year 1 is the first weekday.

## Method descriptions
