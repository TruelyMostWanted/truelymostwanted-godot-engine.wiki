# RadarChart

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURES:** [#937](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/937)

**Inherits:** [Chart](Class-Chart)

A chart that compares series on several axes around a center.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Theme Properties](#theme-properties)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [axis_titles](#axis_titles)<br>
&emsp;6.2\. [filled](#filled)<br>
&emsp;6.3\. [value_axis](#value_axis)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [chart_to_local](#chart_to_local)<br>
8\. [Decisions](#decisions)<br>
9\. [Example](#example)<br>
10\. [Guides](#guides)
<!-- /toc -->

## Responsibility


- **Does:** draws one shape per series, on axes that start in the center.
- **Does not:** draw an x axis and a y axis (that is [AxisChart](Class-AxisChart)), store data ([ChartSeries](Class-ChartSeries)), store the settings of its range ([ChartAxis](Class-ChartAxis)), or explain the colors ([ChartLegend](Class-ChartLegend)).
- **Used by:** game menus, balancing tools, editor plugins.
- **Data model:** [#1298](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1298), model `RadarChart`

## Description


Use `RadarChart` to compare a few things in several abilities, such as two heroes. It works best with two or three series and five to eight axes. The sketches are in the mockup [#1297](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1297).

- **Axes:** the first one points up, the others follow clockwise. There are as many as [axis_titles](#axis_titles), or as the longest series has values, whichever is more.
- **Values:** the first value of a [ChartSeries](Class-ChartSeries) is on the first axis, the second one on the second.
- **Range:** one for all axes, set in [value_axis](#value_axis). An automatic one always has 0 in it, so for positive values the center is 0.
- **Outside a fixed range:** a smaller value is drawn in the center, a larger one at the edge. The tooltip shows the real one.
- **Grid:** rings with straight sides, at round numbers. The numbers stand at the first axis, at 80% of `font_size`.
- **Several series:** all lines are drawn over all areas. Areas let each other shine through.
- **Missing value or gap:** the line ends before it and goes on after it. The area beside it stays empty.
- **Fewer than three axes:** points and a line, but no area. The scene dock shows a warning.
- **No data:** the grid without numbers. If there are no `axis_titles` either, only the background.
- **Tooltip:** the nearest point, such as `Mage: 80 (Magic)`.
- **Screen reader:** also reads the name of each axis with its values.
- **Not used:** `x_values`, `line_shape` and `curve` of a series. If a series has a [Curve](https://docs.godotengine.org/en/stable/classes/class_curve.html), its points are drawn, and the scene dock shows a warning.

Like every control in the scene tree, use it only on the main thread. From another thread, use `call_deferred()`. It works the same on all platforms and on the web.

## Properties


| Version | Type | Name |
|---|---|---|
| 0.4.0 | `PackedStringArray` | [axis_titles](#axis_titles) = `PackedStringArray()` |
| 0.4.0 | `bool` | [filled](#filled) = `true` |
| 0.4.0 | `ChartAxis` | [value_axis](#value_axis) = `ChartAxis.new()` |

## Methods


| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `Vector2` | [chart_to_local](#chart_to_local)(axis: `int`, value: `float`) const |

## Theme Properties


| Version | Type | Name | Description |
|---|---|---|---|
| 0.4.0 | `Color` | grid_color = as token `border` | The rings. Token: `border`. |
| 0.4.0 | `Color` | axis_color = as token `text_muted` | The axes. Token: `text_muted`. |
| 0.4.0 | `Color` | title_color = as token `text` | Names of the axes. Token: `text`. |
| 0.4.0 | `int` | grid_separation = `16` | Smallest space between two rings in pixels. Below 8 counts as 8. |
| 0.4.0 | `int` | fill_opacity = `25` | How strongly an area is filled, in percent from 0 to 100. Outside counts as the nearest end. |
| 0.4.0 | `int` | line_width = `2` | Width of the lines in pixels. Below 1 counts as 1. |

## Property Descriptions


### axis_titles
`PackedStringArray` **axis_titles** = `PackedStringArray()`
- `void set_axis_titles(value: PackedStringArray)`
- `PackedStringArray get_axis_titles()`

The name of each axis, such as `Strength`. Set the whole list: `chart.axis_titles.append(...)` changes only a copy. No input is invalid: an axis without a name has no text, and the tooltip shows its number, starting at 0.

### filled
`bool` **filled** = `true`
- `void set_filled(value: bool)`
- `bool is_filled()`

If `true`, the area of each shape is filled. If `false`, only its line is drawn, which is easier to read with many series. No input is invalid.

### value_axis
`ChartAxis` **value_axis** = `ChartAxis.new()`
- `void set_value_axis(value: ChartAxis)`
- `ChartAxis get_value_axis()`

Range, rings and unit of all axes together. The chart makes one itself, so it is never `null`. Its `title` is not shown. A wrong range counts as automatic, and the scene dock shows a warning. On invalid input: `null` gives a new axis with the default settings.

## Method Descriptions


### chart_to_local
`Vector2` **chart_to_local**(axis: `int`, value: `float`) const

Returns the place of a value on an axis in the control, in pixels. The first axis is 0. Use it to draw something there, such as the value a hero needs. A value outside the range gives a place beyond the grid. On invalid input: an axis that does not exist, `NAN` or `INF` gives an error in the console and `Vector2(0, 0)`.

## Decisions


| Question | Decision | Example |
|---|---|---|
| Why one range for all axes? | Otherwise one shape could look larger only because of its range. Bring your values to one scale first. (decided by the agent, 2026-12-20) | `speed / max_speed * 100` |
| Why are the names a list in the chart? | A [ChartAxis](Class-ChartAxis) has one title, but here many axes share one range. (decided by the agent, 2026-12-20) | `chart.axis_titles = ["Strength", "Speed", "Armor"]` |
| Why is it filled at first, and a `LineChart` is not? | A shape is easier to recognize than a line around a center. (decided by the agent, 2026-12-20) | `chart.filled = false` with five heroes. |
| Why is a missing value not 0? | 0 is a value too. Nothing is guessed. (decided by the agent, 2026-12-20) | `mage.values = [20, NAN, 30, 95, 60]` |

## Example

**GDScript**
```gdscript
@onready var chart: RadarChart = $HeroChart

func _ready() -> void:
	chart.axis_titles = ["Strength", "Speed", "Armor", "Magic", "Luck"]
	chart.value_axis.auto_max = false
	chart.value_axis.max_value = 100

	var mage := ChartSeries.new()
	mage.title = "Mage"
	mage.values = [20, 55, 30, 95, 60]
	chart.add_series(mage)
```

**C#**
```csharp
public override void _Ready()
{
    var chart = GetNode<RadarChart>(path: "HeroChart");
    chart.AxisTitles = new[] { "Strength", "Speed", "Armor", "Magic", "Luck" };
    chart.ValueAxis.AutoMax = false;
    chart.ValueAxis.MaxValue = 100;

    var mage = new ChartSeries();
    mage.Title = "Mage";
    mage.Values = new double[] { 20, 55, 30, 95, 60 };
    chart.AddSeries(series: mage);
}
```

## Guides

- [Charts](Charts)
