# TileMapPathGraphOptions

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

Settings of a [TileMapPathGraph](Class-TileMapPathGraph): neighbors, corner cutting, costs and blocked cells.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Enumerations](#enumerations)<br>
&emsp;4.1\. [NeighborMode](#neighbormode)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [blocked_data_layer](#blocked_data_layer)<br>
&emsp;5.2\. [cost_data_layer](#cost_data_layer)<br>
&emsp;5.3\. [default_cost](#default_cost)<br>
&emsp;5.4\. [diagonal_mode](#diagonal_mode)<br>
&emsp;5.5\. [empty_cells_blocked](#empty_cells_blocked)<br>
&emsp;5.6\. [neighbor_mode](#neighbor_mode)
<!-- /toc -->

## Description

Describes how a `TileMapPathGraph` turns the cells of a `TileMapLayer` into a pathfinding graph. As a Resource it can be saved as `.tres` and edited in the Inspector.

Costs and blocked cells come from custom data layers of the `TileSet`, given by name. Add a custom data layer of type `bool` (for example `"blocked"`) and one of type `float` (for example `"cost"`) to the TileSet, then paint the values per tile in the TileSet editor. Changes take effect at the next `TileMapPathGraph.update_all()`.

**GDScript**
```gdscript
var options := TileMapPathGraphOptions.new()
options.neighbor_mode = TileMapPathGraphOptions.NEIGHBOR_MODE_SIDES_AND_CORNERS
options.blocked_data_layer = "blocked"
options.cost_data_layer = "cost"
var graph := TileMapPathGraph.create($Ground, options)
```

**C#**
```csharp
var options = new TileMapPathGraphOptions
{
    NeighborMode = TileMapPathGraphOptions.NeighborModeEnum.SidesAndCorners,
    BlockedDataLayer = "blocked",
    CostDataLayer = "cost",
};
TileMapPathGraph graph = TileMapPathGraph.Create(GetNode<TileMapLayer>("Ground"), options);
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

## Tutorials

- [Guide: Tile Map Pathfinding](Tile-Map-Pathfinding)

## Properties

| Type | Name | Default |
|---|---|---|
| `String` | [blocked_data_layer](#blocked_data_layer) | `""` |
| `String` | [cost_data_layer](#cost_data_layer) | `""` |
| `float` | [default_cost](#default_cost) | `1.0` |
| `AStarGrid2D.DiagonalMode` | [diagonal_mode](#diagonal_mode) | `3` (`DIAGONAL_MODE_ONLY_IF_NO_OBSTACLES`) |
| `bool` | [empty_cells_blocked](#empty_cells_blocked) | `true` |
| `NeighborMode` | [neighbor_mode](#neighbor_mode) | `0` (`NEIGHBOR_MODE_SIDES`) |

## Enumerations

### NeighborMode

C#: `TileMapPathGraphOptions.NeighborModeEnum` (`Sides`, `SidesAndCorners`).

| Constant | Value | Description |
|---|---|---|
| `NEIGHBOR_MODE_SIDES` | `0` | Steps only across the sides of a cell: 4 neighbors on square and isometric maps, 6 on half-offset and hexagon maps. |
| `NEIGHBOR_MODE_SIDES_AND_CORNERS` | `1` | Steps across sides and corners: 8 neighbors on square and isometric maps, controlled by `diagonal_mode`. Half-offset and hexagon maps have no corner neighbors and keep 6. |
| `NEIGHBOR_MODE_MAX` | `2` | Size of the enum. |

## Property Descriptions

### blocked_data_layer
`String` **blocked_data_layer** = `""`

Name of the TileSet custom data layer that marks blocked tiles. Its value is read as `bool`: `true` blocks the cell. Empty means no tile is blocked by data. An unknown name prints a warning at `update_all()`.

### cost_data_layer
`String` **cost_data_layer** = `""`

Name of the TileSet custom data layer with the cost of entering a cell, read as `float`. A value of `0` or less means "not set" (unpainted custom data is `0`) and uses `default_cost`. Empty means every cell costs `default_cost`. An unknown name prints a warning at `update_all()`.

### default_cost
`float` **default_cost** = `1.0`

Cost of entering a cell without a cost value, including walkable empty cells. Can't be negative.

### diagonal_mode
`AStarGrid2D.DiagonalMode` **diagonal_mode** = `3`

When corner steps are allowed, with `neighbor_mode` set to `NEIGHBOR_MODE_SIDES_AND_CORNERS`. The default `DIAGONAL_MODE_ONLY_IF_NO_OBSTACLES` never cuts the corner of a blocked cell.

**Note:** Applies to the grid backend (square and diamond isometric maps). On the graph backend only stacked and stairs isometric layouts have corners; they are always connected.

### empty_cells_blocked
`bool` **empty_cells_blocked** = `true`

If `true`, cells without a tile inside the used rect of the layer are blocked. If `false`, they are walkable at `default_cost`.

### neighbor_mode
`NeighborMode` **neighbor_mode** = `0`

Which neighbors a cell is connected to. See [NeighborMode](#neighbormode).
