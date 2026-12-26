# BarChart

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#937](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/937)

**Inherits:** [AxisChart](Class-AxisChart)

A chart that draws data as bars, side by side or stacked.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [What Applies When](#what-applies-when)<br>
6\. [Theme Properties](#theme-properties)<br>
7\. [Property Descriptions](#property-descriptions)<br>
&emsp;7.1\. [stacked](#stacked)<br>
8\. [Method Descriptions](#method-descriptions)<br>
&emsp;8.1\. [get_bar_rect](#get_bar_rect)<br>
9\. [Decisions](#decisions)<br>
10\. [Example](#example)<br>
11\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** draws one bar for each value of its series.
- **Does not:** draw grid and labels (that is [AxisChart](Class-AxisChart)), store data ([ChartSeries](Class-ChartSeries)), draw lines ([LineChart](Class-LineChart)), or let a player change values.
- **Used by:** game menus, overlays, editor plugins.
- **Data model:** [#1298](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1298), model `BarChart`

## Description

Use `BarChart` to compare single things, such as what each item earned. It takes the same [ChartSeries](Class-ChartSeries) as a [LineChart](Class-LineChart).

- **Direction:** bars grow along the y axis, away from 0. With a [corner](Class-AxisChart#coordinate_anchor) at the top, downwards.
- **Zero:** every bar starts at 0, and an automatic range always has 0 in it. A value below 0 goes the other way.
- **Several series:** at each x side by side, in the order of `series`, or [stacked](#stacked).
- **Not used:** `line_shape` and `curve` of a series.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `bool` | [stacked](#stacked) = `false` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `Rect2` | [get_bar_rect](#get_bar_rect)(series: `ChartSeries`, index: `int`) const |

## What Applies When

| When | What applies or shows |
|---|---|
| Places | The smallest distance between two x is the room for one place. The x axis gets half a place more at both ends, also with a fixed range, so the first and last bar are complete. |
| Labels | Under the middle of the bars, grid lines between them. If not all fit, only every second, fifth or tenth one. `tick_step` chooses them. |
| Little room | First the gaps get smaller, then the bars, down to 1 pixel. |
| A value is `NAN` or `INF` | No bar. Its room stays free. |
| The mouse is above or below a bar | Its whole height counts, so a small value is easy to hit. In a stack, the nearest part. |
| Several series | Each bar has its series marker near its end, if there is room, for color-blind players. |
| A fixed range without 0 | Bars are cut off at the edge. |
| A series has a [Curve](https://docs.godotengine.org/en/stable/classes/class_curve.html) | Its points are drawn, and the scene dock shows a warning. |

## Theme Properties

Tokens are those of [#938](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/938).

| Version | Type | Name | Description |
|---|---|---|---|
| 0.4.0 | `Color` | marker_color = as token `surface` | Markers inside the bars. |
| 0.4.0 | `int` | bar_separation = `2` | Space between two bars at the same x, side by side or stacked, in pixels. A negative number counts as 0. |
| 0.4.0 | `int` | group_separation = `12` | Space between the bars of two places, in pixels. A negative number counts as 0. |
| 0.4.0 | `int` | bar_max_width = `64` | Largest width of a bar in pixels, as `icon_max_width` of `Button`. `0` means no limit. |

## Property Descriptions

### stacked
`bool` **stacked** = `false`
- `void set_stacked(value: bool)`
- `bool is_stacked()`

If `true`, the bars at the same x stand on top of each other, the first series next to 0. Values above and below 0 are stacked separately. The automatic range then fits the sums. The tooltip still shows the single value.

## Method Descriptions

### get_bar_rect
`Rect2` **get_bar_rect**(series: `ChartSeries`, index: `int`) const

Returns place and size of one bar in the control, in pixels. `index` is the place of the value in its series. Use it to write a number on a bar, or to find a clicked one. The size is never negative. What a fixed range cuts off is still part of it. For a gap, it is `Rect2(0, 0, 0, 0)`, without an error. On invalid input: `null`, a series the chart does not have, or an index that does not exist gives an error in the console and `Rect2(0, 0, 0, 0)`.

## Decisions

Decided by the agent, 2026-12-20.

| Question | Decision | Example |
|---|---|---|
| Why do bars always start at 0? | Otherwise 101 next to 100 could look twice as large. | With 100 and 101, the axis goes from 0 to 150. |
| Why no horizontal bars? | Each axis keeps one meaning. | `chart.y_axis` is always the value. |
| Why the same data class as a line? | "Change Type" in the scene dock keeps the data. | `bar_chart.series = line_chart.series` |
| Why is the gap a theme item? | It is part of the look, as `h_separation` elsewhere. | `chart.add_theme_constant_override("group_separation", 24)` |

## Example

**GDScript**
```gdscript
@onready var chart: BarChart = $TradeChart
const ITEMS = ["Iron", "Wood", "Wheat"]

func _ready() -> void:
	var earned := ChartSeries.new()
	earned.title = "Earned"
	earned.values = [120, -40, 65]
	chart.add_series(earned)
	chart.x_axis.label_callback = func(x: float) -> String: return ITEMS[int(x)]
```

**C#**
```csharp
private static readonly string[] Items = { "Iron", "Wood", "Wheat" };

public override void _Ready()
{
    var chart = GetNode<BarChart>(path: "TradeChart");
    var earned = new ChartSeries();
    earned.Title = "Earned";
    earned.Values = new double[] { 120, -40, 65 };
    chart.AddSeries(series: earned);
    chart.XAxis.LabelCallback = Callable.From<double, string>((x) => Items[(int)x]);
}
```

## Guides

- [Charts](Charts)
