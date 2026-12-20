# LineChart

> **Status:** 🟡 Planned · Contract: [#1299](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1299) · Version: 0.4.0

**Inherits:** [Chart](Class-Chart)

A chart that draws data as lines.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Tutorials](#tutorials)<br>
4\. [Theme Properties](#theme-properties)<br>
5\. [Decisions](#decisions)
<!-- /toc -->

## Responsibility

- **Does:** draws one line per series.
- **Does not:** draw grid and labels or calculate the range (that is [Chart](Class-Chart)), store data ([ChartSeries](Class-ChartSeries)), draw bars ([BarChart](Class-BarChart)), or let a player change points ([LineChartEdit](Class-LineChartEdit)).
- **Used by:** game menus, overlays, editor plugins.
- **Data model:** [#1298](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1298), it adds nothing to the model `Chart`

## Description

Use `LineChart` to show data that goes on, such as money over time or damage per second. It has everything of [Chart](Class-Chart): the series, both axes and the corner they start in.

- **Lines:** straight, curved or in steps, see [line_shape](Class-ChartSeries#line_shape). The last series is on top.
- **Range:** the x axis goes from the first to the last point.
- **One point** is a dot. If all values are equal, the range goes 10 % further up and down, at least by 1.
- **Gaps:** where a value is `NAN` or `INF`, the line stops and goes on at the next point.
- **Curve:** a series can show a [Curve](https://docs.godotengine.org/en/stable/classes/class_curve.html) instead of its points.
- **Many points** cost little: one column of pixels draws only its lowest and highest point.

Like every control in the scene tree, use it only on the main thread. From another thread, use `call_deferred()`. It works the same on all platforms and on the web.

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

## Tutorials

- [Charts](Charts)

## Theme Properties

| Type | Name | Default | Description |
|---|---|---|---|
| `int` | line_width | `2` | Width of the lines in pixels. Below 1 counts as 1. |

## Decisions

| Question | Decision | Example |
|---|---|---|
| Why has it no properties of its own? | How a line looks belongs to its series, and the rest is the same for every chart. (decided by the agent, 2026-12-20) | `anna.line_shape = ChartSeries.LINE_SHAPE_STEPS` |
| Does the value axis start at 0? | Only if you set it. A line shows how something changes. (decided by the agent, 2026-12-20) | `chart.y_axis.auto_min = false` |
