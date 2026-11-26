# TileMapPathGraph

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A pathfinding graph built from a [TileMapLayer](Class-TileMapLayer).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Signals](#signals)<br>
&emsp;5.1\. [updated()](#updated)<br>
6\. [Enumerations](#enumerations)<br>
&emsp;6.1\. [enum Backend](#enum-backend)<br>
7\. [Property Descriptions](#property-descriptions)<br>
&emsp;7.1\. [options](#options)<br>
8\. [Method Descriptions](#method-descriptions)<br>
&emsp;8.1\. [_get_cell_cost](#_get_cell_cost)<br>
&emsp;8.2\. [_is_cell_blocked](#_is_cell_blocked)<br>
&emsp;8.3\. [cell_to_point_id](#cell_to_point_id)<br>
&emsp;8.4\. [create](#create)<br>
&emsp;8.5\. [draw_debug](#draw_debug)<br>
&emsp;8.6\. [get_astar](#get_astar)<br>
&emsp;8.7\. [get_astar_grid](#get_astar_grid)<br>
&emsp;8.8\. [get_backend](#get_backend)<br>
&emsp;8.9\. [get_cell_cost](#get_cell_cost)<br>
&emsp;8.10\. [get_cell_path](#get_cell_path)<br>
&emsp;8.11\. [get_layer](#get_layer)<br>
&emsp;8.12\. [get_point_path](#get_point_path)<br>
&emsp;8.13\. [get_region](#get_region)<br>
&emsp;8.14\. [is_cell_blocked](#is_cell_blocked)<br>
&emsp;8.15\. [point_id_to_cell](#point_id_to_cell)<br>
&emsp;8.16\. [set_layer](#set_layer)<br>
&emsp;8.17\. [update_all](#update_all)<br>
&emsp;8.18\. [update_cells](#update_cells)
<!-- /toc -->

## Description

Builds a pathfinding graph from the cells of a [TileMapLayer](Class-TileMapLayer) and returns paths as cells or as local positions. Neighbors follow the tile shape, layout, offset axis and coordinate system of the [TileSet](Class-TileSet); costs and blocked cells come from custom data layers named in `options`, or from `_get_cell_cost()` and `_is_cell_blocked()`.

Two backends are used, chosen from the [TileSet](Class-TileSet) (see `Backend`): [AStarGrid2D](https://docs.godotengine.org/en/stable/classes/class_astargrid2d.html) for square and diamond isometric maps, [AStar2D](https://docs.godotengine.org/en/stable/classes/class_astar2d.html) for stacked and stairs isometric, half-offset square and hexagon maps.

The graph covers the used rect of the layer (`get_region()`). Blocked cells stay in the graph as solid or disabled points, so changing them is cheap. The layer has no per-cell change signal: call `update_cells()` after changing cells and `update_all()` after larger changes or a change of `options`.

To see the graph, use `draw_debug()` at runtime, or the path graph toggle in the toolbar of the TileMap editor, which also previews the path between two Alt+clicked cells.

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
var ground = GetNode<TileMapLayer>("Ground");
var graph = TileMapPathGraph.Create(ground);
var cells = graph.GetCellPath(new Vector2I(0, 0), new Vector2I(10, 4));
var points = graph.GetPointPath(new Vector2I(0, 0), new Vector2I(10, 4));

ground.SetCell(new Vector2I(5, 2), 0, new Vector2I(1, 0));
graph.UpdateCells([new Vector2I(5, 2)]);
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

**Note:** Not thread-safe, like [AStar2D](https://docs.godotengine.org/en/stable/classes/class_astar2d.html): build and query on one thread. The graph backend uses several times the memory of the grid backend per cell; prefer square or diamond isometric maps for very large maps on the Web and mobile.

## Tutorials

- [Guide: Tile Map Pathfinding](Tile-Map-Pathfinding)

## Properties

| Type | Name | Default |
|---|---|---|
| `TileMapPathGraphOptions` | [options](#options) |  |

## Methods

| Return | Signature |
|---|---|
| `float` | [_get_cell_cost](#_get_cell_cost)(cell: `Vector2i`, tile_data: `TileData`) virtual const |
| `bool` | [_is_cell_blocked](#_is_cell_blocked)(cell: `Vector2i`, tile_data: `TileData`) virtual const |
| `int` | [cell_to_point_id](#cell_to_point_id)(cell: `Vector2i`) static |
| `TileMapPathGraph` | [create](#create)(layer: `TileMapLayer`, options: `TileMapPathGraphOptions` = `null`) static |
| `void` | [draw_debug](#draw_debug)(canvas_item: `RID`, cells: `Rect2i` = `Rect2i(0, 0, 0, 0)`, blocked_color: `Color` = `Color(1, 0.2, 0.1, 0.5)`, cost_color: `Color` = `Color(1, 0.8, 0, 0.5)`) const |
| `AStar2D` | [get_astar](#get_astar)() const |
| `AStarGrid2D` | [get_astar_grid](#get_astar_grid)() const |
| `Backend` | [get_backend](#get_backend)() const |
| `float` | [get_cell_cost](#get_cell_cost)(cell: `Vector2i`) const |
| `Vector2i[]` | [get_cell_path](#get_cell_path)(from: `Vector2i`, to: `Vector2i`, allow_partial_path: `bool` = `false`) |
| `TileMapLayer` | [get_layer](#get_layer)() const |
| `PackedVector2Array` | [get_point_path](#get_point_path)(from: `Vector2i`, to: `Vector2i`, allow_partial_path: `bool` = `false`) |
| `Rect2i` | [get_region](#get_region)() const |
| `bool` | [is_cell_blocked](#is_cell_blocked)(cell: `Vector2i`) const |
| `Vector2i` | [point_id_to_cell](#point_id_to_cell)(id: `int`) static |
| `void` | [set_layer](#set_layer)(layer: `TileMapLayer`) |
| `Error` | [update_all](#update_all)() |
| `void` | [update_cells](#update_cells)(cells: `Vector2i[]`) |

## Signals

### updated()

Emitted after `update_all()` and `update_cells()`, for example to redraw a debug overlay.

## Enumerations

### enum Backend

| Constant | Value | Description |
|---|---|---|
| `BACKEND_GRID` | 0 | [AStarGrid2D](https://docs.godotengine.org/en/stable/classes/class_astargrid2d.html): square maps and isometric maps with a diamond layout. Compact and contiguous in memory. |
| `BACKEND_GRAPH` | 1 | [AStar2D](https://docs.godotengine.org/en/stable/classes/class_astar2d.html) with the neighbors of the [TileSet](Class-TileSet) layout: stacked and stairs isometric, half-offset square and hexagon maps. |
| `BACKEND_MAX` | 2 | Represents the size of the `Backend` enum. |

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
`void` **draw_debug**(canvas_item: `RID`, cells: `Rect2i` = `Rect2i(0, 0, 0, 0)`, blocked_color: `Color` = `Color(1, 0.2, 0.1, 0.5)`, cost_color: `Color` = `Color(1, 0.8, 0, 0.5)`) const

Draws the graph into `canvas_item` for debugging: blocked cells are filled with `blocked_color`, walkable cells are shaded with `cost_color` by cost. The alpha of `cost_color` is scaled from `0` for the cheapest drawn cell to its full value for the most expensive one; if all drawn cells cost the same, none is shaded. Each cell is drawn with the tile shape of the [TileSet](Class-TileSet).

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
		_graph = TileMapPathGraph.Create(GetParent<TileMapLayer>());
		_graph.Updated += QueueRedraw;
		QueueRedraw();
	}

	public override void _Draw()
	{
		_graph?.DrawDebug(GetCanvasItem());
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

### get_cell_cost
`float` **get_cell_cost**(cell: `Vector2i`) const

Returns the cost of entering `cell`, or `0` for cells outside `get_region()`.

### get_cell_path
`Vector2i[]` **get_cell_path**(from: `Vector2i`, to: `Vector2i`, allow_partial_path: `bool` = `false`)

Returns the cells of the cheapest path from `from` to `to`, both included. Returns an empty array if there is no path, if `from` is blocked or if a cell is outside `get_region()`.

If `allow_partial_path` is `true` and `to` can't be reached, returns the path to the reachable cell closest to `to`.

### get_layer
`TileMapLayer` **get_layer**() const

Returns the layer the graph is built from, or `null` if none is set or it was freed.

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

### set_layer
`void` **set_layer**(layer: `TileMapLayer`)

Sets the layer the graph is built from. The graph keeps no reference to it. Call `update_all()` afterwards.

### update_all
`Error` **update_all**()

Builds the whole graph from the layer: chooses the backend, takes the used rect, resolves the custom data layer names and computes every cell. Returns `ERR_UNCONFIGURED` without a layer or [TileSet](Class-TileSet), and `ERR_PARAMETER_RANGE_ERROR` if the graph backend gets cells outside -32768 to 32767. Emits `updated`.

### update_cells
`void` **update_cells**(cells: `Vector2i[]`)

Recomputes only `cells` (blocked state and cost) after they were changed in the layer. Cells outside `get_region()` that now hold a tile trigger a full `update_all()`. Emits `updated`.
