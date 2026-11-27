# Tile Map Pathfinding

Find paths on a `TileMapLayer` without writing a graph yourself. `TileMapPathGraph` builds the pathfinding graph from the painted cells: neighbors follow the tile shape, walls and costs come from custom data that you paint in the TileSet editor, and a changed cell is updated on its own instead of rebuilding the whole map. It works on square, isometric, half-offset and hexagon maps.

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Grid pathfinding in 6 steps](#grid-pathfinding-in-6-steps)<br>
3\. [Update the graph when cells change](#update-the-graph-when-cells-change)<br>
4\. [Diagonal steps and corner cutting](#diagonal-steps-and-corner-cutting)<br>
5\. [Costs and walls from code](#costs-and-walls-from-code)<br>
6\. [Large maps](#large-maps)<br>
7\. [Further](#further)<br>
&emsp;7.1\. [Reference](#reference)<br>
&emsp;7.2\. [Platforms](#platforms)<br>
&emsp;7.3\. [Limitations](#limitations)
<!-- /toc -->

## How it works

`TileMapPathGraph.create(layer, options)` reads the used rect of the layer and builds one of two backends, chosen from the TileSet:

| Tile shape and layout | Backend | Neighbors (sides / sides and corners) |
|---|---|---|
| Square (any layout) | `BACKEND_GRID`: `AStarGrid2D` | 4 / 8 |
| Isometric, Diamond Right or Diamond Down | `BACKEND_GRID`: `AStarGrid2D` | 4 / 8 |
| Isometric, Stacked, Stacked Offset, Stairs Right or Stairs Down | `BACKEND_GRAPH`: `AStar2D` | 4 / 8 |
| Half-offset square, hexagon (any layout) | `BACKEND_GRAPH`: `AStar2D` | 6 / 6 |

Neighbors come from the TileSet itself, so every layout, offset axis and [coordinate system](TileSet-Coordinate-Axes) (`swap_x_and_y_axis`, `flip_x`, `flip_y`) works. Every cell of the used rect is a point. Empty cells are blocked by default; blocked cells stay in the graph as solid or disabled points, so opening or closing a door is cheap. The cost of a cell is the weight of entering it.

Paths come back as cells (`get_cell_path()`) or as local positions of the cell centers (`get_point_path()`).

Full API: [TileMapPathGraph](Class-TileMapPathGraph), [TileMapPathGraphOptions](Class-TileMapPathGraphOptions).

## Grid pathfinding in 6 steps

1. Select the TileSet of your `TileMapLayer`. In the Inspector, open **Custom Data Layers** and add two layers: `blocked` of type `bool` and `cost` of type `float`.
2. Open the **TileSet** editor at the bottom, select the **Paint** tab and choose the custom data layer `blocked`. Tick the value and paint it on the wall tiles.
3. Choose the custom data layer `cost`, enter a value (for example `3` for mud) and paint it on the slow tiles. Unpainted tiles keep `0`, which means "default cost" (`1`).
4. Paint your map with these tiles.
5. Create the graph once, for example in `_ready()`.
6. Ask for paths.

**GDScript**
```gdscript
@onready var ground: TileMapLayer = $Ground
var graph: TileMapPathGraph

func _ready() -> void:
	var options := TileMapPathGraphOptions.new()
	options.blocked_data_layer = "blocked"
	options.cost_data_layer = "cost"
	graph = TileMapPathGraph.create(ground, options)

func walk(from: Vector2i, to: Vector2i) -> PackedVector2Array:
	return graph.get_point_path(from, to) # Local positions of the layer.
```

**C#**
```csharp
private TileMapLayer _ground;
private TileMapPathGraph _graph;

public override void _Ready()
{
    _ground = GetNode<TileMapLayer>("Ground");
    var options = new TileMapPathGraphOptions { BlockedDataLayer = "blocked", CostDataLayer = "cost" };
    _graph = TileMapPathGraph.Create(_ground, options);
}

public Vector2[] Walk(Vector2I from, Vector2I to)
{
    return _graph.GetPointPath(from, to); // Local positions of the layer.
}
```

**C++ (GDExtension)**
```cpp
Ref<TileMapPathGraphOptions> options;
options.instantiate();
options->set_blocked_data_layer("blocked");
options->set_cost_data_layer("cost");
Ref<TileMapPathGraph> graph = TileMapPathGraph::create(ground, options);
PackedVector2Array points = graph->get_point_path(Vector2i(0, 0), Vector2i(10, 4));
```

`TileMapPathGraphOptions` is a Resource: save it as a `.tres` and share it between levels. A name that the TileSet does not have prints a warning and is ignored. To convert positions to global coordinates, use `ground.to_global(point)`.

## Update the graph when cells change

`TileMapLayer` has no signal per changed cell, so tell the graph which cells changed. `update_cells()` recomputes only those cells; painting outside the graph's region rebuilds it to the new used rect. `update_all()` rebuilds everything, for example after changing the options. Both emit `updated`.

**GDScript**
```gdscript
func open_door(cell: Vector2i) -> void:
	ground.set_cell(cell, 0, Vector2i(0, 0)) # A floor tile.
	graph.update_cells([cell])
```

**C#**
```csharp
public void OpenDoor(Vector2I cell)
{
    _ground.SetCell(cell, 0, new Vector2I(0, 0)); // A floor tile.
    _graph.UpdateCells([cell]);
}
```

**C++ (GDExtension)**
```cpp
ground->set_cell(cell, 0, Vector2i(0, 0)); // A floor tile.
TypedArray<Vector2i> cells;
cells.push_back(cell);
graph->update_cells(cells);
```

## Diagonal steps and corner cutting

`neighbor_mode` chooses between steps across sides only (default) and steps across sides and corners. On square and diamond-isometric maps, `diagonal_mode` (the `AStarGrid2D` enum) decides when a corner step is allowed; the default `DIAGONAL_MODE_ONLY_IF_NO_OBSTACLES` never cuts the corner of a wall. Half-offset and hexagon maps have no corner neighbors. The snippets change the `options` resource you passed to `create()`, then call `update_all()`.

**GDScript**
```gdscript
options.neighbor_mode = TileMapPathGraphOptions.NEIGHBOR_MODE_SIDES_AND_CORNERS
options.diagonal_mode = AStarGrid2D.DIAGONAL_MODE_AT_LEAST_ONE_WALKABLE
graph.update_all()
```

**C#**
```csharp
options.NeighborMode = TileMapPathGraphOptions.NeighborModeEnum.SidesAndCorners;
options.DiagonalMode = AStarGrid2D.DiagonalModeEnum.AtLeastOneWalkable;
_graph.UpdateAll();
```

**C++ (GDExtension)**
```cpp
options->set_neighbor_mode(TileMapPathGraphOptions::NEIGHBOR_MODE_SIDES_AND_CORNERS);
options->set_diagonal_mode(AStarGrid2D::DIAGONAL_MODE_AT_LEAST_ONE_WALKABLE);
graph->update_all();
```

## Costs and walls from code

When the rule is more than a painted value, extend `TileMapPathGraph` and override `_is_cell_blocked()` and `_get_cell_cost()`. They get the cell and its `TileData` (`null` for empty cells) and replace the data-layer logic. They run for every cell at `update_all()`, so keep them fast. Create the subclass with `new()` and `set_layer()`; the static `create()` makes a plain `TileMapPathGraph`.

**GDScript**
```gdscript
class_name RiverGraph extends TileMapPathGraph

func _is_cell_blocked(cell: Vector2i, tile_data: TileData) -> bool:
	return tile_data == null or tile_data.terrain == 2 # Deep water.

func _get_cell_cost(cell: Vector2i, tile_data: TileData) -> float:
	return 2.0 if tile_data and tile_data.terrain == 1 else 1.0 # Shallow water is slow.

# Usage:
var river_graph := RiverGraph.new()
river_graph.set_layer(ground)
river_graph.update_all()
```

**C#**
```csharp
public partial class RiverGraph : TileMapPathGraph
{
    public override bool _IsCellBlocked(Vector2I cell, TileData tileData)
    {
        return tileData == null || tileData.Terrain == 2; // Deep water.
    }

    public override float _GetCellCost(Vector2I cell, TileData tileData)
    {
        return tileData != null && tileData.Terrain == 1 ? 2.0f : 1.0f; // Shallow water is slow.
    }
}
```

**C++ (GDExtension)**
```cpp
class RiverGraph : public TileMapPathGraph {
	GDCLASS(RiverGraph, TileMapPathGraph);

protected:
	static void _bind_methods() {}

public:
	bool _is_cell_blocked(const Vector2i &p_cell, TileData *p_tile_data) const override {
		return p_tile_data == nullptr || p_tile_data->get_terrain() == 2;
	}
	double _get_cell_cost(const Vector2i &p_cell, TileData *p_tile_data) const override {
		return p_tile_data && p_tile_data->get_terrain() == 1 ? 2.0 : 1.0;
	}
};
```

## Large maps

- Build once at load, then use `update_cells()`.
- Square maps: `graph.get_astar_grid().jumping_enabled = true` speeds up long paths on open, uniform-cost maps (jump point search ignores costs).
- Pass `allow_partial_path = true` to get the way to the closest reachable cell when the goal is walled off.
- The graph covers the used rect, also its empty cells: a few far-away cells make the graph large.
- Hexagon and other graph-backend maps use several times the memory of square maps. Build time, memory and query time for 400×400 maps are not measured yet.

## Further

See what the graph sees, in the editor and in the game: [Tile Map Path Graph Debug](Tile-Map-Path-Graph-Debug).

### Reference

- Debug overlay in the TileMap editor and at runtime: [Tile Map Path Graph Debug](Tile-Map-Path-Graph-Debug)
- Classes: [TileMapPathGraph](Class-TileMapPathGraph), [TileMapPathGraphOptions](Class-TileMapPathGraphOptions), [TileMapLayer](Class-TileMapLayer), [TileSet](Class-TileSet)
- Issues: [#262](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/262) (decision), [#282](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/282), [#283](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/283) (debug overlay)
- Test project: [`tile-map-pathfinding`](https://github.com/TruelyMostWanted/godot-custom-build-project/tree/main/godot-project/tile-map-pathfinding)

### Platforms

All platforms, including the Web. Building and queries run on the calling thread and need no threads. Needs the tilemap module (not in builds with `disable_2d`).

### Limitations

- One layer per graph. Combining a ground and a building layer, unit sizes and clearance are not covered.
- No automatic update: call `update_cells()` or `update_all()` after changing cells.
- Not thread-safe: build and query on one thread, like `AStar2D`.
- On stacked and stairs isometric maps, corner steps ignore `diagonal_mode` (they are always allowed).
- Cells must stay within -32768 to 32767 per coordinate on the graph backend (the range a `TileMapLayer` saves).
- Positions of `get_astar_grid()` are in cell units; use `get_point_path()` for local positions.

Issue: #282
