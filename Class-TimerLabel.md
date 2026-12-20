# TimerLabel

> [!IMPORTANT]
> **CREATED IN:** [0.3.2](Whats-New-0.3.2)<br>
> **LAST UPDATED IN:** [0.3.2](Whats-New-0.3.2)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#790](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/790) [!803](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/803) [!799](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/799)

**Inherits:** Label

A [Label] that shows the time of a `Timer`.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Property Descriptions](#property-descriptions)<br>
&emsp;3.1\. [`format`](#format)<br>
&emsp;3.2\. [`round_up`](#round_up)<br>
&emsp;3.3\. [`timer`](#timer)<br>
4\. [Method Descriptions](#method-descriptions)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description

Use a `TimerLabel` when you want to show a countdown such as "Bomb in 00:42" or a round timer without a script. It shows the time of the `Timer` at `timer` with the text `format` and updates every frame while the timer runs and when it starts, stops, times out or is paused; it does nothing while the timer is idle. The text is not stored in the scene.  func _ready(): var info = TimerInfo.new() info.total_time = 60.0 $RoundTimer.timer_info = info $TimerLabel.timer = $TimerLabel.get_path_to($RoundTimer) $TimerLabel.round_up = true $RoundTimer.start() 

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.3.2 | String | `format` | `"{mm}:{ss}"` |
| 0.3.2 | bool | `round_up` | `false` |
| 0.3.2 | NodePath | `timer` | `NodePath("")` |

## Property Descriptions

### `format`

String = `"{mm}:{ss}"`

The text to show, with the keys of `format_time`. Use `{d}` or `{dd}` for long countdowns.

### `round_up`

bool = `false`

If `true`, a countdown shows `00:01` until it reaches zero, instead of `00:00` during the last second. Use it for countdowns the player reads. A stopwatch is not affected.

### `timer`

NodePath = `NodePath("")`

The path to the `Timer` to show, relative to this label. If it does not lead to a `Timer`, the text is empty.

## Method Descriptions


## Guides

- No guide yet.
