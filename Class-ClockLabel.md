# ClockLabel

> [!IMPORTANT]
> **CREATED IN:** [0.3.2](Whats-New-0.3.2)<br>
> **LAST UPDATED IN:** [0.3.2](Whats-New-0.3.2)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#790](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/790) [!803](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/803) [!799](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/799)

**Inherits:** Label

A [Label] that shows a clock of `TimeServer`.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Property descriptions](#property-descriptions)<br>
&emsp;3.1\. [`clock`](#clock)<br>
&emsp;3.2\. [`format`](#format)<br>
&emsp;3.3\. [`refresh`](#refresh)<br>
4\. [Method descriptions](#method-descriptions)
<!-- /toc -->

## Description

Use a `ClockLabel` when you want to show the play time in a pause menu or the date in a HUD without a script. It shows the clock `clock` with the text `format` and updates when `TimeServer` emits `clock_unit_changed` for `refresh`, when the clock is set with `clock_set_time` or `set_state`, and when it is paused or resumed, never per frame. The text is not stored in the scene. If the clock does not exist, the text is empty. In the editor no clock runs: the label shows `format` applied to a sample time (Saturday, 15 March 2025, 09:41:07) so you can place and size it.  func _ready(): $PlayTime.clock = &"play" $PlayTime.format = "{dd}:{hh}:{mm}:{ss}" $WorldDate.clock = &"world" $WorldDate.format = "Day {d}, {hh}:{mm}" $WorldDate.refresh = Clock.CLOCK_UNIT_MINUTE 

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.3.2 | StringName | `clock` | `&""` |
| 0.3.2 | String | `format` | `"{dd}:{hh}:{mm}:{ss}"` |
| 0.3.2 | int | `refresh` | `0` |

## Property descriptions

### `clock`

StringName = `&""`

The name of the clock to show: a built-in clock, a clock of `time/clocks` or a clock added with `add_clock`. Use it to choose which time the label shows.

### `format`

String = `"{dd}:{hh}:{mm}:{ss}"`

The text to show, with the keys of `clock_format`. Use it to choose between a duration (`{dd}:{hh}:{mm}:{ss}`) and a date (`{year}-{month}-{day}`).

### `refresh`

int = `0`

The unit whose change updates the text. Use a coarser unit such as `CLOCK_UNIT_MINUTE` when the text has no seconds. The clock must emit this unit (see `notify_units`).

## Method descriptions
