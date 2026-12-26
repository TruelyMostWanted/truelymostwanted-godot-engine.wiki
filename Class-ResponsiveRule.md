# ResponsiveRule

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#962](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/962)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

One layout for the children of a `ResponsiveContainer`, and from which size on it applies.

**Not to be confused with:**
- [FlexContainer](Class-FlexContainer): has the same layout values, but no limit. It is a node, a rule is a resource.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [align_items](#align_items)<br>
&emsp;4.2\. [direction](#direction)<br>
&emsp;4.3\. [gap](#gap)<br>
&emsp;4.4\. [justify](#justify)<br>
&emsp;4.5\. [line_gap](#line_gap)<br>
&emsp;4.6\. [min_aspect_ratio](#min_aspect_ratio)<br>
&emsp;4.7\. [min_width](#min_width)<br>
&emsp;4.8\. [wrap](#wrap)<br>
5\. [Decisions](#decisions)<br>
6\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** holds two limits and one layout.
- **Does not:** compare sizes or place children (that is [ResponsiveContainer](Class-ResponsiveContainer)).
- **Used by:** the list [rules](Class-ResponsiveContainer#rules).
- **Data model:** [#1340](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1340), `ResponsiveRule`

## Description

Both limits have to be reached. A limit of 0 always is, so a rule without limits means: use this layout as soon as the content fits.

- **Layout:** a rule always sets all values. Only the gaps can come from the container.
- **Name:** set `resource_name`, for example "Wide". The inspector shows it, and scripts can compare it.
- **Shared:** save the rule as a file and use it in several containers. A change reaches all of them in the same frame.
- Use it only on the main thread. It works the same on all platforms.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `AlignMode` | [align_items](#align_items) = `3` |
| 0.4.0 | `DirectionMode` | [direction](#direction) = `0` |
| 0.4.0 | `int` | [gap](#gap) = `-1` |
| 0.4.0 | `JustifyMode` | [justify](#justify) = `0` |
| 0.4.0 | `int` | [line_gap](#line_gap) = `-1` |
| 0.4.0 | `float` | [min_aspect_ratio](#min_aspect_ratio) = `0.0` |
| 0.4.0 | `int` | [min_width](#min_width) = `0` |
| 0.4.0 | `WrapMode` | [wrap](#wrap) = `0` |

The four enums are those of [FlexContainer](Class-FlexContainer#enumerations). On invalid input, an unknown number gives an error and changes nothing.

## Property Descriptions

### align_items
`AlignMode` **align_items** = `3`
- `void set_align_items(value: AlignMode)`
- `AlignMode get_align_items()`

Where the children stand across the direction. The default is `ALIGN_STRETCH`.

### direction
`DirectionMode` **direction** = `0`
- `void set_direction(value: DirectionMode)`
- `DirectionMode get_direction()`

Row or column, also reversed. The default is `DIRECTION_ROW`.

### gap
`int` **gap** = `-1`
- `void set_gap(value: int)`
- `int get_gap()`

Pixels between two children. Every negative number means the gap of the container and is kept as -1.

### justify
`JustifyMode` **justify** = `0`
- `void set_justify(value: JustifyMode)`
- `JustifyMode get_justify()`

What happens with free space along the direction. The default is `JUSTIFY_START`.

### line_gap
`int` **line_gap** = `-1`
- `void set_line_gap(value: int)`
- `int get_line_gap()`

Pixels between two lines. It only matters with [wrap](#wrap). Every negative number means the line gap of the container and is kept as -1.

### min_aspect_ratio
`float` **min_aspect_ratio** = `0.0`
- `void set_min_aspect_ratio(value: float)`
- `float get_min_aspect_ratio()`

The rule applies from this ratio of width to height on. It is the ratio of the visible picture, the window without its black bars, not of the container. 1.0 is a square, a desktop has about 1.78, an upright phone about 0.45.

| Where | Ratio of |
|---|---|
| Window without black bars | the window |
| Window with black bars | `Window.content_scale_size`, exactly |
| `SubViewport` | the `SubViewport` |
| 2D editor | the window size in the project settings |

There are bars only with a stretch mode. With the aspect `keep` the ratio never changes. `keep_width` has bars only in a window wider than the project, `keep_height` only in a narrower one, `ignore` only with the stretch `integer`.

On invalid input: a negative number, `NAN` or `INF` gives an error and changes nothing.

### min_width
`int` **min_width** = `0`
- `void set_min_width(value: int)`
- `int get_min_width()`

The rule applies from this width of the container on, in the pixels of controls. With a stretch mode these are not the pixels of the screen, see [Choose the limit](Responsive-Layouts#1-choose-the-limit).

On invalid input: a negative number gives an error and changes nothing.

### wrap
`WrapMode` **wrap** = `0`
- `void set_wrap(value: WrapMode)`
- `WrapMode get_wrap()`

Whether children that do not fit go to a new line. The default is `WRAP_NONE`.

## Decisions

| Question | Decision |
|---|---|
| Why no largest width? | Another rule with a higher limit takes over there. |
| Why no own property for the name? | Every resource has `resource_name`. |
| Why are the layout values not "as the container"? | A rule then shows the whole layout in one place. The gaps are often the same, so they can. |
| Why do black bars not count? | The menu has the same room as before, so its layout stays. |

## Guides

- [Responsive layouts](Responsive-Layouts): the examples in GDScript, C# and C++
