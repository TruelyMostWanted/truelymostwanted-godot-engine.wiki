# TileSet Coordinate Axes

Choose in which direction the cell coordinates of a tile map count: swap X and Y, or reverse X or Y. The tiles stay where they are; only the numbering changes. An isometric map can count X towards the bottom right and Y towards the top right, a square map can count Y upwards. It works for every tile shape and layout.

<!-- toc -->
**Contents**

1\. [Introduction](#introduction)<br>
2\. [References](#references)<br>
3\. [What is not covered](#what-is-not-covered)<br>
4\. [Choosing the axes in the Inspector](#choosing-the-axes-in-the-inspector)<br>
5\. [Setting the axes in code](#setting-the-axes-in-code)<br>
6\. [Changing the axes of a painted map](#changing-the-axes-of-a-painted-map)<br>
7\. [Layout coordinates](#layout-coordinates)<br>
8\. [Limitations](#limitations)
<!-- /toc -->

## Introduction

**In one sentence:** `tile_layout` decides along which lines the cells are numbered (rows, stairs or diagonals), and `coordinate_axes` decides which way X and Y point along those lines.

Without this setting, the direction of X and Y is fixed by `tile_shape`, `tile_offset_axis` and `tile_layout`. For an isometric TileSet with a horizontal offset axis:

| `tile_layout` | +X | +Y |
|---|---|---|
| Stacked | right | half a row down, alternating right and left |
| Stairs Right | right | down right |
| Stairs Down | down right | down |
| Diamond Right | up right | down right |
| Diamond Down | down right | down left |

`coordinate_axes` turns these directions around:

| `coordinate_axes` | X counts … | Y counts … |
|---|---|---|
| Default | as above | as above |
| Flip X | the other way | as above |
| Flip Y | as above | the other way |
| Flip X and Y | the other way | the other way |
| Swap | where Y counted | where X counted |
| Swap and Flip X | where Y counted, the other way | where X counted |
| Swap and Flip Y | where Y counted | where X counted, the other way |
| Swap and Flip X and Y | where Y counted, the other way | where X counted, the other way |

Everything follows: `TileMapLayer.set_cell()`, `get_cell_*()`, `local_to_map()`, `map_to_local()`, `get_neighbor_cell()`, terrains, patterns and the TileMap editor tools. Neighbor names such as `CELL_NEIGHBOR_RIGHT_SIDE` stay relative to the screen.

## References

- Classes: [TileSet](Class-TileSet), [TileMapLayer](Class-TileMapLayer)
- Issue: [#228](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/228)
- Test project: [`228-feature-tile-coordinate-axes`](https://github.com/TruelyMostWanted/godot-custom-build-project/tree/main/godot-project/228-feature-tile-coordinate-axes) (two TileSets and two painted example scenes)

## What is not covered

- No grid math helpers yet (distance between cells, cells in a radius, line between cells).
- No new tile shapes. An octagon grid needs octagons and squares, which `TileSet` cannot describe.

## Choosing the axes in the Inspector

Select the TileSet and set **Coordinate Axes** next to **Tile Shape**, **Tile Layout** and **Tile Offset Axis**.

![Inspector of a TileSet: Tile Shape Isometric, Tile Layout Diamond Right, Coordinate Axes Swap](images/TileSet-Coordinate-Axes/insp-tileset-coordinate-axes.png)

With the grid shown, the TileMap editor draws two arrows at cell `(0, 0)`: red for +X, green for +Y. In the example scenes, the origin is yellow, the +X row red and the +Y row green.

Isometric, **Diamond Right** with **Swap**: +X goes down right, +Y goes up right.

![TileMap editor with an isometric grid: the red +X row goes down right, the green +Y row up right](images/TileSet-Coordinate-Axes/editor-isometric-swap-axes.png)

Square with **Flip Y**: +Y goes up.

![TileMap editor with a square grid: the red +X row goes right, the green +Y row goes up](images/TileSet-Coordinate-Axes/editor-square-flip-y.png)

## Setting the axes in code

**GDScript**
```gdscript
var tile_set := TileSet.new()
tile_set.tile_shape = TileSet.TILE_SHAPE_ISOMETRIC
tile_set.tile_layout = TileSet.TILE_LAYOUT_DIAMOND_RIGHT
tile_set.coordinate_axes = TileSet.COORDINATE_AXES_SWAP
$TileMapLayer.tile_set = tile_set

var cell := $TileMapLayer.local_to_map($TileMapLayer.get_local_mouse_position())
print("Clicked cell: ", cell) # +X towards the bottom right, +Y towards the top right.
```

**C#**
```csharp
var tileSet = new TileSet
{
    TileShape = TileSet.TileShapeEnum.Isometric,
    TileLayout = TileSet.TileLayoutEnum.DiamondRight,
    CoordinateAxes = TileSet.CoordinateAxesEnum.Swap,
};
var layer = GetNode<TileMapLayer>("TileMapLayer");
layer.TileSet = tileSet;

Vector2I cell = layer.LocalToMap(layer.GetLocalMousePosition());
GD.Print("Clicked cell: ", cell);
```

**C++ (GDExtension)**
```cpp
Ref<TileSet> tile_set;
tile_set.instantiate();
tile_set->set_tile_shape(TileSet::TILE_SHAPE_ISOMETRIC);
tile_set->set_tile_layout(TileSet::TILE_LAYOUT_DIAMOND_RIGHT);
tile_set->set_coordinate_axes(TileSet::COORDINATE_AXES_SWAP);
TileMapLayer *layer = get_node<TileMapLayer>("TileMapLayer");
layer->set_tile_set(tile_set);
Vector2i cell = layer->local_to_map(layer->get_local_mouse_position());
```

## Changing the axes of a painted map

Painted cells keep their coordinates. After a change of `tile_layout` or `coordinate_axes`, the same coordinates mean other places, so the map looks different. In the editor, a dialog offers to convert the cells of all layers in the edited scene that use the TileSet; the conversion can be undone. In code, call `convert_cell_coordinates()` with the old values:

**GDScript**
```gdscript
var old_layout := tile_set.tile_layout
var old_axes := tile_set.coordinate_axes
tile_set.coordinate_axes = TileSet.COORDINATE_AXES_FLIP_Y
$TileMapLayer.convert_cell_coordinates(old_layout, old_axes)
```

**C#**
```csharp
var oldLayout = tileSet.TileLayout;
var oldAxes = tileSet.CoordinateAxes;
tileSet.CoordinateAxes = TileSet.CoordinateAxesEnum.FlipY;
GetNode<TileMapLayer>("TileMapLayer").ConvertCellCoordinates(oldLayout, oldAxes);
```

**C++ (GDExtension)**
```cpp
TileSet::TileLayout old_layout = tile_set->get_tile_layout();
TileSet::CoordinateAxes old_axes = tile_set->get_coordinate_axes();
tile_set->set_coordinate_axes(TileSet::COORDINATE_AXES_FLIP_Y);
layer->convert_cell_coordinates(old_layout, old_axes);
```

`TileSet.convert_map_coords()` converts a single cell, for example coordinates stored in a save game.

## Layout coordinates

The coordinates of `tile_layout` alone, before `coordinate_axes`, are called layout coordinates. `map_to_layout_coords()` and `layout_to_map_coords()` convert between both. `TileMapPattern` stores layout coordinates, so a copied pattern keeps its shape whatever the axes are.

**GDScript**
```gdscript
tile_set.coordinate_axes = TileSet.COORDINATE_AXES_SWAP_FLIP_X
print(tile_set.layout_to_map_coords(Vector2i(1, 2))) # (-2, 1)
print(tile_set.map_to_layout_coords(Vector2i(-2, 1))) # (1, 2)
```

**C#**
```csharp
tileSet.CoordinateAxes = TileSet.CoordinateAxesEnum.SwapFlipX;
GD.Print(tileSet.LayoutToMapCoords(new Vector2I(1, 2))); // (-2, 1)
```

**C++ (GDExtension)**
```cpp
tile_set->set_coordinate_axes(TileSet::COORDINATE_AXES_SWAP_FLIP_X);
Vector2i map_coords = tile_set->layout_to_map_coords(Vector2i(1, 2)); // (-2, 1)
```

## Limitations

- Between **Stacked** and **Stacked Offset**, cell centers lie on different grids. Converting between them keeps the shape of the map but moves it by half a cell.
- A TileSet is a shared resource: changing its axes changes every map that uses it. The editor dialog converts the layers of the edited scene only; convert other scenes when you open them, or in code.
- Platforms: all, including the Web. The cost is one integer swap or negation per call.
