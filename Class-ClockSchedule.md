# ClockSchedule

> [!IMPORTANT]
> **CREATED IN:** [0.3.2](Whats-New-0.3.2)<br>
> **LAST UPDATED IN:** [0.3.2](Whats-New-0.3.2)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#790](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/790) [!803](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/803) [!799](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/799)

**Inherits:** Node

A node that is active between two times of day.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Signals](#signals)<br>
5\. [Enumerations](#enumerations)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [`clock`](#clock)<br>
&emsp;6.2\. [`effect`](#effect)<br>
&emsp;6.3\. [`from_hour`](#from_hour)<br>
&emsp;6.4\. [`from_minute`](#from_minute)<br>
&emsp;6.5\. [`to_hour`](#to_hour)<br>
&emsp;6.6\. [`to_minute`](#to_minute)<br>
&emsp;6.7\. [`weekdays`](#weekdays)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [`is_active()` -> bool](#is_active---bool)<br>
8\. [Guides](#guides)
<!-- /toc -->

## Description

Use a `ClockSchedule` when something should be on or off by time: a shop open from 9:00 to 18:00 on weekdays, street lights at night. It is active while the `TimeServer` clock `clock` shows a time from `from_hour`:`from_minute` up to (not including) `to_hour`:`to_minute` on one of the `weekdays`. A window that ends before it starts runs over midnight and belongs to the weekday it starts on. If both times are equal, the schedule is active the whole day. It checks when the minute of the clock changes, never per frame. With `effect` it switches its parent on and off, so the parent needs no script. After a clock jump (loading a save with `set_state`) only the state of the new time counts: `activated` or `deactivated` is emitted if the state changed, and no alarm-like replay happens for the skipped time. When the scene starts and the schedule is active, `activated` is emitted once after the scripts connected in `_ready()`.  func _ready(): $Shop/OpenHours.clock = &"world" $Shop/OpenHours.effect = ClockSchedule.EFFECT_PROCESS $Shop/OpenHours.weekdays = 0b0111110 # Monday to Friday. $Shop/OpenHours.activated.connect($Shop/Door.open) 

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.3.2 | StringName | `clock` | `&""` |
| 0.3.2 | int | `effect` | `0` |
| 0.3.2 | int | `from_hour` | `9` |
| 0.3.2 | int | `from_minute` | `0` |
| 0.3.2 | int | `to_hour` | `18` |
| 0.3.2 | int | `to_minute` | `0` |
| 0.3.2 | int | `weekdays` | `2147483647` |

## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.2 | bool | `is_active()` |

## Signals

- `activated()`: Emitted when the schedule becomes active, and once when the scene starts while it is active.
- `deactivated()`: Emitted when the schedule becomes inactive.

## Enumerations

**enum EffectMode**

- `EFFECT_NONE` = 0: Nothing happens to the parent. Use the signals instead.
- `EFFECT_VISIBLE` = 1: The parent is visible while the schedule is active and hidden otherwise. The parent needs a `visible` property, as [CanvasItem] and [Node3D] have.
- `EFFECT_PROCESS` = 2: The parent keeps its `process_mode` while the schedule is active and gets `PROCESS_MODE_DISABLED` otherwise. The original mode is restored when the effect is changed or the schedule leaves the tree.

## Property Descriptions

### `clock`

StringName = `&""`

The name of the clock to watch.

### `effect`

int = `0`

What the schedule does to its parent node. Use it to switch a node on and off by time without a script.

### `from_hour`

int = `9`

The hour when the schedule becomes active.

### `from_minute`

int = `0`

The minute when the schedule becomes active.

### `to_hour`

int = `18`

The hour when the schedule becomes inactive.

### `to_minute`

int = `0`

The minute when the schedule becomes inactive.

### `weekdays`

int = `2147483647`

The weekdays on which the schedule can be active, as flags: bit 0 is Sunday, bit 1 Monday and so on (the weekday of `clock_get_datetime`). The default is every day. The week has as many days as the calendar of the clock (`weekday_names`), 7 for the Gregorian calendar; bits beyond the week are ignored.

## Method Descriptions

### `is_active()` -> bool

Returns `true` while the schedule is active. Use it when a script needs the state at one moment.

## Guides

- No guide yet.
