# ChartLegend

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#937](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/937)

**Inherits:** [Control](https://docs.godotengine.org/en/stable/classes/class_control.html)

A control that shows which series of a chart is which.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Theme Properties](#theme-properties)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [chart](#chart)<br>
&emsp;5.2\. [vertical](#vertical)<br>
6\. [Decisions](#decisions)<br>
7\. [Example](#example)<br>
8\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** shows sign and title of every series of one chart.
- **Does not:** choose the colors (that is [Chart](Class-Chart)), hold the titles ([ChartSeries](Class-ChartSeries)), or show and hide series.
- **Used by:** game menus next to a chart.
- **Data model:** [#1298](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1298), model `ChartLegend`

## Description

Put a `ChartLegend` anywhere in the same menu and set its [chart](#chart), of any kind. It follows every change of the chart.

- **Entries:** one per series with a title, in the order of `series`.
- **Sign:** a line with a marker for [LineChart](Class-LineChart) and [RadarChart](Class-RadarChart), a marker for [ScatterChart](Class-ScatterChart), a filled square with a marker for [BarChart](Class-BarChart) and [PieChart](Class-PieChart).
- **Size:** at least as large as its entries. No focus, no clicks. The corner of the axes changes nothing.
- **Reading:** a screen reader skips it. Titles are translated, and run right to left in such languages.
- **Threads:** main thread only, else `call_deferred()`. The same on all platforms and the web.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `Chart` | [chart](#chart) = `null` |
| 0.4.0 | `bool` | [vertical](#vertical) = `false` |

## Theme Properties

Tokens are those of [#938](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/938).

| Version | Type | Name | Description |
|---|---|---|---|
| 0.4.0 | `Color` | font_color = as token `text` | The titles. |
| 0.4.0 | `Font` | font = project font | Font of the titles. |
| 0.4.0 | `int` | font_size = project size | Size of the titles. |
| 0.4.0 | `int` | h_separation = `20` | Space between two entries next to each other. A negative number counts as 0. |
| 0.4.0 | `int` | v_separation = `4` | Space between two entries below each other. A negative number counts as 0. |

## Property Descriptions

### chart
`Chart` **chart** = `null`
- `void set_chart(value: Chart)`
- `Chart get_chart()`

The chart to explain, of any kind. On invalid input: with `null`, or after the chart has been deleted, the legend is empty, and the scene dock shows a warning.

### vertical
`bool` **vertical** = `false`
- `void set_vertical(value: bool)`
- `bool is_vertical()`

If `true`, the entries stand below each other, otherwise next to each other. Entries do not wrap.

## Decisions

Decided by the agent, 2026-12-20.

| Question | Decision | Example |
|---|---|---|
| Why an own control? | You place it where the menu has room, or leave it out. | Below the chart on a phone, beside it on a screen. |

## Example

**GDScript**
```gdscript
@onready var chart: Chart = $MoneyChart
@onready var legend: ChartLegend = $Legend

func _ready() -> void:
	legend.chart = chart
	legend.vertical = true
```

**C#**
```csharp
public override void _Ready()
{
    var legend = GetNode<ChartLegend>(path: "Legend");
    legend.Chart = GetNode<Chart>(path: "MoneyChart");
    legend.Vertical = true;
}
```

## Guides

- [Charts](Charts)
