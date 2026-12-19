# TileMapLayer

**Inherits:** [Node2D](https://docs.godotengine.org/en/stable/classes/class_node2d.html) < [CanvasItem](https://docs.godotengine.org/en/stable/classes/class_canvasitem.html) < [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Node for 2D tile-based maps.

> This page lists only what this engine adds to `TileMapLayer`. Everything else is described in the official [TileMapLayer](https://docs.godotengine.org/en/stable/classes/class_tilemaplayer.html) class reference.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Planned changes](#planned-changes)<br>
&emsp;2.1\. [shared_cells](#shared_cells)<br>
&emsp;2.2\. [copy_cells](#copy_cells)<br>
&emsp;2.3\. [Why not `cells` as the name?](#why-not-cells-as-the-name)<br>
&emsp;2.4\. [How do I make one layer unique in code?](#how-do-i-make-one-layer-unique-in-code)<br>
&emsp;2.5\. [A level inherits and painted its own cells earlier. Which cells win?](#a-level-inherits-and-painted-its-own-cells-earlier-which-cells-win)<br>
3\. [Planned changes](#planned-changes-1)<br>
&emsp;3.1\. [shared_cells](#shared_cells-1)<br>
&emsp;3.2\. [copy_cells](#copy_cells-1)<br>
&emsp;3.3\. [Why not `cells` as the name?](#why-not-cells-as-the-name-1)<br>
&emsp;3.4\. [How do I make one layer unique in code?](#how-do-i-make-one-layer-unique-in-code-1)<br>
&emsp;3.5\. [A level inherits and painted its own cells earlier. Which cells win?](#a-level-inherits-and-painted-its-own-cells-earlier-which-cells-win-1)<br>
4\. [Planned changes](#planned-changes-2)<br>
&emsp;4.1\. [shared_cells](#shared_cells-2)<br>
&emsp;4.2\. [copy_cells](#copy_cells-2)<br>
&emsp;4.3\. [Why not `cells` as the name?](#why-not-cells-as-the-name-2)<br>
&emsp;4.4\. [How do I make one layer unique in code?](#how-do-i-make-one-layer-unique-in-code-2)<br>
&emsp;4.5\. [A level inherits and painted its own cells earlier. Which cells win?](#a-level-inherits-and-painted-its-own-cells-earlier-which-cells-win-2)<br>
5\. [Tutorials](#tutorials)<br>
6\. [Methods](#methods)<br>
7\. [Properties](#properties)<br>
8\. [Property Descriptions](#property-descriptions)<br>
&emsp;8.1\. [debug_show_neighbors](#debug_show_neighbors)<br>
&emsp;8.2\. [debug_show_path](#debug_show_path)<br>
&emsp;8.3\. [disabled_physics_quadrants](#disabled_physics_quadrants)<br>
&emsp;8.4\. [disabled_rendering_quadrants](#disabled_rendering_quadrants)<br>
9\. [Method Descriptions](#method-descriptions)<br>
&emsp;9.1\. [convert_cell_coordinates](#convert_cell_coordinates)<br>
&emsp;9.2\. [get_physics_quadrant_at](#get_physics_quadrant_at)<br>
&emsp;9.3\. [get_physics_quadrant_rect](#get_physics_quadrant_rect)<br>
&emsp;9.4\. [get_rendering_quadrant_at](#get_rendering_quadrant_at)<br>
&emsp;9.5\. [get_rendering_quadrant_rect](#get_rendering_quadrant_rect)<br>
&emsp;9.6\. [is_physics_quadrant_enabled](#is_physics_quadrant_enabled)<br>
&emsp;9.7\. [is_rendering_quadrant_enabled](#is_rendering_quadrant_enabled)<br>
&emsp;9.8\. [set_physics_quadrant_enabled](#set_physics_quadrant_enabled)<br>
&emsp;9.9\. [set_physics_quadrants_enabled](#set_physics_quadrants_enabled)<br>
&emsp;9.10\. [set_rendering_quadrant_enabled](#set_rendering_quadrant_enabled)<br>
&emsp;9.11\. [set_rendering_quadrants_enabled](#set_rendering_quadrants_enabled)<br>
10\. [Measurements](#measurements)
<!-- /toc -->

## Description

This engine adds `convert_cell_coordinates()`, which keeps the look of a painted map after `TileSet.tile_layout` or the coordinate system of the TileSet (`swap_x_and_y_axis`, `flip_x`, `flip_y`) changed. See the guide [TileSet Coordinate Axes](TileSet-Coordinate-Axes).

It also lets you turn single rendering or physics quadrants off without touching the cells (`set_rendering_quadrant_enabled()`, `set_physics_quadrant_enabled()` and the lists `disabled_rendering_quadrants` and `disabled_physics_quadrants`). See the guide [Tile Map Quadrants](Tile-Map-Quadrants).

On a Y-sorted layer, `rendering_quadrant_size` splits the rows by x into pieces of that many cells, but only while at least one rendering quadrant is disabled. Without a disabled quadrant the rows are not split, as in Godot.

## Planned changes

> **Status:** 🟡 Planned · Contract: [#786](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/786) · Version: 0.4.0

Several layers can show the same cells. See the guide [Shared Tile Cells](Shared-Tile-Cells).

| Type | Name | Default |
|---|---|---|
| `TileMapCells` | [shared_cells](#shared_cells) | `null` |

| Return | Signature |
|---|---|
| `TileMapCells` | [copy_cells](#copy_cells)() const |

### shared_cells
`TileMapCells` **shared_cells** = `null`
- `void set_shared_cells(value: TileMapCells)`
- `TileMapCells get_shared_cells()`

The cells this layer shows together with other layers, see [TileMapCells](Class-TileMapCells). `null` means that the layer has its own cells, as before.

- While cells are shared, every change on this layer changes all layers with the same cells: `set_cell()`, `erase_cell()`, `clear()`, `set_pattern()`, the terrain methods, `fix_invalid_tiles()` and `tile_map_data`.
- Assigning cells replaces the own cells of the layer. To take them along, assign `copy_cells()`.
- Assigning `null` ends the sharing. The layer keeps the cells and exits it shows as its own.
- The scene file then holds `shared_cells` instead of `tile_map_data`.
- A scene that inherits and has its own `tile_map_data` from before keeps it, and this layer does not share. So before the layer is in the scene tree, assigning `tile_map_data` ends the sharing, with a warning in the console.
- `convert_cell_coordinates()` converts the shared cells and their exits. Call it on one of the layers only.
- `fix_invalid_tiles()` removes the cells that the TileSet of this layer does not have, also for layers with another TileSet.

On invalid input: a cell out of range or broken data changes nothing, with an error. A cell whose tile is not in the TileSet stays in the list and shows nothing.

**GDScript**
```gdscript
$Walls.shared_cells = $Walls.copy_cells()       # the painted cells move along
$WallShadow.shared_cells = $Walls.shared_cells  # same cells from now on
$Walls.erase_cell(Vector2i(7, 2))               # gone in both layers
$WallShadow.shared_cells = null                 # own cells again, nothing disappears
```

**C#**
```csharp
walls.SharedCells = walls.CopyCells();     // the painted cells move along
shadow.SharedCells = walls.SharedCells;    // same cells from now on
walls.EraseCell(new Vector2I(7, 2));       // gone in both layers
shadow.SharedCells = null;                 // own cells again, nothing disappears
```

### copy_cells
`TileMapCells` **copy_cells**() const

Returns a new [TileMapCells](Class-TileMapCells) with the cells and painted exits that this layer shows. It is not connected to any layer yet. Use it to start sharing and to make one layer unique. Takes no input, so nothing can be invalid. An empty layer gives empty cells, never `null`.

### Why not `cells` as the name?

Scripts that extend `TileMapLayer` often have their own `cells`. They would no longer load. `shared_cells` also says what it is for. (decided by the agent, 2026-12-19)

```gdscript
extends TileMapLayer
var cells: Array[Vector2i] = []  # still works
```

### How do I make one layer unique in code?

With the same call that starts the sharing. (decided by the agent, 2026-12-19)

```gdscript
$Walls.shared_cells = $Walls.copy_cells()
```

### A level inherits and painted its own cells earlier. Which cells win?

Its own. Nobody loses a map because the base level starts sharing. (decided by the agent, 2026-12-19)

```
[node name="Walls" parent="." index="1"]
tile_map_data = PackedByteArray("AAAAAAAAAAABAAAAAAA=")
```

## Planned changes

> **Status:** 🟡 Planned · Contract: [#1012](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1012) · Version: 0.4.0

Several layers can show the same cells. See the guide [Shared Tile Cells](Shared-Tile-Cells).

| Type | Name | Default |
|---|---|---|
| `TileMapCells` | [shared_cells](#shared_cells) | `null` |

| Return | Signature |
|---|---|
| `TileMapCells` | [copy_cells](#copy_cells)() const |

### shared_cells
`TileMapCells` **shared_cells** = `null`
- `void set_shared_cells(value: TileMapCells)`
- `TileMapCells get_shared_cells()`

The cells this layer shows together with other layers, see [TileMapCells](Class-TileMapCells). `null` means that the layer has its own cells, as before.

- While cells are shared, every change on this layer changes all layers with the same cells: `set_cell()`, `erase_cell()`, `clear()`, `set_pattern()`, the terrain methods, `fix_invalid_tiles()` and `tile_map_data`.
- Assigning cells replaces the own cells of the layer. To take them along, assign `copy_cells()`.
- Assigning `null` ends the sharing. The layer keeps the cells and exits it shows as its own.
- The scene file then holds `shared_cells` instead of `tile_map_data`.
- A scene that inherits and has its own `tile_map_data` from before keeps it, and this layer does not share. So before the layer is in the scene tree, assigning `tile_map_data` ends the sharing, with a warning in the console.
- `convert_cell_coordinates()` converts the shared cells and their exits. Call it on one of the layers only.
- `fix_invalid_tiles()` removes the cells that the TileSet of this layer does not have, also for layers with another TileSet.

On invalid input: a cell out of range or broken data changes nothing, with an error. A cell whose tile is not in the TileSet stays in the list and shows nothing.

**GDScript**
```gdscript
$Walls.shared_cells = $Walls.copy_cells()       # the painted cells move along
$WallShadow.shared_cells = $Walls.shared_cells  # same cells from now on
$Walls.erase_cell(Vector2i(7, 2))               # gone in both layers
$WallShadow.shared_cells = null                 # own cells again, nothing disappears
```

**C#**
```csharp
walls.SharedCells = walls.CopyCells();     // the painted cells move along
shadow.SharedCells = walls.SharedCells;    // same cells from now on
walls.EraseCell(new Vector2I(7, 2));       // gone in both layers
shadow.SharedCells = null;                 // own cells again, nothing disappears
```

### copy_cells
`TileMapCells` **copy_cells**() const

Returns a new [TileMapCells](Class-TileMapCells) with the cells and painted exits that this layer shows. It is not connected to any layer yet. Use it to start sharing and to make one layer unique. Takes no input, so nothing can be invalid. An empty layer gives empty cells, never `null`.

### Why not `cells` as the name?

Scripts that extend `TileMapLayer` often have their own `cells`. They would no longer load. `shared_cells` also says what it is for. (decided by the agent, 2026-12-19)

```gdscript
extends TileMapLayer
var cells: Array[Vector2i] = []  # still works
```

### How do I make one layer unique in code?

With the same call that starts the sharing. (decided by the agent, 2026-12-19)

```gdscript
$Walls.shared_cells = $Walls.copy_cells()
```

### A level inherits and painted its own cells earlier. Which cells win?

Its own. Nobody loses a map because the base level starts sharing. (decided by the agent, 2026-12-19)

```
[node name="Walls" parent="." index="1"]
tile_map_data = PackedByteArray("AAAAAAAAAAABAAAAAAA=")
```

## Planned changes

> **Status:** 🟡 Planned · Contract: [#1012](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1012) · Version: 0.4.0

Several layers can show the same cells. See the guide [Shared Tile Cells](Shared-Tile-Cells).

| Type | Name | Default |
|---|---|---|
| `TileMapCells` | [shared_cells](#shared_cells) | `null` |

| Return | Signature |
|---|---|
| `TileMapCells` | [copy_cells](#copy_cells)() const |

### shared_cells
`TileMapCells` **shared_cells** = `null`
- `void set_shared_cells(value: TileMapCells)`
- `TileMapCells get_shared_cells()`

The cells this layer shows together with other layers, see [TileMapCells](Class-TileMapCells). `null` means that the layer has its own cells, as before.

- While cells are shared, every change on this layer changes all layers with the same cells: `set_cell()`, `erase_cell()`, `clear()`, `set_pattern()`, the terrain methods, `fix_invalid_tiles()` and `tile_map_data`.
- Assigning cells replaces the own cells of the layer. To take them along, assign `copy_cells()`.
- Assigning `null` ends the sharing. The layer keeps the cells and exits it shows as its own.
- The scene file then holds `shared_cells` instead of `tile_map_data`.
- A scene that inherits and has its own `tile_map_data` from before keeps it, and this layer does not share. So before the layer is in the scene tree, assigning `tile_map_data` ends the sharing, with a warning in the console.
- `convert_cell_coordinates()` converts the shared cells and their exits. Call it on one of the layers only.
- `fix_invalid_tiles()` removes the cells that the TileSet of this layer does not have, also for layers with another TileSet.

On invalid input: a cell out of range or broken data changes nothing, with an error. A cell whose tile is not in the TileSet stays in the list and shows nothing.

**GDScript**
```gdscript
$Walls.shared_cells = $Walls.copy_cells()       # the painted cells move along
$WallShadow.shared_cells = $Walls.shared_cells  # same cells from now on
$Walls.erase_cell(Vector2i(7, 2))               # gone in both layers
$WallShadow.shared_cells = null                 # own cells again, nothing disappears
```

**C#**
```csharp
walls.SharedCells = walls.CopyCells();     // the painted cells move along
shadow.SharedCells = walls.SharedCells;    // same cells from now on
walls.EraseCell(new Vector2I(7, 2));       // gone in both layers
shadow.SharedCells = null;                 // own cells again, nothing disappears
```

### copy_cells
`TileMapCells` **copy_cells**() const

Returns a new [TileMapCells](Class-TileMapCells) with the cells and painted exits that this layer shows. It is not connected to any layer yet. Use it to start sharing and to make one layer unique. Takes no input, so nothing can be invalid. An empty layer gives empty cells, never `null`.

### Why not `cells` as the name?

Scripts that extend `TileMapLayer` often have their own `cells`. They would no longer load. `shared_cells` also says what it is for. (decided by the agent, 2026-12-19)

```gdscript
extends TileMapLayer
var cells: Array[Vector2i] = []  # still works
```

### How do I make one layer unique in code?

With the same call that starts the sharing. (decided by the agent, 2026-12-19)

```gdscript
$Walls.shared_cells = $Walls.copy_cells()
```

### A level inherits and painted its own cells earlier. Which cells win?

Its own. Nobody loses a map because the base level starts sharing. (decided by the agent, 2026-12-19)

```
[node name="Walls" parent="." index="1"]
tile_map_data = PackedByteArray("AAAAAAAAAAABAAAAAAA=")
```

## Tutorials

- [Guide: TileSet-Coordinate-Axes](TileSet-Coordinate-Axes)
- [Guide: Tile-Map-Quadrants](Tile-Map-Quadrants)

## Methods

| Return | Signature |
|---|---|
| `void` | [convert_cell_coordinates](#convert_cell_coordinates)(from_layout: `TileLayout`, from_swap_x_and_y_axis: `bool` = false, from_flip_x: `bool` = false, from_flip_y: `bool` = false) |
| `Vector2i` | [get_physics_quadrant_at](#get_physics_quadrant_at)(cell: `Vector2i`) const |
| `Rect2i` | [get_physics_quadrant_rect](#get_physics_quadrant_rect)(quadrant: `Vector2i`) const |
| `Vector2i` | [get_rendering_quadrant_at](#get_rendering_quadrant_at)(cell: `Vector2i`) const |
| `Rect2i` | [get_rendering_quadrant_rect](#get_rendering_quadrant_rect)(quadrant: `Vector2i`) const |
| `bool` | [is_physics_quadrant_enabled](#is_physics_quadrant_enabled)(quadrant: `Vector2i`) const |
| `bool` | [is_rendering_quadrant_enabled](#is_rendering_quadrant_enabled)(quadrant: `Vector2i`) const |
| `void` | [set_physics_quadrant_enabled](#set_physics_quadrant_enabled)(quadrant: `Vector2i`, enabled: `bool`) |
| `void` | [set_physics_quadrants_enabled](#set_physics_quadrants_enabled)(quadrants: `Rect2i`, enabled: `bool`) |
| `void` | [set_rendering_quadrant_enabled](#set_rendering_quadrant_enabled)(quadrant: `Vector2i`, enabled: `bool`) |
| `void` | [set_rendering_quadrants_enabled](#set_rendering_quadrants_enabled)(quadrants: `Rect2i`, enabled: `bool`) |

## Properties

| Type | Name | Default |
|---|---|---|
| `bool` | [debug_show_neighbors](#debug_show_neighbors) | `false` |
| `bool` | [debug_show_path](#debug_show_path) | `false` |
| `Array[Vector2i]` | [disabled_physics_quadrants](#disabled_physics_quadrants) | `[]` |
| `Array[Vector2i]` | [disabled_rendering_quadrants](#disabled_rendering_quadrants) | `[]` |

## Property Descriptions

### debug_show_neighbors
`bool` **debug_show_neighbors** = `false` (setter `set_debug_show_neighbors`, getter `is_debug_show_neighbors`)

If `true`, the TileMap editor draws the exits of each cell of this layer as arrows (open exits, green) and bars (closed exits, red) while the layer is edited, even when the Neighbors button of the path graph toolbar is off. Saved with the scene and only used in the editor. Inspector group **Debug**.

### debug_show_path
`bool` **debug_show_path** = `false` (setter `set_debug_show_path`, getter `is_debug_show_path`)

If `true`, the TileMap editor shades the cells of this layer as a [TileMapPathGraph](Class-TileMapPathGraph) while the layer is edited, even when the path graph button of the toolbar is off: blocked cells in red, walkable cells in light green that gets deeper with the cost. Without picked options in the toolbar, the custom data layers named `blocked` (`bool`) and `cost` (`float` or `int`) of the [TileSet](Class-TileSet) are used if it has them. Saved with the scene and only used in the editor. Inspector group **Debug**.

### disabled_physics_quadrants
`Array[Vector2i]` **disabled_physics_quadrants** = `[]` (setter `set_disabled_physics_quadrants`, getter `get_disabled_physics_quadrants`)

The physics quadrants that are turned off, as integer quadrant coordinates, sorted. Saved in the scene and editable in the Inspector (group **Quadrants**). Changing `physics_quadrant_size` clears the list. See `set_physics_quadrant_enabled()`.

**GDScript**
```gdscript
$Ground.disabled_physics_quadrants = [Vector2i(7, 7)] as Array[Vector2i]
```

**C#**
```csharp
Ground.DisabledPhysicsQuadrants = new Godot.Collections.Array<Vector2I> { new Vector2I(7, 7) };
```

**C++ (GDExtension)**
```cpp
TypedArray<Vector2i> list;
list.push_back(Vector2i(7, 7));
ground->set("disabled_physics_quadrants", list);
```

### disabled_rendering_quadrants
`Array[Vector2i]` **disabled_rendering_quadrants** = `[]` (setter `set_disabled_rendering_quadrants`, getter `get_disabled_rendering_quadrants`)

The rendering quadrants that are turned off, as integer quadrant coordinates, sorted. Saved in the scene and editable in the Inspector (group **Quadrants**). Changing `rendering_quadrant_size` clears the list. See `set_rendering_quadrant_enabled()`.

**GDScript**
```gdscript
$Ground.disabled_rendering_quadrants = [Vector2i(2, 1), Vector2i(-1, 5)] as Array[Vector2i]
```

**C#**
```csharp
Ground.DisabledRenderingQuadrants = new Godot.Collections.Array<Vector2I> { new Vector2I(2, 1), new Vector2I(-1, 5) };
```

**C++ (GDExtension)**
```cpp
TypedArray<Vector2i> list;
list.push_back(Vector2i(2, 1));
ground->set("disabled_rendering_quadrants", list);
```

## Method Descriptions

### convert_cell_coordinates
`void` **convert_cell_coordinates**(from_layout: `TileLayout`, from_swap_x_and_y_axis: `bool` = false, from_flip_x: `bool` = false, from_flip_y: `bool` = false)

Moves every cell so the map keeps its look after `TileSet.tile_layout` or the coordinate system (`TileSet.swap_x_and_y_axis`, `TileSet.flip_x`, `TileSet.flip_y`) of `tile_set` changed. `from_layout`, `from_swap_x_and_y_axis`, `from_flip_x` and `from_flip_y` are the values the cells were painted with. See `TileSet.convert_map_coords()`.

**GDScript**
```gdscript
var old_layout = tile_set.tile_layout
var old_swap = tile_set.swap_x_and_y_axis
var old_flip_x = tile_set.flip_x
var old_flip_y = tile_set.flip_y
tile_set.swap_x_and_y_axis = true
$TileMapLayer.convert_cell_coordinates(old_layout, old_swap, old_flip_x, old_flip_y)
```

**C#**
```csharp
var oldLayout = TileSet.TileLayout;
var oldSwap = TileSet.SwapXAndYAxis;
var oldFlipX = TileSet.FlipX;
var oldFlipY = TileSet.FlipY;
TileSet.SwapXAndYAxis = true;
GetNode<TileMapLayer>("TileMapLayer").ConvertCellCoordinates(oldLayout, oldSwap, oldFlipX, oldFlipY);
```

**C++ (GDExtension)**
```cpp
TileSet::TileLayout old_layout = tile_set->get_tile_layout();
bool old_swap = tile_set->is_swap_x_and_y_axis();
bool old_flip_x = tile_set->is_flip_x();
bool old_flip_y = tile_set->is_flip_y();
tile_set->set_swap_x_and_y_axis(true);
layer->convert_cell_coordinates(old_layout, old_swap, old_flip_x, old_flip_y);
```

### get_physics_quadrant_at
`Vector2i` **get_physics_quadrant_at**(cell: `Vector2i`) const

Returns the physics quadrant that contains `cell`, using `physics_quadrant_size`. Negative cells round down.

**GDScript**
```gdscript
var q := $Ground.get_physics_quadrant_at(Vector2i(40, 5))
```

**C#**
```csharp
Vector2I q = Ground.GetPhysicsQuadrantAt(new Vector2I(40, 5));
```

**C++ (GDExtension)**
```cpp
Vector2i q = ground->call("get_physics_quadrant_at", Vector2i(40, 5));
```

### get_physics_quadrant_rect
`Rect2i` **get_physics_quadrant_rect**(quadrant: `Vector2i`) const

Returns the cells of the physics quadrant `quadrant` as a `Rect2i`.

**GDScript**
```gdscript
print($Ground.get_physics_quadrant_rect(Vector2i(2, 0)))
```

**C#**
```csharp
GD.Print(Ground.GetPhysicsQuadrantRect(new Vector2I(2, 0)));
```

**C++ (GDExtension)**
```cpp
Rect2i r = ground->call("get_physics_quadrant_rect", Vector2i(2, 0));
```

### get_rendering_quadrant_at
`Vector2i` **get_rendering_quadrant_at**(cell: `Vector2i`) const

Returns the rendering quadrant that contains `cell`, using `rendering_quadrant_size`. Negative cells round down.

**GDScript**
```gdscript
var q := $Ground.get_rendering_quadrant_at(Vector2i(40, 5))
```

**C#**
```csharp
Vector2I q = Ground.GetRenderingQuadrantAt(new Vector2I(40, 5));
```

**C++ (GDExtension)**
```cpp
Vector2i q = ground->call("get_rendering_quadrant_at", Vector2i(40, 5));
```

### get_rendering_quadrant_rect
`Rect2i` **get_rendering_quadrant_rect**(quadrant: `Vector2i`) const

Returns the cells of the rendering quadrant `quadrant` as a `Rect2i`.

**GDScript**
```gdscript
print($Ground.get_rendering_quadrant_rect(Vector2i(2, 0)))
```

**C#**
```csharp
GD.Print(Ground.GetRenderingQuadrantRect(new Vector2I(2, 0)));
```

**C++ (GDExtension)**
```cpp
Rect2i r = ground->call("get_rendering_quadrant_rect", Vector2i(2, 0));
```

### is_physics_quadrant_enabled
`bool` **is_physics_quadrant_enabled**(quadrant: `Vector2i`) const

Returns `false` if the physics quadrant `quadrant` is turned off.

**GDScript**
```gdscript
print($Ground.is_physics_quadrant_enabled(Vector2i(3, 2)))
```

**C#**
```csharp
GD.Print(Ground.IsPhysicsQuadrantEnabled(new Vector2I(3, 2)));
```

**C++ (GDExtension)**
```cpp
bool on = ground->call("is_physics_quadrant_enabled", Vector2i(3, 2));
```

### is_rendering_quadrant_enabled
`bool` **is_rendering_quadrant_enabled**(quadrant: `Vector2i`) const

Returns `false` if the rendering quadrant `quadrant` is turned off.

**GDScript**
```gdscript
print($Ground.is_rendering_quadrant_enabled(Vector2i(3, 2)))
```

**C#**
```csharp
GD.Print(Ground.IsRenderingQuadrantEnabled(new Vector2I(3, 2)));
```

**C++ (GDExtension)**
```cpp
bool on = ground->call("is_rendering_quadrant_enabled", Vector2i(3, 2));
```

### set_physics_quadrant_enabled
`void` **set_physics_quadrant_enabled**(quadrant: `Vector2i`, enabled: `bool`)

Turns the collision of the physics quadrant `quadrant` on or off. The bodies leave the physics space and come back without a rebuild. Cells painted into a disabled quadrant take its state. Navigation and `TileMapPathGraph` are not affected.

**GDScript**
```gdscript
$Ground.set_physics_quadrant_enabled(Vector2i(3, 2), false)
```

**C#**
```csharp
Ground.SetPhysicsQuadrantEnabled(new Vector2I(3, 2), false);
```

**C++ (GDExtension)**
```cpp
ground->call("set_physics_quadrant_enabled", Vector2i(3, 2), false);
```

### set_physics_quadrants_enabled
`void` **set_physics_quadrants_enabled**(quadrants: `Rect2i`, enabled: `bool`)

Turns the physics of all quadrants inside `quadrants` (in quadrant coordinates) on or off.

**GDScript**
```gdscript
$Ground.set_physics_quadrants_enabled(Rect2i(0, 0, 4, 4), false)
```

**C#**
```csharp
Ground.SetPhysicsQuadrantsEnabled(new Rect2I(0, 0, 4, 4), false);
```

**C++ (GDExtension)**
```cpp
ground->call("set_physics_quadrants_enabled", Rect2i(0, 0, 4, 4), false);
```

### set_rendering_quadrant_enabled
`void` **set_rendering_quadrant_enabled**(quadrant: `Vector2i`, enabled: `bool`)

Turns the drawing of the rendering quadrant `quadrant` on or off. The canvas items are hidden, so the 2D renderer skips them. Cells, collision, navigation and scenes keep working. Cells painted into a disabled quadrant take its state. On a Y-sorted layer, disabling the first quadrant rebuilds the layer with rows split by x, and enabling the last one rebuilds it unsplit.

**GDScript**
```gdscript
$Ground.set_rendering_quadrant_enabled(Vector2i(3, 2), false)
```

**C#**
```csharp
Ground.SetRenderingQuadrantEnabled(new Vector2I(3, 2), false);
```

**C++ (GDExtension)**
```cpp
ground->call("set_rendering_quadrant_enabled", Vector2i(3, 2), false);
```

### set_rendering_quadrants_enabled
`void` **set_rendering_quadrants_enabled**(quadrants: `Rect2i`, enabled: `bool`)

Turns the drawing of all quadrants inside `quadrants` (in quadrant coordinates) on or off.

**GDScript**
```gdscript
$Ground.set_rendering_quadrants_enabled(Rect2i(0, 0, 4, 4), false)
```

**C#**
```csharp
Ground.SetRenderingQuadrantsEnabled(new Rect2I(0, 0, 4, 4), false);
```

**C++ (GDExtension)**
```cpp
ground->call("set_rendering_quadrants_enabled", Rect2i(0, 0, 4, 4), false);
```

## Measurements

2000 x 2000 cells, one layer, camera on about 1 % of the map, 800 x 450 window, Windows, editor build with the Mono module, Forward+ on an NVIDIA GeForce RTX 3080, AMD Ryzen 9 9900X. Mean of 120 frames, render CPU time of the viewport. Base branch = `truely-godot-engine` at 36aefadc09, same build type.

| Case | Expected | Measured |
|---|---|---|
| base branch (no quadrants), not Y-sorted | baseline | 3.82 ms, 4 draw calls |
| base branch, Y-sorted | baseline | 9.22 ms, 20 draw calls |
| not Y-sorted, all on | same as base (no overhead) | 3.96 ms |
| not Y-sorted, off-screen off | < all on | 2.67 ms |
| Y-sorted, size 16, all on (rows not split) | same as base | 9.08 ms, 20 draw calls |
| Y-sorted, size 16, off-screen off (rows split) | < all on | 8.60 ms, 3 draw calls |
| Y-sorted, size 2000, all on | same as base | 9.31 ms |
| Y-sorted, size 2000, off-screen off | < 2 ms | 1.96 ms, 0 draw calls |

Before the split was limited to layers with a disabled quadrant, a Y-sorted layer with size 16 took 50.3 ms with all quadrants on. Differences of about 1 ms between runs are noise. The expected values of my earlier runs (> 1 ms, < 0.3 ms, 9.1 ms) were estimates without a measurement of the base branch; this run measures the base branch first (same machine, same session, base build of `truely-godot-engine` without the feature). With the feature unused the cost equals the base branch. Turning quadrants off helps much less than I estimated: without Y-sort 3.96 to 2.67 ms, with Y-sort and size 16 only 9.08 to 8.60 ms (size 2000: 9.31 to 1.96 ms). The remaining time is not in the quadrants; I have not profiled it, #620 covers 2D canvas culling and Y-sorting.

See the guide [Tile Map Quadrants](Tile-Map-Quadrants).
