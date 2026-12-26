# ChartAxis

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#937](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/937)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

The settings of one axis of a chart: range, grid and labels.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [auto_max](#auto_max)<br>
&emsp;4.2\. [auto_min](#auto_min)<br>
&emsp;4.3\. [grid_visible](#grid_visible)<br>
&emsp;4.4\. [label_callback](#label_callback)<br>
&emsp;4.5\. [labels_visible](#labels_visible)<br>
&emsp;4.6\. [max_value](#max_value)<br>
&emsp;4.7\. [min_value](#min_value)<br>
&emsp;4.8\. [prefix](#prefix)<br>
&emsp;4.9\. [suffix](#suffix)<br>
&emsp;4.10\. [tick_step](#tick_step)<br>
&emsp;4.11\. [title](#title)<br>
5\. [Decisions](#decisions)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** holds what one axis shows: its range, its steps and the text of its labels.
- **Does not:** calculate the range or draw (that is [AxisChart](Class-AxisChart) and [RadarChart](Class-RadarChart)), or hold data ([ChartSeries](Class-ChartSeries)).
- **Used by:** [AxisChart](Class-AxisChart) and its kinds, [RadarChart](Class-RadarChart).
- **Data model:** [#1298](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1298), model `ChartAxis`

## Description

Every [AxisChart](Class-AxisChart) has two of them, `x_axis` and `y_axis`. A [RadarChart](Class-RadarChart) has one, `value_axis`, for all its axes.

- **Range:** both ends follow the data until you turn [auto_min](#auto_min) or [auto_max](#auto_max) off.
- **Text:** [prefix](#prefix) and [suffix](#suffix) as in `SpinBox`, or your own with [label_callback](#label_callback).
- **Direction:** an axis does not know it. See the [corner](Class-AxisChart#coordinate_anchor) of the chart.
- **Shared:** two charts may use one axis. Each calculates its own range.
- **Threads:** fill it on another thread while no chart shows it, then use the main thread. The same on all platforms and the web.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `bool` | [auto_max](#auto_max) = `true` |
| 0.4.0 | `bool` | [auto_min](#auto_min) = `true` |
| 0.4.0 | `bool` | [grid_visible](#grid_visible) = `true` |
| 0.4.0 | `Callable` | [label_callback](#label_callback) = `Callable()` |
| 0.4.0 | `bool` | [labels_visible](#labels_visible) = `true` |
| 0.4.0 | `float` | [max_value](#max_value) = `1.0` |
| 0.4.0 | `float` | [min_value](#min_value) = `0.0` |
| 0.4.0 | `String` | [prefix](#prefix) = `""` |
| 0.4.0 | `String` | [suffix](#suffix) = `""` |
| 0.4.0 | `float` | [tick_step](#tick_step) = `0.0` |
| 0.4.0 | `String` | [title](#title) = `""` |

## Property Descriptions

### auto_max
`bool` **auto_max** = `true`
- `void set_auto_max(value: bool)`
- `bool is_auto_max()`

If `true`, the upper end follows the data, and the inspector hides [max_value](#max_value).

### auto_min
`bool` **auto_min** = `true`
- `void set_auto_min(value: bool)`
- `bool is_auto_min()`

If `true`, the lower end follows the data, and the inspector hides [min_value](#min_value). In a [BarChart](Class-BarChart), a filled [LineChart](Class-LineChart) and a [RadarChart](Class-RadarChart), 0 is always part of an automatic range.

### grid_visible
`bool` **grid_visible** = `true`
- `void set_grid_visible(value: bool)`
- `bool is_grid_visible()`

Shows the grid lines of this axis.

### label_callback
`Callable` **label_callback** = `Callable()`
- `void set_label_callback(value: Callable)`
- `Callable get_label_callback()`

A function that gets the number of a label and returns its text, such as a time, a date or a name under a bar. It also writes this number in the tooltip. `prefix` and `suffix` are not added then. Set it in a script: it is not saved and not in the inspector. On invalid input: if it returns no text, the result is turned into text. If it cannot be called, the label shows the number, with one error in the console.

### labels_visible
`bool` **labels_visible** = `true`
- `void set_labels_visible(value: bool)`
- `bool are_labels_visible()`

Shows the labels of this axis. Without them, the grid uses the room.

### max_value
`float` **max_value** = `1.0`
- `void set_max_value(value: float)`
- `float get_max_value()`

Upper end of the range if [auto_max](#auto_max) is off. On invalid input: `NAN` or `INF` gives an error in the console and changes nothing. A number that is not above the lower end gives a warning in the scene dock, and the chart uses the automatic range.

### min_value
`float` **min_value** = `0.0`
- `void set_min_value(value: float)`
- `float get_min_value()`

Lower end of the range if [auto_min](#auto_min) is off. On invalid input: as for [max_value](#max_value).

### prefix
`String` **prefix** = `""`
- `void set_prefix(value: String)`
- `String get_prefix()`

Text before every number, such as `"$"`. No input is invalid.

### suffix
`String` **suffix** = `""`
- `void set_suffix(value: String)`
- `String get_suffix()`

Text after every number, such as `" G"`. Write the space yourself. No input is invalid.

### tick_step
`float` **tick_step** = `0.0`
- `void set_tick_step(value: float)`
- `float get_tick_step()`

Distance between two labels, such as `30` for half minutes. `0` finds a round step, or takes the places of the bars in a [BarChart](Class-BarChart). If the labels do not fit, only every second, fifth or tenth one is shown. On invalid input: a negative number, `NAN` or `INF` gives an error in the console and changes nothing.

### title
`String` **title** = `""`
- `void set_title(value: String)`
- `String get_title()`

Name of the axis, such as `Money`. Empty shows none and needs no room. A [RadarChart](Class-RadarChart) does not show it. No input is invalid.

## Decisions

Decided by the agent, 2026-12-20.

| Question | Decision | Example |
|---|---|---|
| Why two switches for the range? | Often one end is fixed: from 0 to what the data needs. | `axis.auto_min = false` |
| Why no error for a wrong range? | While you type the two numbers, the range is wrong for a moment. | `min_value = 100`, then `max_value = 500` |
| Why no format text? | `SpinBox` has prefix and suffix. For everything else there is the function. | `TimeSpan.from_seconds(x).format("mm:ss")` |

## Example

**GDScript**
```gdscript
var axis := chart.y_axis
axis.title = "Money"
axis.suffix = " G"
axis.auto_min = false  # starts at min_value, which is 0

chart.x_axis.label_callback = func(x: float) -> String: return "Day %d" % x
```

**C#**
```csharp
ChartAxis axis = chart.YAxis;
axis.Title = "Money";
axis.Suffix = " G";
axis.AutoMin = false;  // starts at MinValue, which is 0

chart.XAxis.LabelCallback = Callable.From<double, string>((x) => $"Day {x}");
```

## Guides

- [Charts](Charts)
