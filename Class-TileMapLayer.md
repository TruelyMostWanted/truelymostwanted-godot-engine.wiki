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

This engine adds `convert_cell_coordinates()`, which keeps the look of a painted map after `TileSet.tile_layout` or `TileSet.coordinate_axes` changed. See the guide [TileSet Coordinate Axes](TileSet-Coordinate-Axes).

## Tutorials

- [Guide: TileSet-Coordinate-Axes](TileSet-Coordinate-Axes)

## Methods

| Return | Signature |
|---|---|
| `void` | [convert_cell_coordinates](#convert_cell_coordinates)(from_layout: `TileLayout`, from_axes: `CoordinateAxes`) |

## Method Descriptions

### convert_cell_coordinates
`void` **convert_cell_coordinates**(from_layout: `TileLayout`, from_axes: `CoordinateAxes`)

Moves every cell so the map keeps its look after `TileSet.tile_layout` or `TileSet.coordinate_axes` of `tile_set` changed. `from_layout` and `from_axes` are the values the cells were painted with. See `TileSet.convert_map_coords()`.

**GDScript**
```gdscript
var old_layout = tile_set.tile_layout
var old_axes = tile_set.coordinate_axes
tile_set.coordinate_axes = TileSet.COORDINATE_AXES_SWAP
$TileMapLayer.convert_cell_coordinates(old_layout, old_axes)
```

**C#**
```csharp
var oldLayout = TileSet.TileLayout;
var oldAxes = TileSet.CoordinateAxes;
TileSet.CoordinateAxes = TileSet.CoordinateAxesEnum.Swap;
GetNode<TileMapLayer>("TileMapLayer").ConvertCellCoordinates(oldLayout, oldAxes);
```
