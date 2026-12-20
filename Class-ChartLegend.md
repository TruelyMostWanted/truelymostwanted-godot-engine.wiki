# ChartLegend

> **Status:** 🟡 Planned · Contract: [#1299](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1299) · Version: 0.4.0

**Inherits:** [Control](https://docs.godotengine.org/en/stable/classes/class_control.html)

A control that shows which line of a chart is which.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Tutorials](#tutorials)<br>
4\. [Properties](#properties)<br>
5\. [Theme Properties](#theme-properties)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [chart](#chart)<br>
&emsp;6.2\. [vertical](#vertical)<br>
7\. [Decisions](#decisions)
<!-- /toc -->

## Responsibility

- **Does:** shows line, marker and title of every series of one chart.
- **Does not:** choose the colors (that is [LineChart](Class-LineChart)), hold the titles ([ChartSeries](Class-ChartSeries)), or show and hide lines.
- **Used by:** game menus next to a chart.
- **Data model:** [#1298](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1298), model `ChartLegend`

## Description

Put a `ChartLegend` anywhere in the same menu and set its [chart](#chart). It follows every change: a new line, another title, another color.

- **Entries:** one per series with a title, in the order of `series`.
- **Size:** the control is at least as large as its entries. It takes no focus and no clicks.
- **Screen reader:** skips it, because the chart already reads the titles.
- **Languages:** titles go through the translations of the game. In languages written from right to left, the entries run that way too.

Like every control in the scene tree, use it only on the main thread. From another thread, use `call_deferred()`. It works the same on all platforms and on the web.

**GDScript**
```gdscript
@onready var chart: LineChart = $MoneyChart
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
    legend.Chart = GetNode<LineChart>(path: "MoneyChart");
    legend.Vertical = true;
}
```

## Tutorials

- [Charts](Charts)

## Properties

| Type | Name | Default |
|---|---|---|
| `LineChart` | [chart](#chart) | `null` |
| `bool` | [vertical](#vertical) | `false` |

## Theme Properties

| Type | Name | Default | Description |
|---|---|---|---|
| `Color` | font_color | as token `text` | The titles. Token of [#938](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/938): `text`. |
| `Font` | font | project font | Font of the titles. |
| `int` | font_size | project size | Size of the titles. |
| `int` | h_separation | `20` | Space between two entries next to each other. A negative number counts as 0. |
| `int` | v_separation | `4` | Space between two entries below each other. A negative number counts as 0. |

## Property Descriptions

### chart
`LineChart` **chart** = `null`
- `void set_chart(value: LineChart)`
- `LineChart get_chart()`

The chart to explain, also a [LineChartEdit](Class-LineChartEdit). On invalid input: with `null`, or after the chart has been deleted, the legend is empty, and the scene dock shows a warning.

### vertical
`bool` **vertical** = `false`
- `void set_vertical(value: bool)`
- `bool is_vertical()`

If `true`, the entries stand below each other, otherwise next to each other. Entries do not wrap. No input is invalid.

## Decisions

| Question | Decision | Example |
|---|---|---|
| Why an own control? | You place it where the menu has room, or leave it out. (decided by the agent, 2026-12-20) | Below the chart on a phone, beside it on a screen. |
| What if a line has no title? | It has no entry. A helper line needs none. (decided by the agent, 2026-12-20) | `target.title = ""` |
