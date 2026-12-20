# Chart

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURES:** [#937](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/937)

**Inherits:** [Control](https://docs.godotengine.org/en/stable/classes/class_control.html)

Abstract base class for all kinds of charts.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Theme Properties](#theme-properties)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [series](#series)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [add_series](#add_series)<br>
&emsp;7.2\. [get_series_color](#get_series_color)<br>
&emsp;7.3\. [get_series_at_position](#get_series_at_position)<br>
&emsp;7.4\. [remove_series](#remove_series)<br>
8\. [Decisions](#decisions)<br>
9\. [Example](#example)<br>
10\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** holds the series, gives each one its color, and shows the tooltip.
- **Does not:** draw data (that is each kind), draw a grid or labels ([AxisChart](Class-AxisChart)), store data ([ChartSeries](Class-ChartSeries)), or explain the colors ([ChartLegend](Class-ChartLegend)).
- **Used by:** [AxisChart](Class-AxisChart), [PieChart](Class-PieChart), [RadarChart](Class-RadarChart), [ChartLegend](Class-ChartLegend). Use it as a type if your code works with every kind.
- **Data model:** [#1298](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1298), model `Chart`

## Description

`Chart` is what all kinds of charts share. You cannot add it to a scene, as with `Range`. Choose the kind by what you show:

| You show | Use |
|---|---|
| How something changes, such as money over time | [LineChart](Class-LineChart) |
| Single things, such as what each item earned | [BarChart](Class-BarChart) |
| How two numbers belong together, such as price and damage | [ScatterChart](Class-ScatterChart) |
| Parts of a whole, such as where the income came from | [PieChart](Class-PieChart) |
| Several abilities of a few things, such as two heroes | [RadarChart](Class-RadarChart) |

The sketches are in the mockup [#1297](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1297).

- **Data:** each [ChartSeries](Class-ChartSeries) is one line, one row of bars, one group of points, one slice or one shape. The first one is drawn first.
- **Change the kind:** "Change Type" in the scene dock keeps the series. The axes stay only between kinds with an x axis and a y axis.
- **Colors:** the first eight series get eight colors of the theme. With several series, each one also has its own [marker](Class-ChartSeries#marker).
- **Gaps:** a value that is `NAN` or `INF` is not drawn.
- **Tooltip:** the mouse on a point, bar or slice shows title, value and place, such as `Anna: 160 G (3)`. If you set `tooltip_text`, your text is shown instead. Touch has no tooltip.
- **Live data:** change a series as often as you like, the chart is drawn at most once per frame. The methods always use the newest data, also before the next frame.
- **Focus:** none. A chart that only shows is no stop for keys and gamepad.
- **Screen reader:** reads for each series its title and its first, last, lowest and highest value.
- **Languages:** all titles go through the translations of the game.

Like every control in the scene tree, use it only on the main thread. From another thread, use `call_deferred()`. It works the same on all platforms and on the web.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `Array[ChartSeries]` | [series](#series) = `[]` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `void` | [add_series](#add_series)(series: `ChartSeries`) |
| 0.4.0 | `Color` | [get_series_color](#get_series_color)(series: `ChartSeries`) const |
| 0.4.0 | `ChartSeries` | [get_series_at_position](#get_series_at_position)(position: `Vector2`) const |
| 0.4.0 | `void` | [remove_series](#remove_series)(series: `ChartSeries`) |

## Theme Properties

| Version | Type | Name | Description |
|---|---|---|---|
| 0.4.0 | `Color` | series_1_color to series_8_color = as tokens `series_1` to `series_8` | Colors of the series that have no own color, in the order of [series](#series). The ninth one starts again with the first color. Tokens of [#938](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/938): `series_1` to `series_8`. |
| 0.4.0 | `Color` | font_color = as token `text_muted` | Labels, and the texts beside slices. Token: `text_muted`. |
| 0.4.0 | `StyleBox` | panel = as in `PanelContainer` | Background. Token of its `bg_color`: `surface`. |
| 0.4.0 | `Font` | font = project font | Font of all texts. |
| 0.4.0 | `int` | font_size = project size | Size of all texts. |
| 0.4.0 | `int` | marker_size = `8` | Width of a marker in pixels. A negative number counts as 0. |

## Property Descriptions

### series
`Array[ChartSeries]` **series** = `[]`
- `void set_series(value: Array[ChartSeries])`
- `Array[ChartSeries] get_series()`

What the chart shows. Set the whole list, or use [add_series](#add_series) and [remove_series](#remove_series): `chart.series.append(...)` changes only a copy. On invalid input: an empty entry is skipped without an error, so you can fill the list in the inspector. The same series twice is drawn twice.

## Method Descriptions

### add_series
`void` **add_series**(series: `ChartSeries`)

Adds a series after the others. On invalid input: `null`, or a series the chart has already, gives an error in the console and changes nothing.

### get_series_color
`Color` **get_series_color**(series: `ChartSeries`) const

Returns the color the chart draws this series with: its own, or the one from the theme. On invalid input: `null`, or a series the chart does not have, gives an error in the console and white.

### get_series_at_position
`ChartSeries` **get_series_at_position**(position: `Vector2`) const

Returns the series at a place in the control, such as the mouse position, or `null` if there is none. It is the one the tooltip tells about: the nearest point, the bar or the slice. Use it for a click. On invalid input: `NAN` or `INF` gives an error in the console and `null`.

### remove_series
`void` **remove_series**(series: `ChartSeries`)

Removes a series. It keeps its data. The automatic colors of those after it move up. On invalid input: `null`, or a series the chart does not have, gives an error in the console and changes nothing.

## Decisions

| Question | Decision | Example |
|---|---|---|
| Why a common base? | Each kind has one job: drawing its data. Colors, tooltip and legend are the same everywhere. (decided by the agent, 2026-12-20) | `func show_player(chart: Chart, ...)` takes every kind. |
| Why are the axes not here? | A pie has none. Kinds with an x axis and a y axis share [AxisChart](Class-AxisChart). (decided by the agent, 2026-12-20) | The inspector of a `PieChart` shows no grid. |
| Where do colors come from? | From normal theme items of `Chart`, so all kinds look alike. A theme can still set them for `BarChart` only. [#938](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/938) can link them to its tokens. (decided by the agent, 2026-12-20) | `chart.add_theme_color_override("series_1_color", Color.GOLD)` |
| Why no signal for a click? | The chart only shows. Use `gui_input` and `get_series_at_position()`. (decided by the agent, 2026-12-20) | `var series := chart.get_series_at_position(event.position)` |
| What about an add-on that has a script class `Chart`? | Godot reports that it hides a native class. Rename one of the two. Easy Charts is such an add-on. Its other classes do not clash. (decided by the agent, 2026-12-20) | `class_name EasyChart` |

## Example

**GDScript**
```gdscript
# Works with every kind of chart.
func show_player(chart: Chart, title: String, values: PackedFloat64Array) -> void:
	var player := ChartSeries.new()
	player.title = title
	player.values = values
	chart.add_series(player)
	print(chart.get_series_color(player))
```

**C#**
```csharp
// Works with every kind of chart.
private void ShowPlayer(Chart chart, string title, double[] values)
{
    var player = new ChartSeries();
    player.Title = title;
    player.Values = values;
    chart.AddSeries(series: player);
    GD.Print(chart.GetSeriesColor(series: player));
}
```

## Guides

- [Charts](Charts)
