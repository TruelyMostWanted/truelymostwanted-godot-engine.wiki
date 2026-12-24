# LineChartEdit

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURES:** [#937](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/937)

**Inherits:** [LineChart](Class-LineChart)

A line chart in which the player adds, moves and deletes points.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Signals](#signals)<br>
&emsp;5.1\. [edit_ended(changed: `bool`)](#edit_endedchanged-bool)<br>
&emsp;5.2\. [edit_started()](#edit_started)<br>
&emsp;5.3\. [point_selected(index: `int`)](#point_selectedindex-int)<br>
&emsp;5.4\. [points_edited()](#points_edited)<br>
6\. [Constants](#constants)<br>
7\. [Theme Properties](#theme-properties)<br>
8\. [Property Descriptions](#property-descriptions)<br>
&emsp;8.1\. [editable](#editable)<br>
&emsp;8.2\. [edited_series](#edited_series)<br>
&emsp;8.3\. [value_snap](#value_snap)<br>
&emsp;8.4\. [values_only](#values_only)<br>
&emsp;8.5\. [x_snap](#x_snap)<br>
9\. [Method Descriptions](#method-descriptions)<br>
&emsp;9.1\. [add_point_after_selected](#add_point_after_selected)<br>
&emsp;9.2\. [get_selected_point](#get_selected_point)<br>
&emsp;9.3\. [remove_selected_point](#remove_selected_point)<br>
&emsp;9.4\. [select_point](#select_point)<br>
10\. [Decisions](#decisions)<br>
11\. [Example](#example)<br>
12\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** lets the player change the points of one series, and tells the game.
- **Does not:** draw the chart (that is [LineChart](Class-LineChart)), store the points ([ChartSeries](Class-ChartSeries)), change a [Curve](https://docs.godotengine.org/en/stable/classes/class_curve.html), or keep an undo history ([UndoRedo](https://docs.godotengine.org/en/stable/classes/class_undoredo.html)).
- **Used by:** game menus, level editors in a game.
- **Data model:** [#1298](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1298), model `LineChartEdit`

## Description

Use `LineChartEdit` where a player shapes data, such as the number of enemies per wave. It has everything of [LineChart](Class-LineChart), also the corner in which the axes start. The sketches are in the mockup [#1297](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1297).

- **Mouse:** a click chooses a point, dragging moves it, a double click on a free place adds one, a right click deletes one. A single click on a free place only ends the selection.
- **Touch:** tap, drag and double tap do the same. Swiping beside a point scrolls the page. For deleting, give the player a button that calls [remove_selected_point](#remove_selected_point).
- **Keyboard:** left and right choose the next point on that side. Enter picks it up, arrows move it where they point, Enter lets go. This is the same from every corner: with a corner at the top, up makes the value smaller. Insert adds a point after it, Delete removes it. Up, down and Tab go to the next control.
- **Gamepad:** directions choose, A picks up and lets go, B puts back. A and B work only after your game has added them to the actions `ui_accept` and `ui_cancel` in its input map, because Godot gives these two no gamepad button. Add and delete are buttons of your game.
- **Taking back:** Escape during a move puts the point back.
- **Steps of the arrow keys:** [x_snap](#x_snap) and [value_snap](#value_snap). Without them, a fiftieth of the range.
- **Limits of a move:** a point stops at its neighbours and at the edge of the range. During a move the range stands still, after it an automatic range adapts. For a player, a fixed range is easier.
- **Adding:** stops when `max_point_count` of the series is reached. No old point leaves here.
- **Markers:** every point of the edited series has one, also if the series has none.
- **Script changes** are silent. If a script changes the points during a move, the move ends and the new points stay.

Like every control in the scene tree, use it only on the main thread. From another thread, use `call_deferred()`. It works the same on all platforms and on the web.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `bool` | [editable](#editable) = `true` |
| 0.4.0 | `int` | [edited_series](#edited_series) = `0` |
| 0.4.0 | `float` | [value_snap](#value_snap) = `0.0` |
| 0.4.0 | `bool` | [values_only](#values_only) = `false` |
| 0.4.0 | `float` | [x_snap](#x_snap) = `0.0` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `void` | [add_point_after_selected](#add_point_after_selected)() |
| 0.4.0 | `int` | [get_selected_point](#get_selected_point)() const |
| 0.4.0 | `void` | [remove_selected_point](#remove_selected_point)() |
| 0.4.0 | `void` | [select_point](#select_point)(index: `int`) |

## Signals

### edit_ended(changed: `bool`)

Emitted after the player has let go, added, deleted or put a point back. Then save, if `changed` is `true`. It is `false` if all points are where they were before. Always comes after an `edit_started`.

### edit_started()

Emitted just before the player changes the points for the first time. The series still has its old points, so you can keep them for an undo. A click that only selects does not emit it.

### point_selected(index: `int`)

Emitted when the player selects a point, or ends the selection: then `index` is `NO_POINT`. Use it to switch your buttons on and off.

### points_edited()

Emitted each time the player changes the points, also many times during a move. Not emitted when a script changes them.

## Constants

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.4.0 | `NO_POINT` | -1 | No point is selected. |

## Theme Properties

| Version | Type | Name | Description |
|---|---|---|---|
| 0.4.0 | `Color` | selected_color = as token `accent_border` | Frame of the selected point, and the point while it moves. Token of [#938](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/938): `accent_border`. |
| 0.4.0 | `int` | grab_size = `32` | Size in pixels of the area around a point that takes a click or a tap. Use 44 for touch. Below 8 counts as 8. |
| 0.4.0 | `StyleBox` | focus = as in `Button` | Frame around the control while keys or a gamepad use it. Token of its `border_color`: `focus`. |

## Property Descriptions

### editable
`bool` **editable** = `true`
- `void set_editable(value: bool)`
- `bool is_editable()`

If `false`, the player can only look. The line is paler and the control takes no focus. A script can still change the points. No input is invalid.

### edited_series
`int` **edited_series** = `0`
- `void set_edited_series(value: int)`
- `int get_edited_series()`

Which series the player changes, as its place in `series`, starting at 0. The others are only shown. On invalid input: a negative number gives an error in the console and changes nothing. If the place is empty or the series shows a [Curve](https://docs.godotengine.org/en/stable/classes/class_curve.html), nothing can be edited and the scene dock shows a warning.

### value_snap
`float` **value_snap** = `0.0`
- `void set_value_snap(value: float)`
- `float get_value_snap()`

Step of the values while the player moves or adds a point: with `1`, only whole numbers. `0` means no steps. On invalid input: a negative number, `NAN` or `INF` gives an error in the console and changes nothing.

### values_only
`bool` **values_only** = `false`
- `void set_values_only(value: bool)`
- `bool is_values_only()`

If `true`, the player moves points only up and down. No adding, no deleting, no moving sideways. Good for one value per day or wave. No input is invalid.

### x_snap
`float` **x_snap** = `0.0`
- `void set_x_snap(value: float)`
- `float get_x_snap()`

Step of x while the player moves or adds a point. `0` means no steps. If the next step is behind a neighbour, the point stops at the neighbour. On invalid input: as for [value_snap](#value_snap).

## Method Descriptions

### add_point_after_selected
`void` **add_point_after_selected**()

Adds a point on the line, halfway to the next one, and selects it. After the last point, it is halfway to the end of the x axis, or halfway back if there is no room. For a button in your game: it counts as a change by the player and emits the signals. On invalid input: if no point is selected, or the player may not add one, nothing happens, without an error.

### get_selected_point
`int` **get_selected_point**() const

Returns the place of the selected point in its series, or `NO_POINT`. Takes no input, so nothing can be invalid.

### remove_selected_point
`void` **remove_selected_point**()

Deletes the selected point. Counts as a change by the player and emits the signals. On invalid input: if no point is selected, or the player may not delete, nothing happens, without an error.

### select_point
`void` **select_point**(index: `int`)

Selects a point of the edited series. `NO_POINT` ends the selection. Emits no signal. On invalid input: a place that does not exist gives an error in the console and changes nothing.

## Decisions

| Question | Decision | Example |
|---|---|---|
| Why an own control? | A chart that only shows has no focus, no signals and no settings for editing. (decided by the agent, 2026-12-20) | `LineChart` for the result, `LineChartEdit` for the level editor. |
| Why three signals for a change? | Undo needs the moment before, a preview every step, saving the end. (decided by the agent, 2026-12-20) | `edit_started`: keep `values`. `edit_ended(true)`: save. |
| Do the two methods for buttons emit signals? | Yes. The player has pressed the button, and one function handles every change. (decided by the agent, 2026-12-20) | `add_button.pressed.connect(chart.add_point_after_selected)` |
| Why do arrow keys not follow the value? | A player looks at the screen, not at the axis. (decided by the agent, 2026-12-20) | Corner at the top: the up key moves the point up, 8 becomes 7. |
| Can a point pass its neighbour? | No. Its place in the list stays the same during a move. (decided by the agent, 2026-12-20) | Wave 5 never becomes wave 6. |

## Example
**GDScript**

```gdscript
@onready var chart: LineChartEdit = $WaveChart

func _ready() -> void:
	var enemies := ChartSeries.new()
	enemies.values = [5, 8, 12, 9]
	chart.add_series(enemies)
	chart.value_snap = 1
	chart.edit_ended.connect(_on_chart_edit_ended)

func _on_chart_edit_ended(changed: bool) -> void:
	if changed:
		print(chart.series[0].values)  # [5.0, 8.0, 14.0, 9.0]
```

**C#**

```csharp
private LineChartEdit _chart;

public override void _Ready()
{
    _chart = GetNode<LineChartEdit>(path: "WaveChart");
    var enemies = new ChartSeries();
    enemies.Values = new double[] { 5, 8, 12, 9 };
    _chart.AddSeries(series: enemies);
    _chart.ValueSnap = 1;
    _chart.EditEnded += OnChartEditEnded;
}

private void OnChartEditEnded(bool changed)
{
    if (changed)
        GD.Print(string.Join(separator: ", ", values: _chart.Series[0].Values));  // 5, 8, 14, 9
}
```

## Guides

- [Charts](Charts)

