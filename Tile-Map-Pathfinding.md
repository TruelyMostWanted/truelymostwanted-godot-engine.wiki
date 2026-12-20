# Tile Map Pathfinding

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#282](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/282) [#283](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/283) [!309](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/309) [!310](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/310) [!326](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/326)

Find paths on a `TileMapLayer` without writing a graph yourself. `TileMapPathGraph` builds the pathfinding graph from the painted cells: neighbors follow the tile shape, walls and costs come from custom data that you paint in the TileSet editor, and a changed cell is updated on its own instead of rebuilding the whole map. It works on square, isometric, half-offset and hexagon maps.

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Grid pathfinding in 6 steps](#grid-pathfinding-in-6-steps)<br>
3\. [Update the graph when cells change](#update-the-graph-when-cells-change)<br>
4\. [Keep the graph up to date while painting](#keep-the-graph-up-to-date-while-painting)<br>
5\. [Diagonal steps and corner cutting](#diagonal-steps-and-corner-cutting)<br>
6\. [Costs and walls from code](#costs-and-walls-from-code)<br>
7\. [Neighbor masks (blocked and one-way edges)](#neighbor-masks-blocked-and-one-way-edges)<br>
&emsp;7.1\. [Paint the exits of a tile in the TileSet editor](#paint-the-exits-of-a-tile-in-the-tileset-editor)<br>
8\. [Large maps](#large-maps)<br>
9\. [Further](#further)<br>
&emsp;9.1\. [Reference](#reference)<br>
&emsp;9.2\. [Platforms](#platforms)<br>
&emsp;9.3\. [Limitations](#limitations)<br>
10\. [Measurements](#measurements)<br>
&emsp;10.1\. [Automatic update](#automatic-update)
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

## Keep the graph up to date while painting

Set `auto_update` on the options and the graph follows its layer. `TileMapLayer` collects every changed cell and handles them once per frame in its own update pass (the pass that calls `_update_cells()`). With `auto_update`, the layer hands that list to the graph, which runs one `update_cells()` and emits `updated` once. A paint stroke, a fill or a loop of `set_cell()` calls is one pass, so one update, and a frame without a change costs nothing. A hidden or disabled layer still updates its graph, so a hidden logic layer works too.

**GDScript**
```gdscript
options.auto_update = true
ground.set_cell(Vector2i(4, 2), 0, Vector2i(1, 0)) # A wall tile where the door was.
await get_tree().process_frame # The layer's update pass hands the changed cell to the graph.
print(walk(Vector2i(0, 2), Vector2i(7, 2)))
```

**C#**
```csharp
options.AutoUpdate = true;
_ground.SetCell(new Vector2I(4, 2), 0, new Vector2I(1, 0)); // A wall tile where the door was.
await ToSignal(GetTree(), SceneTree.SignalName.ProcessFrame); // The layer's update pass hands the changed cell to the graph.
GD.Print(string.Join(", ", Walk(new Vector2I(0, 2), new Vector2I(7, 2))));
```

**C++ (GDExtension)**
```cpp
options->set_auto_update(true);
ground->set_cell(Vector2i(4, 2), 0, Vector2i(1, 0)); // The graph follows in the next update pass of the layer.
```

- `auto_update` is `false` by default, so existing code is unchanged.
- The graph must be built once (`create()` or `update_all()`); the pass only updates a built graph. A tile placed outside the built region rebuilds the graph, as in `update_cells()`.
- Saving needs no step: the graph is built from the tile data. The path graph overlay of the TileMap editor follows the painting the same way.
- The pass runs only while the layer is enabled and visible in the tree. Call `update_internals()` on the layer to run it at once, for example in a test.
- Masks from `set_cell_neighbors()` last until their cell is part of a pass again.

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

## Neighbor masks (blocked and one-way edges)

A blocked cell stops every step into it. A neighbor mask is finer: it says towards which neighbors a cell can be left, so you can build a fence between two walkable cells (a wall on one edge) or a ledge you can jump down but not climb up (a one-way edge).

**Data model:** one byte per cell. Bit `i` is the `i`-th existing neighbor of the tile shape, in `TileSet.CellNeighbor` order. A step from a cell to a neighbor is only taken when the cell has the bit of that neighbor. `0xFF` (`TileMapPathGraph.NEIGHBORS_ALL`) is the default of every cell, so a map without masks finds the same paths as before.

| Bit | Value | Square and diamond isometric | Half-offset square, hexagon |
|---|---|---|---|
| 0 | 1 | right | 1st side |
| 1 | 2 | bottom right (corner) | 2nd side |
| 2 | 4 | bottom | 3rd side |
| 3 | 8 | bottom left (corner) | 4th side |
| 4 | 16 | left | 5th side |
| 5 | 32 | top left (corner) | 6th side |
| 6 | 64 | top | unused |
| 7 | 128 | top right (corner) | unused |

Do not count bits yourself: `get_neighbor_bit(TileSet.CELL_NEIGHBOR_TOP_SIDE)` returns the bit of a neighbor for the TileSet of your map (`0` if the shape has no such neighbor), and `get_bit_neighbor()` is the reverse. Corner bits only count with `NEIGHBOR_MODE_SIDES_AND_CORNERS`.

The mask of a cell comes from three sources, each one replacing the one before:

1. **Data layer:** `TileMapPathGraphOptions.neighbors_data_layer` names an `int` custom data layer of the TileSet; it defaults to the project setting `navigation/path_graph/neighbors_data_layer` (`path_neighbors`). [Paint the exits per tile with arrows](#paint-the-exits-of-a-tile-in-the-tileset-editor), for example a fence tile without the bit towards the fence. `0` is the value of unpainted tiles and means "all exits".
2. **Painted cells:** in the TileMap editor, [click the arrows of a cell](Tile-Map-Path-Graph-Debug#neighbors-edit-exits-in-the-editor). The masks are stored on the `TileMapLayer` as metadata `path_graph_neighbors` (a `Dictionary` of cell to mask, only the painted cells), saved with the scene and read on every build. A painted mask replaces the data layer mask of that cell.
3. **Run time:** `set_cell_neighbors(cell, mask)` for doors and bridges. The value lasts until `update_cells()` or `update_all()` reads the sources of that cell again.

Notes on the sources:

- **Data layer 0 = all exits.** The value of an unpainted tile is `0`, so `0` in the data layer means "all exits", never "no exits". To give a tile no exits, paint its cell in the editor with all arrows closed (a painted `0` means no exits).
- **Masks are bit-ordered per tile shape.** If you change the TileSet shape (for example square to hexagon), a stored mask keeps its bits, but they now mean other neighbors. Repaint or convert the masks after changing the shape.
- **Painted masks equal to the tile's own mask are not stored.** Closing and reopening an exit in the editor leaves the metadata as it was; an empty metadata is removed.
- `get_cell_neighbors()` returns `0` before the first build with `update_all()`, because the graph has no cells yet; `set_cell_neighbors()` needs a build too.
- `set_cell_neighbors()` emits `updated` once per call, also in a loop over many cells. Connect to it with care, or batch the changes in a data layer.

**Door:** close the east edge between two cells. A wall needs the bit cleared on both sides.

**GDScript**
```gdscript
var east := graph.get_neighbor_bit(TileSet.CELL_NEIGHBOR_RIGHT_SIDE)
var west := graph.get_neighbor_bit(TileSet.CELL_NEIGHBOR_LEFT_SIDE)
graph.set_cell_neighbors(room, graph.get_cell_neighbors(room) & ~east)
graph.set_cell_neighbors(hall, graph.get_cell_neighbors(hall) & ~west)
```

**C#**
```csharp
var east = _graph.GetNeighborBit(TileSet.CellNeighbor.RightSide);
var west = _graph.GetNeighborBit(TileSet.CellNeighbor.LeftSide);
_graph.SetCellNeighbors(room, _graph.GetCellNeighbors(room) & ~east);
_graph.SetCellNeighbors(hall, _graph.GetCellNeighbors(hall) & ~west);
```

**C++ (GDExtension)**
```cpp
int64_t east = graph->get_neighbor_bit(TileSet::CELL_NEIGHBOR_RIGHT_SIDE);
int64_t west = graph->get_neighbor_bit(TileSet::CELL_NEIGHBOR_LEFT_SIDE);
graph->set_cell_neighbors(room, (int64_t)graph->get_cell_neighbors(room) & ~east);
graph->set_cell_neighbors(hall, (int64_t)graph->get_cell_neighbors(hall) & ~west);
```

Open it again with `graph.set_cell_neighbors(room, TileMapPathGraph.NEIGHBORS_ALL)` (and the same for `hall`).

**Ledge:** `low` lies below `high`. Units step down from `high` to `low`, but the way back up is closed, so only `low` loses its top bit.

**GDScript**
```gdscript
var up := graph.get_neighbor_bit(TileSet.CELL_NEIGHBOR_TOP_SIDE)
graph.set_cell_neighbors(low, graph.get_cell_neighbors(low) & ~up)
```

**C#**
```csharp
var up = _graph.GetNeighborBit(TileSet.CellNeighbor.TopSide);
_graph.SetCellNeighbors(low, _graph.GetCellNeighbors(low) & ~up);
```

**C++ (GDExtension)**
```cpp
int64_t up = graph->get_neighbor_bit(TileSet::CELL_NEIGHBOR_TOP_SIDE);
graph->set_cell_neighbors(low, (int64_t)graph->get_cell_neighbors(low) & ~up);
```

Use the data layer when the exits belong to the tile (a fence or cliff tile). A layer named like the project setting needs no option at all; any other name is set on the options:

**GDScript**
```gdscript
options.neighbors_data_layer = "exits" # An int custom data layer; 0 = all exits.
graph.update_all()
```

**C#**
```csharp
options.NeighborsDataLayer = "exits"; // An int custom data layer; 0 = all exits.
_graph.UpdateAll();
```

**C++ (GDExtension)**
```cpp
options->set_neighbors_data_layer("exits"); // An int custom data layer; 0 = all exits.
graph->update_all();
```

**How the backends use it**

- **Grid backend (square and diamond isometric):** each tile mask is translated into an `AStarGrid2D` mask (`AStarGrid2D.set_point_neighbors()`), which needs no extra memory per cell. In the diagonal modes `DIAGONAL_MODE_AT_LEAST_ONE_WALKABLE` and `DIAGONAL_MODE_ONLY_IF_NO_OBSTACLES`, a side a cell cannot be left towards counts as an obstacle for the diagonal steps next to it, like a solid neighbor: a wall on the top edge also blocks the top-left and top-right steps.
- **Graph backend (stacked and stairs isometric, half-offset, hexagon):** every allowed exit becomes a one-way connection of the `AStar2D`; two allowed exits between a cell and its neighbor are one two-way segment, so a map without masks has the same graph as before. A closed side does not block the diagonal steps next to it here, only the bit of the edge itself counts.

The two backends differ in this one point: on the grid backend a closed side blocks the adjacent diagonal steps in the diagonal modes `AT_LEAST_ONE_WALKABLE` and `ONLY_IF_NO_OBSTACLES`, on the graph backend it does not.

Masks need `jumping_enabled = false` on the grid backend (jump point search only checks the masks of the expanded cell, not of the cells it jumps over). `AStarGrid2D` prints a warning once when masks are set and jumping is on. `TileMapPathGraph` never turns jumping on itself.

Masks and costs combine: a mask only removes edges, the cost of entering the target cell still applies. A blocked cell stays blocked whatever its mask says.

### Paint the exits of a tile in the TileSet editor

1. In the inspector of the TileSet, add a custom data layer named `path_neighbors` (the project setting `navigation/path_graph/neighbors_data_layer` changes the name) with the type `int`.
2. Open the TileSet editor, tab **Paint**, and pick `path_neighbors` in the property list. Instead of a number, every tile shows one arrow per exit of the tile shape (4 sides and 4 corners on square and diamond tiles, 6 sides on hexagon and half-offset tiles).
3. **Click an arrow** to toggle that exit: a green arrow is open, an orange bar is closed. **Shift+click** the tile to open all exits again. The last open exit cannot be closed; use the `blocked` layer for a tile that nobody enters.
4. Paint the fence tile on the map. The graph reads the mask of the tile; a cell painted in the TileMap editor still wins.

The editor stores the plain number (`247` is all exits but bit 3, `0` is all exits), so scripts and the inspector see the same value. It works for alternative tiles too, and every click is one undo step.

The Paint tab with the property `blocked` shows a tick on every blocked tile (the sea). With `path_neighbors` the arrows appear on the tiles; the grass tile has four closed exits (orange bars), the yellow tile one.

![TileSet editor, Paint tab, property blocked on the square TileSet: the blue tile is ticked](images/Tile-Map-Pathfinding/tileset-paint-blocked-square.png)

![TileSet editor, Paint tab, property path_neighbors on the square TileSet: green arrows for open exits, orange bars for closed exits](images/Tile-Map-Pathfinding/tileset-paint-exits-square.png)

An isometric TileSet (diamond tiles, sand walkable, sea blocked) has 4 sides and 4 corners per tile, drawn the same way:

![TileSet editor, Paint tab, property blocked on the isometric sand and sea TileSet: only the sea tile is ticked](images/Tile-Map-Pathfinding/tileset-paint-blocked-iso.png)

![TileSet editor, Paint tab, property path_neighbors on the isometric TileSet: arrows on the diamond tiles, orange bars for the closed exits](images/Tile-Map-Pathfinding/tileset-paint-exits-iso.png)

The [path graph overlay](Tile-Map-Path-Graph-Debug#isometric-example-sand-and-sea) shows the result on the isometric map.

## Large maps

- Build once at load, then use `update_cells()`.
- Square maps: `graph.get_astar_grid().jumping_enabled = true` speeds up long paths on open, uniform-cost maps (jump point search ignores costs and [neighbor masks](#neighbor-masks-blocked-and-one-way-edges)).
- Pass `allow_partial_path = true` to get the way to the closest reachable cell when the goal is walled off.
- The graph covers the used rect, also its empty cells: a few far-away cells make the graph large.
- Hexagon and other graph-backend maps use several times the memory of square maps. Build time, memory and query time for 400×400 maps: see [Measurements](#measurements).

## Further

See what the graph sees, in the editor and in the game: [Tile Map Path Graph Debug](Tile-Map-Path-Graph-Debug).

### Reference

- Debug overlay in the TileMap editor and at runtime: [Tile Map Path Graph Debug](Tile-Map-Path-Graph-Debug)
- Classes: [TileMapPathGraph](Class-TileMapPathGraph), [TileMapPathGraphOptions](Class-TileMapPathGraphOptions), `AStarGrid2D` ([Godot docs](https://docs.godotengine.org/en/stable/classes/class_astargrid2d.html), new `Neighbors` flags and `set_point_neighbors()`), [TileMapLayer](Class-TileMapLayer), [TileSet](Class-TileSet)
- Issues: [#262](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/262) (decision), [#282](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/282), [#283](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/283) (debug overlay), [#512](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/512) (neighbor masks)
- Test project: [`tile-map-pathfinding`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/tile-map-pathfinding)

### Platforms

All platforms, including the Web. Building and queries run on the calling thread and need no threads. Neighbor masks cost one byte per cell on the graph backend and nothing extra on the grid backend; painted masks are saved with the scene and need no files. Needs the tilemap module (not in builds with `disable_2d`).

### Limitations

- One layer per graph. Combining a ground and a building layer, unit sizes and clearance are not covered.
- The graph updates on its own only with `auto_update`; without it, call `update_cells()` or `update_all()` after changing cells.
- Not thread-safe: build and query on one thread, like `AStar2D`.
- On stacked and stairs isometric maps, corner steps ignore `diagonal_mode` (they are always allowed).
- Cells must stay within -32768 to 32767 per coordinate on the graph backend (the range a `TileMapLayer` saves).
- Positions of `get_astar_grid()` are in cell units; use `get_point_path()` for local positions.
- Neighbor masks are not honored by jump point search (`AStarGrid2D.jumping_enabled`); keep jumping off on maps with masks.
- A run-time mask from `set_cell_neighbors()` is overwritten when `update_cells()` or `update_all()` reads that cell again; set it again afterwards, or paint the mask in the editor or the data layer.

Issue: #282, #512

## Measurements

Windows 11, editor build (mono, dev), `benchmark.tscn` of the test project, 400×400 map with walls every 20 columns. "With masks": a ledge tile in every 10th cell of every 10th row (data layer) plus 1600 painted cells.

| Backend | Map | Build | Memory | Path query | update_cells (100) |
|---|---|---|---|---|---|
| grid | square | 62.1 ms | 11.9 MB | 9.60 ms | 0.07 ms |
| grid | square, neighbor masks | 66.9 ms | 11.9 MB | 9.39 ms | 0.10 ms |
| graph | hexagon | 476.2 ms | 87.1 MB | 74.00 ms | 0.57 ms |
| graph | hexagon, neighbor masks | 429.1 ms | 87.1 MB | 69.72 ms | 0.62 ms |

### Automatic update

`auto_update` runs one `update_cells()` per update pass of the layer. Expected values come from the baseline above (build 62.1 ms and 476.2 ms for 160,000 cells; `update_cells` of 100 cells 0.07 ms and 0.57 ms); the unit test "Measurements of update_cells() and auto_update on 400x400 cells" of the engine prints the measured values.

| Case | Expected | Measured |
|---|---|---|
| grid, square: 1,000-cell batch | about 0.4 ms (< 1 ms) | pending |
| graph, hexagon: 1,000-cell batch | about 3 ms (< 6 ms) | pending |
| frame without a change | 0 ms extra | pending |

The mask costs no memory in `AStarGrid2D` (it uses the padding of `Point`); the graph keeps 1 byte per cell (160 KB here).
