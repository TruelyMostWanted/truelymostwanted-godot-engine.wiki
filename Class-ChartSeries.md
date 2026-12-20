# ChartSeries

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURES:** [#937](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/937)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

The data and the look of one series in a chart: a line, a row of bars, points, a slice or a shape.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Enumerations](#enumerations)<br>
&emsp;5.1\. [enum LineShape](#enum-lineshape)<br>
&emsp;5.2\. [enum Marker](#enum-marker)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [automatic_color](#automatic_color)<br>
&emsp;6.2\. [color](#color)<br>
&emsp;6.3\. [curve](#curve)<br>
&emsp;6.4\. [line_shape](#line_shape)<br>
&emsp;6.5\. [marker](#marker)<br>
&emsp;6.6\. [max_point_count](#max_point_count)<br>
&emsp;6.7\. [title](#title)<br>
&emsp;6.8\. [values](#values)<br>
&emsp;6.9\. [x_values](#x_values)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [add_point](#add_point)<br>
&emsp;7.2\. [add_value](#add_value)<br>
&emsp;7.3\. [clear_points](#clear_points)<br>
&emsp;7.4\. [get_point_count](#get_point_count)<br>
&emsp;7.5\. [remove_point](#remove_point)<br>
&emsp;7.6\. [sample](#sample)<br>
&emsp;7.7\. [set_point](#set_point)<br>
8\. [Decisions](#decisions)<br>
9\. [Example](#example)<br>
10\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** holds the points of one series, and how they look.
- **Does not:** draw itself (that is each kind of [Chart](Class-Chart)), or set the range and the labels ([ChartAxis](Class-ChartAxis)).
- **Used by:** [Chart](Class-Chart) and its kinds, [ChartLegend](Class-ChartLegend), your scripts.
- **Data model:** [#1298](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1298), model `ChartSeries`

## Description

Make one `ChartSeries` for each line, row of bars, group of points, slice or shape, and add it to a chart. Every chart that shows it follows each change. The same series can be a line in one chart and bars in another.

| Kind | What it does with the values |
|---|---|
| [LineChart](Class-LineChart), [BarChart](Class-BarChart), [ScatterChart](Class-ScatterChart) | each one is a point or a bar at its x |
| [PieChart](Class-PieChart) | their sum is the size of the one slice |
| [RadarChart](Class-RadarChart) | the first one is on the first axis, the second one on the second |

- **Points:** [values](#values) is enough for data with even steps. The points are then at 0, 1, 2 and so on. For uneven steps, [x_values](#x_values) says where each one is.
- **Exact numbers:** 64 bits, as `float` in GDScript. Whole numbers up to 2^53 and times since 1970 stay exact.
- **Order:** with an x axis, points are drawn in the order of x, also if the list is not sorted. The places you use in a script are always those of the list.
- **Same x twice:** a line goes straight up or down there. Of two bars, the later one is drawn over the other.
- **Gap:** a value that is `NAN` or `INF`.
- **Only for lines:** [line_shape](#line_shape) and [curve](#curve). If `curve` is set, a [LineChart](Class-LineChart) draws it instead of the points. Other kinds still draw the points, and the scene dock shows a warning.

You can fill a resource on another thread as long as no chart shows it yet. After that, use the main thread. It works the same on all platforms and on the web.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `bool` | [automatic_color](#automatic_color) = `true` |
| 0.4.0 | `Color` | [color](#color) = `Color(1, 1, 1, 1)` |
| 0.4.0 | `Curve` | [curve](#curve) = `null` |
| 0.4.0 | `LineShape` | [line_shape](#line_shape) = `0` |
| 0.4.0 | `Marker` | [marker](#marker) = `0` |
| 0.4.0 | `int` | [max_point_count](#max_point_count) = `0` |
| 0.4.0 | `String` | [title](#title) = `""` |
| 0.4.0 | `PackedFloat64Array` | [values](#values) = `PackedFloat64Array()` |
| 0.4.0 | `PackedFloat64Array` | [x_values](#x_values) = `PackedFloat64Array()` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `void` | [add_point](#add_point)(x: `float`, value: `float`) |
| 0.4.0 | `void` | [add_value](#add_value)(value: `float`) |
| 0.4.0 | `void` | [clear_points](#clear_points)() |
| 0.4.0 | `int` | [get_point_count](#get_point_count)() const |
| 0.4.0 | `void` | [remove_point](#remove_point)(index: `int`) |
| 0.4.0 | `float` | [sample](#sample)(x: `float`) const |
| 0.4.0 | `void` | [set_point](#set_point)(index: `int`, x: `float`, value: `float`) |

## Enumerations

### enum LineShape

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.4.0 | `LINE_SHAPE_LINEAR` | 0 | A straight line. |
| 0.4.0 | `LINE_SHAPE_CURVED` | 1 | A smooth line. Between two points it never goes above the higher or below the lower one. |
| 0.4.0 | `LINE_SHAPE_STEPS` | 2 | The value holds until the next point, then it jumps. |
| 0.4.0 | `LINE_SHAPE_MAX` | 3 | Number of shapes. |

### enum Marker

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.4.0 | `MARKER_AUTOMATIC` | 0 | With one series no marker, in a `ScatterChart` a circle. With several, the series get circle, square, triangle and diamond in turn. |
| 0.4.0 | `MARKER_NONE` | 1 | No marker, in a `ScatterChart` a dot of 2 pixels. The series then differ only by color. |
| 0.4.0 | `MARKER_CIRCLE` | 2 | A circle. |
| 0.4.0 | `MARKER_SQUARE` | 3 | A square. |
| 0.4.0 | `MARKER_TRIANGLE` | 4 | A triangle. |
| 0.4.0 | `MARKER_DIAMOND` | 5 | A square on its tip. |
| 0.4.0 | `MARKER_MAX` | 6 | Number of values. |

## Property Descriptions

### automatic_color
`bool` **automatic_color** = `true`
- `void set_automatic_color(value: bool)`
- `bool is_automatic_color()`

If `true`, the chart gives the series a color of the theme. If you set [color](#color), it becomes `false` by itself. Setting it back to `true` makes `color` white again. No input is invalid.

### color
`Color` **color** = `Color(1, 1, 1, 1)`
- `void set_color(value: Color)`
- `Color get_color()`

Own color of the series. Setting it turns [automatic_color](#automatic_color) off. The inspector shows it only then. No input is invalid.

### curve
`Curve` **curve** = `null`
- `void set_curve(value: Curve)`
- `Curve get_curve()`

A [Curve](https://docs.godotengine.org/en/stable/classes/class_curve.html) that a [LineChart](Class-LineChart) shows instead of the points, with its own shape. The chart follows its changes. An automatic axis takes the range of the curve: `min_domain` to `max_domain` and `min_value` to `max_value`. The points stay in the series, but are not shown. No input is invalid: `null` shows the points again.

### line_shape
`LineShape` **line_shape** = `0`
- `void set_line_shape(value: LineShape)`
- `LineShape get_line_shape()`

How the line of a [LineChart](Class-LineChart) goes from one point to the next. Not used for a [curve](#curve) and by other kinds. On invalid input: an unknown number gives an error in the console and changes nothing.

### marker
`Marker` **marker** = `0`
- `void set_marker(value: Marker)`
- `Marker get_marker()`

The sign at each point, inside each bar near its end, or inside a slice. Where points of a line are closer than a marker, only some of them get one. A bar or slice that is too small has none. A `ScatterChart` draws every point. On invalid input: an unknown number gives an error in the console and changes nothing.

### max_point_count
`int` **max_point_count** = `0`
- `void set_max_point_count(value: int)`
- `int get_max_point_count()`

For live data: if there are more points, [add_value](#add_value) and [add_point](#add_point) remove those with the smallest x. `0` means no limit. Lists you set yourself are not cut. On invalid input: a negative number gives an error in the console and changes nothing.

### title
`String` **title** = `""`
- `void set_title(value: String)`
- `String get_title()`

Name of the series in the legend and the tooltip, and beside a slice. Without a title, it is not in the legend. No input is invalid.

### values
`PackedFloat64Array` **values** = `PackedFloat64Array()`
- `void set_values(value: PackedFloat64Array)`
- `PackedFloat64Array get_values()`

The value of each point. Set the whole list, or use the methods: `anna.values.append(5)` changes only a copy. No input is invalid: `NAN` and `INF` are gaps.

### x_values
`PackedFloat64Array` **x_values** = `PackedFloat64Array()`
- `void set_x_values(value: PackedFloat64Array)`
- `PackedFloat64Array get_x_values()`

Where each point is, for charts with an x axis. Empty means 0, 1, 2 and so on. If it is shorter than [values](#values), each missing one is the last plus 1. Extra ones are not used. A method that needs the full list fills it up. On invalid input: a point with `NAN` or `INF` here is not drawn, without an error.

## Method Descriptions

### add_point
`void` **add_point**(x: `float`, value: `float`)

Adds a point. It goes to its place in the order of x, behind points with the same x. On invalid input: `NAN` or `INF` as x gives an error in the console and changes nothing. As value, it is a gap.

### add_value
`void` **add_value**(value: `float`)

Adds a value at the end, at the largest x plus 1. The first one is at 0. If old points leave, the others keep their x. No input is invalid: `NAN` and `INF` are gaps.

### clear_points
`void` **clear_points**()

Removes all points. Title, look and `curve` stay. Takes no input, so nothing can be invalid.

### get_point_count
`int` **get_point_count**() const

Returns the number of points, gaps included. Takes no input, so nothing can be invalid.

### remove_point
`void` **remove_point**(index: `int`)

Removes a point by its place in the list. The others keep their x. On invalid input: a place that does not exist gives an error in the console and changes nothing.

### sample
`float` **sample**(x: `float`) const

Returns the value of the line at x, also between two points, as it is drawn. Before the first and after the last point, it is their value. In a gap or without points, it is `NAN`. If [curve](#curve) is set, it is the value of the curve. On invalid input: `NAN` gives `NAN`, without an error.

### set_point
`void` **set_point**(index: `int`, x: `float`, value: `float`)

Changes a point by its place in the list. On invalid input: a place that does not exist, or `NAN` or `INF` as x, gives an error in the console and changes nothing.

## Decisions

| Question | Decision | Example |
|---|---|---|
| Why two lists and not a list of `Vector2`? | `Vector2` has 32 bits. Two times one minute apart became the same number. (decided by the agent, 2026-12-20) | `anna.add_point(Time.get_unix_time_from_system(), 120)` |
| What does `add_value()` do after an old point has left? | It goes on counting. The labels stay right. (decided by the agent, 2026-12-20) | With a limit of 3, five values are at 2, 3 and 4. |
| Why does the limit not cut a list I set? | A typing mistake in the inspector would delete data. (decided by the agent, 2026-12-20) | `max_point_count = 5`, then `50`: all points are still there. |
| What does the curved line do at a peak? | It is flat there and does not go higher. (decided by the agent, 2026-12-20) | Money of 0 never looks like -5. |
| How do series differ for color-blind players? | By their markers, without any setting. (decided by the agent, 2026-12-20) | Anna has circles, Ben squares. |

## Example

**GDScript**
```gdscript
var anna := ChartSeries.new()
anna.title = "Anna"
anna.values = [100, 120, 90, 160]
anna.add_value(150)      # at 4
anna.add_point(7, 210)   # nothing known for 5 and 6
print(anna.sample(5.5))  # 180.0
```

**C#**
```csharp
var anna = new ChartSeries();
anna.Title = "Anna";
anna.Values = new double[] { 100, 120, 90, 160 };
anna.AddValue(value: 150);        // at 4
anna.AddPoint(x: 7, value: 210);  // nothing known for 5 and 6
GD.Print(anna.Sample(x: 5.5));    // 180
```

## Guides

- [Charts](Charts)
