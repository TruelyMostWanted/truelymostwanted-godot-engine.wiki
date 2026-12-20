# TileSet Coordinate Axes

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#228](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/228) [!232](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/232) [!246](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/246) [!294](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/294)

Choose in which direction the cell coordinates of a tile map count: swap X and Y, or reverse X or Y. The tiles stay where they are; only the numbering changes. An isometric map can count X towards the bottom right and Y towards the top right, a square map can count Y upwards. It works for every tile shape and layout.

To follow along, open the folder `tileset-coordinate-axes/` of the [test project](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/tileset-coordinate-axes): `scenes/example_gd.tscn` (and `example_cs.tscn`) runs the snippets of this page in order, and `resources/` holds the example data (`axis_tiles_isometric.png`, `axis_tiles_square.png`, `isometric_diagonal_axes.tres`, `legacy_coordinate_axes.tres`, `square_y_up.tres`). The scenes `scenes/isometric_axes_demo.tscn` and `scenes/square_y_up_demo.tscn` belong to the examples too.

<!-- toc -->
**Contents**

1\. [How the axes work](#how-the-axes-work)<br>
2\. [Choosing the axes in the Inspector](#choosing-the-axes-in-the-inspector)<br>
3\. [The eight combinations](#the-eight-combinations)<br>
&emsp;3.1\. [Square](#square)<br>
&emsp;3.2\. [Isometric](#isometric)<br>
&emsp;3.3\. [Half-offset square](#half-offset-square)<br>
&emsp;3.4\. [Hexagonal](#hexagonal)<br>
4\. [Setting the axes in code](#setting-the-axes-in-code)<br>
5\. [Changing the axes of a painted map](#changing-the-axes-of-a-painted-map)<br>
6\. [Layout coordinates](#layout-coordinates)<br>
7\. [Further](#further)<br>
&emsp;7.1\. [References](#references)<br>
&emsp;7.2\. [Not covered](#not-covered)<br>
&emsp;7.3\. [Limitations](#limitations)
<!-- /toc -->

## How the axes work

**In one sentence:** `tile_layout` decides along which lines the cells are numbered (rows, stairs or diagonals), and the coordinate system of the TileSet (`swap_x_and_y_axis`, `flip_x`, `flip_y`) decides which way X and Y point along those lines.

Without it, the direction of X and Y is fixed by `tile_shape`, `tile_offset_axis` and `tile_layout`. For an isometric TileSet with a horizontal offset axis:

- Stacked: +X points right, +Y points half a row down, alternating right and left.
- Stairs Right: +X points right, +Y points down right.
- Stairs Down: +X points down right, +Y points down.
- Diamond Right: +X points up right, +Y points down right.
- Diamond Down: +X points down right, +Y points down left.

Three properties in the Inspector group **Coordinate System** turn these directions around:

- `swap_x_and_y_axis`: X counts where Y counted, and Y where X counted. Applied first.
- `flip_x`: X counts the other way.
- `flip_y`: Y counts the other way.

Swapping and flipping both axes is a half turn; swapping and flipping one axis is a quarter turn.

Everything follows: `TileMapLayer.set_cell()`, `get_cell_*()`, `local_to_map()`, `map_to_local()`, `get_neighbor_cell()`, terrains, patterns and the TileMap editor tools. Neighbor names such as `CELL_NEIGHBOR_RIGHT_SIDE` stay relative to the screen.

## Choosing the axes in the Inspector

Select the TileSet and open the group **Coordinate System** below **Tile Shape**, **Tile Layout**, **Tile Offset Axis** and **Tile Size**.

With the grid shown, the TileMap editor draws two arrows at cell `(0, 0)`: red for +X, green for +Y. In the example scenes, the origin is yellow, the +X row red and the +Y row green.

Isometric, **Diamond Right** with **Swap X and Y Axis**: +X goes down right, +Y goes up right.

![TileMap editor with an isometric grid: the red +X row goes down right, the green +Y row up right](images/TileSet-Coordinate-Axes/editor-isometric-swap-axes.png)

Square with **Flip Y**: +Y goes up.

![TileMap editor with a square grid: the red +X row goes right, the green +Y row goes up](images/TileSet-Coordinate-Axes/editor-square-flip-y.png)

## The eight combinations

Each picture shows one combination: the Inspector on the left, the grid on the right. Cell `(0, 0)` is yellow, +X red, +Y green. The pairs on one row differ only in `swap_x_and_y_axis`.

### Square

| Swap off | Swap on |
|:---:|:---:|
| ![Swap off, flip X off, flip Y off: +X right, +Y down](images/TileSet-Coordinate-Axes/tileset-coordinates-000.png)<br>**Default:** +X right, +Y down | ![Swap on, flip X off, flip Y off: +X down, +Y right](images/TileSet-Coordinate-Axes/tileset-coordinates-100.png)<br>**Swap:** +X down, +Y right |
| ![Swap off, flip X on, flip Y off: +X left, +Y down](images/TileSet-Coordinate-Axes/tileset-coordinates-010.png)<br>**Flip X:** +X left, +Y down | ![Swap on, flip X on, flip Y off: +X up, +Y right](images/TileSet-Coordinate-Axes/tileset-coordinates-110.png)<br>**Swap, flip X:** +X up, +Y right |
| ![Swap off, flip X off, flip Y on: +X right, +Y up](images/TileSet-Coordinate-Axes/tileset-coordinates-001.png)<br>**Flip Y:** +X right, +Y up | ![Swap on, flip X off, flip Y on: +X down, +Y left](images/TileSet-Coordinate-Axes/tileset-coordinates-101.png)<br>**Swap, flip Y:** +X down, +Y left |
| ![Swap off, flip X on, flip Y on: +X left, +Y up](images/TileSet-Coordinate-Axes/tileset-coordinates-011.png)<br>**Flip X and Y:** +X left, +Y up | ![Swap on, flip X on, flip Y on: +X up, +Y left](images/TileSet-Coordinate-Axes/tileset-coordinates-111.png)<br>**Swap, flip X and Y:** +X up, +Y left |

### Isometric

An isometric TileSet with **Diamond Right** and a horizontal offset axis, the layout of the code example below. The axes run along the diagonals of the diamonds.

| Swap off | Swap on |
|:---:|:---:|
| ![Isometric, swap off, flip X off, flip Y off: +X up right, +Y down right](images/TileSet-Coordinate-Axes/tileset-coordinates-iso-000.png)<br>**Default:** +X up right, +Y down right | ![Isometric, swap on, flip X off, flip Y off: +X down right, +Y up right](images/TileSet-Coordinate-Axes/tileset-coordinates-iso-100.png)<br>**Swap:** +X down right, +Y up right |
| ![Isometric, swap off, flip X on, flip Y off: +X down left, +Y down right](images/TileSet-Coordinate-Axes/tileset-coordinates-iso-010.png)<br>**Flip X:** +X down left, +Y down right | ![Isometric, swap on, flip X on, flip Y off: +X up left, +Y up right](images/TileSet-Coordinate-Axes/tileset-coordinates-iso-110.png)<br>**Swap, flip X:** +X up left, +Y up right |
| ![Isometric, swap off, flip X off, flip Y on: +X up right, +Y up left](images/TileSet-Coordinate-Axes/tileset-coordinates-iso-001.png)<br>**Flip Y:** +X up right, +Y up left | ![Isometric, swap on, flip X off, flip Y on: +X down right, +Y down left](images/TileSet-Coordinate-Axes/tileset-coordinates-iso-101.png)<br>**Swap, flip Y:** +X down right, +Y down left |
| ![Isometric, swap off, flip X on, flip Y on: +X down left, +Y up left](images/TileSet-Coordinate-Axes/tileset-coordinates-iso-011.png)<br>**Flip X and Y:** +X down left, +Y up left | ![Isometric, swap on, flip X on, flip Y on: +X up left, +Y down left](images/TileSet-Coordinate-Axes/tileset-coordinates-iso-111.png)<br>**Swap, flip X and Y:** +X up left, +Y down left |

### Half-offset square

A **Half-Offset Square** TileSet with the default **Stacked** layout and a horizontal offset axis: every other row is shifted by half a cell. The vertical axis zigzags (by default one step down right, the next down left), so its arrow spans two rows.

| Swap off | Swap on |
|:---:|:---:|
| ![Half-offset square, swap off, flip X off, flip Y off: +X right, +Y down](images/TileSet-Coordinate-Axes/tileset-coordinates-half-000.png)<br>**Default:** +X right, +Y down | ![Half-offset square, swap on, flip X off, flip Y off: +X down, +Y right](images/TileSet-Coordinate-Axes/tileset-coordinates-half-100.png)<br>**Swap:** +X down, +Y right |
| ![Half-offset square, swap off, flip X on, flip Y off: +X left, +Y down](images/TileSet-Coordinate-Axes/tileset-coordinates-half-010.png)<br>**Flip X:** +X left, +Y down | ![Half-offset square, swap on, flip X on, flip Y off: +X up, +Y right](images/TileSet-Coordinate-Axes/tileset-coordinates-half-110.png)<br>**Swap, flip X:** +X up, +Y right |
| ![Half-offset square, swap off, flip X off, flip Y on: +X right, +Y up](images/TileSet-Coordinate-Axes/tileset-coordinates-half-001.png)<br>**Flip Y:** +X right, +Y up | ![Half-offset square, swap on, flip X off, flip Y on: +X down, +Y left](images/TileSet-Coordinate-Axes/tileset-coordinates-half-101.png)<br>**Swap, flip Y:** +X down, +Y left |
| ![Half-offset square, swap off, flip X on, flip Y on: +X left, +Y up](images/TileSet-Coordinate-Axes/tileset-coordinates-half-011.png)<br>**Flip X and Y:** +X left, +Y up | ![Half-offset square, swap on, flip X on, flip Y on: +X up, +Y left](images/TileSet-Coordinate-Axes/tileset-coordinates-half-111.png)<br>**Swap, flip X and Y:** +X up, +Y left |

### Hexagonal

A **Hexagon** TileSet with the defaults **Stacked** and **Horizontal Offset**: pointy-top hexagons, every other row shifted by half a cell. As with the half-offset square, the vertical axis zigzags and its arrow spans two rows.

| Swap off | Swap on |
|:---:|:---:|
| ![Hexagon, swap off, flip X off, flip Y off: +X right, +Y down](images/TileSet-Coordinate-Axes/tileset-coordinates-hex-000.png)<br>**Default:** +X right, +Y down | ![Hexagon, swap on, flip X off, flip Y off: +X down, +Y right](images/TileSet-Coordinate-Axes/tileset-coordinates-hex-100.png)<br>**Swap:** +X down, +Y right |
| ![Hexagon, swap off, flip X on, flip Y off: +X left, +Y down](images/TileSet-Coordinate-Axes/tileset-coordinates-hex-010.png)<br>**Flip X:** +X left, +Y down | ![Hexagon, swap on, flip X on, flip Y off: +X up, +Y right](images/TileSet-Coordinate-Axes/tileset-coordinates-hex-110.png)<br>**Swap, flip X:** +X up, +Y right |
| ![Hexagon, swap off, flip X off, flip Y on: +X right, +Y up](images/TileSet-Coordinate-Axes/tileset-coordinates-hex-001.png)<br>**Flip Y:** +X right, +Y up | ![Hexagon, swap on, flip X off, flip Y on: +X down, +Y left](images/TileSet-Coordinate-Axes/tileset-coordinates-hex-101.png)<br>**Swap, flip Y:** +X down, +Y left |
| ![Hexagon, swap off, flip X on, flip Y on: +X left, +Y up](images/TileSet-Coordinate-Axes/tileset-coordinates-hex-011.png)<br>**Flip X and Y:** +X left, +Y up | ![Hexagon, swap on, flip X on, flip Y on: +X up, +Y left](images/TileSet-Coordinate-Axes/tileset-coordinates-hex-111.png)<br>**Swap, flip X and Y:** +X up, +Y left |

## Setting the axes in code

**GDScript**
```gdscript
var tile_set := TileSet.new()
tile_set.tile_shape = TileSet.TILE_SHAPE_ISOMETRIC
tile_set.tile_layout = TileSet.TILE_LAYOUT_DIAMOND_RIGHT
tile_set.swap_x_and_y_axis = true
$TileMapLayer.tile_set = tile_set

var cell: Vector2i = $TileMapLayer.local_to_map($TileMapLayer.get_local_mouse_position())
print("Clicked cell: ", cell) # +X towards the bottom right, +Y towards the top right.
```

**C#**
```csharp
var tileSet = new TileSet
{
    TileShape = TileSet.TileShapeEnum.Isometric,
    TileLayout = TileSet.TileLayoutEnum.DiamondRight,
    SwapXAndYAxis = true,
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
tile_set->set_swap_x_and_y_axis(true);
TileMapLayer *layer = get_node<TileMapLayer>("TileMapLayer");
layer->set_tile_set(tile_set);
Vector2i cell = layer->local_to_map(layer->get_local_mouse_position());
```

## Changing the axes of a painted map

Painted cells keep their coordinates. After a change of `tile_layout`, `swap_x_and_y_axis`, `flip_x` or `flip_y`, the same coordinates mean other places, so the map looks different. In the editor, a dialog offers to convert the cells of all layers in the edited scene that use the TileSet. The conversion and the changed TileSet setting are one step in the scene's history: one undo restores both, and the dialog doesn't ask again after undo or redo. In code, call `convert_cell_coordinates()` with the old values (the three bools default to `false`):

**GDScript**
```gdscript
var old_layout := tile_set.tile_layout
var old_swap := tile_set.swap_x_and_y_axis
var old_flip_x := tile_set.flip_x
var old_flip_y := tile_set.flip_y
tile_set.flip_y = true
$TileMapLayer.convert_cell_coordinates(old_layout, old_swap, old_flip_x, old_flip_y)
```

**C#**
```csharp
var oldLayout = tileSet.TileLayout;
bool oldSwap = tileSet.SwapXAndYAxis;
bool oldFlipX = tileSet.FlipX;
bool oldFlipY = tileSet.FlipY;
tileSet.FlipY = true;
GetNode<TileMapLayer>("TileMapLayer").ConvertCellCoordinates(oldLayout, oldSwap, oldFlipX, oldFlipY);
```

**C++ (GDExtension)**
```cpp
TileSet::TileLayout old_layout = tile_set->get_tile_layout();
bool old_swap = tile_set->is_swap_x_and_y_axis();
bool old_flip_x = tile_set->is_flip_x();
bool old_flip_y = tile_set->is_flip_y();
tile_set->set_flip_y(true);
layer->convert_cell_coordinates(old_layout, old_swap, old_flip_x, old_flip_y);
```

`TileSet.convert_map_coords()` converts a single cell, for example coordinates stored in a save game.

## Layout coordinates

The coordinates of `tile_layout` alone, before the coordinate system, are called layout coordinates. `map_to_layout_coords()` and `layout_to_map_coords()` convert between both. `TileMapPattern` stores layout coordinates, so a copied pattern keeps its shape whatever the axes are. The values below assume `flip_y` is off.

**GDScript**
```gdscript
tile_set.flip_y = false
tile_set.swap_x_and_y_axis = true
tile_set.flip_x = true
print(tile_set.layout_to_map_coords(Vector2i(1, 2))) # (-2, 1)
print(tile_set.map_to_layout_coords(Vector2i(-2, 1))) # (1, 2)
```

**C#**
```csharp
tileSet.FlipY = false;
tileSet.SwapXAndYAxis = true;
tileSet.FlipX = true;
GD.Print(tileSet.LayoutToMapCoords(new Vector2I(1, 2))); // (-2, 1)
```

**C++ (GDExtension)**
```cpp
tile_set->set_flip_y(false);
tile_set->set_swap_x_and_y_axis(true);
tile_set->set_flip_x(true);
Vector2i map_coords = tile_set->layout_to_map_coords(Vector2i(1, 2)); // (-2, 1)
```

## Further

### References

- Classes: [TileSet](Class-TileSet), [TileMapLayer](Class-TileMapLayer)
- Issues: [#228](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/228), [#261](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/261) (three bools instead of one enum)
- Test project: [`tileset-coordinate-axes`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/tileset-coordinate-axes) (two TileSets, two painted example scenes, the scene that renders the images above)

### Not covered

- No grid math helpers yet (distance between cells, cells in a radius, line between cells).
- No new tile shapes. An octagon grid needs octagons and squares, which `TileSet` cannot describe.

### Limitations

- Between **Stacked** and **Stacked Offset**, cell centers lie on different grids. Converting between them keeps the shape of the map but moves it by half a cell.
- A TileSet is a shared resource: changing its axes changes every map that uses it. The editor dialog converts the layers of the edited scene only; convert other scenes when you open them, or in code.
- TileSets saved with the earlier `coordinate_axes` property (one value of eight) load correctly: the value is read once and saved as the three bools.
- Platforms: all, including the Web. The cost is one integer swap or negation per call.
