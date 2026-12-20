# PieChart

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURES:** [#937](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/937)

**Inherits:** [Chart](Class-Chart)

A chart that shows shares of a whole as a pie or as a ring.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Enumerations](#enumerations)<br>
&emsp;5.1\. [enum SliceLabel](#enum-slicelabel)<br>
6\. [Theme Properties](#theme-properties)<br>
7\. [Property Descriptions](#property-descriptions)<br>
&emsp;7.1\. [counterclockwise](#counterclockwise)<br>
&emsp;7.2\. [inner_radius_ratio](#inner_radius_ratio)<br>
&emsp;7.3\. [prefix](#prefix)<br>
&emsp;7.4\. [slice_label](#slice_label)<br>
&emsp;7.5\. [start_angle_degrees](#start_angle_degrees)<br>
&emsp;7.6\. [suffix](#suffix)<br>
8\. [Method Descriptions](#method-descriptions)<br>
&emsp;8.1\. [get_slice_center](#get_slice_center)<br>
9\. [Decisions](#decisions)<br>
10\. [Example](#example)<br>
11\. [Guides](#guides)
<!-- /toc -->

## Responsibility


- **Does:** draws one slice per series, as large as its share.
- **Does not:** draw axes (that is [AxisChart](Class-AxisChart)), store data ([ChartSeries](Class-ChartSeries)), write something into the middle of a ring, or explain the colors ([ChartLegend](Class-ChartLegend)).
- **Used by:** game menus, editor plugins.
- **Data model:** [#1298](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1298), model `PieChart`

## Description


Use `PieChart` to show parts of a whole, such as where the income came from. It works best with up to six slices. The sketches are in the mockup [#1297](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1297).

- **Slice:** each [ChartSeries](Class-ChartSeries) is one slice. Its size is the sum of its values. Type one number, or use what a [BarChart](Class-BarChart) shows: a slice is then all bars of one player together.
- **What fits:** numbers that make sense as a sum. What each item earned does. The money on each day does not, because it counts the same money again and again.
- **Name, color, marker:** those of the series. So [ChartLegend](Class-ChartLegend) works as with every chart.
- **Order:** as in `series`, from the top and clockwise. See [start_angle_degrees](#start_angle_degrees) and [counterclockwise](#counterclockwise).
- **Text:** stands beside each slice, see [slice_label](#slice_label). A text that would overlap another one is left out. The tooltip still tells it.
- **Ring:** [inner_radius_ratio](#inner_radius_ratio) makes a hole. The circle is always in the middle of the control. A `Label` as a child with the layout preset Center is in the middle of the ring.
- **Tooltip:** title, value and share, such as `Iron: 320 G (39%)`. There is none in the hole.
- **0 or below 0:** a series with such a sum has no slice. Below 0, the scene dock also shows a warning. The others share the whole circle.
- **No data:** an empty circle, also if every sum is 0.
- **One slice:** a full circle.
- **Tiny slice:** at least 2 pixels wide at the edge, so it does not vanish. Its text is `<1%`. The mouse finds it up to 4 pixels beside it.
- **Gaps:** `NAN` and `INF` are not counted.
- **Screen reader:** reads title, value and share of each slice.
- **Not used:** `x_values`, `line_shape` and `curve` of a series. If a series has a [Curve](https://docs.godotengine.org/en/stable/classes/class_curve.html), its points count, and the scene dock shows a warning.

Like every control in the scene tree, use it only on the main thread. From another thread, use `call_deferred()`. It works the same on all platforms and on the web.

## Properties


| Version | Type | Name |
|---|---|---|
| 0.4.0 | `bool` | [counterclockwise](#counterclockwise) = `false` |
| 0.4.0 | `float` | [inner_radius_ratio](#inner_radius_ratio) = `0.0` |
| 0.4.0 | `String` | [prefix](#prefix) = `""` |
| 0.4.0 | `SliceLabel` | [slice_label](#slice_label) = `1` |
| 0.4.0 | `float` | [start_angle_degrees](#start_angle_degrees) = `0.0` |
| 0.4.0 | `String` | [suffix](#suffix) = `""` |

## Methods


| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `Vector2` | [get_slice_center](#get_slice_center)(series: `ChartSeries`) const |

## Enumerations


### enum SliceLabel

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.4.0 | `SLICE_LABEL_NONE` | 0 | No text. The circle uses the room. |
| 0.4.0 | `SLICE_LABEL_PERCENT` | 1 | The share, such as `33%`, as a whole number. |
| 0.4.0 | `SLICE_LABEL_VALUE` | 2 | The value with `prefix` and `suffix`, such as `320 G`. |
| 0.4.0 | `SLICE_LABEL_TITLE` | 3 | The title of the series, such as `Iron`. You then need no legend. |
| 0.4.0 | `SLICE_LABEL_MAX` | 4 | Number of values. |

## Theme Properties


| Version | Type | Name | Description |
|---|---|---|---|
| 0.4.0 | `Color` | marker_color = as token `surface` | Markers inside the slices. Token of [#938](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/938): `surface`. |
| 0.4.0 | `Color` | empty_color = as token `border` | The empty circle without data. Token: `border`. |
| 0.4.0 | `int` | slice_separation = `2` | Space between two slices in pixels. A negative number counts as 0. |

## Property Descriptions


### counterclockwise
`bool` **counterclockwise** = `false`
- `void set_counterclockwise(value: bool)`
- `bool is_counterclockwise()`

If `true`, the slices go the other way round. No input is invalid.

### inner_radius_ratio
`float` **inner_radius_ratio** = `0.0`
- `void set_inner_radius_ratio(value: float)`
- `float get_inner_radius_ratio()`

Size of the hole, as a part of the radius: `0` is a pie, `0.6` a ring. On invalid input: below 0 counts as 0, above 0.95 as 0.95. `NAN` gives an error in the console and changes nothing.

### prefix
`String` **prefix** = `""`
- `void set_prefix(value: String)`
- `String get_prefix()`

Text before every value, such as `"$"`. No input is invalid.

### slice_label
`SliceLabel` **slice_label** = `1`
- `void set_slice_label(value: SliceLabel)`
- `SliceLabel get_slice_label()`

What stands beside each slice. On invalid input: an unknown number gives an error in the console and changes nothing.

### start_angle_degrees
`float` **start_angle_degrees** = `0.0`
- `void set_start_angle_degrees(value: float)`
- `float get_start_angle_degrees()`

Where the first slice starts, in degrees. `0` is at the top, `90` on the right, as `radial_initial_angle` of `TextureProgressBar`. This is the same in both directions. On invalid input: a number outside 0 to 360 is turned into the same angle inside it. `NAN` or `INF` gives an error in the console and changes nothing.

### suffix
`String` **suffix** = `""`
- `void set_suffix(value: String)`
- `String get_suffix()`

Text after every value, such as `" G"`. Write the space yourself. No input is invalid.

## Method Descriptions


### get_slice_center
`Vector2` **get_slice_center**(series: `ChartSeries`) const

Returns the middle of a slice in the control, in pixels. In a ring, it is the middle of the band. Use it to draw an icon on it. If the series has no slice, it is the middle of the circle, without an error. On invalid input: `null`, or a series the chart does not have, gives an error in the console and `Vector2(0, 0)`.

## Decisions


| Question | Decision | Example |
|---|---|---|
| Why is a slice a whole series and not one value? | A series has a name, a color and a marker. One value has none of them. (decided by the agent, 2026-12-20) | `slice.title = "Iron"`, in the inspector or in a script. |
| Why is the sum taken? | So the same series fit bars and a pie. (decided by the agent, 2026-12-20) | Anna earned 320, 180 and 90: her slice is 590. |
| Why is a ring no class of its own? | It is a pie with a hole. (decided by the agent, 2026-12-20) | `chart.inner_radius_ratio = 0.6` |
| Why do the texts stand outside? | They are readable on every color, and fit a thin ring. (decided by the agent, 2026-12-20) | `33%` has the color of all labels. |
| Why can the shares add up to 99%? | Each one is rounded by itself. The tooltip shows the exact value. (decided by the agent, 2026-12-20) | Three equal slices: 33%, 33%, 33%. |

## Example

**GDScript**
```gdscript
@onready var chart: PieChart = $IncomeChart

func _ready() -> void:
	var income := {"Iron": 320, "Wood": 180, "Wheat": 90}
	for item: String in income:
		var slice := ChartSeries.new()
		slice.title = item
		slice.values = [income[item]]
		chart.add_series(slice)
	chart.suffix = " G"
	chart.inner_radius_ratio = 0.6  # a ring
```

**C#**
```csharp
public override void _Ready()
{
    var chart = GetNode<PieChart>(path: "IncomeChart");
    foreach ((string item, double gold) in new[] { ("Iron", 320.0), ("Wood", 180.0), ("Wheat", 90.0) })
    {
        var slice = new ChartSeries();
        slice.Title = item;
        slice.Values = new double[] { gold };
        chart.AddSeries(series: slice);
    }
    chart.Suffix = " G";
    chart.InnerRadiusRatio = 0.6;  // a ring
}
```

## Guides

- [Charts](Charts)
