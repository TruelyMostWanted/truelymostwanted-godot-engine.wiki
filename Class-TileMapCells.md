# TileMapCells

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURES:** [#786](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/786)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Painted cells that several [TileMapLayer](Class-TileMapLayer) nodes share.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Signals](#signals)<br>
&emsp;5.1\. [changed()](#changed)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [path_graph_neighbors](#path_graph_neighbors)<br>
&emsp;6.2\. [resource_local_to_scene](#resource_local_to_scene)<br>
&emsp;6.3\. [tile_map_data](#tile_map_data)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [clear](#clear)<br>
&emsp;7.2\. [erase_cell](#erase_cell)<br>
&emsp;7.3\. [get_cell_alternative_tile](#get_cell_alternative_tile)<br>
&emsp;7.4\. [get_cell_atlas_coords](#get_cell_atlas_coords)<br>
&emsp;7.5\. [get_cell_source_id](#get_cell_source_id)<br>
&emsp;7.6\. [get_used_cells](#get_used_cells)<br>
&emsp;7.7\. [get_used_rect](#get_used_rect)<br>
&emsp;7.8\. [set_cell](#set_cell)<br>
8\. [Decisions](#decisions)<br>
&emsp;8.1\. [What is the class called?](#what-is-the-class-called)<br>
&emsp;8.2\. [Does a hole from the last game stay?](#does-a-hole-from-the-last-game-stay)<br>
&emsp;8.3\. [Two running scenes need the same cells. How?](#two-running-scenes-need-the-same-cells-how)<br>
&emsp;8.4\. [Is there a signal per cell?](#is-there-a-signal-per-cell)<br>
&emsp;8.5\. [What happens with a cell too far away?](#what-happens-with-a-cell-too-far-away)<br>
9\. [Example](#example)<br>
10\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** holds one list of painted cells and painted path exits, and tells its layers when one changes.
- **Does not:** draw, collide or know a TileSet (that is [TileMapLayer](Class-TileMapLayer)), find paths ([TileMapPathGraph](Class-TileMapPathGraph)) or work as a stamp ([TileMapPattern](https://docs.godotengine.org/en/stable/classes/class_tilemappattern.html)).
- **Used by:** [TileMapLayer.shared_cells](Class-TileMapLayer#planned-changes), the TileMap editor, scripts.
- **Data model:** [#1011](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1011), `TileMapCells`.

## Description

Put the same `TileMapCells` into `shared_cells` of several layers, and all of them show the same cells. A change reaches every layer, whether it comes from the editor, from a layer or from this resource. Each layer keeps its own position, color, TileSet, collision and navigation.

A cell that a TileSet does not have stays in the list. A layer with that TileSet shows nothing there.

Each time a scene starts, it gets its own copy of the cells, shared by its layers. So a hole from the last game is gone when the level starts again. This is `resource_local_to_scene`, which is on by default in this class. Switch it off when two running scenes, such as a level and its HUD, must change the same cells.

Without a layer, you can fill the cells in a background thread. Once a layer in the scene tree shows them, change them only on the main thread. It works the same on all platforms. The web export does it without threads.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `Dictionary` | [path_graph_neighbors](#path_graph_neighbors) = `{}` |
| 0.4.0 | `bool` | [resource_local_to_scene](#resource_local_to_scene) = `true` (overrides `Resource`) |
| 0.4.0 | `PackedByteArray` | [tile_map_data](#tile_map_data) = `PackedByteArray()` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `void` | [clear](#clear)() |
| 0.4.0 | `void` | [erase_cell](#erase_cell)(coords: `Vector2i`) |
| 0.4.0 | `int` | [get_cell_alternative_tile](#get_cell_alternative_tile)(coords: `Vector2i`) const |
| 0.4.0 | `Vector2i` | [get_cell_atlas_coords](#get_cell_atlas_coords)(coords: `Vector2i`) const |
| 0.4.0 | `int` | [get_cell_source_id](#get_cell_source_id)(coords: `Vector2i`) const |
| 0.4.0 | `Array[Vector2i]` | [get_used_cells](#get_used_cells)() const |
| 0.4.0 | `Rect2i` | [get_used_rect](#get_used_rect)() const |
| 0.4.0 | `void` | [set_cell](#set_cell)(coords: `Vector2i`, source_id: `int` = -1, atlas_coords: `Vector2i` = Vector2i(-1, -1), alternative_tile: `int` = 0) |

## Signals

### changed()

From `Resource`. Emitted once at the end of a frame in which cells or exits changed, however many they were. Layers do not need it, they follow on their own.

## Property Descriptions

### path_graph_neighbors
`Dictionary` **path_graph_neighbors** = `{}`
- `void set_path_graph_neighbors(value: Dictionary)`
- `Dictionary get_path_graph_neighbors()`

The painted exits for pathfinding: cell (`Vector2i`) to a mask (`int`) of [TileMapPathGraph.Neighbors](Class-TileMapPathGraph#enum-neighbors). A cell that is not in it uses the exits of its tile. The getter returns a copy, so assign the dictionary again after a change. On invalid input: a key that is not a `Vector2i`, a value that is not an `int`, a mask outside 0 to 255 or a cell out of range changes nothing, with an error. (decided by me, 2026-12-22)

### resource_local_to_scene
`bool` **resource_local_to_scene** = `true`
- `void set_local_to_scene(enable: bool)`
- `bool is_local_to_scene()`

From `Resource`, where the default is `false`. If `true`, every scene that starts gets its own copy, shared by the layers of that scene. If `false`, all running scenes use the same cells, and a change by the game stays until the cells are loaded from disk again. Every value is valid.

### tile_map_data
`PackedByteArray` **tile_map_data** = `PackedByteArray()`
- `void set_tile_map_data_from_array(tile_map_layer_data: PackedByteArray)`
- `PackedByteArray get_tile_map_data_as_array()`

All cells as bytes, in the same form as `TileMapLayer.tile_map_data`. Assigning it replaces all cells and leaves the exits as they are. An empty array removes all cells. On invalid input: cut off data or an unknown format changes nothing, with an error.

## Method Descriptions

### clear
`void` **clear**()

Removes all cells, in every layer that shows them. Painted exits stay, as in a layer today. Assign `{}` to `path_graph_neighbors` to remove them. Takes no input, so nothing can be invalid.

### erase_cell
`void` **erase_cell**(coords: `Vector2i`)

Removes one cell, in every layer that shows it. Its painted exits stay. On invalid input: an empty cell or one out of range changes nothing, without an error.

### get_cell_alternative_tile
`int` **get_cell_alternative_tile**(coords: `Vector2i`) const

Returns the alternative tile of a cell. On invalid input: `-1` for an empty cell or one out of range.

### get_cell_atlas_coords
`Vector2i` **get_cell_atlas_coords**(coords: `Vector2i`) const

Returns the position of the tile in its atlas. On invalid input: `Vector2i(-1, -1)` for an empty cell or one out of range.

### get_cell_source_id
`int` **get_cell_source_id**(coords: `Vector2i`) const

Returns the TileSet source of a cell. On invalid input: `-1` for an empty cell or one out of range.

### get_used_cells
`Array[Vector2i]` **get_used_cells**() const

Returns the coordinates of all painted cells, also of those that a TileSet does not have. Takes no input, so nothing can be invalid.

### get_used_rect
`Rect2i` **get_used_rect**() const

Returns the smallest rectangle around all painted cells. Without cells it is `Rect2i()`. Takes no input, so nothing can be invalid.

### set_cell
`void` **set_cell**(coords: `Vector2i`, source_id: `int` = -1, atlas_coords: `Vector2i` = Vector2i(-1, -1), alternative_tile: `int` = 0)

Sets one cell, in every layer that shows these cells. The parameters are those of `TileMapLayer.set_cell()`. With `-1` as source or atlas position it removes the cell. On invalid input: a number outside -32,768 to 32,767 changes nothing, with an error.

## Decisions

### What is the class called?

`TileMapCells`, next to `TileMapPattern` and `TileMapPathGraph`. The methods have the names of `TileMapLayer`, so nothing new has to be learned. (decided by the agent, 2026-12-19)

```gdscript
$Walls.set_cell(Vector2i(3, 2), 0, Vector2i(1, 0))
cells.set_cell(Vector2i(3, 2), 0, Vector2i(1, 0))  # the same for shared cells
```

### Does a hole from the last game stay?

No. Each start of a scene gets its own copy. A resource inside a scene would otherwise keep the change until the game ends. (decided by the agent, 2026-12-19)

```gdscript
$Walls.erase_cell(Vector2i(7, 2))
get_tree().reload_current_scene()  # the wall is back
```

### Two running scenes need the same cells. How?

Give the cells of one to the other, or switch `resource_local_to_scene` off. (decided by the agent, 2026-12-19)

```gdscript
hud.minimap.shared_cells = level.walls.shared_cells
```

### Is there a signal per cell?

No. `TileMapLayer` has none either, and 10,000 signals for a new map are slow. `changed` comes once per frame. (decided by the agent, 2026-12-19)

```gdscript
cells.changed.connect(func(): save_button.disabled = false)
```

### What happens with a cell too far away?

It is refused with an error. The saved form holds -32,768 to 32,767, so the cell would be at another place after loading. (decided by the agent, 2026-12-19)

```gdscript
cells.set_cell(Vector2i(40000, 0), 0, Vector2i(1, 0))  # error, nothing changes
```

## Example

**GDScript**
```gdscript
func _ready() -> void:
	var cells := TileMapCells.new()
	for x in 10:
		cells.set_cell(Vector2i(x, 0), 0, Vector2i(1, 0))
	$Walls.shared_cells = cells
	$WallShadow.shared_cells = cells

	$Walls.erase_cell(Vector2i(7, 0))
	print($WallShadow.get_cell_source_id(Vector2i(7, 0)))  # -1
```

**C#**
```csharp
public override void _Ready()
{
    var walls = GetNode<TileMapLayer>(path: "Walls");
    var shadow = GetNode<TileMapLayer>(path: "WallShadow");

    var cells = new TileMapCells();
    for (int x = 0; x < 10; x++)
    {
        cells.SetCell(coords: new Vector2I(x: x, y: 0), sourceId: 0, atlasCoords: new Vector2I(x: 1, y: 0));
    }
    walls.SharedCells = cells;
    shadow.SharedCells = cells;

    walls.EraseCell(coords: new Vector2I(x: 7, y: 0));
    GD.Print(shadow.GetCellSourceId(coords: new Vector2I(x: 7, y: 0)));  // -1
}
```

## Guides

- [Guide: Shared Tile Cells](Shared-Tile-Cells)
