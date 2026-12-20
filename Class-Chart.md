# Chart

> **Status:** 🟡 Planned · Contract: [#1299](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1299) · Version: 0.4.0

**Inherits:** [Control](https://docs.godotengine.org/en/stable/classes/class_control.html)

Abstract base class for controls that draw data along an x axis and a y axis.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Tutorials](#tutorials)<br>
4\. [Properties](#properties)<br>
5\. [Methods](#methods)<br>
6\. [Theme Properties](#theme-properties)<br>
7\. [Property Descriptions](#property-descriptions)<br>
&emsp;7.1\. [coordinate_anchor](#coordinate_anchor)<br>
&emsp;7.2\. [series](#series)<br>
&emsp;7.3\. [x_axis](#x_axis)<br>
&emsp;7.4\. [y_axis](#y_axis)<br>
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

- **Does:** draws background, grid and labels, calculates the range it shows, and turns values into places, from any of the four corners.
- **Does not:** draw the data (that is [LineChart](Class-LineChart) and [BarChart](Class-BarChart)), store data ([ChartSeries](Class-ChartSeries)), store the settings of an axis ([ChartAxis](Class-ChartAxis)), or explain the colors ([ChartLegend](Class-ChartLegend)).
- **Used by:** [LineChart](Class-LineChart), [BarChart](Class-BarChart), [LineChartEdit](Class-LineChartEdit), [ChartLegend](Class-ChartLegend). Use it as a type if your code works with every kind.
- **Data model:** [#1298](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1298), model `Chart`

## Description

`Chart` is what all kinds of charts share. You cannot add it to a scene, as with `Range`. Use [LineChart](Class-LineChart) for data that goes on, such as money over time, and [BarChart](Class-BarChart) for single things, such as what each item earned. The sketches are in the mockup [#1297](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1297).

- **Data:** each [ChartSeries](Class-ChartSeries) is one line or one row of bars. The first one is drawn first.
- **Corner:** both axes start in [coordinate_anchor](#coordinate_anchor), at their lower ends. Labels and titles go along, see the table. Text is never mirrored.
- **Range:** an automatic end of an axis follows the data. The y axis goes on to the next round number, so nothing touches the edge.
- **Fixed range:** what is outside is cut off.
- **Grid and labels:** steps are 1, 2 or 5 times a power of ten, as many as fit. Labels never overlap.
- **Zero:** if 0 is between the two ends of the y axis, a line marks it.
- **No data:** the grid without numbers.
- **Gaps:** where a value is `NAN` or `INF`, nothing is drawn.
- **Tooltip:** the mouse near a point or over a bar shows title, value and place, such as `Anna: 160 G (3)`. If you set `tooltip_text`, your text is shown instead. Touch has no tooltip.
- **Live data:** change a series as often as you like, the chart is drawn at most once per frame. The methods here always use the newest data, also before the next frame.
- **Focus:** none. A chart that only shows is no stop for keys and gamepad.
- **Screen reader:** reads the titles of the axes, and for each series its title and its first, last, lowest and highest value.
- **Languages:** titles, prefixes and suffixes go through the translations of the game. The language never changes the corner.

| Corner | x values go | y values go | x labels | y labels |
|---|---|---|---|---|
| `CORNER_BOTTOM_LEFT` | right | up | below | left |
| `CORNER_BOTTOM_RIGHT` | left | up | below | right |
| `CORNER_TOP_LEFT` | right | down | above | left |
| `CORNER_TOP_RIGHT` | left | down | above | right |

Like every control in the scene tree, use it only on the main thread. From another thread, use `call_deferred()`. It works the same on all platforms and on the web.

**GDScript**
```gdscript
# Works with a LineChart and with a BarChart.
func show_money(chart: Chart, money: PackedFloat64Array) -> void:
	var anna := ChartSeries.new()
	anna.title = "Anna"
	anna.values = money
	chart.add_series(anna)
	chart.y_axis.suffix = " G"
	chart.coordinate_anchor = CORNER_BOTTOM_LEFT  # the default
```

**C#**
```csharp
// Works with a LineChart and with a BarChart.
private void ShowMoney(Chart chart, double[] money)
{
    var anna = new ChartSeries();
    anna.Title = "Anna";
    anna.Values = money;
    chart.AddSeries(series: anna);
    chart.YAxis.Suffix = " G";
    chart.CoordinateAnchor = Corner.BottomLeft;  // the default
}
```

## Tutorials

- [Charts](Charts)

## Properties

| Type | Name | Default |
|---|---|---|
| `Corner` | [coordinate_anchor](#coordinate_anchor) | `3` |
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
| `Color` | series_1_color to series_8_color | as tokens `series_1` to `series_8` | Colors of the series that have no own color, in the order of [series](#series). The ninth one starts again with the first color. Tokens of [#938](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/938): `series_1` to `series_8`. |
| `Color` | grid_color | as token `border` | Grid lines. Token: `border`. |
| `Color` | axis_color | as token `text_muted` | The two lines that start in the corner, and the line at 0. Token: `text_muted`. |
| `Color` | font_color | as token `text_muted` | Labels. Token: `text_muted`. |
| `Color` | title_color | as token `text` | Titles of the axes. Token: `text`. |
| `StyleBox` | panel | as in `PanelContainer` | Background. Token of its `bg_color`: `surface`. |
| `Font` | font | project font | Font of labels and titles. |
| `int` | font_size | project size | Size of labels and titles. |
| `int` | marker_size | `8` | Width of a marker in pixels. A negative number counts as 0. |
| `int` | grid_separation | `46` | Smallest space between two grid lines in pixels. Below 8 counts as 8. |

## Property Descriptions

### coordinate_anchor
`Corner` **coordinate_anchor** = `3`
- `void set_coordinate_anchor(value: Corner)`
- `Corner get_coordinate_anchor()`

The corner in which both axes start, one of the four values of [Corner](https://docs.godotengine.org/en/stable/classes/class_@globalscope.html#enum-globalscope-corner). With a corner on the right, x runs to the left. With a corner at the top, values grow downwards, and so do bars. The default `3` is `CORNER_BOTTOM_LEFT`. On invalid input: an unknown number gives an error in the console and changes nothing.

### series
`Array[ChartSeries]` **series** = `[]`
- `void set_series(value: Array[ChartSeries])`
- `Array[ChartSeries] get_series()`

The lines or rows of bars. Set the whole list, or use [add_series](#add_series) and [remove_series](#remove_series): `chart.series.append(...)` changes only a copy. On invalid input: an empty entry is skipped without an error, so you can fill the list in the inspector. The same series twice is drawn twice.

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

Adds a series after the others. On invalid input: `null`, or a series the chart has already, gives an error in the console and changes nothing.

### chart_to_local
`Vector2` **chart_to_local**(x: `float`, value: `float`) const

Returns the place of a point in the control, in pixels, from every corner. Use it to draw something at a value, such as a mark where the boss died. A point outside the range gives a place outside the grid. On invalid input: `NAN` or `INF` gives an error in the console and `Vector2(0, 0)`.

### get_series_color
`Color` **get_series_color**(series: `ChartSeries`) const

Returns the color the chart draws this series with: its own, or the one from the theme. On invalid input: `null`, or a series the chart does not have, gives an error in the console and white.

### local_to_value
`float` **local_to_value**(position: `Vector2`) const

Returns the value at a place in the control, such as the mouse position. A place outside the grid gives a value outside the range. On invalid input: `NAN` or `INF` gives an error in the console and `0.0`.

### local_to_x
`float` **local_to_x**(position: `Vector2`) const

Returns the x at a place in the control. On invalid input: as for [local_to_value](#local_to_value).

### remove_series
`void` **remove_series**(series: `ChartSeries`)

Removes a series. It keeps its data. The automatic colors of those after it move up. On invalid input: `null`, or a series the chart does not have, gives an error in the console and changes nothing.

## Decisions

| Question | Decision | Example |
|---|---|---|
| Why a common base? | Each kind has one job: drawing its data. Axes, corner and tooltip are the same everywhere. (decided by the agent, 2026-12-20) | `func show_money(chart: Chart)` takes both kinds. |
| Why `Corner` and no own enum? | Godot has these four values already, as in `StyleBoxFlat.set_corner_radius()`. (decided by the agent, 2026-12-20) | `chart.coordinate_anchor = CORNER_TOP_LEFT` |
| Does a right corner mirror the text? | No. Only the direction of x and the side of the labels change. (decided by the agent, 2026-12-20) | `120 G` stands right of the grid, and reads `120 G`. |
| Does an Arabic game start on the right by itself? | No. Time goes to the right in every language. You choose the corner. (decided by the agent, 2026-12-20) | `chart.coordinate_anchor = CORNER_BOTTOM_RIGHT` |
| Why is an axis never empty? | So a script can write to it at once. (decided by the agent, 2026-12-20) | `chart.y_axis.suffix = " G"` |
| Where do colors come from? | From normal theme items of `Chart`, so both kinds look alike. A theme can still set them for `BarChart` only. [#938](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/938) can link them to its tokens. (decided by the agent, 2026-12-20) | `chart.add_theme_color_override("grid_color", Color.DIM_GRAY)` |
| Why no signal for a click on a point? | The chart only shows. Use `gui_input` and `local_to_x()`. (decided by the agent, 2026-12-20) | `var day := roundi(chart.local_to_x(event.position))` |
| What about an add-on that has a script class `Chart`? | Godot reports that it hides a native class. Rename one of the two. Easy Charts is such an add-on. (decided by the agent, 2026-12-20) | `class_name EasyChart` |
