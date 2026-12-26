# PathGraph2D

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#933](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/933)

**Inherits:** [Node2D](https://docs.godotengine.org/en/stable/classes/class_node2d.html) < [CanvasItem](https://docs.godotengine.org/en/stable/classes/class_canvasitem.html) < [Node](https://docs.godotengine.org/en/stable/classes/class_node.html)

Roads and other free paths in a 2D scene, drawn by hand, with the shortest way between two positions.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [graph](#graph)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [get_astar](#get_astar)<br>
&emsp;6.2\. [get_global_path](#get_global_path)<br>
&emsp;6.3\. [is_point_disabled](#is_point_disabled)<br>
&emsp;6.4\. [set_point_disabled](#set_point_disabled)<br>
7\. [Decisions](#decisions)<br>
8\. [Example](#example)<br>
9\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** places a [WaypointGraph2D](Class-WaypointGraph2D) in the scene and finds ways on it.
- **Does not:** hold points and connections (that is [WaypointGraph2D](Class-WaypointGraph2D)), search on tiles (that is [TileMapPathGraph](Class-TileMapPathGraph)), follow one single line (that is [Path2D](https://docs.godotengine.org/en/stable/classes/class_path2d.html)) or walk on free areas (that is [NavigationRegion2D](https://docs.godotengine.org/en/stable/classes/class_navigationregion2d.html)).
- **Used by:** the user's scripts and the 2D view of the editor.
- **Data model:** [#1232](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1232), `PathGraph2D`.

## Description

Use a `PathGraph2D` for roads, patrols and world maps, where paths fork and meet again. Draw the graph in the 2D view, then ask for a way with [get_global_path](#get_global_path). It does not move anything, your script walks along the positions.

- **Positions:** `get_global_path()` takes and returns global positions. The node can be moved, rotated and scaled.
- **Start and end:** a way starts and ends at the nearest place of a road, also between two points. A unit beside the road walks straight to the first position.
- **Slow points:** the length of the way to a point is multiplied by its weight. The cheapest way wins.
- **Closed points:** no way leads through a disabled point. A connection to it can still be used from its open end, so a unit can walk off a broken bridge. With both ends disabled, a connection no longer counts.
- **While the game runs:** [set_point_disabled](#set_point_disabled) closes a bridge for this node only. The file stays as drawn.
- **See it:** the editor always shows the graph. In the running game, turn on "Visible Paths" in the Debug menu. Release exports do not show it.

Call it from the main thread only. It works the same on all platforms and on the web.


The Scene dock shows a warning at the node in these cases:

| Warning | Why |
|---|---|
| No `graph` | Every call gives an error. |
| A graph without points | Every way is empty. |

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `WaypointGraph2D` | [graph](#graph) = `null` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `AStar2D` | [get_astar](#get_astar)() const |
| 0.4.0 | `PackedVector2Array` | [get_global_path](#get_global_path)(from: `Vector2`, to: `Vector2`, allow_partial_path: `bool` = `false`) const |
| 0.4.0 | `bool` | [is_point_disabled](#is_point_disabled)(id: `int`) const |
| 0.4.0 | `void` | [set_point_disabled](#set_point_disabled)(id: `int`, disabled: `bool` = `true`) |

## Property Descriptions

### graph
`WaypointGraph2D` **graph**

The points and connections, relative to this node. Several nodes can use the same file. If the graph changes, the next call uses the new state.

Another graph forgets everything that `set_point_disabled()` did. On invalid input: `null` is allowed, then every method gives an error.

## Method Descriptions

### get_astar
`AStar2D` **get_astar**() const

The search of Godot behind this node, for calls that `PathGraph2D` does not have, such as `get_closest_point()` or `get_id_path()`. It has the same point numbers, and the points closed by `set_point_disabled()` are closed there too. Its positions are relative to the node.

Only read from it. A change of the graph builds it again, so ask for it each time. On invalid input: without a graph there is an error and `null`.

### get_global_path
`PackedVector2Array` **get_global_path**(from: `Vector2`, to: `Vector2`, allow_partial_path: `bool` = `false`) const

The cheapest way between two global positions, as global positions. The first is the nearest place of a road to `from`, the last the nearest one to `to`. In between are the points of the graph. Two equal positions in a row become one.

If there is no way, the result is empty, without an error. With `allow_partial_path` it leads to the reachable point that is nearest to `to`.

On invalid input: no graph, a position that is not a finite number, or a node scaled to 0 gives an error and an empty result. A graph without open points gives an empty result.

If `to` is on a road that cannot be reached, the result is empty, not a way to some other road.

### is_point_disabled
`bool` **is_point_disabled**(id: `int`) const

Returns `true` if the point is closed now, either as drawn or by `set_point_disabled()`. On invalid input: a number that is not in the graph gives an error and `false`.

### set_point_disabled
`void` **set_point_disabled**(id: `int`, disabled: `bool` = `true`)

Closes or opens a point for this node, until the node is freed. It is not saved, and other nodes with the same graph do not notice. Ways that were asked for before stay as they are, so ask again.

On invalid input: no graph, or a number that is not in the graph, gives an error and changes nothing.

## Decisions

| Question | Decision | Example |
|---|---|---|
| Why global positions? | Units know their global position. Nothing to convert, nothing to forget. (decided by the agent, 2026-12-19) | `roads.get_global_path(guard.global_position, shop.global_position)` |
| Why does a way not start at a point? | A unit between two points would walk back first. (decided by the agent, 2026-12-19) | `way[0]` |
| Why do roads to a closed point still count? | Otherwise `to` would jump to another road, and the unit would seem to have arrived. (decided by the agent, 2026-12-19) | `way.is_empty()` |
| Why is there a second closed state at the node? | A bridge closed in one level must be open after a restart. (decided by the agent, 2026-12-19) | `roads.set_point_disabled(4)` |
| Why is `AStar2D` visible? | All its other calls work without a copy here, as in `TileMapPathGraph`. (decided by the agent, 2026-12-19) | `roads.get_astar().get_id_path(1, 5)` |
| Why no node that walks? | Games move their units differently. It can come later. (decided by the agent, 2026-12-19) | `position.move_toward(way[0], 2.0)` |

## Example

**GDScript**
```gdscript
@onready var roads: PathGraph2D = $Roads

func find_way_to_shop() -> void:
	var way := roads.get_global_path($Guard.global_position, $Shop.global_position)
	if way.is_empty():
		print("The shop cannot be reached.")
```

**C#**
```csharp
private void FindWayToShop()
{
    var roads = GetNode<PathGraph2D>(path: "Roads");
    var guard = GetNode<Node2D>(path: "Guard");
    var shop = GetNode<Node2D>(path: "Shop");
    Vector2[] way = roads.GetGlobalPath(from: guard.GlobalPosition, to: shop.GlobalPosition);
    if (way.Length == 0)
    {
        GD.Print(what: "The shop cannot be reached.");
    }
}
```

## Guides

- [Free paths in 2D](Free-Paths-In-2D)
