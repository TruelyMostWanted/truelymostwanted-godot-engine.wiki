# TileMapPathGraphOptions

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#282](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/282)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Settings of a [TileMapPathGraph](Class-TileMapPathGraph): neighbors, corner cutting, costs and blocked cells.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Enumerations](#enumerations)<br>
&emsp;3.1\. [enum NeighborMode](#enum-neighbormode)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [auto_update](#auto_update)<br>
&emsp;4.2\. [blocked_data_layer](#blocked_data_layer)<br>
&emsp;4.3\. [cost_data_layer](#cost_data_layer)<br>
&emsp;4.4\. [default_cost](#default_cost)<br>
&emsp;4.5\. [diagonal_mode](#diagonal_mode)<br>
&emsp;4.6\. [empty_cells_blocked](#empty_cells_blocked)<br>
&emsp;4.7\. [neighbor_mode](#neighbor_mode)<br>
&emsp;4.8\. [neighbors_data_layer](#neighbors_data_layer)<br>
5\. [Example](#example)<br>
6\. [Guides](#guides)
<!-- /toc -->

## Description

Describes how a [TileMapPathGraph](Class-TileMapPathGraph) turns the cells of a [TileMapLayer](Class-TileMapLayer) into a pathfinding graph. As a [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) it can be saved and edited in the inspector.

Costs and blocked cells come from custom data layers of the [TileSet](Class-TileSet), given by name. Paint them in the TileSet editor: add a custom data layer of type `bool` (for example `"blocked"`) and one of type `float` (for example `"cost"`), then set the values per tile. An `int` custom data layer (`neighbors_data_layer`) holds the exits of a tile as a neighbor mask.

Changes take effect at the next [`TileMapPathGraph.update_all()`](Class-TileMapPathGraph#update_all).

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `bool` | [auto_update](#auto_update) | `false` |
| 0.1.0 | `String` | [blocked_data_layer](#blocked_data_layer) | `""` |
| 0.1.0 | `String` | [cost_data_layer](#cost_data_layer) | `""` |
| 0.1.0 | `float` | [default_cost](#default_cost) | `1.0` |
| 0.1.0 | `AStarGrid2D.DiagonalMode` | [diagonal_mode](#diagonal_mode) | `3` |
| 0.1.0 | `bool` | [empty_cells_blocked](#empty_cells_blocked) | `true` |
| 0.1.0 | `NeighborMode` | [neighbor_mode](#neighbor_mode) | `0` |
| 0.1.0 | `String` | [neighbors_data_layer](#neighbors_data_layer) | `"path_neighbors"` |

## Enumerations

### enum NeighborMode

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.1.0 | `NEIGHBOR_MODE_SIDES` | 0 | Steps only across the sides of a cell: 4 neighbors on square and isometric maps, 6 on half-offset and hexagon maps. |
| 0.1.0 | `NEIGHBOR_MODE_SIDES_AND_CORNERS` | 1 | Steps across sides and corners: 8 neighbors on square and isometric maps, controlled by `diagonal_mode`. Half-offset and hexagon maps have no corner neighbors and keep 6. |
| 0.1.0 | `NEIGHBOR_MODE_MAX` | 2 | Represents the size of the `NeighborMode` enum. |

## Property Descriptions

### auto_update
`bool` **auto_update** = `false`
- `void set_auto_update(value: bool)`
- `bool is_auto_update()`

If `true`, the [TileMapPathGraph](Class-TileMapPathGraph) follows its [TileMapLayer](Class-TileMapLayer): the layer's own deferred update pass (the one that calls `_update_cells()`) hands the changed cells to the graph, which runs one [`update_cells()`](Class-TileMapPathGraph#update_cells) and emits [`updated`](Class-TileMapPathGraph#updated) once per pass. Painting a stroke or filling an area is one pass, so one update. A frame without a change costs nothing. The graph follows the layer also while the layer is hidden or disabled (for example a hidden logic layer), as long as it is inside the tree and has a TileSet. Cells that the layer's `_update_cells()` changes in the same pass reach the graph too.

The graph must have been built once with `update_all()` (or `create()`). Masks set with [`set_cell_neighbors()`](Class-TileMapPathGraph#set_cell_neighbors) stay until the cell is part of a pass again.

**GDScript**
```gdscript
var options = TileMapPathGraphOptions.new()
options.auto_update = true
```

**C#**
```csharp
var options = new TileMapPathGraphOptions();
options.AutoUpdate = true;
```

### blocked_data_layer
`String` **blocked_data_layer** = `""`
- `void set_blocked_data_layer(value: String)`
- `String get_blocked_data_layer()`

Name of the [TileSet](Class-TileSet) custom data layer that marks blocked tiles. Its value is read as `bool`: `true` blocks the cell. Empty means no tile is blocked by data. An unknown name prints a warning at [`TileMapPathGraph.update_all()`](Class-TileMapPathGraph#update_all).

### cost_data_layer
`String` **cost_data_layer** = `""`
- `void set_cost_data_layer(value: String)`
- `String get_cost_data_layer()`

Name of the [TileSet](Class-TileSet) custom data layer with the cost of entering a cell, read as `float`. A value of `0` or less means "not set" (unpainted custom data is `0`) and uses `default_cost`. Empty means every cell costs `default_cost`. An unknown name prints a warning at [`TileMapPathGraph.update_all()`](Class-TileMapPathGraph#update_all).

### default_cost
`float` **default_cost** = `1.0`
- `void set_default_cost(value: float)`
- `float get_default_cost()`

Cost of entering a cell without a cost value, including walkable empty cells. Can't be negative.

### diagonal_mode
`AStarGrid2D.DiagonalMode` **diagonal_mode** = `3`
- `void set_diagonal_mode(value: AStarGrid2D.DiagonalMode)`
- `AStarGrid2D.DiagonalMode get_diagonal_mode()`

When corner steps are allowed, with `neighbor_mode` set to `NEIGHBOR_MODE_SIDES_AND_CORNERS`. The default `AStarGrid2D.DIAGONAL_MODE_ONLY_IF_NO_OBSTACLES` never cuts the corner of a blocked cell.

**Note:** Applies to the grid backend (square and diamond isometric maps). On the graph backend only stacked and stairs isometric layouts have corners; they are always connected.

### empty_cells_blocked
`bool` **empty_cells_blocked** = `true`
- `void set_empty_cells_blocked(value: bool)`
- `bool is_empty_cells_blocked()`

If `true`, cells without a tile inside the used rect of the layer are blocked. If `false`, they are walkable at `default_cost`.

### neighbor_mode
`NeighborMode` **neighbor_mode** = `0`
- `void set_neighbor_mode(value: NeighborMode)`
- `NeighborMode get_neighbor_mode()`

Which neighbors a cell is connected to. See `NeighborMode`.

### neighbors_data_layer
`String` **neighbors_data_layer** = `"path_neighbors"`
- `void set_neighbors_data_layer(value: String)`
- `String get_neighbors_data_layer()`

Name of an integer custom data layer of the [TileSet](Class-TileSet) with the exits of each tile, a mask of [`TileMapPathGraph.Neighbors`](Class-TileMapPathGraph#enum-neighbors) (for example a fence tile without the exit towards the fence). The default is the project setting `navigation/path_graph/neighbors_data_layer`. In the TileSet editor, an `int` layer with that name is painted with arrows: click toggles one exit, Shift+click sets all exits. `0`, the value of unpainted tiles, means all exits. Cells painted in the editor (layer metadata `path_graph_neighbors`) replace this mask, see [`TileMapPathGraph.set_cell_neighbors()`](Class-TileMapPathGraph#set_cell_neighbors). If the [TileSet](Class-TileSet) has no layer with this name, every tile has all exits; a warning is printed only for a name other than the project setting. Options saved before this default existed (with the implicit empty value) load with the project setting's name; that only changes paths if the TileSet has a layer with that name.

**GDScript**
```gdscript
var options = TileMapPathGraphOptions.new()
options.neighbors_data_layer = "exits"
```

**C#**
```csharp
var options = new TileMapPathGraphOptions();
options.NeighborsDataLayer = "exits";
```

**C++ (GDExtension)**
```cpp
Ref<TileMapPathGraphOptions> options;
options.instantiate();
options->set_neighbors_data_layer("exits");
```

## Example

**GDScript**
```gdscript
var options = TileMapPathGraphOptions.new()
options.neighbor_mode = TileMapPathGraphOptions.NEIGHBOR_MODE_SIDES_AND_CORNERS
options.blocked_data_layer = "blocked"
options.cost_data_layer = "cost"
var graph = TileMapPathGraph.create($Ground, options)
```

**C#**
```csharp
var options = new TileMapPathGraphOptions();
options.NeighborMode = TileMapPathGraphOptions.NeighborModeEnum.SidesAndCorners;
options.BlockedDataLayer = "blocked";
options.CostDataLayer = "cost";
var graph = TileMapPathGraph.Create(GetNode<TileMapLayer>("Ground"), options);
```

**C++ (GDExtension)**
```cpp
Ref<TileMapPathGraphOptions> options;
options.instantiate();
options->set_neighbor_mode(TileMapPathGraphOptions::NEIGHBOR_MODE_SIDES_AND_CORNERS);
options->set_blocked_data_layer("blocked");
options->set_cost_data_layer("cost");
Ref<TileMapPathGraph> graph = TileMapPathGraph::create(ground, options);
```

## Guides

- [Guide: Tile Map Pathfinding](Tile-Map-Pathfinding)
