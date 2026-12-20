# Charts

> **Status:** 🟡 Planned · Docs: [#1300](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1300) · Version: 0.4.0

A `LineChart` shows data as lines in a running game. This page builds the end of a trading match: how much money every player had on each day. Then it shows live data, and a chart the player can change. Every name is explained in [[Class-LineChart]], [[Class-ChartSeries]], [[Class-ChartAxis]], [[Class-ChartLegend]] and [[Class-LineChartEdit]].

<!-- toc -->
**Contents**

1\. [Where you see it](#where-you-see-it)<br>
2\. [Data model and files](#data-model-and-files)<br>
3\. [Use it](#use-it)<br>
&emsp;3.1\. [1. Show one line](#1-show-one-line)<br>
&emsp;3.2\. [2. Compare players with a legend](#2-compare-players-with-a-legend)<br>
&emsp;3.3\. [3. Set the range, the unit and the titles](#3-set-the-range-the-unit-and-the-titles)<br>
&emsp;3.4\. [4. Choose the line and leave gaps](#4-choose-the-line-and-leave-gaps)<br>
&emsp;3.5\. [5. Say where each point is](#5-say-where-each-point-is)<br>
&emsp;3.6\. [6. Show live data](#6-show-live-data)<br>
&emsp;3.7\. [7. Write times and dates on an axis](#7-write-times-and-dates-on-an-axis)<br>
&emsp;3.8\. [8. Show a Curve](#8-show-a-curve)<br>
&emsp;3.9\. [9. Mark a moment](#9-mark-a-moment)<br>
&emsp;3.10\. [10. Show small charts in a list](#10-show-small-charts-in-a-list)<br>
&emsp;3.11\. [11. Let the player change points](#11-let-the-player-change-points)<br>
&emsp;3.12\. [12. Add undo](#12-add-undo)<br>
&emsp;3.13\. [13. Make it fit for touch and gamepad](#13-make-it-fit-for-touch-and-gamepad)<br>
&emsp;3.14\. [14. Save the points](#14-save-the-points)<br>
&emsp;3.15\. [When something goes wrong](#when-something-goes-wrong)<br>
&emsp;3.16\. [C++ (GDExtension)](#c-gdextension)<br>
4\. [Example](#example)<br>
5\. [Further](#further)<br>
6\. [Measurements](#measurements)
<!-- /toc -->

## Where you see it

In a game, with three lines and a legend:

![Sketch of a match result: money of Anna, Ben and Cem over 30 days with a legend below](images/Charts/game-money-chart.png)

In the inspector, where you type the values of a line or assign a `Curve`:

![Sketch of the inspector: values of a series, settings of an axis, a Curve and the warning in the scene dock](images/Charts/inspector-line-chart.png)

<!-- chapter 3: screenshot images/Charts/inspector.png -->

## Data model and files

- A `ChartSeries` is one line: a title and its values. Without anything else, the values are at 0, 1, 2 and so on.
- A `ChartAxis` holds the settings of one axis. Every chart has two of them from the start.

Both are resources, so a scene saves them:

```
[sub_resource type="ChartSeries" id="anna"]
title = "Anna"
values = PackedFloat64Array(100, 120, 90, 160)
```

## Use it

### 1. Show one line

Add a `LineChart` named `MoneyChart` to your menu and give it some room, for example a minimum size of 600 x 300. In the inspector, add a `ChartSeries` to `series` and type the values. Or do it in a script:

**GDScript**
```gdscript
# match_over.gd
extends PanelContainer

@onready var chart: LineChart = %MoneyChart

func show_money(title: String, money: PackedFloat64Array) -> void:
	var line := ChartSeries.new()
	line.title = title
	line.values = money
	chart.add_series(line)
```

**C#**
```csharp
// MatchOver.cs
using Godot;

public partial class MatchOver : PanelContainer
{
    private LineChart _chart;

    public override void _Ready()
    {
        _chart = GetNode<LineChart>(path: "%MoneyChart");
    }

    public void ShowMoney(string title, double[] money)
    {
        var line = new ChartSeries();
        line.Title = title;
        line.Values = money;
        _chart.AddSeries(series: line);
    }
}
```

Move the mouse near a point to read its value.

### 2. Compare players with a legend

Call `show_money()` once per player. Each line gets its own color and its own marker. Add a `ChartLegend` below the chart and set its `chart` in the inspector, or in a script:

```gdscript
show_money("Anna", [100, 120, 90, 160])
show_money("Ben", [100, 90, 130, 140])
%Legend.chart = chart
```

```csharp
ShowMoney(title: "Anna", money: new double[] { 100, 120, 90, 160 });
ShowMoney(title: "Ben", money: new double[] { 100, 90, 130, 140 });
GetNode<ChartLegend>(path: "%Legend").Chart = _chart;
```

Do you want your own color? Set it on the line:

```gdscript
chart.series[0].color = Color.GOLD
```

```csharp
_chart.Series[0].Color = Colors.Gold;
```

### 3. Set the range, the unit and the titles

At first, both axes follow the data. For money, let the axis start at 0:

```gdscript
chart.x_axis.title = "Day"
chart.y_axis.title = "Money"
chart.y_axis.suffix = " G"
chart.y_axis.auto_min = false  # starts at min_value, which is 0
```

```csharp
_chart.XAxis.Title = "Day";
_chart.YAxis.Title = "Money";
_chart.YAxis.Suffix = " G";
_chart.YAxis.AutoMin = false;  // starts at MinValue, which is 0
```

The upper end still follows the data. For a fixed end, set `auto_max` to `false` and write `max_value`. The first value is at 0. If your first day is 1, see step 5.

### 4. Choose the line and leave gaps

`line_shape` is `LINE_SHAPE_LINEAR`, `LINE_SHAPE_CURVED` or `LINE_SHAPE_STEPS`. Steps fit a price that holds until it changes.

```gdscript
line.line_shape = ChartSeries.LINE_SHAPE_STEPS
line.values = [20, 24, 22, NAN, NAN, 30]  # shop closed on two days
```

```csharp
line.LineShape = ChartSeries.LineShapeEnum.Steps;
line.Values = new double[] { 20, 24, 22, double.NaN, double.NaN, 30 };  // shop closed on two days
```

![Sketch of all states: linear, curved, steps, no data, one point, equal values, gap, live, tooltip, fixed range, own labels, small charts](images/Charts/line-chart-states.png)

### 5. Say where each point is

Without `x_values`, the points are at 0, 1, 2. If you write only the first one, the others count on from there:

```gdscript
line.x_values = [1]  # 1, 2, 3, 4
```

```csharp
line.XValues = new double[] { 1 };  // 1, 2, 3, 4
```

For uneven steps, add every point with its place:

```gdscript
line.add_point(7, 210)
```

```csharp
line.AddPoint(x: 7, value: 210);
```

### 6. Show live data

A timer adds the damage per second. With a limit, the oldest points leave and the chart moves on:

```gdscript
var damage := ChartSeries.new()

func _ready() -> void:
	damage.max_point_count = 60
	%DamageChart.add_series(damage)

func _on_second_timer_timeout() -> void:
	damage.add_value(damage_this_second)
	damage_this_second = 0
```

```csharp
private readonly ChartSeries _damage = new();

public override void _Ready()
{
    _damage.MaxPointCount = 60;
    GetNode<LineChart>(path: "%DamageChart").AddSeries(series: _damage);
}

private void OnSecondTimerTimeout()
{
    _damage.AddValue(value: _damageThisSecond);
    _damageThisSecond = 0;
}
```

Always set a limit for data that never ends. Without one, the list grows until the game closes.

### 7. Write times and dates on an axis

Give the axis a function that turns the number into a text. Here, seconds become minutes and seconds, with a label every 30 seconds:

```gdscript
chart.x_axis.tick_step = 30
chart.x_axis.label_callback = func(seconds: float) -> String:
	return TimeSpan.from_seconds(seconds).format("mm:ss")
```

```csharp
chart.XAxis.TickStep = 30;
chart.XAxis.LabelCallback = Callable.From<double, string>((seconds) =>
    Godot.TimeSpan.FromSeconds(seconds: seconds).ToString(format: "mm:ss"));
```

For dates, use the seconds since 1970 as x. They stay exact. One day is 86,400 seconds:

```gdscript
line.add_point(Time.get_unix_time_from_system(), 120)
chart.x_axis.tick_step = 86400
chart.x_axis.label_callback = func(time: float) -> String:
	return DateTime.from_unix_time(time).format("dd.MM.")
```

```csharp
line.AddPoint(x: Time.GetUnixTimeFromSystem(), value: 120);
chart.XAxis.TickStep = 86400;
chart.XAxis.LabelCallback = Callable.From<double, string>((time) =>
    Godot.DateTime.FromUnixTime(unixTime: time).ToString(format: "dd.MM."));
```

A scene cannot save the function, so set it in `_ready()`.

### 8. Show a Curve

Assign a `Curve` to a series, in the inspector or in a script. The chart shows it with its own shape and range, and follows its changes:

```gdscript
line.curve = preload("res://volume_curve.tres")
```

```csharp
line.Curve = GD.Load<Curve>(path: "res://volume_curve.tres");
```

### 9. Mark a moment

`chart_to_local()` gives the place of a value. Add a `Control` with this script as a child of the chart, with the layout preset Full Rect, and draw there:

```gdscript
# boss_mark.gd
extends Control

@onready var chart: LineChart = get_parent()

func _draw() -> void:
	var place := chart.chart_to_local(42, chart.series[0].sample(42))
	draw_circle(place, 6, Color.RED)  # the boss died after 42 seconds
```

```csharp
// BossMark.cs
using Godot;

public partial class BossMark : Control
{
    public override void _Draw()
    {
        var chart = GetParent<LineChart>();
        Vector2 place = chart.ChartToLocal(x: 42, value: chart.Series[0].Sample(x: 42));
        DrawCircle(position: place, radius: 6, color: Colors.Red);  // the boss died after 42 seconds
    }
}
```

If the data changes, call `queue_redraw()` on the mark too. Set its `mouse_filter` to Ignore, so the chart still shows its tooltip.

### 10. Show small charts in a list

Turn off the grid and the labels of both axes. Then the line has all the room:

```gdscript
for axis: ChartAxis in [chart.x_axis, chart.y_axis]:
	axis.grid_visible = false
	axis.labels_visible = false
```

```csharp
foreach (ChartAxis axis in new[] { chart.XAxis, chart.YAxis })
{
    axis.GridVisible = false;
    axis.LabelsVisible = false;
}
```

### 11. Let the player change points

Use a `LineChartEdit` instead of the `LineChart`. Here, the player sets how many enemies come in each wave:

![Sketch of editing: start, selected, moving, adding, keyboard and read-only](images/Charts/line-chart-edit.png)

```gdscript
# wave_editor.gd
extends PanelContainer

@onready var chart: LineChartEdit = %WaveChart
var enemies := ChartSeries.new()

func _ready() -> void:
	enemies.values = [5, 8, 12, 9, 18, 22, 14, 30]
	enemies.x_values = [1]
	chart.add_series(enemies)
	chart.x_snap = 1
	chart.value_snap = 1
	chart.y_axis.auto_min = false
	chart.y_axis.auto_max = false
	chart.y_axis.max_value = 40

func get_enemy_count(wave: int) -> int:
	return roundi(enemies.sample(wave))
```

```csharp
// WaveEditor.cs
using Godot;

public partial class WaveEditor : PanelContainer
{
    private LineChartEdit _chart;
    private readonly ChartSeries _enemies = new();

    public override void _Ready()
    {
        _chart = GetNode<LineChartEdit>(path: "%WaveChart");
        _enemies.Values = new double[] { 5, 8, 12, 9, 18, 22, 14, 30 };
        _enemies.XValues = new double[] { 1 };
        _chart.AddSeries(series: _enemies);
        _chart.XSnap = 1;
        _chart.ValueSnap = 1;
        _chart.YAxis.AutoMin = false;
        _chart.YAxis.AutoMax = false;
        _chart.YAxis.MaxValue = 40;
    }

    public int GetEnemyCount(int wave)
    {
        return Mathf.RoundToInt(s: _enemies.Sample(x: wave));
    }
}
```

- A fixed range is easier here: the player sees how far a point can go.
- If every wave always has exactly one value, set `values_only = true`. The player then moves points only up and down.

### 12. Add undo

Keep the lists before a change and give both versions to `UndoRedo`:

```gdscript
var undo := UndoRedo.new()
var old_values: PackedFloat64Array
var old_x: PackedFloat64Array

func _on_wave_chart_edit_started() -> void:
	old_values = enemies.values
	old_x = enemies.x_values

func _on_wave_chart_edit_ended(changed: bool) -> void:
	if not changed:
		return
	undo.create_action("Change waves")
	undo.add_do_property(enemies, "values", enemies.values)
	undo.add_do_property(enemies, "x_values", enemies.x_values)
	undo.add_undo_property(enemies, "values", old_values)
	undo.add_undo_property(enemies, "x_values", old_x)
	undo.commit_action()

func _exit_tree() -> void:
	undo.free()
```

```csharp
private readonly UndoRedo _undo = new();
private double[] _oldValues;
private double[] _oldX;

private void OnWaveChartEditStarted()
{
    _oldValues = _enemies.Values;
    _oldX = _enemies.XValues;
}

private void OnWaveChartEditEnded(bool changed)
{
    if (!changed)
        return;
    _undo.CreateAction(name: "Change waves");
    _undo.AddDoProperty(@object: _enemies, property: "values", value: _enemies.Values);
    _undo.AddDoProperty(@object: _enemies, property: "x_values", value: _enemies.XValues);
    _undo.AddUndoProperty(@object: _enemies, property: "values", value: _oldValues);
    _undo.AddUndoProperty(@object: _enemies, property: "x_values", value: _oldX);
    _undo.CommitAction();
}

public override void _ExitTree()
{
    _undo.Free();
}
```

Connect both signals to these functions. `changed` is `false` if the player put the point back with Escape. `undo.undo()` sets the old lists. The signals stay silent then, so nothing runs in a circle.

### 13. Make it fit for touch and gamepad

Give the player two buttons, because a finger has no right click and a gamepad no double click. Make the area around a point larger:

![Sketch on a phone: buttons Add and Remove, and the area around a point](images/Charts/line-chart-touch.png)

```gdscript
chart.add_theme_constant_override("grab_size", 44)
%Add.pressed.connect(chart.add_point_after_selected)
%Remove.pressed.connect(chart.remove_selected_point)
chart.point_selected.connect(func(index: int) -> void:
	%Add.disabled = index == LineChartEdit.NO_POINT
	%Remove.disabled = index == LineChartEdit.NO_POINT)
```

```csharp
var add = GetNode<Button>(path: "%Add");
var remove = GetNode<Button>(path: "%Remove");
_chart.AddThemeConstantOverride(name: "grab_size", constant: 44);
add.Pressed += _chart.AddPointAfterSelected;
remove.Pressed += _chart.RemoveSelectedPoint;
_chart.PointSelected += (index) =>
{
    add.Disabled = index == LineChartEdit.NoPoint;
    remove.Disabled = index == LineChartEdit.NoPoint;
};
```

### 14. Save the points

A series is a resource. Save it as a file, or save only the lists:

```gdscript
ResourceSaver.save(enemies, "user://waves.tres")
enemies.values = load("user://waves.tres").values
```

```csharp
ResourceSaver.Save(resource: _enemies, path: "user://waves.tres");
_enemies.Values = GD.Load<ChartSeries>(path: "user://waves.tres").Values;
```

### When something goes wrong

| What you see | Why | What to do |
|---|---|---|
| `chart.series.append(line)` or `line.values.append(5)` does nothing | Godot gives your script a copy of the list | `chart.add_series(line)`, `line.add_value(5)` |
| Only the grid, without numbers | The chart has no points | Check that the series is in this chart and has values |
| A line ends and goes on later | A value is `NAN` or `INF`, for example after a division by 0 | Correct the value, or keep the gap |
| A part of the line is missing at the top | The range is fixed and the value is outside | Raise `max_value`, or set `auto_max` to `true` |
| The scene dock warns about `min_value` | The lower end is not below the upper end | Correct the two numbers |
| The player cannot change anything | `edited_series` points to nothing, or that line shows a `Curve` | Correct the number, or use points |
| The legend is empty | No `chart` is set, or the lines have no `title` | Set both |

### C++ (GDExtension)

<!-- chapter 3: C++ example -->

## Example

<!-- chapter 3: link to the match result and the wave editor in the test project -->

## Further

- Works the same on Windows, Linux, macOS, Android, iOS and the web. Touch has no tooltip: show a value in your own label there.
- Colors come from the theme. With the color tokens of [#938](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/938), they follow light, dark and high contrast. Both are planned.
- Not part of it: bars, areas, zoom and a second value axis.
- Issue: [#937](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/937)

## Measurements

<!-- chapter 3: measurements -->
