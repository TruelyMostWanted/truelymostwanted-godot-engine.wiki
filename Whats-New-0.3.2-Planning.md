# What's Next: 0.3.2 and 0.4.0 (Planning)

*Ideas, not promises. Small, self-contained changes go into 0.3.2; new data models, new node families and anything that touches many systems go into 0.4.0. Every idea gets its own issue before work starts; a new data model or API starts with a concept.*

Back to [Version 0.3.1](Whats-New-0.3.1).

<!-- toc -->
**Contents**

1\. [0.3.2: small and self-contained](#032-small-and-self-contained)<br>
&emsp;1.1\. [Editor: readable path graph exits and paths](#editor-readable-path-graph-exits-and-paths)<br>
&emsp;1.2\. [2D: `Trail2D`](#2d-trail2d)<br>
&emsp;1.3\. [GUI: locale picker for games](#gui-locale-picker-for-games)<br>
&emsp;1.4\. [Core: `ClockServer`](#core-clockserver)<br>
2\. [0.4.0: new data models and node families](#040-new-data-models-and-node-families)<br>
&emsp;2.1\. [Physics: bake static 2D colliders into chunks](#physics-bake-static-2d-colliders-into-chunks)<br>
&emsp;2.2\. [Data: shared tile cells and graphs as resources](#data-shared-tile-cells-and-graphs-as-resources)<br>
&emsp;2.3\. [Rendering: many sprites with Y-sort](#rendering-many-sprites-with-y-sort)<br>
&emsp;2.4\. [Core: date and time type](#core-date-and-time-type)<br>
&emsp;2.5\. [GUI: `DateTimePicker`](#gui-datetimepicker)<br>
&emsp;2.6\. [Core: event bus](#core-event-bus)<br>
3\. [Answers](#answers)
<!-- /toc -->

## 0.3.2: small and self-contained

### Editor: readable path graph exits and paths

The exit arrows and closed-exit bars of the path graph are 1-2 px thin, and orange closed exits are hard to tell from sand or dirt tiles. Thicker lines, a 1 px black outline, clear green for walkable and clear red for blocked, the same style in the TileMap and TileSet editors, and per-layer Inspector toggles (Debug: show path, show neighbors).

- Issue: [#785](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/785)
- Today: [Tile Map Path Graph Debug](Tile-Map-Path-Graph-Debug)

### 2D: `Trail2D`

Godot 4.8 brings `Trail3D` (on `LineBase3D`): a line that follows a moving node and fades out. `Trail2D` brings the same to 2D on top of `Line2D`: point count or lifetime, width and color curves over the trail length, local or global points.

### GUI: locale picker for games

The editor has a locale dialog with two lists (languages and countries), but it is editor-only. A runtime `LocalePicker` control and a `LocaleDialog` let a game offer the same choice, next to the [Locale option button](Locale-Option-Button) of 0.3.1.

### Core: `ClockServer`

One place for the clocks a game needs, next to the [TimerServer](Timers):

- Real time (wall clock, e.g. 23:59).
- Play time: total time played (dd:hh:mm:ss), pausable, saved with the game.
- Simulation time: an in-game date and time (24 h days, own speed, own calendar start).

Each clock has a name, a time scale and signals for new minutes, hours and days.

## 0.4.0: new data models and node families

### Physics: bake static 2D colliders into chunks

`TileMapLayer` merges the collision shapes of neighboring cells into chunks since [Godot 4.5](https://godotengine.org/article/dev-snapshot-godot-4-5-dev-1/#chunk-tilemap-physics). The same for free 2D nodes: a `CollisionChunk2D` area bakes the `CollisionPolygon2D`, `CollisionShape2D` and `Polygon2D` outlines of the static bodies inside it into one merged polygon collider (one body, fewer shapes), rebuilt on change in the editor.

### Data: shared tile cells and graphs as resources

Split data from the node that renders it:

- Painted tile cells in a resource that several `TileMapLayer` nodes share ([#786](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/786), concept [#787](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/787)).
- A free path graph: a node with points and edges edited in the 2D view, its data in a resource, built on `AStar2D`, with the same debug overlay as the [tile path graph](Tile-Map-Pathfinding).

### Rendering: many sprites with Y-sort

Thousands of units drawn like tiles: one node that draws many sprites from atlases at free positions (one canvas item, batched), with per-instance Y-sort that interleaves with `TileMapLayer` cells and other Y-sorted nodes. `MultiMeshInstance2D` batches but sorts only as a whole; this closes that gap.

### Core: date and time type

A `DateTime` class for GDScript, C# and C++ with `now()`, arithmetic, formatting and parsing, saved in resources. It is a class, not a new `Variant` type: a new `Variant` type changes every binding and file format of Godot. C# maps it to `System.DateTime`.

### GUI: `DateTimePicker`

A calendar and clock control (and a dialog), like `ColorPicker` and `ColorPickerButton`, for `DateTime` values, also usable in the Inspector.

### Core: event bus

Godot notifications (`_notification(what)`) are integer messages an object sends to itself or down the scene tree, not a broadcast. An event bus adds the broadcast: `emit(sender, event, payload)`, a signal `event_emitted(sender, event, payload)`, and filters by event name or sender, from GDScript, C# and C++.

## Answers

- **Shaders on Control nodes:** already possible. Every `Control` is a `CanvasItem`, so its `material` takes a `ShaderMaterial` with `shader_type canvas_item`.
- **Custom Inspector and docks from GDScript and C#:** already possible in an editor plugin (`@tool`): `EditorInspectorPlugin` for custom Inspector controls, `EditorPlugin` for docks and bottom panels. C++ is only needed inside the engine.
