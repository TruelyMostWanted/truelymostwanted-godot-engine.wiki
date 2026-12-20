# ClockAlarm

> [!IMPORTANT]
> **CREATED IN:** [0.3.2](Whats-New-0.3.2)<br>
> **LAST UPDATED IN:** [0.3.2](Whats-New-0.3.2)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#790](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/790) [!803](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/803) [!799](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/799)

**Inherits:** Node

A node that emits a signal when a clock shows a moment.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Signals](#signals)<br>
4\. [Enumerations](#enumerations)<br>
5\. [Property descriptions](#property-descriptions)<br>
&emsp;5.1\. [`clock`](#clock)<br>
&emsp;5.2\. [`day`](#day)<br>
&emsp;5.3\. [`hour`](#hour)<br>
&emsp;5.4\. [`minute`](#minute)<br>
&emsp;5.5\. [`repeat`](#repeat)<br>
6\. [Method descriptions](#method-descriptions)
<!-- /toc -->

## Description

Use a `ClockAlarm` when you want to react to a moment of a `TimeServer` clock, such as "every day at 9:00" or "on day 10 at 22:00", without connecting `clock_unit_changed` and comparing values yourself. It checks when the minute of the clock changes and emits `triggered` when the time matches `repeat`, `day`, `hour` and `minute`. A value of `-1` matches any value. The alarm only reacts to time that passes. A jump of the clock (`clock_set_time`, `set_state` after loading a save) triggers nothing, so skipped moments do not fire. On a very fast clock that passes several minutes in one frame, every minute since the last check is tested, so the moment is never missed; if a moment lies in several of them (for example every hour), the signal is emitted once in that frame.  func _ready(): $WolfAlarm.clock = &"world" $WolfAlarm.repeat = ClockAlarm.REPEAT_ONCE $WolfAlarm.day = 10 $WolfAlarm.hour = 22 $WolfAlarm.minute = 0 $WolfAlarm.triggered.connect(spawn_wolves) 

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.3.2 | StringName | `clock` | `&""` |
| 0.3.2 | int | `day` | `-1` |
| 0.3.2 | int | `hour` | `-1` |
| 0.3.2 | int | `minute` | `0` |
| 0.3.2 | int | `repeat` | `2` |

## Signals

- `triggered()`: Emitted when the clock shows the moment. Connect it to the code that should run at that time.

## Enumerations

**enum RepeatMode**

- `REPEAT_ONCE` = 0: Triggers once, the first time the clock shows the moment. It can trigger again after the node re-entered the tree or a property changed.
- `REPEAT_EVERY_HOUR` = 1: Triggers every hour at `minute`.
- `REPEAT_EVERY_DAY` = 2: Triggers every day at `hour` and `minute`.
- `REPEAT_EVERY_WEEK` = 3: Triggers every week on the weekday `day` at `hour` and `minute`.
- `REPEAT_EVERY_MONTH` = 4: Triggers every month on the day `day` at `hour` and `minute`.

## Property descriptions

### `clock`

StringName = `&""`

The name of the clock to watch. Use it to choose between real, play and in-game time.

### `day`

int = `-1`

The day, for `REPEAT_ONCE` and `REPEAT_EVERY_MONTH` the day of the month (on a session or play clock the days passed), for `REPEAT_EVERY_WEEK` the weekday (`0` is Sunday). Ignored by `REPEAT_EVERY_HOUR` and `REPEAT_EVERY_DAY`. `-1` matches any day.

### `hour`

int = `-1`

The hour of the day. Ignored by `REPEAT_EVERY_HOUR`. `-1` matches any hour.

### `minute`

int = `0`

The minute of the hour. `-1` matches every minute.

### `repeat`

int = `2`

How often the moment comes back. Use `REPEAT_ONCE` for a single event and the other values for recurring events.

## Method descriptions
