# LineChart

> **Status:** 🟡 Planned · Contract: [#1299](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1299) · Version: 0.4.0

**Inherits:** [Control](https://docs.godotengine.org/en/stable/classes/class_control.html)

A control that draws data as lines, with a grid and axis labels.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Tutorials](#tutorials)<br>
4\. [Properties](#properties)<br>
5\. [Methods](#methods)<br>
6\. [Theme Properties](#theme-properties)<br>
7\. [Property Descriptions](#property-descriptions)<br>
&emsp;7.1\. [series](#series)<br>
&emsp;7.2\. [x_axis](#x_axis)<br>
&emsp;7.3\. [y_axis](#y_axis)<br>
8\. [Method Descriptions](#method-descriptions)<br>
&emsp;8.1\. [add_series](#add_series)<br>
&emsp;8.2\. [chart_to_local](#chart_to_local)<br>
&emsp;8.3\. [get_series_color](#get_series_color)<br>
&emsp;8.4\. [local_to_value](#local_to_value)<br>
&emsp;8.5\. [local_to_x](#local_to_x)<br>
&emsp;8.6\. [remove_series](#remove_series)<br>
9\. [Decisions](#decisions)
<!-- /toc -->

## Responsibility

- **Does:** draws the lines of its series, the grid and the labels, and calculates the range it shows.
- **Does not:** store data (that is [ChartSeries](Class-ChartSeries)), store the settings of an axis ([ChartAxis](Class-ChartAxis)), let a player change points ([LineChartEdit](Class-LineChartEdit)), or explain the colors ([ChartLegend](Class-ChartLegend)).
- **Used by:** game menus, overlays, editor plugins.
- **Data model:** [#1298](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1298), model `LineChart`

## Description

Use `LineChart` to show data in a running game, such as money over time or damage per second. The sketches are in the mockup of [#937](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/937).

- **Lines:** each [ChartSeries](Class-ChartSeries) is one line. The first one is drawn first, so the last one is on top.
- **Range:** an automatic end of an axis follows the data. The x axis goes from the first to the last point. The y axis goes on to the next round number, so a line does not touch the edge.
- **Fixed range:** what is outside is cut off.
- **Grid and labels:** steps are 1, 2 or 5 times a power of ten, as many as fit. Labels never overlap.
- **No data:** the grid without numbers. One point is a dot. If all values are equal, the range goes 10 % further up and down, at least by 1.
- **Gaps:** where a value is `NAN` or `INF`, the line stops and goes on at the next point.
- **Tooltip:** the mouse near a point shows title, value and place, such as `Anna: 160 G (3)`. If you set `tooltip_text`, your text is shown instead. Touch has no tooltip.
- **Live data:** change a series as often as you like, the chart is drawn at most once per frame. Many points cost little: one column of pixels draws only its lowest and highest point.
- **Focus:** none. A chart that only shows is no stop for keys and gamepad.
- **Screen reader:** reads the titles of the axes, and for each line its title and its first, last, lowest and highest value.
- **Languages:** titles, prefixes and suffixes go through the translations of the game. Time runs to the right in every language.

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

## Properties

| Type | Name | Default |
|---|---|---|
| `Array[ChartSeries]` | [series](#series) | `[]` |
| `ChartAxis` | [x_axis](#x_axis) | `ChartAxis.new()` |
| `ChartAxis` | [y_axis](#y_axis) | `ChartAxis.new()` |

## Methods

| Return | Signature |
|---|---|
| `void` | [add_series](#add_series)(series: `ChartSeries`) |
| `Vector2` | [chart_to_local](#chart_to_local)(x: `float`, value: `float`) const |
| `Color` | [get_series_color](#get_series_color)(series: `ChartSeries`) const |
| `float` | [local_to_value](#local_to_value)(position: `Vector2`) const |
| `float` | [local_to_x](#local_to_x)(position: `Vector2`) const |
| `void` | [remove_series](#remove_series)(series: `ChartSeries`) |

## Theme Properties

| Type | Name | Default | Description |
|---|---|---|---|
| `Color` | series_1_color to series_8_color | as tokens `series_1` to `series_8` | Colors of the lines that have no own color, in the order of [series](#series). The ninth line starts again with the first color. Tokens of [#938](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/938): `series_1` to `series_8`. |
| `Color` | grid_color | as token `border` | Grid lines. Token: `border`. |
| `Color` | axis_color | as token `text_muted` | The left and the bottom line. Token: `text_muted`. |
| `Color` | font_color | as token `text_muted` | Labels. Token: `text_muted`. |
| `Color` | title_color | as token `text` | Titles of the axes. Token: `text`. |
| `StyleBox` | panel | as in `PanelContainer` | Background. Token of its `bg_color`: `surface`. |
| `Font` | font | project font | Font of labels and titles. |
| `int` | font_size | project size | Size of labels and titles. |
| `int` | line_width | `2` | Width of the lines in pixels. Below 1 counts as 1. |
| `int` | marker_size | `8` | Width of a marker in pixels. A negative number counts as 0. |
| `int` | grid_separation | `46` | Smallest space between two grid lines in pixels. Below 8 counts as 8. |

## Property Descriptions

### series
`Array[ChartSeries]` **series** = `[]`
- `void set_series(value: Array[ChartSeries])`
- `Array[ChartSeries] get_series()`

The lines, from bottom to top. Set the whole list, or use [add_series](#add_series) and [remove_series](#remove_series): `chart.series.append(...)` changes only a copy. On invalid input: an empty entry is skipped without an error, so you can fill the list in the inspector. The same series twice is drawn twice.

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

### add_series
`void` **add_series**(series: `ChartSeries`)

Adds a line on top of the others. On invalid input: `null`, or a series the chart has already, gives an error in the console and changes nothing.

### chart_to_local
`Vector2` **chart_to_local**(x: `float`, value: `float`) const

Returns the place of a point in the control, in pixels. Use it to draw something at a value, such as a mark where the boss died. A point outside the range gives a place outside the grid. On invalid input: `NAN` or `INF` gives an error in the console and `Vector2(0, 0)`.

### get_series_color
`Color` **get_series_color**(series: `ChartSeries`) const

Returns the color the chart draws this line with: its own, or the one from the theme. On invalid input: `null`, or a series the chart does not have, gives an error in the console and white.

### local_to_value
`float` **local_to_value**(position: `Vector2`) const

Returns the value at a place in the control, such as the mouse position. A place outside the grid gives a value outside the range. On invalid input: `NAN` or `INF` gives an error in the console and `0.0`.

### local_to_x
`float` **local_to_x**(position: `Vector2`) const

Returns the x at a place in the control. On invalid input: as for [local_to_value](#local_to_value).

### remove_series
`void` **remove_series**(series: `ChartSeries`)

Removes a line. The series keeps its data. The automatic colors of the lines after it move up. On invalid input: `null`, or a series the chart does not have, gives an error in the console and changes nothing.

## Decisions

| Question | Decision | Example |
|---|---|---|
| Why not only `Chart`? | `LineChart` says what it draws. Bars can become a `BarChart` beside it. (decided by the agent, 2026-12-20) | `var chart := LineChart.new()` |
| Why is an axis never empty? | So a script can write to it at once. (decided by the agent, 2026-12-20) | `chart.y_axis.suffix = " G"` |
| Where do colors come from? | From normal theme items. [#938](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/938) can link them to its tokens, the chart does not need it. (decided by the agent, 2026-12-20) | `chart.add_theme_color_override("grid_color", Color.DIM_GRAY)` |
| Why no signal for a click on a point? | The chart only shows. Use `gui_input` and `local_to_x()`. (decided by the agent, 2026-12-20) | `var day := roundi(chart.local_to_x(event.position))` |
