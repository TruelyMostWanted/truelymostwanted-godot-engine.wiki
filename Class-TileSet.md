# TileSet

> [!IMPORTANT]
> **CREATED IN:** Godot<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#228](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/228) [!246](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/246) [!232](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/232)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Tile library for tilemaps.

> This page lists only what this engine adds to `TileSet`. Everything else is described in the official [TileSet](https://docs.godotengine.org/en/stable/classes/class_tileset.html) class reference.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [flip_x](#flip_x)<br>
&emsp;4.2\. [flip_y](#flip_y)<br>
&emsp;4.3\. [swap_x_and_y_axis](#swap_x_and_y_axis)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [convert_map_coords](#convert_map_coords)<br>
&emsp;5.2\. [layout_to_map_coords](#layout_to_map_coords)<br>
&emsp;5.3\. [map_to_layout_coords](#map_to_layout_coords)<br>
6\. [Guides](#guides)
<!-- /toc -->

## Description

This engine adds the coordinate system: `swap_x_and_y_axis`, `flip_x` and `flip_y`, in the Inspector group **Coordinate System**. They choose the direction in which cell coordinates count, for every tile shape and layout. `tile_layout` decides along which lines the cells are numbered (rows, stairs or diagonals); the coordinate system decides which way X and Y point along those lines. See the guide [TileSet Coordinate Axes](TileSet-Coordinate-Axes).

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `bool` | [flip_x](#flip_x) | `false` |
| 0.1.0 | `bool` | [flip_y](#flip_y) | `false` |
| 0.1.0 | `bool` | [swap_x_and_y_axis](#swap_x_and_y_axis) | `false` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `Vector2i` | [convert_map_coords](#convert_map_coords)(coords: `Vector2i`, from_layout: `TileLayout`, from_swap_x_and_y_axis: `bool` = false, from_flip_x: `bool` = false, from_flip_y: `bool` = false) const |
| 0.1.0 | `Vector2i` | [layout_to_map_coords](#layout_to_map_coords)(layout_coords: `Vector2i`) const |
| 0.1.0 | `Vector2i` | [map_to_layout_coords](#map_to_layout_coords)(map_coords: `Vector2i`) const |

## Property Descriptions

### flip_x
`bool` **flip_x** = `false`
- `void set_flip_x(value: bool)`
- `bool is_flip_x()`

If `true`, X counts the other way: the cell to the right of cell `(0, 0)` in the layout becomes `(-1, 0)`. Applied after `swap_x_and_y_axis`. Part of the coordinate system, see `swap_x_and_y_axis`.

### flip_y
`bool` **flip_y** = `false`
- `void set_flip_y(value: bool)`
- `bool is_flip_y()`

If `true`, Y counts the other way, for example upwards with `TILE_SHAPE_SQUARE`. Applied after `swap_x_and_y_axis`. Part of the coordinate system, see `swap_x_and_y_axis`.

### swap_x_and_y_axis
`bool` **swap_x_and_y_axis** = `false`
- `void set_swap_x_and_y_axis(value: bool)`
- `bool is_swap_x_and_y_axis()`

If `true`, X counts where Y counted, and Y where X counted. Applied before `flip_x` and `flip_y`.

Together these three properties are the coordinate system: the direction in which cell coordinates count. `tile_layout` decides along which lines the cells are numbered (rows, stairs or diagonals); the coordinate system decides which way X and Y point along those lines. The tiles stay where they are, only the numbering changes, so `TileMapLayer.local_to_map()`, `TileMapLayer.map_to_local()`, `TileMapLayer.set_cell()` and every other method use the new coordinates. Neighbor names (`CELL_NEIGHBOR_RIGHT_SIDE` and others) stay relative to the screen.

Examples: `TILE_SHAPE_ISOMETRIC` with `TILE_LAYOUT_DIAMOND_RIGHT` and `swap_x_and_y_axis` counts X towards the bottom right and Y towards the top right; `TILE_SHAPE_SQUARE` with `flip_y` counts Y upwards. Swapping and flipping both axes is a half turn; swapping and flipping one axis is a quarter turn.

Changing the coordinate system on a painted map makes it look different, like changing `tile_layout`. The TileMap editor offers to convert the cells; in code, call `TileMapLayer.convert_cell_coordinates()`.

## Method Descriptions

### convert_map_coords
`Vector2i` **convert_map_coords**(coords: `Vector2i`, from_layout: `TileLayout`, from_swap_x_and_y_axis: `bool` = false, from_flip_x: `bool` = false, from_flip_y: `bool` = false) const

Returns the cell at the same place on screen for `coords` that were made with `from_layout` and the coordinate system `from_swap_x_and_y_axis`, `from_flip_x` and `from_flip_y`, under the current `tile_layout`, `swap_x_and_y_axis`, `flip_x` and `flip_y`. Layouts whose cell centers lie on different grids (`TILE_LAYOUT_STACKED` and `TILE_LAYOUT_STACKED_OFFSET`) shift the whole map by half a cell; the shape stays. Used by `TileMapLayer.convert_cell_coordinates()`.

### layout_to_map_coords
`Vector2i` **layout_to_map_coords**(layout_coords: `Vector2i`) const

Returns the map coordinates for the layout coordinates `layout_coords`: the coordinates of `tile_layout` alone, before `swap_x_and_y_axis`, `flip_x` and `flip_y` are applied. [TileMapPattern](https://docs.godotengine.org/en/stable/classes/class_tilemappattern.html) stores layout coordinates.

### map_to_layout_coords
`Vector2i` **map_to_layout_coords**(map_coords: `Vector2i`) const

Returns the layout coordinates for the map coordinates `map_coords`, the reverse of `layout_to_map_coords()`. When `swap_x_and_y_axis`, `flip_x` and `flip_y` are all `false`, both are the same.

## Guides

- [Guide: TileSet-Coordinate-Axes](TileSet-Coordinate-Axes)
- [Tile Map Pathfinding](Tile-Map-Pathfinding)
