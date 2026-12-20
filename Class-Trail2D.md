# Class Trail2D

> [!IMPORTANT]
> **CREATED IN:** [0.3.2](Whats-New-0.3.2)<br>
> **LAST UPDATED IN:** [0.3.2](Whats-New-0.3.2)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#788](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/788) [!795](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/795)

Inherits: `Line2D` < `Node2D` < `CanvasItem` < `Node` < `Object`

A node that draws a fading line behind a moving object. Guide: [Trail-2D](Trail-2D).

<!-- toc -->
**Contents**

1\. [Properties](#properties)<br>
2\. [Methods](#methods)<br>
3\. [Enum LimitMode](#enum-limitmode)<br>
4\. [Guides](#guides)
<!-- /toc -->

## Properties

| Version | Type | GDScript / C# | Default |
|---|---|---|---|
| 0.3.2 | `bool` | `emitting` / `Emitting` | `true` |
| 0.3.2 | `Trail2D.LimitMode` | `limit_mode` / `LimitMode` (enum `Trail2D.LimitModeEnum`) | `LIMIT_MODE_LIFETIME` |
| 0.3.2 | `float` | `lifetime` / `Lifetime` (seconds) | `0.5` |
| 0.3.2 | `float` | `max_length` / `MaxLength` (pixels) | `200.0` |
| 0.3.2 | `float` | `min_section_length` / `MinSectionLength` (pixels) | `4.0` |
| 0.3.2 | `bool` | `local_coords` / `LocalCoords` | `false` |

## Methods

| Version | Return | GDScript / C# |
|---|---|---|
| 0.3.2 | `void` | `clear()` / `Clear()` |
| 0.3.2 | `float` | `get_current_length()` / `GetCurrentLength()` |

## Enum LimitMode

`LIMIT_MODE_LIFETIME` = 0, `LIMIT_MODE_MAX_LENGTH` = 1, `LIMIT_MODE_MAX` = 2 (C#: `Lifetime`, `MaxLength`, `Max`).

Everything else (`width`, `width_curve`, `default_color`, `gradient`, `texture`, joints, caps) comes from `Line2D`. `points` and `closed` are set by the trail and not saved.

## Guides
- No guide yet.
