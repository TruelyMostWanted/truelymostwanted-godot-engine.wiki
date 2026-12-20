# Charts

> **Status:** 🟡 Planned · Docs: [#1300](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1300) · Version: 0.4.0

Charts show data in a running game: a `LineChart` as lines, a `BarChart` as bars. This page builds the end of a trading match: how much money every player had on each day, and what each item earned. Then it shows live data, and a chart the player can change. Every name is explained in [[Class-Chart]], [[Class-LineChart]], [[Class-BarChart]], [[Class-ChartSeries]], [[Class-ChartAxis]], [[Class-ChartLegend]] and [[Class-LineChartEdit]].

<!-- toc -->
**Contents**

1\. [Where you see it](#where-you-see-it)<br>
2\. [Data model and files](#data-model-and-files)<br>
3\. [Use it](#use-it)<br>
&emsp;3.1\. [1. Show one line](#1-show-one-line)<br>
&emsp;3.2\. [2. Compare players with a legend](#2-compare-players-with-a-legend)<br>
&emsp;3.3\. [3. Show bars instead](#3-show-bars-instead)<br>
&emsp;3.4\. [4. Put bars side by side or stack them](#4-put-bars-side-by-side-or-stack-them)<br>
&emsp;3.5\. [5. Set the range, the unit and the titles](#5-set-the-range-the-unit-and-the-titles)<br>
&emsp;3.6\. [6. Start in another corner](#6-start-in-another-corner)<br>
&emsp;3.7\. [7. Choose the line and leave gaps](#7-choose-the-line-and-leave-gaps)<br>
&emsp;3.8\. [8. Say where each point is](#8-say-where-each-point-is)<br>
&emsp;3.9\. [9. Show live data](#9-show-live-data)<br>
&emsp;3.10\. [10. Write times and dates on an axis](#10-write-times-and-dates-on-an-axis)<br>
&emsp;3.11\. [11. Show a Curve](#11-show-a-curve)<br>
&emsp;3.12\. [12. Write something on a chart](#12-write-something-on-a-chart)<br>
&emsp;3.13\. [13. Show small charts in a list](#13-show-small-charts-in-a-list)<br>
&emsp;3.14\. [14. Let the player change points](#14-let-the-player-change-points)<br>
&emsp;3.15\. [15. Add undo](#15-add-undo)<br>
&emsp;3.16\. [16. Make it fit for touch and gamepad](#16-make-it-fit-for-touch-and-gamepad)<br>
&emsp;3.17\. [17. Save the points](#17-save-the-points)<br>
&emsp;3.18\. [When something goes wrong](#when-something-goes-wrong)<br>
&emsp;3.19\. [C++ (GDExtension)](#c-gdextension)<br>
4\. [Example](#example)<br>
5\. [Further](#further)<br>
6\. [Measurements](#measurements)
<!-- /toc -->

## Where you see it

In a game, with three lines and a legend:

![Sketch of a match result: money of Anna, Ben and Cem over 30 days with a legend below](images/Charts/game-money-chart.png)

The same players with bars, one group for each item:

![Sketch of the trade of a week: three bars for each of five items, two of them below 0, with a legend below](images/Charts/game-bar-chart.png)

In the inspector, where you type the values, assign a `Curve` or choose the corner:

![Sketch of the inspector: values of a series, settings of an axis, a Curve, stacked bars, the corner and the warnings in the scene dock](images/Charts/inspector-line-chart.png)

<!-- chapter 3: screenshot images/Charts/inspector.png -->

## Data model and files

- A `ChartSeries` is one line or one row of bars: a title and its values. Without anything else, the values are at 0, 1, 2 and so on.
- A `ChartAxis` holds the settings of one axis. Every chart has two of them from the start.
- `LineChart` and `BarChart` take the same series. What they share is in `Chart`.

Series and axes are resources, so a scene saves them:

```
[sub_resource type="ChartSeries" id="anna"]
title = "Anna"
values = PackedFloat64Array(100, 120, 90, 160)
```

Which chart fits?

| You show | Use |
|---|---|
| How something changes: money, damage per second | `LineChart` |
| Single things next to each other: items, players, rounds | `BarChart` |
| Parts of a sum: income of each item per day | `BarChart` with `stacked` |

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

**C++ (GDExtension)**
```cpp
// match_over.h
#include <godot_cpp/classes/class_db_singleton.hpp>
#include <godot_cpp/classes/panel_container.hpp>
#include <godot_cpp/classes/resource.hpp>

using namespace godot;

class MatchOver : public PanelContainer {
	GDCLASS(MatchOver, PanelContainer)

	Control *chart = nullptr;

protected:
	static void _bind_methods() {}

public:
	void _ready() override {
		chart = get_node<Control>("%MoneyChart");
	}

	void show_money(const String &title, const PackedFloat64Array &money) {
		Ref<Resource> line = ClassDBSingleton::get_singleton()->instantiate("ChartSeries");
		line->set("title", title);
		line->set("values", money);
		chart->call("add_series", line);
	}
};
```

Move the mouse near a point to read its value.

### 2. Compare players with a legend

Call the function once per player. Each line gets its own color and its own marker. Add a `ChartLegend` below the chart and set its `chart` in the inspector, or in a script:

**GDScript**
```gdscript
show_money("Anna", [100, 120, 90, 160])
show_money("Ben", [100, 90, 130, 140])
%Legend.chart = chart
```

**C#**
```csharp
ShowMoney(title: "Anna", money: new double[] { 100, 120, 90, 160 });
ShowMoney(title: "Ben", money: new double[] { 100, 90, 130, 140 });
GetNode<ChartLegend>(path: "%Legend").Chart = _chart;
```

**C++ (GDExtension)**
```cpp
show_money("Anna", PackedFloat64Array({ 100, 120, 90, 160 }));
show_money("Ben", PackedFloat64Array({ 100, 90, 130, 140 }));
get_node<Control>("%Legend")->set("chart", chart);
```

Do you want your own color? Set it on the series:

**GDScript**
```gdscript
chart.series[0].color = Color.GOLD
```

**C#**
```csharp
_chart.Series[0].Color = Colors.Gold;
```

**C++ (GDExtension)**
```cpp
TypedArray<Resource> series = chart->get("series");
Ref<Resource> anna = series[0];
anna->set("color", Color("gold"));
```

### 3. Show bars instead

A `BarChart` takes the same series. Here it shows what each item earned. The values are at 0, 1 and 2, and a function writes the name of the item under each bar:

**GDScript**
```gdscript
const ITEMS = ["Iron", "Wood", "Wheat"]

func show_trade(title: String, earned: PackedFloat64Array) -> void:
	var bars := ChartSeries.new()
	bars.title = title
	bars.values = earned
	%TradeChart.add_series(bars)
	%TradeChart.x_axis.label_callback = func(x: float) -> String: return ITEMS[int(x)]
```

**C#**
```csharp
private static readonly string[] Items = { "Iron", "Wood", "Wheat" };

private void ShowTrade(string title, double[] earned)
{
    var bars = new ChartSeries();
    bars.Title = title;
    bars.Values = earned;
    var chart = GetNode<BarChart>(path: "%TradeChart");
    chart.AddSeries(series: bars);
    chart.XAxis.LabelCallback = Callable.From<double, string>((x) => Items[(int)x]);
}
```

**C++ (GDExtension)**
```cpp
String MatchOver::item_text(double x) {
	static const char *items[] = { "Iron", "Wood", "Wheat" };
	return items[int(x)];
}

void MatchOver::show_trade(const String &title, const PackedFloat64Array &earned) {
	Ref<Resource> bars = ClassDBSingleton::get_singleton()->instantiate("ChartSeries");
	bars->set("title", title);
	bars->set("values", earned);
	Control *trade_chart = get_node<Control>("%TradeChart");
	trade_chart->call("add_series", bars);
	Ref<Resource> x_axis = trade_chart->get("x_axis");
	x_axis->set("label_callback", callable_mp(this, &MatchOver::item_text));
}
```

Bars always start at 0 and grow along the y axis. A loss, such as -40, goes the other way.

Do you want to see a line as bars? Right-click the node in the scene dock and choose "Change Type". The series and both axes stay.

### 4. Put bars side by side or stack them

With several series, the bars of one item stand side by side, in the order of the legend. To see the sum, stack them:

**GDScript**
```gdscript
show_trade("Anna", [120, -40, 65])
show_trade("Ben", [80, 30, 95])
%TradeChart.stacked = true
```

**C#**
```csharp
ShowTrade(title: "Anna", earned: new double[] { 120, -40, 65 });
ShowTrade(title: "Ben", earned: new double[] { 80, 30, 95 });
GetNode<BarChart>(path: "%TradeChart").Stacked = true;
```

**C++ (GDExtension)**
```cpp
show_trade("Anna", PackedFloat64Array({ 120, -40, 65 }));
show_trade("Ben", PackedFloat64Array({ 80, 30, 95 }));
get_node<Control>("%TradeChart")->set("stacked", true);
```

![Sketch of all states of bars: one series, side by side, stacked, below 0, gap, no data, one bar, uneven places, many bars, fixed range, tooltip, numbers and legend](images/Charts/bar-chart-states.png)

Values above and below 0 are stacked separately. For more room between the items, set the theme constant `group_separation`.

### 5. Set the range, the unit and the titles

At first, both axes follow the data. For money as a line, let the axis start at 0. Bars do this by themselves.

**GDScript**
```gdscript
chart.x_axis.title = "Day"
chart.y_axis.title = "Money"
chart.y_axis.suffix = " G"
chart.y_axis.auto_min = false  # starts at min_value, which is 0
```

**C#**
```csharp
_chart.XAxis.Title = "Day";
_chart.YAxis.Title = "Money";
_chart.YAxis.Suffix = " G";
_chart.YAxis.AutoMin = false;  // starts at MinValue, which is 0
```

**C++ (GDExtension)**
```cpp
Ref<Resource> x_axis = chart->get("x_axis");
Ref<Resource> y_axis = chart->get("y_axis");
x_axis->set("title", "Day");
y_axis->set("title", "Money");
y_axis->set("suffix", " G");
y_axis->set("auto_min", false); // Starts at min_value, which is 0.
```

The upper end still follows the data. For a fixed end, set `auto_max` to `false` and write `max_value`. The first value is at 0. If your first day is 1, see step 8.

### 6. Start in another corner

Both axes start in the bottom left corner. Set `coordinate_anchor` for another one. A dive looks better from the top, where 0 is the surface of the sea:

**GDScript**
```gdscript
%DepthChart.coordinate_anchor = CORNER_TOP_LEFT
```

**C#**
```csharp
GetNode<LineChart>(path: "%DepthChart").CoordinateAnchor = Corner.TopLeft;
```

**C++ (GDExtension)**
```cpp
get_node<Control>("%DepthChart")->set("coordinate_anchor", int(CORNER_TOP_LEFT));
```

![Sketch of the four corners: the same lines and the same bars from bottom left, bottom right, top left and top right](images/Charts/chart-corners.png)

- **Corner at the top:** values grow downwards, and so do bars. The labels of the x axis stand above.
- **Corner on the right:** x runs to the left. The labels of the y axis stand on the right.
- The text is never mirrored. The tooltip and `chart_to_local()` work from every corner.

### 7. Choose the line and leave gaps

`line_shape` is `LINE_SHAPE_LINEAR`, `LINE_SHAPE_CURVED` or `LINE_SHAPE_STEPS`. Steps fit a price that holds until it changes. Bars do not use it.

**GDScript**
```gdscript
line.line_shape = ChartSeries.LINE_SHAPE_STEPS
line.values = [20, 24, 22, NAN, NAN, 30]  # shop closed on two days
```

**C#**
```csharp
line.LineShape = ChartSeries.LineShapeEnum.Steps;
line.Values = new double[] { 20, 24, 22, double.NaN, double.NaN, 30 };  // shop closed on two days
```

**C++ (GDExtension)**
```cpp
line->set("line_shape", 2); // LINE_SHAPE_STEPS
line->set("values", PackedFloat64Array({ 20, 24, 22, NAN, NAN, 30 })); // Shop closed on two days.
```

A gap works for bars too: there is no bar, and its room stays free.

![Sketch of all states of lines: linear, curved, steps, no data, one point, equal values, gap, live, tooltip, fixed range, own labels, small charts](images/Charts/line-chart-states.png)

### 8. Say where each point is

Without `x_values`, the points are at 0, 1, 2. If you write only the first one, the others count on from there:

**GDScript**
```gdscript
line.x_values = [1]  # 1, 2, 3, 4
```

**C#**
```csharp
line.XValues = new double[] { 1 };  // 1, 2, 3, 4
```

**C++ (GDExtension)**
```cpp
line->set("x_values", PackedFloat64Array({ 1 })); // 1, 2, 3, 4
```

For uneven steps, add every point with its place:

**GDScript**
```gdscript
line.add_point(7, 210)
```

**C#**
```csharp
line.AddPoint(x: 7, value: 210);
```

**C++ (GDExtension)**
```cpp
line->call("add_point", 7, 210);
```

### 9. Show live data

A timer adds the damage per second. With a limit, the oldest points leave and the chart moves on:

**GDScript**
```gdscript
var damage := ChartSeries.new()
var damage_this_second := 0.0

func _ready() -> void:
	damage.max_point_count = 60
	%DamageChart.add_series(damage)

func _on_second_timer_timeout() -> void:
	damage.add_value(damage_this_second)
	damage_this_second = 0.0
```

**C#**
```csharp
private readonly ChartSeries _damage = new();
private double _damageThisSecond;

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

**C++ (GDExtension)**
```cpp
// Members: Ref<Resource> damage; double damage_this_second = 0.0;
void DamageOverlay::_ready() {
	damage = ClassDBSingleton::get_singleton()->instantiate("ChartSeries");
	damage->set("max_point_count", 60);
	get_node<Control>("%DamageChart")->call("add_series", damage);
	get_node<Timer>("%SecondTimer")->connect("timeout", callable_mp(this, &DamageOverlay::on_second_timer_timeout));
}

void DamageOverlay::on_second_timer_timeout() {
	damage->call("add_value", damage_this_second);
	damage_this_second = 0.0;
}
```

Always set a limit for data that never ends. Without one, the list grows until the game closes.

### 10. Write times and dates on an axis

Give the axis a function that turns the number into a text. Here, seconds become minutes and seconds, with a label every 30 seconds:

**GDScript**
```gdscript
chart.x_axis.tick_step = 30
chart.x_axis.label_callback = func(seconds: float) -> String:
	return TimeSpan.from_seconds(seconds).format("mm:ss")
```

**C#**
```csharp
_chart.XAxis.TickStep = 30;
_chart.XAxis.LabelCallback = Callable.From<double, string>((seconds) =>
    Godot.TimeSpan.FromSeconds(seconds: seconds).ToString(format: "mm:ss"));
```

**C++ (GDExtension)**
```cpp
String MatchOver::seconds_text(double seconds) {
	return vformat("%02d:%02d", int(seconds) / 60, int(seconds) % 60);
}

void MatchOver::show_times() {
	Ref<Resource> x_axis = chart->get("x_axis");
	x_axis->set("tick_step", 30);
	x_axis->set("label_callback", callable_mp(this, &MatchOver::seconds_text));
}
```

For dates, use the seconds since 1970 as x. They stay exact. One day is 86,400 seconds:

**GDScript**
```gdscript
line.add_point(Time.get_unix_time_from_system(), 120)
chart.x_axis.tick_step = 86400
chart.x_axis.label_callback = func(time: float) -> String:
	return DateTime.from_unix_time(time).format("dd.MM.")
```

**C#**
```csharp
line.AddPoint(x: Time.GetUnixTimeFromSystem(), value: 120);
_chart.XAxis.TickStep = 86400;
_chart.XAxis.LabelCallback = Callable.From<double, string>((time) =>
    Godot.DateTime.FromUnixTime(unixTime: time).ToString(format: "dd.MM."));
```

**C++ (GDExtension)**
```cpp
// Also needs <godot_cpp/classes/time.hpp>.
String MatchOver::date_text(double time) {
	Dictionary date = Time::get_singleton()->get_date_dict_from_unix_time(int64_t(time));
	return vformat("%02d.%02d.", date["day"], date["month"]);
}

void MatchOver::show_today(const Ref<Resource> &line) {
	line->call("add_point", Time::get_singleton()->get_unix_time_from_system(), 120);
	Ref<Resource> x_axis = chart->get("x_axis");
	x_axis->set("tick_step", 86400);
	x_axis->set("label_callback", callable_mp(this, &MatchOver::date_text));
}
```

A scene cannot save the function, so set it in `_ready()`.

### 11. Show a Curve

Assign a `Curve` to a series of a `LineChart`, in the inspector or in a script. The chart shows it with its own shape and range, and follows its changes:

**GDScript**
```gdscript
line.curve = preload("res://volume_curve.tres")
```

**C#**
```csharp
line.Curve = GD.Load<Curve>(path: "res://volume_curve.tres");
```

**C++ (GDExtension)**
```cpp
// Also needs <godot_cpp/classes/resource_loader.hpp>.
line->set("curve", ResourceLoader::get_singleton()->load("res://volume_curve.tres"));
```

### 12. Write something on a chart

`chart_to_local()` gives the place of a value. Add a `Control` with this script as a child of the chart, with the layout preset Full Rect, and draw there:

**GDScript**
```gdscript
# boss_mark.gd
extends Control

@onready var chart: Chart = get_parent()

func _draw() -> void:
	var place := chart.chart_to_local(42, chart.series[0].sample(42))
	draw_circle(place, 6, Color.RED)  # the boss died after 42 seconds
```

**C#**
```csharp
// BossMark.cs
using Godot;

public partial class BossMark : Control
{
    public override void _Draw()
    {
        var chart = GetParent<Chart>();
        Vector2 place = chart.ChartToLocal(x: 42, value: chart.Series[0].Sample(x: 42));
        DrawCircle(position: place, radius: 6, color: Colors.Red);  // the boss died after 42 seconds
    }
}
```

**C++ (GDExtension)**
```cpp
// Class BossMark : public Control
void BossMark::_draw() {
	Node *chart = get_parent();
	TypedArray<Resource> series = chart->get("series");
	Ref<Resource> damage = series[0];
	Vector2 place = chart->call("chart_to_local", 42, damage->call("sample", 42));
	draw_circle(place, 6, Color("red")); // The boss died after 42 seconds.
}
```

For a number on every bar, ask the `BarChart` for the place of each one:

**GDScript**
```gdscript
# bar_numbers.gd
extends Control

@onready var chart: BarChart = get_parent()

func _draw() -> void:
	for series in chart.series:
		for i in series.get_point_count():
			if not is_finite(series.values[i]):
				continue  # a gap has no bar
			var place := chart.get_bar_rect(series, i).get_center()
			draw_string(ThemeDB.fallback_font, place, str(series.values[i]))
```

**C#**
```csharp
// BarNumbers.cs
using Godot;

public partial class BarNumbers : Control
{
    public override void _Draw()
    {
        var chart = GetParent<BarChart>();
        foreach (ChartSeries series in chart.Series)
        {
            for (int i = 0; i < series.GetPointCount(); i++)
            {
                if (!double.IsFinite(d: series.Values[i]))
                    continue;  // a gap has no bar
                Vector2 place = chart.GetBarRect(series: series, index: i).GetCenter();
                DrawString(font: ThemeDB.FallbackFont, pos: place, text: series.Values[i].ToString());
            }
        }
    }
}
```

**C++ (GDExtension)**
```cpp
// Class BarNumbers : public Control. Also needs <godot_cpp/classes/font.hpp> and <godot_cpp/classes/theme_db.hpp>.
void BarNumbers::_draw() {
	Node *chart = get_parent();
	TypedArray<Resource> all_series = chart->get("series");
	for (int s = 0; s < all_series.size(); s++) {
		Ref<Resource> series = all_series[s];
		PackedFloat64Array values = series->get("values");
		for (int i = 0; i < values.size(); i++) {
			if (!Math::is_finite(values[i])) {
				continue; // A gap has no bar.
			}
			Rect2 bar = chart->call("get_bar_rect", series, i);
			draw_string(ThemeDB::get_singleton()->get_fallback_font(), bar.get_center(), String::num(values[i]));
		}
	}
}
```

If the data changes, call `queue_redraw()` on this control too. Set its `mouse_filter` to Ignore, so the chart still shows its tooltip.

### 13. Show small charts in a list

Turn off the grid and the labels of both axes. Then the data has all the room:

**GDScript**
```gdscript
for axis: ChartAxis in [chart.x_axis, chart.y_axis]:
	axis.grid_visible = false
	axis.labels_visible = false
```

**C#**
```csharp
foreach (ChartAxis axis in new[] { _chart.XAxis, _chart.YAxis })
{
    axis.GridVisible = false;
    axis.LabelsVisible = false;
}
```

**C++ (GDExtension)**
```cpp
for (const char *name : { "x_axis", "y_axis" }) {
	Ref<Resource> axis = chart->get(name);
	axis->set("grid_visible", false);
	axis->set("labels_visible", false);
}
```

### 14. Let the player change points

Use a `LineChartEdit` instead of the `LineChart`. Here, the player sets how many enemies come in each wave. Bars cannot be changed by a player.

![Sketch of editing: start, selected, moving, adding, keyboard and read-only](images/Charts/line-chart-edit.png)

**GDScript**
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

**C#**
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

**C++ (GDExtension)**
```cpp
// Class WaveEditor : public PanelContainer. Members: Control *chart = nullptr; Ref<Resource> enemies;
void WaveEditor::_ready() {
	chart = get_node<Control>("%WaveChart");
	enemies = ClassDBSingleton::get_singleton()->instantiate("ChartSeries");
	enemies->set("values", PackedFloat64Array({ 5, 8, 12, 9, 18, 22, 14, 30 }));
	enemies->set("x_values", PackedFloat64Array({ 1 }));
	chart->call("add_series", enemies);
	chart->set("x_snap", 1);
	chart->set("value_snap", 1);
	Ref<Resource> y_axis = chart->get("y_axis");
	y_axis->set("auto_min", false);
	y_axis->set("auto_max", false);
	y_axis->set("max_value", 40);
}

int WaveEditor::get_enemy_count(int wave) const {
	return int(Math::round(double(enemies->call("sample", wave))));
}
```

- A fixed range is easier here: the player sees how far a point can go.
- If every wave always has exactly one value, set `values_only = true`. The player then moves points only up and down.

### 15. Add undo

Keep the lists before a change and give both versions to `UndoRedo`:

**GDScript**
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

**C#**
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

**C++ (GDExtension)**
```cpp
// Also needs <godot_cpp/classes/undo_redo.hpp>.
// Members: UndoRedo *undo = memnew(UndoRedo); PackedFloat64Array old_values; PackedFloat64Array old_x;
void WaveEditor::on_edit_started() {
	old_values = enemies->get("values");
	old_x = enemies->get("x_values");
}

void WaveEditor::on_edit_ended(bool changed) {
	if (!changed) {
		return;
	}
	undo->create_action("Change waves");
	undo->add_do_property(enemies.ptr(), "values", enemies->get("values"));
	undo->add_do_property(enemies.ptr(), "x_values", enemies->get("x_values"));
	undo->add_undo_property(enemies.ptr(), "values", old_values);
	undo->add_undo_property(enemies.ptr(), "x_values", old_x);
	undo->commit_action();
}

WaveEditor::~WaveEditor() {
	memdelete(undo);
}
```

Connect both signals to these functions, in C++ in `_ready()` with `chart->connect("edit_started", callable_mp(this, &WaveEditor::on_edit_started))`. `changed` is `false` if the player put the point back with Escape. `undo.undo()` sets the old lists. The signals stay silent then, so nothing runs in a circle.

### 16. Make it fit for touch and gamepad

Give the player two buttons, because a finger has no right click and a gamepad no double click. Make the area around a point larger:

![Sketch on a phone: buttons Add and Remove, and the area around a point](images/Charts/line-chart-touch.png)

**GDScript**
```gdscript
chart.add_theme_constant_override("grab_size", 44)
%Add.pressed.connect(chart.add_point_after_selected)
%Remove.pressed.connect(chart.remove_selected_point)
chart.point_selected.connect(func(index: int) -> void:
	%Add.disabled = index == LineChartEdit.NO_POINT
	%Remove.disabled = index == LineChartEdit.NO_POINT)
```

**C#**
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

**C++ (GDExtension)**
```cpp
// Also needs <godot_cpp/classes/button.hpp>.
void WaveEditor::on_point_selected(int index) {
	get_node<Button>("%Add")->set_disabled(index == -1); // NO_POINT
	get_node<Button>("%Remove")->set_disabled(index == -1);
}

void WaveEditor::connect_buttons() {
	chart->add_theme_constant_override("grab_size", 44);
	get_node<Button>("%Add")->connect("pressed", Callable(chart, "add_point_after_selected"));
	get_node<Button>("%Remove")->connect("pressed", Callable(chart, "remove_selected_point"));
	chart->connect("point_selected", callable_mp(this, &WaveEditor::on_point_selected));
}
```

### 17. Save the points

A series is a resource. Save it as a file, or save only the lists:

**GDScript**
```gdscript
ResourceSaver.save(enemies, "user://waves.tres")
enemies.values = load("user://waves.tres").values
```

**C#**
```csharp
ResourceSaver.Save(resource: _enemies, path: "user://waves.tres");
_enemies.Values = GD.Load<ChartSeries>(path: "user://waves.tres").Values;
```

**C++ (GDExtension)**
```cpp
// Also needs <godot_cpp/classes/resource_loader.hpp> and <godot_cpp/classes/resource_saver.hpp>.
ResourceSaver::get_singleton()->save(enemies, "user://waves.tres");
Ref<Resource> saved = ResourceLoader::get_singleton()->load("user://waves.tres");
enemies->set("values", saved->get("values"));
```

### When something goes wrong

| What you see | Why | What to do |
|---|---|---|
| `chart.series.append(line)` or `line.values.append(5)` does nothing | Godot gives your script a copy of the list | `chart.add_series(line)`, `line.add_value(5)` |
| Only the grid, without numbers | The chart has no points | Check that the series is in this chart and has values |
| A line ends and goes on later, or a bar is missing | A value is `NAN` or `INF`, for example after a division by 0 | Correct the value, or keep the gap |
| A part of the line or bar is missing | The range is fixed and the value is outside | Raise `max_value`, or set `auto_max` to `true` |
| The bars are very thin | Two places are very close, for example 59.98 and 60 | Round x, so both series use the same places |
| The scene dock warns about `min_value` | The lower end is not below the upper end | Correct the two numbers |
| The scene dock warns about a `Curve` in a `BarChart` | Bars show only points | Use a `LineChart`, or type values |
| The player cannot change anything | `edited_series` points to nothing, or that line shows a `Curve` | Correct the number, or use points |
| The legend is empty | No `chart` is set, or the series have no `title` | Set both |
| "Class "Chart" hides a native class" | A script of yours or of an add-on has the name `Chart` | Give that script another `class_name` |

### C++ (GDExtension)

The C++ examples above reach the charts with `call()`, `set()`, `get()` and `connect()`. godot-cpp knows `LineChart`, `BarChart` and the other classes by name only if you regenerate `extension_api.json` with this engine. Until then, a chart is a `Control` and a series is a `Resource`. Register your own classes in your extension as usual.

<!-- chapter 3: embed of the C++ example -->

## Example

<!-- chapter 3: link to the match result, the trade and the wave editor in the test project -->

## Further

- Works the same on Windows, Linux, macOS, Android, iOS and the web. Touch has no tooltip: show a value in your own label there.
- Colors come from the theme. With the color tokens of [#938](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/938), they follow light, dark and high contrast. Both are planned.
- Not part of it: pies, horizontal bars, areas, zoom and a second value axis.
- Issue: [#937](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/937)

## Measurements

<!-- chapter 3: measurements -->
