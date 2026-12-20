# FlexContainer

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#473](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/473) [!565](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/565)

**Inherits:** [Container](https://docs.godotengine.org/en/stable/classes/class_container.html)

A container that lays out its children on lines like a CSS flexbox: wrap, distributed spacing, grow and shrink. Guide: [Flex container](Flex-Container).

<!-- toc -->
**Contents**

1\. [Properties](#properties)<br>
2\. [Methods](#methods)<br>
3\. [Enumerations](#enumerations)<br>
4\. [Theme Properties](#theme-properties)<br>
5\. [Property Descriptions](#property-descriptions)<br>
6\. [Method Descriptions](#method-descriptions)<br>
7\. [Added to Control](#added-to-control)<br>
8\. [Guides](#guides)
<!-- /toc -->

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.3.0 | `AlignMode` | `align_items` | `ALIGN_STRETCH` |
| 0.3.0 | `DirectionMode` | `direction` | `DIRECTION_ROW` |
| 0.3.0 | `int` | `gap` | theme `gap` (4) |
| 0.3.0 | `JustifyMode` | `justify` | `JUSTIFY_START` |
| 0.3.0 | `int` | `line_gap` | theme `line_gap` (4) |
| 0.3.0 | `WrapMode` | `wrap` | `WRAP_NONE` |

## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.0 | `int` | `get_line_count()` const |

## Enumerations

- `DirectionMode`: `DIRECTION_ROW` 0, `DIRECTION_ROW_REVERSE` 1, `DIRECTION_COLUMN` 2, `DIRECTION_COLUMN_REVERSE` 3
- `WrapMode`: `WRAP_NONE` 0, `WRAP_WRAP` 1, `WRAP_REVERSE` 2
- `JustifyMode`: `JUSTIFY_START` 0, `JUSTIFY_CENTER` 1, `JUSTIFY_END` 2, `JUSTIFY_SPACE_BETWEEN` 3, `JUSTIFY_SPACE_AROUND` 4, `JUSTIFY_SPACE_EVENLY` 5
- `AlignMode`: `ALIGN_START` 0, `ALIGN_CENTER` 1, `ALIGN_END` 2, `ALIGN_STRETCH` 3

## Theme Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.3.0 | `int` | `gap` | 4 |
| 0.3.0 | `int` | `line_gap` | 4 |

## Property Descriptions

- **align_items**: cross-axis alignment of the children inside their line; a child overrides it with `Control.flex_align_self`.
- **direction**: main axis and order of the children.
- **gap**: space in pixels between two children of a line. View of the theme constant `gap` (override or theme value); setting creates the override, a negative value removes it.
- **justify**: how the space left on the main axis is distributed on each line (no effect without free space).
- **line_gap**: space in pixels between two lines, like `gap`.
- **wrap**: whether children that do not fit move to a new line.

## Method Descriptions

- **get_line_count() const**: the number of lines of the last layout.

## Added to Control

| Version | Type | Name | Default |
|---|---|---|---|
| 0.3.0 | `FlexAlign` | `flex_align_self` | `FLEX_ALIGN_AUTO` |
| 0.3.0 | `float` | `flex_basis` | `-1.0` |
| 0.3.0 | `float` | `flex_shrink` | `1.0` |

`Control.FlexAlign`: `FLEX_ALIGN_AUTO` 0, `FLEX_ALIGN_START` 1, `FLEX_ALIGN_CENTER` 2, `FLEX_ALIGN_END` 3, `FLEX_ALIGN_STRETCH` 4. The properties only act on a child of a `FlexContainer` and are hidden in the Inspector elsewhere.

## Guides

- [Flex container](Flex-Container)
