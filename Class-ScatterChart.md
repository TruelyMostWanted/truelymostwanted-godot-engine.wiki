# ScatterChart

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURES:** [#937](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/937)

**Inherits:** [AxisChart](Class-AxisChart)

A chart that draws data as single points.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Theme Properties](#theme-properties)<br>
4\. [Decisions](#decisions)<br>
5\. [Example](#example)<br>
6\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** draws one marker for each point of its series.
- **Does not:** draw grid and labels (that is [AxisChart](Class-AxisChart)), store data ([ChartSeries](Class-ChartSeries)), connect points ([LineChart](Class-LineChart)), or let a player change points.
- **Used by:** game menus, balancing tools, editor plugins.
- **Data model:** [#1298](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1298), it adds nothing to the model `AxisChart`

## Description

Use `ScatterChart` to see how two numbers belong together, such as price and damage of each weapon. It has everything of [AxisChart](Class-AxisChart), and takes the same [ChartSeries](Class-ChartSeries) as a [LineChart](Class-LineChart). The sketches are in the mockup [#1297](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1297).

- **Places:** [x_values](Class-ChartSeries#x_values) and [values](Class-ChartSeries#values) say where each point is. Without `x_values`, the points are at 0, 1, 2 and so on.
- **Range:** both automatic axes go on to the next round number, so no marker is cut off. 0 is in the range only if the data needs it.
- **Markers:** always there. A single series has circles, several series get their own sign each.
- **Points on top of each other:** markers let others shine through, so crowded places look denser.
- **Tooltip:** the nearest point. If two are at the same place, the upper one, which comes later.
- **Very many points:** points of one series in the same pixel are drawn once. `MARKER_NONE` draws small dots.
- **Fixed range:** a point outside is not drawn.
- **Not used:** `line_shape` and `curve` of a series. If a series has a [Curve](https://docs.godotengine.org/en/stable/classes/class_curve.html), its points are drawn, and the scene dock shows a warning.

Like every control in the scene tree, use it only on the main thread. From another thread, use `call_deferred()`. It works the same on all platforms and on the web.


## Theme Properties

| Version | Type | Name | Description |
|---|---|---|---|
| 0.4.0 | `int` | marker_opacity = `70` | How strongly a marker is drawn, in percent from 0 to 100. Outside counts as the nearest end. |

## Decisions

| Question | Decision | Example |
|---|---|---|
| Why not a `LineChart` without its line? | It would cut off markers at both ends and skip some of them. Here every point counts. (decided by the agent, 2026-12-20) | `ScatterChart` for weapons, `LineChart` for money. |
| Why has it no properties of its own? | The data says where the points are, the series how they look. (decided by the agent, 2026-12-20) | `swords.marker = ChartSeries.MARKER_SQUARE` |
| Can the size of a point show a third number? | No, all are equally large. Nobody needs it yet. (decided by the agent, 2026-12-20) | `chart.add_theme_constant_override("marker_size", 12)` |

## Example
**GDScript**
```gdscript
@onready var chart: ScatterChart = $WeaponChart

func _ready() -> void:
	var swords := ChartSeries.new()
	swords.title = "Swords"
	swords.add_point(120, 14)  # price 120, damage 14
	swords.add_point(300, 22)
	swords.add_point(310, 35)
	chart.add_series(swords)
```

**C#**
```csharp
public override void _Ready()
{
    var chart = GetNode<ScatterChart>(path: "WeaponChart");
    var swords = new ChartSeries();
    swords.Title = "Swords";
    swords.AddPoint(x: 120, value: 14);  // price 120, damage 14
    swords.AddPoint(x: 300, value: 22);
    swords.AddPoint(x: 310, value: 35);
    chart.AddSeries(series: swords);
}
```
## Guides

- [Charts](Charts)
