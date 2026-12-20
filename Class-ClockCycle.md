# ClockCycle

> [!IMPORTANT]
> **CREATED IN:** [0.3.2](Whats-New-0.3.2)<br>
> **LAST UPDATED IN:** [0.3.2](Whats-New-0.3.2)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#790](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/790) [!803](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/803) [!799](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/799)

**Inherits:** Node

A node that moves an animation with the progress of a clock.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [`animation`](#animation)<br>
&emsp;4.2\. [`animation_player`](#animation_player)<br>
&emsp;4.3\. [`clock`](#clock)<br>
&emsp;4.4\. [`period`](#period)<br>
&emsp;4.5\. [`preview_progress`](#preview_progress)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [`get_progress()` -> float](#get_progress---float)<br>
6\. [Guides](#guides)
<!-- /toc -->

## Description

Use a `ClockCycle` for looks that follow the time of day: the sun, the sky colour, ambient sound. Make an [AnimationPlayer] animation that is the length of one cycle (for example 1 second, with keys for the whole day) and set `animation_player` and `animation`. Each frame the node moves the animation to the position that `clock` has reached in its `period`: at noon of a `CLOCK_UNIT_DAY` period, the animation is at half its length. It does not play the animation and needs no script. It is the only node of this group that processes each frame, and it only seeks when the progress changed. In the editor, `preview_progress` moves the animation by hand to light a scene for a time of day. It is not stored in the scene and has no effect in the running game.  func _ready(): $DayNight.clock = &"world" $DayNight.period = Clock.CLOCK_UNIT_DAY $DayNight.animation_player = $DayNight.get_path_to($AnimationPlayer) $DayNight.animation = &"day" 

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.3.2 | StringName | `animation` | `&""` |
| 0.3.2 | NodePath | `animation_player` | `NodePath("")` |
| 0.3.2 | StringName | `clock` | `&""` |
| 0.3.2 | int | `period` | `3` |
| 0.3.2 | float | `preview_progress` | `0.0` |

## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.2 | float | `get_progress()` |

## Property Descriptions

### `animation`

StringName = `&""`

The name of the animation to move. It should be the length of one cycle; its length is mapped to the whole period.

### `animation_player`

NodePath = `NodePath("")`

The path to the [AnimationPlayer], relative to this node.

### `clock`

StringName = `&""`

The name of the clock to follow.

### `period`

int = `3`

The length of one cycle. Use `CLOCK_UNIT_DAY` for day and night, `CLOCK_UNIT_YEAR` for the seasons.

### `preview_progress`

float = `0.0`

Editor only: the progress through the cycle, from `0.0` to `1.0`, that moves the animation while you edit the scene. It is not stored in the scene and does nothing in the running game.

## Method Descriptions

### `get_progress()` -> float

Returns the progress through the cycle that the node last read from the clock, from `0.0` to `1.0`. Use it to drive things the animation cannot, such as the volume of a sound.

## Guides

- No guide yet.
