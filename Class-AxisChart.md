# AxisChart

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURES:** [#937](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/937)

**Inherits:** [Chart](Class-Chart)

Abstract base class for charts with an x axis and a y axis.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Theme Properties](#theme-properties)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [coordinate_anchor](#coordinate_anchor)<br>
&emsp;6.2\. [x_axis](#x_axis)<br>
&emsp;6.3\. [y_axis](#y_axis)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [chart_to_local](#chart_to_local)<br>
&emsp;7.2\. [local_to_value](#local_to_value)<br>
&emsp;7.3\. [local_to_x](#local_to_x)<br>
8\. [Decisions](#decisions)<br>
9\. [Example](#example)<br>
10\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** draws background, grid and labels, calculates the range it shows, and turns values into places, from any of the four corners.
- **Does not:** draw the data (that is [LineChart](Class-LineChart), [BarChart](Class-BarChart) and [ScatterChart](Class-ScatterChart)), hold the series ([Chart](Class-Chart)), or store the settings of an axis ([ChartAxis](Class-ChartAxis)).
- **Used by:** [LineChart](Class-LineChart), [BarChart](Class-BarChart), [ScatterChart](Class-ScatterChart), [LineChartEdit](Class-LineChartEdit). Use it as a type if your code sets axes.
- **Data model:** [#1298](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1298), model `AxisChart`

## Description

`AxisChart` is what all charts with an x axis and a y axis share. You cannot add it to a scene. Use [LineChart](Class-LineChart), [BarChart](Class-BarChart) or [ScatterChart](Class-ScatterChart). Do not mix it up with [ChartAxis](Class-ChartAxis), which holds the settings of one axis.

- **Corner:** both axes start in [coordinate_anchor](#coordinate_anchor), at their lower ends. Labels and titles go along, see the table. Text is never mirrored.
- **Range:** an automatic end of an axis follows the data. The y axis goes on to the next round number, so nothing touches the edge.
- **Fixed range:** what is outside is cut off.
- **Grid and labels:** steps are 1, 2 or 5 times a power of ten, as many as fit. Labels never overlap.
- **Zero:** if 0 is between the two ends of the y axis, a line marks it.
- **No data:** the grid without numbers.
- **Screen reader:** also reads the titles of the axes.
- **Languages:** titles, prefixes and suffixes go through the translations of the game. The language never changes the corner.

| Corner | x values go | y values go | x labels | y labels |
|---|---|---|---|---|
| `CORNER_BOTTOM_LEFT` | right | up | below | left |
| `CORNER_BOTTOM_RIGHT` | left | up | below | right |
| `CORNER_TOP_LEFT` | right | down | above | left |
| `CORNER_TOP_RIGHT` | left | down | above | right |

Like every control in the scene tree, use it only on the main thread. From another thread, use `call_deferred()`. It works the same on all platforms and on the web.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `Corner` | [coordinate_anchor](#coordinate_anchor) = `3` |
| 0.4.0 | `ChartAxis` | [x_axis](#x_axis) = `ChartAxis.new()` |
| 0.4.0 | `ChartAxis` | [y_axis](#y_axis) = `ChartAxis.new()` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `Vector2` | [chart_to_local](#chart_to_local)(x: `float`, value: `float`) const |
| 0.4.0 | `float` | [local_to_value](#local_to_value)(position: `Vector2`) const |
| 0.4.0 | `float` | [local_to_x](#local_to_x)(position: `Vector2`) const |

## Theme Properties

| Version | Type | Name | Description |
|---|---|---|---|
| 0.4.0 | `Color` | grid_color = as token `border` | Grid lines. Token: `border`. |
| 0.4.0 | `Color` | axis_color = as token `text_muted` | The two lines that start in the corner, and the line at 0. Token: `text_muted`. |
| 0.4.0 | `Color` | title_color = as token `text` | Titles of the axes. Token: `text`. |
| 0.4.0 | `int` | grid_separation = `46` | Smallest space between two grid lines in pixels. Below 8 counts as 8. |

## Property Descriptions

### coordinate_anchor
`Corner` **coordinate_anchor** = `3`
- `void set_coordinate_anchor(value: Corner)`
- `Corner get_coordinate_anchor()`

The corner in which both axes start, one of the four values of [Corner](https://docs.godotengine.org/en/stable/classes/class_@globalscope.html#enum-globalscope-corner). With a corner on the right, x runs to the left. With a corner at the top, values grow downwards, and so do bars. The default `3` is `CORNER_BOTTOM_LEFT`. On invalid input: an unknown number gives an error in the console and changes nothing.

### x_axis
`ChartAxis` **x_axis** = `ChartAxis.new()`
- `void set_x_axis(value: ChartAxis)`
- `ChartAxis get_x_axis()`

Settings of the horizontal axis. The chart makes one itself, so it is never `null`. Two charts may share one axis, each still calculates its own range. On invalid input: `null` gives a new axis with the default settings.

### y_axis
`ChartAxis` **y_axis** = `ChartAxis.new()`
- `void set_y_axis(value: ChartAxis)`
- `ChartAxis get_y_axis()`

Settings of the vertical axis, as for [x_axis](#x_axis). On invalid input: `null` gives a new axis with the default settings.

## Method Descriptions

### chart_to_local
`Vector2` **chart_to_local**(x: `float`, value: `float`) const

Returns the place of a point in the control, in pixels, from every corner. Use it to draw something at a value, such as a mark where the boss died. A point outside the range gives a place outside the grid. On invalid input: `NAN` or `INF` gives an error in the console and `Vector2(0, 0)`.

### local_to_value
`float` **local_to_value**(position: `Vector2`) const

Returns the value at a place in the control, such as the mouse position. A place outside the grid gives a value outside the range. On invalid input: `NAN` or `INF` gives an error in the console and `0.0`.

### local_to_x
`float` **local_to_x**(position: `Vector2`) const

Returns the x at a place in the control. On invalid input: as for [local_to_value](#local_to_value).

## Decisions

| Question | Decision | Example |
|---|---|---|
| Why `Corner` and no own enum? | Godot has these four values already, as in `StyleBoxFlat.set_corner_radius()`. (decided by the agent, 2026-12-20) | `chart.coordinate_anchor = CORNER_TOP_LEFT` |
| Does a right corner mirror the text? | No. Only the direction of x and the side of the labels change. (decided by the agent, 2026-12-20) | `120 G` stands right of the grid, and reads `120 G`. |
| Does an Arabic game start on the right by itself? | No. Time goes to the right in every language. You choose the corner. (decided by the agent, 2026-12-20) | `chart.coordinate_anchor = CORNER_BOTTOM_RIGHT` |
| Why is an axis never empty? | So a script can write to it at once. (decided by the agent, 2026-12-20) | `chart.y_axis.suffix = " G"` |
| Why are the theme items of the grid here and not in `Chart`? | The inspector lists the items of all parents. In a pie, they would do nothing. (decided by the agent, 2026-12-20) | `chart.add_theme_color_override("grid_color", Color.DIM_GRAY)` |

## Example

**GDScript**
```gdscript
# Works with a LineChart, a BarChart and a ScatterChart.
func set_money_axis(chart: AxisChart) -> void:
	chart.y_axis.title = "Money"
	chart.y_axis.suffix = " G"
	chart.coordinate_anchor = CORNER_BOTTOM_LEFT  # the default
```

**C#**
```csharp
// Works with a LineChart, a BarChart and a ScatterChart.
private void SetMoneyAxis(AxisChart chart)
{
    chart.YAxis.Title = "Money";
    chart.YAxis.Suffix = " G";
    chart.CoordinateAnchor = Corner.BottomLeft;  // the default
}
```

## Guides

- [Charts](Charts)
