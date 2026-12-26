# Free Paths in 2D

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#933](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/933)

Draw roads into a 2D scene and let units find the way on them, without tiles. This page builds a village with a guard, a bridge and a ford. Every name is explained in [[Class-PathGraph2D]] and [[Class-WaypointGraph2D]].

<!-- toc -->
**Contents**

1\. [When to use it](#when-to-use-it)<br>
2\. [Where you see it](#where-you-see-it)<br>
3\. [Data model and files](#data-model-and-files)<br>
4\. [Use it](#use-it)<br>
&emsp;4.1\. [1. Draw the roads](#1-draw-the-roads)<br>
&emsp;4.2\. [2. One-way, slow and closed](#2-one-way-slow-and-closed)<br>
&emsp;4.3\. [3. Try a way](#3-try-a-way)<br>
&emsp;4.4\. [4. Let the guard walk](#4-let-the-guard-walk)<br>
&emsp;4.5\. [5. Close the bridge](#5-close-the-bridge)<br>
&emsp;4.6\. [6. If there is no way](#6-if-there-is-no-way)<br>
&emsp;4.7\. [7. Walk from level to level](#7-walk-from-level-to-level)<br>
&emsp;4.8\. [8. Build a graph by script](#8-build-a-graph-by-script)<br>
&emsp;4.9\. [When something goes wrong](#when-something-goes-wrong)<br>
&emsp;4.10\. [C++ (GDExtension)](#c-gdextension)<br>
5\. [Example](#example)<br>
6\. [Further](#further)<br>
7\. [Measurements](#measurements)
<!-- /toc -->

## When to use it

| You want | Take |
|---|---|
| Roads, patrols or a world map with crossroads | `PathGraph2D` |
| One line from start to end, such as a train track | `Path2D` |
| Ways on painted tiles | [[Tile-Map-Pathfinding]] |
| Units that walk freely on areas | `NavigationRegion2D` |

## Where you see it

Select a `PathGraph2D`, and the 2D view shows its toolbar and the graph. Green is open, deeper green is slow, red with a cross is closed. An arrow marks a one-way road.

![Sketch of the 2D view: a village with roads, the toolbar and a selected point](images/Free-Paths-In-2D/editor-2d-view.png)

<!-- chapter 3: screenshot images/Free-Paths-In-2D/village.png -->

## Data model and files

- `village_roads.tres` is a `WaypointGraph2D`: the points and their connections.
- The scene holds a node that uses it:
  - `Village` (Node2D)
    - `Roads` (PathGraph2D)
    - `Guard` (Node2D)
    - `Shop` (Marker2D)

| Point | Place | Connected with |
|---|---|---|
| 1 | Gate | 2 |
| 2 | Crossroads | 1, 3, 4, 6 |
| 3 | Cliff | 2, and 5 one-way: jump down |
| 4 | Bridge | 2, 5 |
| 5 | Shop | 4, 6 |
| 6 | Ford, weight 3 | 2, 5 |

## Use it

### 1. Draw the roads

1. Add a `PathGraph2D` to the scene and name it `Roads`.
2. Click "Create Graph" in the toolbar.
3. Choose "Add Points" and click along the road: gate, crossroads, then the cliff. Each new point is connected to the one before.
4. Press Esc, or click the last point again, to end this road. Click the crossroads, then go on with the bridge and the shop.
5. Press Esc, click the crossroads, then the ford and the shop. A click on an existing point connects it.

A click on a connection puts a new point into it. That is how a crossroads comes later.

![Sketch of the steps: empty node, adding a point, splitting a connection, one-way, closed and slow point](images/Free-Paths-In-2D/editor-steps.png)

Deleted the wrong point? Undo works for every step. To use the graph in other scenes, save it as `village_roads.tres` with the menu of "Graph" in the inspector.

### 2. One-way, slow and closed

- **One-way:** choose "Add Points", press Esc, and click the cliff and the shop. Then choose "Change Direction" and click the connection until the arrow points to the shop.
- **Slow:** choose "Select Points", click the ford and set "Weight" to 3 in the toolbar. The road there now counts as three times as long.
- **Closed:** tick "Disabled" for a point that is closed from the start.

### 3. Try a way

Choose "Preview Path" and click a start and an end. With Alt+click it works in every mode.

![Sketch of the preview: a way over the bridge, and the text for a place that cannot be reached](images/Free-Paths-In-2D/editor-preview.png)

### 4. Let the guard walk

`get_global_path()` takes two positions of the world and returns the positions in between:

**GDScript**
```gdscript
# guard.gd
extends Node2D

@export var speed := 120.0
@onready var roads: PathGraph2D = $"../Roads"
@onready var shop: Marker2D = $"../Shop"
var way: PackedVector2Array

func _ready() -> void:
	find_way()

func find_way() -> void:
	way = roads.get_global_path(global_position, shop.global_position)

func _process(delta: float) -> void:
	if way.is_empty():
		return
	global_position = global_position.move_toward(way[0], speed * delta)
	if global_position.is_equal_approx(way[0]):
		way.remove_at(0)
```

**C#**
```csharp
// Guard.cs
using System.Collections.Generic;
using Godot;

public partial class Guard : Node2D
{
    [Export] public float Speed { get; set; } = 120.0f;

    private PathGraph2D _roads;
    private Marker2D _shop;
    private Queue<Vector2> _way = new();

    public override void _Ready()
    {
        _roads = GetNode<PathGraph2D>(path: "../Roads");
        _shop = GetNode<Marker2D>(path: "../Shop");
        FindWay();
    }

    public void FindWay()
    {
        _way = new Queue<Vector2>(collection: _roads.GetGlobalPath(from: GlobalPosition, to: _shop.GlobalPosition));
    }

    public override void _Process(double delta)
    {
        if (_way.Count == 0)
        {
            return;
        }
        GlobalPosition = GlobalPosition.MoveToward(to: _way.Peek(), delta: Speed * (float)delta);
        if (GlobalPosition.IsEqualApprox(other: _way.Peek()))
        {
            _way.Dequeue();
        }
    }
}
```

The way starts at the nearest place of a road. A guard beside the road walks straight to it, so draw roads close to where units stand, and not only behind walls.

### 5. Close the bridge

Point 4 is the bridge, the number stands next to it in the 2D view. Ask for the way again after closing it:

**GDScript**
```gdscript
func _on_bridge_broken() -> void:
	roads.set_point_disabled(4)
	find_way()

func _on_bridge_repaired() -> void:
	roads.set_point_disabled(4, false)
	find_way()
```

**C#**
```csharp
private void OnBridgeBroken()
{
    _roads.SetPointDisabled(id: 4);
    FindWay();
}

private void OnBridgeRepaired()
{
    _roads.SetPointDisabled(id: 4, disabled: false);
    FindWay();
}
```

The guard now takes the cliff. On his way back he cannot jump up, so he takes the ford. After a restart of the level the bridge is open again, because the file never changes.

To watch it, turn on "Visible Paths" in the Debug menu and run the game:

![Sketch of the running game: the bridge is closed and the guard takes the cliff](images/Free-Paths-In-2D/game-visible-paths.png)

### 6. If there is no way

The result is empty. To let the guard walk as far as he can, pass `true` as the third value:

**GDScript**
```gdscript
way = roads.get_global_path(global_position, shop.global_position, true)
```

**C#**
```csharp
Vector2[] way = _roads.GetGlobalPath(from: GlobalPosition, to: _shop.GlobalPosition, allowPartialPath: true);
```

### 7. Walk from level to level

On a world map, every level is a point. The neighbors are the levels that the player can go to next:

**GDScript**
```gdscript
var levels := {1: "res://levels/gate.tscn", 5: "res://levels/shop.tscn"}

func get_next_levels(current: int) -> Array[int]:
	var next: Array[int] = []
	for id in roads.graph.get_point_connections(current):
		if not roads.is_point_disabled(id):
			next.append(id)
	return next
```

**C#**
```csharp
private List<long> GetNextLevels(long current)
{
    var next = new List<long>();
    foreach (long id in _roads.Graph.GetPointConnections(id: current))
    {
        if (!_roads.IsPointDisabled(id: id))
        {
            next.Add(item: id);
        }
    }
    return next;
}
```

### 8. Build a graph by script

For roads from your own data, for example a generated map:

**GDScript**
```gdscript
func build_road(positions: PackedVector2Array) -> void:
	var graph := WaypointGraph2D.new()
	var last := -1
	for point in positions:
		var id := graph.add_point(point)
		if last != -1:
			graph.connect_points(last, id)
		last = id
	roads.graph = graph
```

**C#**
```csharp
private void BuildRoad(Vector2[] positions)
{
    var graph = new WaypointGraph2D();
    long last = -1;
    foreach (Vector2 point in positions)
    {
        long id = graph.AddPoint(position: point);
        if (last != -1)
        {
            graph.ConnectPoints(id: last, toId: id);
        }
        last = id;
    }
    _roads.Graph = graph;
}
```

### When something goes wrong

| You see | Reason | Do this |
|---|---|---|
| Yellow sign at the node | No graph, or no points | Click "Create Graph" and draw |
| Error "has no point 9" | The number is wrong or the point was deleted | Look at the number in the 2D view |
| The guard ignores the closed bridge | The way is older than the closing | Ask for the way again |
| The guard goes through a wall | He stands beside the road | Draw a road to his place |
| The way is empty | Closed point, missing connection or wrong one-way arrow | Try it with "Preview Path" |

![Sketch of the inspector, the warnings in the Scene dock and the errors](images/Free-Paths-In-2D/inspector-and-warnings.png)

![Sketch of the script editor with completion, and of the errors in the debugger](images/Free-Paths-In-2D/script-and-errors.png)

### C++ (GDExtension)

godot-cpp knows `PathGraph2D` and `WaypointGraph2D` by name only if you regenerate `extension_api.json` with this engine. Without that, reach them with `call()`. Here steps 4 and 5:

```cpp
Node2D *roads = get_node<Node2D>("../Roads");
Node2D *shop = get_node<Node2D>("../Shop");
roads->call("set_point_disabled", 4);
PackedVector2Array way = roads->call("get_global_path", get_global_position(), shop->get_global_position());
```

## Example

In GDScript and C#: [`minimal-test-projects/free-paths-in-2d`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/free-paths-in-2d)

- `scenes/example_gd.tscn`, `example_cs.tscn`: the village, the guard runs through steps 4 to 8.
- `resources/village_roads.tres`: the roads of steps 1 to 3.

## Further

- **Platforms:** Windows, Linux, macOS, Android, iOS and web, without threads. "Visible Paths" does not work in release exports.
- **Limits:** straight connections, 2D only, about 10,000 points. A weight belongs to a point, not to a connection.
- **Files:** a graph is loaded like every resource. Your game can save its own graph to `user://` with `ResourceSaver`.
- **Issue:** [#933](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/933)

## Measurements

`get_global_path()` with 1,000 points and 1,935 connections:

| What | Expected | Measured |
|---|---|---|
| Any two places | at most 0.2 ms | 0.051 to 0.052 ms |
| From corner to corner | at most 0.2 ms | 0.083 to 0.092 ms |
| Closing one point | no rebuild | no rebuild |

Windows editor build, median of five runs, all weights 1. A weight near 0 makes the search slower, that was not measured.
