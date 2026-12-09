# Planned: Version 0.4.0

![Banner of Truely 0.4.0](images/Whats-New/planned/banner-0.4.0.png)

*Ideas for 0.4.0: new data models, node families and changes that touch many systems. Each idea gets a concept before work starts; plans can change.*

After [Version 0.3.2](Planned-Version-0.3.2)

<!-- toc -->
**Contents**

1\. [Physics: bake static 2D colliders into chunks](#physics-bake-static-2d-colliders-into-chunks)<br>
2\. [Data: shared tile cells and graphs as resources](#data-shared-tile-cells-and-graphs-as-resources)<br>
3\. [Rendering: many sprites with Y-sort](#rendering-many-sprites-with-y-sort)<br>
4\. [Core: date and time type](#core-date-and-time-type)<br>
5\. [GUI: `DateTimePicker`](#gui-datetimepicker)<br>
6\. [Core: event bus](#core-event-bus)
<!-- /toc -->

## Physics: bake static 2D colliders into chunks

`TileMapLayer` merges the collision shapes of neighboring cells into chunks since [Godot 4.5](https://godotengine.org/article/dev-snapshot-godot-4-5-dev-1/#chunk-tilemap-physics). The same for free 2D nodes: a `CollisionChunk2D` area bakes the `CollisionPolygon2D`, `CollisionShape2D` and `Polygon2D` outlines of the static bodies inside it into one merged polygon collider (one body, fewer shapes), rebuilt on change in the editor.

## Data: shared tile cells and graphs as resources

Split data from the node that renders it:

- Painted tile cells in a resource that several `TileMapLayer` nodes share ([#786](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/786), concept [#787](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/787)).
- A free path graph: a node with points and edges edited in the 2D view, its data in a resource, built on `AStar2D`, with the same debug overlay as the [tile path graph](Tile-Map-Pathfinding).

## Rendering: many sprites with Y-sort

Thousands of units drawn like tiles: one node that draws many sprites from atlases at free positions (one canvas item, batched), with per-instance Y-sort that interleaves with `TileMapLayer` cells and other Y-sorted nodes. `MultiMeshInstance2D` batches but sorts only as a whole; this closes that gap.

## Core: date and time type

A `DateTime` class for GDScript, C# and C++ with `now()`, arithmetic, formatting and parsing, saved in resources. It is a class, not a new `Variant` type: a new `Variant` type changes every binding and file format of Godot. C# maps it to `System.DateTime`.

## GUI: `DateTimePicker`

A calendar and clock control (and a dialog), like `ColorPicker` and `ColorPickerButton`, for `DateTime` values, also usable in the Inspector.

## Core: event bus

Godot notifications (`_notification(what)`) are integer messages an object sends to itself or down the scene tree, not a broadcast. An event bus adds the broadcast: `emit(sender, event, payload)`, a signal `event_emitted(sender, event, payload)`, and filters by event name or sender, from GDScript, C# and C++.
