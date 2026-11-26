# TileMapLayer

**Inherits:** [Node2D](https://docs.godotengine.org/en/stable/classes/class_node2d.html) < [CanvasItem](https://docs.godotengine.org/en/stable/classes/class_canvasitem.html) < [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Node for 2D tile-based maps.

> This page lists only what this engine adds to `TileMapLayer`. Everything else is described in the official [TileMapLayer](https://docs.godotengine.org/en/stable/classes/class_tilemaplayer.html) class reference.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Methods](#methods)<br>
4\. [Method Descriptions](#method-descriptions)<br>
&emsp;4.1\. [convert_cell_coordinates](#convert_cell_coordinates)
<!-- /toc -->

## Description

This engine adds `convert_cell_coordinates()`, which keeps the look of a painted map after `TileSet.tile_layout` or the coordinate system of the TileSet (`swap_x_and_y_axis`, `flip_x`, `flip_y`) changed. See the guide [TileSet Coordinate Axes](TileSet-Coordinate-Axes).

## Tutorials

- [Guide: TileSet-Coordinate-Axes](TileSet-Coordinate-Axes)

## Methods

| Return | Signature |
|---|---|
| `void` | [convert_cell_coordinates](#convert_cell_coordinates)(from_layout: `TileLayout`, from_swap_x_and_y_axis: `bool` = false, from_flip_x: `bool` = false, from_flip_y: `bool` = false) |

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
