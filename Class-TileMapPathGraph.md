# TileMapPathGraph

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#282](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/282)

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A pathfinding graph built from a [TileMapLayer](Class-TileMapLayer).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Signals](#signals)<br>
&emsp;4.1\. [updated()](#updated)<br>
5\. [Enumerations](#enumerations)<br>
&emsp;5.1\. [enum Backend](#enum-backend)<br>
&emsp;5.2\. [enum Neighbors](#enum-neighbors)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [options](#options)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [_get_cell_cost](#_get_cell_cost)<br>
&emsp;7.2\. [_is_cell_blocked](#_is_cell_blocked)<br>
&emsp;7.3\. [cell_to_point_id](#cell_to_point_id)<br>
&emsp;7.4\. [create](#create)<br>
&emsp;7.5\. [draw_debug](#draw_debug)<br>
&emsp;7.6\. [get_astar](#get_astar)<br>
&emsp;7.7\. [get_astar_grid](#get_astar_grid)<br>
&emsp;7.8\. [get_backend](#get_backend)<br>
&emsp;7.9\. [get_bit_neighbor](#get_bit_neighbor)<br>
&emsp;7.10\. [get_cell_cost](#get_cell_cost)<br>
&emsp;7.11\. [get_cell_neighbors](#get_cell_neighbors)<br>
&emsp;7.12\. [get_cell_path](#get_cell_path)<br>
&emsp;7.13\. [get_layer](#get_layer)<br>
&emsp;7.14\. [get_neighbor_bit](#get_neighbor_bit)<br>
&emsp;7.15\. [get_point_path](#get_point_path)<br>
&emsp;7.16\. [get_region](#get_region)<br>
&emsp;7.17\. [is_cell_blocked](#is_cell_blocked)<br>
&emsp;7.18\. [point_id_to_cell](#point_id_to_cell)<br>
&emsp;7.19\. [set_cell_neighbors](#set_cell_neighbors)<br>
&emsp;7.20\. [set_layer](#set_layer)<br>
&emsp;7.21\. [update_all](#update_all)<br>
&emsp;7.22\. [update_cells](#update_cells)<br>
8\. [Example](#example)<br>
9\. [Guides](#guides)<br>
10\. [Planned Changes](#planned-changes)<br>
&emsp;10.1\. [Version 0.4.0](#version-040)
<!-- /toc -->

## Description

Builds a pathfinding graph from the cells of a [TileMapLayer](Class-TileMapLayer) and returns paths as cells or as local positions. Neighbors follow the tile shape, layout, offset axis and coordinate system of the [TileSet](Class-TileSet); costs and blocked cells come from custom data layers named in `options`, or from `_get_cell_cost()` and `_is_cell_blocked()`.

Two backends are used, chosen from the [TileSet](Class-TileSet) (see `Backend`): [AStarGrid2D](https://docs.godotengine.org/en/stable/classes/class_astargrid2d.html) for square and diamond isometric maps, [AStar2D](https://docs.godotengine.org/en/stable/classes/class_astar2d.html) for stacked and stairs isometric, half-offset square and hexagon maps.

The graph covers the used rect of the layer (`get_region()`). Blocked cells stay in the graph as solid or disabled points, so changing them is cheap. The layer has no per-cell change signal: call `update_cells()` after changing cells and `update_all()` after larger changes or a change of `options`.

Each cell has a mask of the neighbors it can be left towards (`Neighbors`): bit `i` is the `i`-th existing neighbor of the tile shape in `TileSet.CellNeighbor` order (see `get_neighbor_bit()`). A step from a cell to a neighbor is only taken when the cell has the bit of that neighbor, so one cleared bit is a one-way edge (a ledge) and the bit cleared on both cells is a wall between them (a fence). The mask comes from [`TileMapPathGraphOptions.neighbors_data_layer`](Class-TileMapPathGraphOptions#neighbors_data_layer), then from cells painted in the editor (layer metadata `path_graph_neighbors`, a `Dictionary` of cell to mask), then from `set_cell_neighbors()` at run time.

To see the graph, use `draw_debug()` at runtime, or the path graph toggle in the toolbar of the TileMap editor, which also previews the path between two Alt+clicked cells. Its Neighbors mode draws the open exits of each cell as arrows and the closed ones as bars (only when few cells are on screen, zoom in otherwise): click near an edge of a cell to toggle the exit towards that neighbor, Shift+click to toggle both directions of the edge. Tile painting is off while the Neighbors mode is on. A painted mask equal to the mask of the tile itself is not stored.

**Note:** Masks are bit-ordered per tile shape. A mask painted in the editor or stored in a data layer keeps its bits when the `TileSet.tile_shape` changes, but the bits then mean other neighbors: repaint or convert the masks after changing the shape.

**Note:** The grid backend (square and diamond isometric tiles) treats a closed side of a cell as an obstacle for the diagonal steps next to it, depending on `TileMapPathGraphOptions.diagonal_mode`. The graph backend (other shapes) only checks the bit of the edge itself.

**Note:** `get_cell_neighbors()` returns `0` before the first build with `update_all()`.

**Note:** Not thread-safe, like [AStar2D](https://docs.godotengine.org/en/stable/classes/class_astar2d.html): build and query on one thread. The graph backend uses several times the memory of the grid backend per cell; prefer square or diamond isometric maps for very large maps on the Web and mobile.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.1.0 | `TileMapPathGraphOptions` | [options](#options) |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `float` | [_get_cell_cost](#_get_cell_cost)(cell: `Vector2i`, tile_data: `TileData`) virtual const |
| 0.1.0 | `bool` | [_is_cell_blocked](#_is_cell_blocked)(cell: `Vector2i`, tile_data: `TileData`) virtual const |
| 0.1.0 | `int` | [cell_to_point_id](#cell_to_point_id)(cell: `Vector2i`) static |
| 0.1.0 | `TileMapPathGraph` | [create](#create)(layer: `TileMapLayer`, options: `TileMapPathGraphOptions` = `null`) static |
| 0.1.0 | `void` | [draw_debug](#draw_debug)(canvas_item: `RID`, cells: `Rect2i` = `Rect2i(0, 0, 0, 0)`, blocked_color: `Color` = `Color(1, 0.1, 0.1, 0.6)`, cost_color: `Color` = `Color(1, 0.8, 0, 0.5)`, walkable_color: `Color` = `Color(0.2, 0.9, 0.3, 0.25)`) const |
| 0.1.0 | `AStar2D` | [get_astar](#get_astar)() const |
| 0.1.0 | `AStarGrid2D` | [get_astar_grid](#get_astar_grid)() const |
| 0.1.0 | `Backend` | [get_backend](#get_backend)() const |
| 0.3.0 | `TileSet.CellNeighbor` | [get_bit_neighbor](#get_bit_neighbor)(bit: `Neighbors`) const |
| 0.1.0 | `float` | [get_cell_cost](#get_cell_cost)(cell: `Vector2i`) const |
| 0.3.0 | `Neighbors` | [get_cell_neighbors](#get_cell_neighbors)(cell: `Vector2i`) const |
| 0.1.0 | `Vector2i[]` | [get_cell_path](#get_cell_path)(from: `Vector2i`, to: `Vector2i`, allow_partial_path: `bool` = `false`) |
| 0.1.0 | `TileMapLayer` | [get_layer](#get_layer)() const |
| 0.3.0 | `Neighbors` | [get_neighbor_bit](#get_neighbor_bit)(neighbor: `TileSet.CellNeighbor`) const |
| 0.1.0 | `PackedVector2Array` | [get_point_path](#get_point_path)(from: `Vector2i`, to: `Vector2i`, allow_partial_path: `bool` = `false`) |
| 0.1.0 | `Rect2i` | [get_region](#get_region)() const |
| 0.1.0 | `bool` | [is_cell_blocked](#is_cell_blocked)(cell: `Vector2i`) const |
| 0.1.0 | `Vector2i` | [point_id_to_cell](#point_id_to_cell)(id: `int`) static |
| 0.3.0 | `void` | [set_cell_neighbors](#set_cell_neighbors)(cell: `Vector2i`, neighbors: `Neighbors`) |
| 0.1.0 | `void` | [set_layer](#set_layer)(layer: `TileMapLayer`) |
| 0.1.0 | `Error` | [update_all](#update_all)() |
| 0.1.0 | `void` | [update_cells](#update_cells)(cells: `Vector2i[]`) |

## Signals

### updated()

Emitted after `update_all()`, `update_cells()` and `set_cell_neighbors()`, for example to redraw a debug overlay.

## Enumerations

### enum Backend

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.1.0 | `BACKEND_GRID` | 0 | [AStarGrid2D](https://docs.godotengine.org/en/stable/classes/class_astargrid2d.html): square maps and isometric maps with a diamond layout. Compact and contiguous in memory. |
| 0.1.0 | `BACKEND_GRAPH` | 1 | [AStar2D](https://docs.godotengine.org/en/stable/classes/class_astar2d.html) with the neighbors of the [TileSet](Class-TileSet) layout: stacked and stairs isometric, half-offset square and hexagon maps. |
| 0.1.0 | `BACKEND_MAX` | 2 | Represents the size of the `Backend` enum. |

### enum Neighbors

Flags, a bitfield. A cell mask: the neighbors a cell can be left towards. Bit `i` is the `i`-th existing neighbor of the tile shape in [TileSet](Class-TileSet) `CellNeighbor` order. Square and diamond isometric tiles have 8 neighbors (4 sides, 4 corners), half-offset square and hexagon tiles 6 sides.

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.3.0 | `NEIGHBOR_0` | 1 | The first existing neighbor of the tile shape in `TileSet.CellNeighbor` order (square tiles: right). |
| 0.3.0 | `NEIGHBOR_1` | 2 | The second existing neighbor of the tile shape (square tiles: bottom right corner). |
| 0.3.0 | `NEIGHBOR_2` | 4 | The third existing neighbor of the tile shape (square tiles: bottom). |
| 0.3.0 | `NEIGHBOR_3` | 8 | The fourth existing neighbor of the tile shape (square tiles: bottom left corner). |
| 0.3.0 | `NEIGHBOR_4` | 16 | The fifth existing neighbor of the tile shape (square tiles: left). |
| 0.3.0 | `NEIGHBOR_5` | 32 | The sixth existing neighbor of the tile shape (square tiles: top left corner). |
| 0.3.0 | `NEIGHBOR_6` | 64 | The seventh existing neighbor of the tile shape (square tiles: top). Unused by half-offset square and hexagon tiles. |
| 0.3.0 | `NEIGHBOR_7` | 128 | The eighth existing neighbor of the tile shape (square tiles: top right corner). Unused by half-offset square and hexagon tiles. |
| 0.3.0 | `NEIGHBORS_ALL` | 255 | All neighbors, the default of every cell. |

In C#: `TileMapPathGraph.Neighbors.Neighbor0` ... `Neighbor7`, `TileMapPathGraph.Neighbors.NeighborsAll`.

## Property Descriptions

### options
`TileMapPathGraphOptions` **options**
- `void set_options(value: TileMapPathGraphOptions)`
- `TileMapPathGraphOptions get_options()`

The settings of the graph. Setting `null` restores the defaults. Changes take effect at the next `update_all()`.

## Method Descriptions

### _get_cell_cost
`float` **_get_cell_cost**(cell: `Vector2i`, tile_data: `TileData`) virtual const

Override to compute the cost of entering `cell` yourself. When overridden, [`TileMapPathGraphOptions.cost_data_layer`](Class-TileMapPathGraphOptions#cost_data_layer) and [`TileMapPathGraphOptions.default_cost`](Class-TileMapPathGraphOptions#default_cost) are not used. `tile_data` is `null` for empty cells. Negative values are treated as `0`.

Called for every cell of the graph at `update_all()` and for each given cell at `update_cells()`, so keep it fast on large maps.

### _is_cell_blocked
`bool` **_is_cell_blocked**(cell: `Vector2i`, tile_data: `TileData`) virtual const

Override to decide yourself whether `cell` is blocked. When overridden, [`TileMapPathGraphOptions.blocked_data_layer`](Class-TileMapPathGraphOptions#blocked_data_layer) and [`TileMapPathGraphOptions.empty_cells_blocked`](Class-TileMapPathGraphOptions#empty_cells_blocked) are not used. `tile_data` is `null` for empty cells.

### cell_to_point_id
`int` **cell_to_point_id**(cell: `Vector2i`) static

Returns the [AStar2D](https://docs.godotengine.org/en/stable/classes/class_astar2d.html) point id of `cell` used by the graph backend: `((x + 32768) << 16) | (y + 32768)`. The id is never negative and unique for every cell a [TileMapLayer](Class-TileMapLayer) can save (-32768 to 32767 per coordinate). Returns `-1` and prints an error for cells outside that range. See `point_id_to_cell()`.

### create
`TileMapPathGraph` **create**(layer: `TileMapLayer`, options: `TileMapPathGraphOptions` = `null`) static

Creates a graph for `layer` with `options` (default options if `null`) and builds it with `update_all()`. For a subclass with overridden virtuals, use `new()`, `set_layer()` and `update_all()` instead.

### draw_debug
`void` **draw_debug**(canvas_item: `RID`, cells: `Rect2i` = `Rect2i(0, 0, 0, 0)`, blocked_color: `Color` = `Color(1, 0.1, 0.1, 0.6)`, cost_color: `Color` = `Color(1, 0.8, 0, 0.5)`, walkable_color: `Color` = `Color(0.2, 0.9, 0.3, 0.25)`) const

Draws the graph into `canvas_item` for debugging: blocked cells are filled with `blocked_color`, walkable cells are filled with `walkable_color` and shaded towards `cost_color` by cost: the cheapest drawn cell gets `walkable_color`, the most expensive one `cost_color`, in between the colors are mixed (alpha included). If all drawn cells cost the same, they all get `walkable_color`. A color with alpha `0` draws nothing for its cells. Each cell is drawn with the tile shape of the [TileSet](Class-TileSet).

Only the cells of `cells` inside `get_region()` are drawn; an empty `cells` draws the whole region. On large maps, pass the cells on screen. The geometry is in local coordinates of the layer and is added in one `RenderingServer.canvas_item_add_triangle_array()` call; the canvas item is not cleared first. Draws nothing before the first `update_all()`.

Works in every build. Call it from `CanvasItem._draw()` of a [Node2D](https://docs.godotengine.org/en/stable/classes/class_node2d.html) child of the layer and redraw on `updated`:

**GDScript**
```gdscript
extends Node2D

var graph: TileMapPathGraph

func _ready():
	if not OS.is_debug_build():
		return
	graph = TileMapPathGraph.create(get_parent())
	graph.updated.connect(queue_redraw)
	queue_redraw()

func _draw():
	if graph:
		graph.draw_debug(get_canvas_item())
```

**C#**
```csharp
using Godot;

public partial class PathGraphDebug : Node2D
{
	private TileMapPathGraph _graph;

	public override void _Ready()
	{
		if (!OS.IsDebugBuild())
		{
			return;
		}
		_graph = TileMapPathGraph.Create(layer: GetParent<TileMapLayer>());
		_graph.Updated += QueueRedraw;
		QueueRedraw();
	}

	public override void _Draw()
	{
		_graph?.DrawDebug(canvasItem: GetCanvasItem());
	}
}
```

### get_astar
`AStar2D` **get_astar**() const

Returns the [AStar2D](https://docs.godotengine.org/en/stable/classes/class_astar2d.html) of the graph backend, or `null` when the grid backend is used. Point ids come from `cell_to_point_id()`, positions are local positions of the layer. Changes made directly are lost at the next `update_all()`.

### get_astar_grid
`AStarGrid2D` **get_astar_grid**() const

Returns the [AStarGrid2D](https://docs.godotengine.org/en/stable/classes/class_astargrid2d.html) of the grid backend, or `null` when the graph backend is used. Points are the cells themselves; positions are in cell units, not local positions. Useful for advanced settings such as `AStarGrid2D.jumping_enabled` on large square maps. Changes made directly are lost at the next `update_all()`.

### get_backend
`Backend` **get_backend**() const

Returns the backend chosen at the last `update_all()`.

### get_bit_neighbor
`TileSet.CellNeighbor` **get_bit_neighbor**(bit: `Neighbors`) const

Returns the neighbor of a single `bit` for the tile shape of the [TileSet](Class-TileSet), or `CELL_NEIGHBOR_MAX` (16) if the shape has no neighbor for it or `bit` has more than one bit set. The reverse of `get_neighbor_bit()`. Square tiles: bits 0 to 7 are right, bottom right, bottom, bottom left, left, top left, top and top right.

### get_cell_cost
`float` **get_cell_cost**(cell: `Vector2i`) const

Returns the cost of entering `cell`, or `0` for cells outside `get_region()`.

### get_cell_neighbors
`Neighbors` **get_cell_neighbors**(cell: `Vector2i`) const

Returns the neighbors `cell` can be left towards, or `0` for cells outside `get_region()`. See `set_cell_neighbors()`.

### get_cell_path
`Vector2i[]` **get_cell_path**(from: `Vector2i`, to: `Vector2i`, allow_partial_path: `bool` = `false`)

Returns the cells of the cheapest path from `from` to `to`, both included. Returns an empty array if there is no path, if `from` is blocked or if a cell is outside `get_region()`.

If `allow_partial_path` is `true` and `to` can't be reached, returns the path to the reachable cell closest to `to`.

### get_layer
`TileMapLayer` **get_layer**() const

Returns the layer the graph is built from, or `null` if none is set or it was freed.

### get_neighbor_bit
`Neighbors` **get_neighbor_bit**(neighbor: `TileSet.CellNeighbor`) const

Returns the bit of `neighbor` in a cell mask for the tile shape of the [TileSet](Class-TileSet) (of the last build, or of the layer before the first build), or `0` if the shape has no such neighbor. Square and diamond isometric tiles have 8 neighbors (4 sides, 4 corners), half-offset square and hexagon tiles 6 sides.

### get_point_path
`PackedVector2Array` **get_point_path**(from: `Vector2i`, to: `Vector2i`, allow_partial_path: `bool` = `false`)

Like `get_cell_path()`, but returns the centers of the cells as local positions of the layer ([`TileMapLayer.map_to_local()`](Class-TileMapLayer#map_to_local)).

### get_region
`Rect2i` **get_region**() const

Returns the cells covered by the graph: the used rect of the layer at the last build ([`TileMapLayer.get_used_rect()`](Class-TileMapLayer#get_used_rect)). Grows when `update_cells()` gets a painted cell outside of it.

### is_cell_blocked
`bool` **is_cell_blocked**(cell: `Vector2i`) const

Returns `true` if `cell` is blocked or outside `get_region()`.

### point_id_to_cell
`Vector2i` **point_id_to_cell**(id: `int`) static

Returns the cell of an [AStar2D](https://docs.godotengine.org/en/stable/classes/class_astar2d.html) point id made by `cell_to_point_id()`.

### set_cell_neighbors
`void` **set_cell_neighbors**(cell: `Vector2i`, neighbors: `Neighbors`)

Sets the neighbors `cell` can be left towards, for example for doors and bridges. The value lasts until `update_cells()` or `update_all()` reads the sources of the cell again. Corners only count with [`NEIGHBOR_MODE_SIDES_AND_CORNERS`](Class-TileMapPathGraphOptions#enum-neighbormode). Emits `updated`.

**GDScript**
```gdscript
var north = graph.get_neighbor_bit(TileSet.CELL_NEIGHBOR_TOP_SIDE)
graph.set_cell_neighbors(door_cell, graph.get_cell_neighbors(door_cell) & ~north) # Close north.
graph.set_cell_neighbors(door_cell, TileMapPathGraph.NEIGHBORS_ALL) # Open.
```

**C#**
```csharp
var north = graph.GetNeighborBit(neighbor: TileSet.CellNeighbor.TopSide);
graph.SetCellNeighbors(cell: doorCell, neighbors: graph.GetCellNeighbors(cell: doorCell) & ~north); // Close north.
graph.SetCellNeighbors(cell: doorCell, neighbors: TileMapPathGraph.Neighbors.NeighborsAll); // Open.
```

**C++ (GDExtension)**
```cpp
int64_t north = graph->get_neighbor_bit(TileSet::CELL_NEIGHBOR_TOP_SIDE);
graph->set_cell_neighbors(door_cell, (int64_t)graph->get_cell_neighbors(door_cell) & ~north); // Close north.
graph->set_cell_neighbors(door_cell, TileMapPathGraph::NEIGHBORS_ALL); // Open.
```

### set_layer
`void` **set_layer**(layer: `TileMapLayer`)

Sets the layer the graph is built from. The graph keeps no reference to it. Call `update_all()` afterwards.

### update_all
`Error` **update_all**()

Builds the whole graph from the layer: chooses the backend, takes the used rect, resolves the custom data layer names and computes every cell. Returns `ERR_UNCONFIGURED` without a layer or [TileSet](Class-TileSet), and `ERR_PARAMETER_RANGE_ERROR` if the graph backend gets cells outside -32768 to 32767. Emits `updated`.

### update_cells
`void` **update_cells**(cells: `Vector2i[]`)

Recomputes only `cells` (blocked state, cost and neighbors) after they were changed in the layer. Cells outside `get_region()` that now hold a tile trigger a full `update_all()`. Emits `updated`.

## Example

**GDScript**
```gdscript
var graph = TileMapPathGraph.create($Ground)
var cells = graph.get_cell_path(Vector2i(0, 0), Vector2i(10, 4))
var points = graph.get_point_path(Vector2i(0, 0), Vector2i(10, 4))

$Ground.set_cell(Vector2i(5, 2), 0, Vector2i(1, 0))
graph.update_cells([Vector2i(5, 2)])
```

**C#**
```csharp
var ground = GetNode<TileMapLayer>(path: "Ground");
var graph = TileMapPathGraph.Create(layer: ground);
var cells = graph.GetCellPath(from: new Vector2I(x: 0, y: 0), to: new Vector2I(x: 10, y: 4));
var points = graph.GetPointPath(from: new Vector2I(x: 0, y: 0), to: new Vector2I(x: 10, y: 4));

ground.SetCell(coords: new Vector2I(x: 5, y: 2), sourceId: 0, atlasCoords: new Vector2I(x: 1, y: 0));
graph.UpdateCells(cells: [new Vector2I(x: 5, y: 2)]);
```

**C++ (GDExtension)**
```cpp
Ref<TileMapPathGraph> graph = TileMapPathGraph::create(ground);
TypedArray<Vector2i> cells = graph->get_cell_path(Vector2i(0, 0), Vector2i(10, 4));
PackedVector2Array points = graph->get_point_path(Vector2i(0, 0), Vector2i(10, 4));

ground->set_cell(Vector2i(5, 2), 0, Vector2i(1, 0));
TypedArray<Vector2i> changed;
changed.push_back(Vector2i(5, 2));
graph->update_cells(changed);
```

## Guides

- [Guide: Tile Map Pathfinding](Tile-Map-Pathfinding)
- [Tile Map Path Graph Debug](Tile-Map-Path-Graph-Debug)

## Planned Changes

### Version 0.4.0

Features: [#786](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/786) (Frozen). When a feature is released, its rows and texts move into the sections above.

#### Feature #786

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#786](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/786)

No new names. Only the place of the painted exits changes.

- A layer with [shared_cells](Class-TileMapLayer#planned-changes): the graph reads [TileMapCells.path_graph_neighbors](Class-TileMapCells#path_graph_neighbors). The metadata of the layer is not used.
- A layer with its own cells: the metadata `path_graph_neighbors`, as before.
- Graphs with `auto_update` follow a change of the shared cells and of their exits, on every layer that shows them. Other graphs need `update_cells()` or `update_all()`, as before.
- `set_cell_neighbors()` still changes only this one graph, not the shared exits.
- On invalid input: nothing changes. A mask for a cell outside the graph is ignored.

**GDScript**
```gdscript
var exits := cells.path_graph_neighbors
exits[Vector2i(1, 0)] = 11  # close the exit with the value 4
cells.path_graph_neighbors = exits
```

**C#**
```csharp
var exits = cells.PathGraphNeighbors;
exits[new Vector2I(x: 1, y: 0)] = 11;  // close the exit with the value 4
cells.PathGraphNeighbors = exits;
```
