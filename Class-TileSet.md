# TileSet

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Tile library for tilemaps.

> This page lists only what this engine adds to `TileSet`. Everything else is described in the official [TileSet](https://docs.godotengine.org/en/stable/classes/class_tileset.html) class reference.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Enumerations](#enumerations)<br>
&emsp;5.1\. [enum CoordinateAxes](#enum-coordinateaxes)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [coordinate_axes](#coordinate_axes)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [convert_map_coords](#convert_map_coords)<br>
&emsp;7.2\. [layout_to_map_coords](#layout_to_map_coords)<br>
&emsp;7.3\. [map_to_layout_coords](#map_to_layout_coords)
<!-- /toc -->

## Description

This engine adds `coordinate_axes`: the direction in which cell coordinates count, for every tile shape and layout. `tile_layout` decides along which lines the cells are numbered (rows, stairs or diagonals); `coordinate_axes` decides which way X and Y point along those lines. See the guide [TileSet Coordinate Axes](TileSet-Coordinate-Axes).

## Tutorials

- [Guide: TileSet-Coordinate-Axes](TileSet-Coordinate-Axes)

## Properties

| Type | Name | Default |
|---|---|---|
| `CoordinateAxes` | [coordinate_axes](#coordinate_axes) | `0` |

## Methods

| Return | Signature |
|---|---|
| `Vector2i` | [convert_map_coords](#convert_map_coords)(coords: `Vector2i`, from_layout: `TileLayout`, from_axes: `CoordinateAxes`) const |
| `Vector2i` | [layout_to_map_coords](#layout_to_map_coords)(layout_coords: `Vector2i`) const |
| `Vector2i` | [map_to_layout_coords](#map_to_layout_coords)(map_coords: `Vector2i`) const |

## Enumerations

### enum CoordinateAxes

C#: `TileSet.CoordinateaxesEnum` (the enum has the suffix `Enum` because the property `Coordinateaxes` has the same name).

| Constant | Value | Description |
|---|---|---|
| `COORDINATE_AXES_DEFAULT` | 0 | X and Y count as defined by `tile_layout`. |
| `COORDINATE_AXES_FLIP_X` | 1 | X counts the other way. |
| `COORDINATE_AXES_FLIP_Y` | 2 | Y counts the other way. |
| `COORDINATE_AXES_FLIP_XY` | 3 | X and Y count the other way (a half turn). |
| `COORDINATE_AXES_SWAP` | 4 | X counts where Y counted, and Y where X counted. |
| `COORDINATE_AXES_SWAP_FLIP_X` | 5 | X and Y are swapped, then X counts the other way (a quarter turn). |
| `COORDINATE_AXES_SWAP_FLIP_Y` | 6 | X and Y are swapped, then Y counts the other way (a quarter turn the other way). |
| `COORDINATE_AXES_SWAP_FLIP_XY` | 7 | X and Y are swapped, then both count the other way. |
| `COORDINATE_AXES_MAX` | 8 | Represents the size of the `CoordinateAxes` enum. |

## Property Descriptions

### coordinate_axes
`CoordinateAxes` **coordinate_axes** = `0`
- `void set_coordinate_axes(value: CoordinateAxes)`
- `CoordinateAxes get_coordinate_axes()`

The direction in which cell coordinates count. `tile_layout` decides along which lines the cells are numbered (rows, stairs or diagonals); `coordinate_axes` decides which way X and Y point along those lines. The tiles stay where they are, only the numbering changes, so `TileMapLayer.local_to_map()`, `TileMapLayer.map_to_local()`, `TileMapLayer.set_cell()` and every other method use the new coordinates. Neighbor names (`CELL_NEIGHBOR_RIGHT_SIDE` and others) stay relative to the screen.

Examples: `TILE_SHAPE_ISOMETRIC` with `TILE_LAYOUT_DIAMOND_RIGHT` and `COORDINATE_AXES_SWAP` counts X towards the bottom right and Y towards the top right; `TILE_SHAPE_SQUARE` with `COORDINATE_AXES_FLIP_Y` counts Y upwards.

Changing this on a painted map makes it look different, like changing `tile_layout`. The TileMap editor offers to convert the cells; in code, call `TileMapLayer.convert_cell_coordinates()`.

## Method Descriptions

### convert_map_coords
`Vector2i` **convert_map_coords**(coords: `Vector2i`, from_layout: `TileLayout`, from_axes: `CoordinateAxes`) const

Returns the cell at the same place on screen for `coords` that were made with `from_layout` and `from_axes`, under the current `tile_layout` and `coordinate_axes`. Layouts whose cell centers lie on different grids (`TILE_LAYOUT_STACKED` and `TILE_LAYOUT_STACKED_OFFSET`) shift the whole map by half a cell; the shape stays. Used by `TileMapLayer.convert_cell_coordinates()`.

### layout_to_map_coords
`Vector2i` **layout_to_map_coords**(layout_coords: `Vector2i`) const

Returns the map coordinates for the layout coordinates `layout_coords`: the coordinates of `tile_layout` alone, before `coordinate_axes` is applied. [TileMapPattern](https://docs.godotengine.org/en/stable/classes/class_tilemappattern.html) stores layout coordinates.

### map_to_layout_coords
`Vector2i` **map_to_layout_coords**(map_coords: `Vector2i`) const

Returns the layout coordinates for the map coordinates `map_coords`, the reverse of `layout_to_map_coords()`. With `COORDINATE_AXES_DEFAULT`, both are the same.
