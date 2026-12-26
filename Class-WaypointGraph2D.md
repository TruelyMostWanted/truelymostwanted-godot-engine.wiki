# WaypointGraph2D

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURES:** [#933](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/933)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html)

Points and the connections between them, as drawn for a [PathGraph2D](Class-PathGraph2D).

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Methods](#methods)<br>
4\. [Method Descriptions](#method-descriptions)<br>
&emsp;4.1\. [add_point](#add_point)<br>
&emsp;4.2\. [are_points_connected](#are_points_connected)<br>
&emsp;4.3\. [clear](#clear)<br>
&emsp;4.4\. [connect_points](#connect_points)<br>
&emsp;4.5\. [disconnect_points](#disconnect_points)<br>
&emsp;4.6\. [get_point_connections](#get_point_connections)<br>
&emsp;4.7\. [get_point_count](#get_point_count)<br>
&emsp;4.8\. [get_point_ids](#get_point_ids)<br>
&emsp;4.9\. [get_point_position](#get_point_position)<br>
&emsp;4.10\. [get_point_weight_scale](#get_point_weight_scale)<br>
&emsp;4.11\. [has_point](#has_point)<br>
&emsp;4.12\. [is_point_disabled](#is_point_disabled)<br>
&emsp;4.13\. [remove_point](#remove_point)<br>
&emsp;4.14\. [set_point_disabled](#set_point_disabled)<br>
&emsp;4.15\. [set_point_position](#set_point_position)<br>
&emsp;4.16\. [set_point_weight_scale](#set_point_weight_scale)<br>
5\. [Decisions](#decisions)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** holds points with position, weight and closed state, and their connections.
- **Does not:** find ways (that is [PathGraph2D](Class-PathGraph2D)), keep what a running game closes (also [PathGraph2D](Class-PathGraph2D)), or hold a graph without positions (that is `Graph`, [#960](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/960)).
- **Used by:** [PathGraph2D](Class-PathGraph2D) and the user's scripts.
- **Data model:** [#1232](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1232), `WaypointGraph2D`.

## Description

You draw it in the 2D view and rarely need its methods. Use them to build a graph from your own data, or to draw roads in the game.

- **Numbers:** every point gets a number from [add_point](#add_point). It stays the same when other points are deleted, and is never used twice. Undo in the editor brings a deleted point back with its old number. The 2D view shows it next to the point.
- **Positions** are relative to the node that uses the graph.
- **Shared:** a change here is seen by every node with this graph. To close a point in the running game, use [PathGraph2D.set_point_disabled](Class-PathGraph2D#set_point_disabled). For other changes in one level only, work with `duplicate()`.
- **Damaged file:** one error, and what is still valid loads.

Every change emits `changed`. Change it from the main thread only. It works the same on all platforms and on the web.

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `int` | [add_point](#add_point)(position: `Vector2`, weight_scale: `float` = `1.0`) |
| 0.4.0 | `bool` | [are_points_connected](#are_points_connected)(id: `int`, to_id: `int`, bidirectional: `bool` = `true`) const |
| 0.4.0 | `void` | [clear](#clear)() |
| 0.4.0 | `void` | [connect_points](#connect_points)(id: `int`, to_id: `int`, bidirectional: `bool` = `true`) |
| 0.4.0 | `void` | [disconnect_points](#disconnect_points)(id: `int`, to_id: `int`, bidirectional: `bool` = `true`) |
| 0.4.0 | `PackedInt64Array` | [get_point_connections](#get_point_connections)(id: `int`) const |
| 0.4.0 | `int` | [get_point_count](#get_point_count)() const |
| 0.4.0 | `PackedInt64Array` | [get_point_ids](#get_point_ids)() const |
| 0.4.0 | `Vector2` | [get_point_position](#get_point_position)(id: `int`) const |
| 0.4.0 | `float` | [get_point_weight_scale](#get_point_weight_scale)(id: `int`) const |
| 0.4.0 | `bool` | [has_point](#has_point)(id: `int`) const |
| 0.4.0 | `bool` | [is_point_disabled](#is_point_disabled)(id: `int`) const |
| 0.4.0 | `void` | [remove_point](#remove_point)(id: `int`) |
| 0.4.0 | `void` | [set_point_disabled](#set_point_disabled)(id: `int`, disabled: `bool` = `true`) |
| 0.4.0 | `void` | [set_point_position](#set_point_position)(id: `int`, position: `Vector2`) |
| 0.4.0 | `void` | [set_point_weight_scale](#set_point_weight_scale)(id: `int`, weight_scale: `float`) |

## Method Descriptions

### add_point
`int` **add_point**(position: `Vector2`, weight_scale: `float` = `1.0`)

Adds a point without connections and returns its number. On invalid input: a position or weight that is not a finite number, or a weight below 0, gives an error and returns -1. When all numbers up to 2147483647 are used, it gives an error and returns -1 too.

### are_points_connected
`bool` **are_points_connected**(id: `int`, to_id: `int`, bidirectional: `bool` = `true`) const

Returns `true` if the points are connected in any direction. With `bidirectional` off, only the direction from `id` to `to_id` counts. On invalid input: an unknown number gives an error and `false`.

### clear
`void` **clear**()

Removes all points and connections. New points still get new numbers. It has no invalid input, an empty graph stays empty.

### connect_points
`void` **connect_points**(id: `int`, to_id: `int`, bidirectional: `bool` = `true`)

Connects two points. With `bidirectional` off, the connection leads only from `id` to `to_id`. A second call for the other direction makes it two-way. On invalid input: an unknown number, or a point connected to itself, gives an error and changes nothing.

### disconnect_points
`void` **disconnect_points**(id: `int`, to_id: `int`, bidirectional: `bool` = `true`)

Removes the connection. With `bidirectional` off, only the direction from `id` to `to_id` goes, the other one stays. On invalid input: an unknown number gives an error. Two points without a connection stay as they are, without an error.

### get_point_connections
`PackedInt64Array` **get_point_connections**(id: `int`) const

The numbers of all points that can be reached from this one directly. Use it for the next level on a world map. On invalid input: an unknown number gives an error and an empty list.

### get_point_count
`int` **get_point_count**() const

The number of points. It has no invalid input, an empty graph gives 0.

### get_point_ids
`PackedInt64Array` **get_point_ids**() const

The numbers of all points, smallest first. It has no invalid input, an empty graph gives an empty list.

### get_point_position
`Vector2` **get_point_position**(id: `int`) const

The position, relative to the node. On invalid input: an unknown number gives an error and `Vector2(0, 0)`.

### get_point_weight_scale
`float` **get_point_weight_scale**(id: `int`) const

The weight of the point. On invalid input: an unknown number gives an error and 0.

### has_point
`bool` **has_point**(id: `int`) const

Returns `true` if the graph has a point with this number. On invalid input: `false`, without an error.

### is_point_disabled
`bool` **is_point_disabled**(id: `int`) const

Returns `true` if the point is drawn as closed. What a running game closed is in [PathGraph2D.is_point_disabled](Class-PathGraph2D#is_point_disabled). On invalid input: an unknown number gives an error and `false`.

### remove_point
`void` **remove_point**(id: `int`)

Removes the point and all its connections. The other points keep their numbers. On invalid input: an unknown number gives an error and changes nothing.

### set_point_disabled
`void` **set_point_disabled**(id: `int`, disabled: `bool` = `true`)

Closes or opens the point in the graph itself, for all nodes that use it. It is saved with the graph. On invalid input: an unknown number gives an error and changes nothing.

### set_point_position
`void` **set_point_position**(id: `int`, position: `Vector2`)

Moves the point. On invalid input: an unknown number, or a position that is not a finite number, gives an error and changes nothing.

### set_point_weight_scale
`void` **set_point_weight_scale**(id: `int`, weight_scale: `float`)

Sets how slow the way to this point is. 1.0 is normal, 3.0 counts as three times the length. On invalid input: an unknown number, a value below 0, or one that is not a finite number, gives an error and changes nothing.

[PathGraph2D.get_global_path](Class-PathGraph2D#get_global_path) finds the cheapest way with every weight. A weight near 0 makes the search slower.

## Decisions

| Question | Decision | Example |
|---|---|---|
| Why are the names those of `AStar2D`? | Who knows one knows the other. (decided by the agent, 2026-12-19) | `roads.connect_points(1, 2)` |
| Why does `add_point()` give out the number? | With `AStar2D` you count yourself, and a wrong number replaces a point. (decided by the agent, 2026-12-19) | `var gate := roads.add_point(Vector2(96, 320))` |
| Why no search here? | A search needs the closed points of the running game, and those belong to a node. (decided by the agent, 2026-12-19) | `$Roads.get_global_path(from, to)` |
| Why no weight per connection? | `AStar2D` has none. Put a point on the slow road. (decided by the agent, 2026-12-19) | `roads.add_point(Vector2(480, 480), 3.0)` |

## Example

**GDScript**
```gdscript
var roads := WaypointGraph2D.new()
var gate := roads.add_point(Vector2(96, 320))
var bridge := roads.add_point(Vector2(480, 320))
var ford := roads.add_point(Vector2(480, 480), 3.0)
roads.connect_points(gate, bridge)
roads.connect_points(gate, ford)
```

**C#**
```csharp
var roads = new WaypointGraph2D();
long gate = roads.AddPoint(position: new Vector2(x: 96, y: 320));
long bridge = roads.AddPoint(position: new Vector2(x: 480, y: 320));
long ford = roads.AddPoint(position: new Vector2(x: 480, y: 480), weightScale: 3.0f);
roads.ConnectPoints(id: gate, toId: bridge);
roads.ConnectPoints(id: gate, toId: ford);
```

## Guides

- [Free paths in 2D](Free-Paths-In-2D)
