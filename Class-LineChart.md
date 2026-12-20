# LineChart

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURES:** [#937](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/937)

**Inherits:** [AxisChart](Class-AxisChart)

A chart that draws data as lines, with or without a filled area.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Theme Properties](#theme-properties)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [filled](#filled)<br>
6\. [Decisions](#decisions)<br>
7\. [Example](#example)<br>
8\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** draws one line per series, and the area between it and 0 if you want it.
- **Does not:** draw grid and labels or calculate the range (that is [AxisChart](Class-AxisChart)), store data ([ChartSeries](Class-ChartSeries)), draw bars ([BarChart](Class-BarChart)), or let a player change points ([LineChartEdit](Class-LineChartEdit)).
- **Used by:** game menus, overlays, editor plugins.
- **Data model:** [#1298](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1298), model `LineChart`

## Description

Use `LineChart` to show data that goes on, such as money over time or damage per second. It has everything of [AxisChart](Class-AxisChart): both axes and the corner they start in.

- **Lines:** straight, curved or in steps, see [line_shape](Class-ChartSeries#line_shape). The last series is on top.
- **Area:** with [filled](#filled), the area between each line and 0 has the color of the line and lets the others shine through. All lines are drawn over all areas.
- **Range:** the x axis goes from the first to the last point.
- **One point** is a dot. If all values are equal, the range goes 10 % further up and down, at least by 1.
- **Gaps:** where a value is `NAN` or `INF`, the line stops and goes on at the next point. The area stops too.
- **Curve:** a series can show a [Curve](https://docs.godotengine.org/en/stable/classes/class_curve.html) instead of its points.
- **Many points** cost little: one column of pixels draws only its lowest and highest point.

Like every control in the scene tree, use it only on the main thread. From another thread, use `call_deferred()`. It works the same on all platforms and on the web.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `bool` | [filled](#filled) = `false` |

## Theme Properties

| Version | Type | Name | Description |
|---|---|---|---|
| 0.4.0 | `int` | fill_opacity = `25` | How strongly an area is filled, in percent from 0 to 100. Outside counts as the nearest end. |
| 0.4.0 | `int` | line_width = `2` | Width of the lines in pixels. Below 1 counts as 1. |

## Property Descriptions

### filled
`bool` **filled** = `false`
- `void set_filled(value: bool)`
- `bool is_filled()`

If `true`, the area between each line and 0 is filled, also below 0. From a [corner](Class-AxisChart#coordinate_anchor) at the top, it goes up to 0. An automatic range then always has 0 in it. With a fixed range without 0, the area goes to the edge. Areas are not added up: for a sum, use a [stacked](Class-BarChart#stacked) `BarChart`. No input is invalid.

## Decisions

| Question | Decision | Example |
|---|---|---|
| Why is the shape of a line not set here? | How a line looks belongs to its series. (decided by the agent, 2026-12-20) | `anna.line_shape = ChartSeries.LINE_SHAPE_STEPS` |
| Why is the area no kind of its own? | It is the same line, only filled. One switch is enough. (decided by the agent, 2026-12-20) | `chart.filled = true` |
| Does the value axis start at 0? | Only with `filled`, or if you set it. A line shows how something changes. (decided by the agent, 2026-12-20) | `chart.y_axis.auto_min = false` |

## Example
**GDScript**

```gdscript
@onready var chart: LineChart = $MoneyChart

func _ready() -> void:
	var anna := ChartSeries.new()
	anna.title = "Anna"
	anna.values = [100, 120, 90, 160]
	chart.add_series(anna)

	chart.x_axis.title = "Day"
	chart.y_axis.title = "Money"
	chart.y_axis.suffix = " G"
```

**C#**

```csharp
public override void _Ready()
{
    var chart = GetNode<LineChart>(path: "MoneyChart");
    var anna = new ChartSeries();
    anna.Title = "Anna";
    anna.Values = new double[] { 100, 120, 90, 160 };
    chart.AddSeries(series: anna);

    chart.XAxis.Title = "Day";
    chart.YAxis.Title = "Money";
    chart.YAxis.Suffix = " G";
}
```

## Guides

- [Charts](Charts)

