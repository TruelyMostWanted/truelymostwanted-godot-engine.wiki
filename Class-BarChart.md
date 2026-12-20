# BarChart

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURES:** [#937](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/937)

**Inherits:** [AxisChart](Class-AxisChart)

A chart that draws data as bars, side by side or stacked.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Theme Properties](#theme-properties)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [stacked](#stacked)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [get_bar_rect](#get_bar_rect)<br>
8\. [Decisions](#decisions)<br>
9\. [Example](#example)<br>
10\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** draws one bar for each value of its series.
- **Does not:** draw grid and labels (that is [AxisChart](Class-AxisChart)), store data ([ChartSeries](Class-ChartSeries)), draw lines ([LineChart](Class-LineChart)), or let a player change values.
- **Used by:** game menus, overlays, editor plugins.
- **Data model:** [#1298](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1298), model `BarChart`

## Description

Use `BarChart` to compare single things, such as what each item earned. It has everything of [AxisChart](Class-AxisChart), and takes the same [ChartSeries](Class-ChartSeries) as a [LineChart](Class-LineChart). The sketches are in the mockup [#1297](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1297).

- **Direction:** bars always grow along the y axis, away from 0. With a [corner](Class-AxisChart#coordinate_anchor) at the top, they grow downwards.
- **Zero:** every bar starts at 0. An automatic range always has 0 in it. A value below 0 goes the other way.
- **Several series:** at each x, their bars stand side by side, in the order of `series`. With [stacked](#stacked), they stand on top of each other.
- **Places:** the smallest distance between two x is the room for one place. The x axis gets half a place more at both ends, also with a fixed range. So the first and the last bar are complete.
- **Labels:** stand under the middle of the bars, grid lines between them. If not all fit, only every second, fifth or tenth one is shown. With `tick_step`, you choose them yourself.
- **Little room:** first the gaps get smaller, then the bars, down to 1 pixel.
- **Gaps:** a value that is `NAN` or `INF` has no bar. Its room stays free.
- **Tooltip:** the whole height above and below a bar counts, so a small value is easy to hit. In a stack, it is the nearest part.
- **Markers:** with several series, each bar has the marker of its series near its end, if there is room. So color-blind players find it in the legend.
- **Fixed range without 0:** bars are cut off at the edge.
- **Not used:** `line_shape` and `curve` of a series. If a series has a [Curve](https://docs.godotengine.org/en/stable/classes/class_curve.html), its points are drawn, and the scene dock shows a warning.

Like every control in the scene tree, use it only on the main thread. From another thread, use `call_deferred()`. It works the same on all platforms and on the web.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `bool` | [stacked](#stacked) = `false` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `Rect2` | [get_bar_rect](#get_bar_rect)(series: `ChartSeries`, index: `int`) const |

## Theme Properties

| Version | Type | Name | Description |
|---|---|---|---|
| 0.4.0 | `Color` | marker_color = as token `surface` | Markers inside the bars. Token of [#938](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/938): `surface`. |
| 0.4.0 | `int` | bar_separation = `2` | Space between two bars at the same x, side by side or stacked, in pixels. A negative number counts as 0. |
| 0.4.0 | `int` | group_separation = `12` | Space between the bars of two places, in pixels. A negative number counts as 0. |
| 0.4.0 | `int` | bar_max_width = `64` | Largest width of a bar in pixels, as `icon_max_width` of `Button`. `0` means no limit. |

## Property Descriptions

### stacked
`bool` **stacked** = `false`
- `void set_stacked(value: bool)`
- `bool is_stacked()`

If `true`, the bars at the same x stand on top of each other, the first series next to 0. Values above and below 0 are stacked separately. The automatic range then fits the sums. The tooltip still shows the single value. No input is invalid.

## Method Descriptions

### get_bar_rect
`Rect2` **get_bar_rect**(series: `ChartSeries`, index: `int`) const

Returns place and size of one bar in the control, in pixels. `index` is the place of the value in its series. Use it to write a number on a bar, or to find a clicked one. The size is never negative. What a fixed range cuts off is still part of it. For a gap, it is `Rect2(0, 0, 0, 0)`, without an error. On invalid input: `null`, a series the chart does not have, or an index that does not exist gives an error in the console and `Rect2(0, 0, 0, 0)`.

## Decisions

| Question | Decision | Example |
|---|---|---|
| Why do bars always start at 0? | Otherwise 101 next to 100 could look twice as large. (decided by the agent, 2026-12-20) | With 100 and 101, the axis goes from 0 to 150. |
| Side by side or stacked? | Both. Side by side compares, stacked shows the sum. (decided by the agent, 2026-12-20) | `chart.stacked = true` |
| Why no horizontal bars? | Bars always grow along the y axis. This keeps one meaning for each axis. (decided by the agent, 2026-12-20) | `chart.y_axis` is always the value. |
| Why the same data class as a line? | You can change your mind. "Change Type" in the scene dock keeps the data. (decided by the agent, 2026-12-20) | `bar_chart.series = line_chart.series` |
| Can the player change bars? | No, only lines, with [LineChartEdit](Class-LineChartEdit). Nobody needs it yet. (decided by the agent, 2026-12-20) | `LineChartEdit` for waves, `BarChart` for the result. |
| Why is the gap a theme item and not a property? | It is part of the look, as `h_separation` elsewhere. (decided by the agent, 2026-12-20) | `chart.add_theme_constant_override("group_separation", 24)` |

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
