# Shared Tile Cells

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#786](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/786)

Several `TileMapLayer` nodes can show the same painted cells. This page builds a level whose walls, shadow and minimap share one list: paint or break a wall once, and all three follow. Every name is explained in [[Class-TileMapCells]] and [[Class-TileMapLayer]].

<!-- toc -->
**Contents**

1\. [Where you see it](#where-you-see-it)<br>
2\. [Data model and files](#data-model-and-files)<br>
3\. [Use it](#use-it)<br>
&emsp;3.1\. [1. Share the cells of a painted layer](#1-share-the-cells-of-a-painted-layer)<br>
&emsp;3.2\. [2. Paint](#2-paint)<br>
&emsp;3.3\. [3. Break a wall in the game](#3-break-a-wall-in-the-game)<br>
&emsp;3.4\. [4. Show them in another scene](#4-show-them-in-another-scene)<br>
&emsp;3.5\. [5. Give the same walls a winter look](#5-give-the-same-walls-a-winter-look)<br>
&emsp;3.6\. [6. Make one layer differ](#6-make-one-layer-differ)<br>
&emsp;3.7\. [7. Keep the cells in their own file](#7-keep-the-cells-in-their-own-file)<br>
&emsp;3.8\. [8. Find paths](#8-find-paths)<br>
&emsp;3.9\. [9. Build a map on a loading screen](#9-build-a-map-on-a-loading-screen)<br>
&emsp;3.10\. [When something goes wrong](#when-something-goes-wrong)<br>
&emsp;3.11\. [C++ (GDExtension)](#c-gdextension)<br>
4\. [Example](#example)<br>
5\. [Further](#further)<br>
6\. [Measurements](#measurements)
<!-- /toc -->

## Where you see it

**In the inspector** of a `TileMapLayer`, below **Tile Set**. The field **Shared Cells** is empty until you share.

![The Shared Cells field: empty, its menu, shared by two layers, Make Unique](images/Shared-Tile-Cells/shared-cells-inspector.png)

**In the TileMap editor**, above the tiles. A note says that cells are shared before you paint.

![The note above the tiles in four states](images/Shared-Tile-Cells/shared-cells-tilemap-panel.png)

<!-- chapter 3: replace the sketches with screenshots -->

## Data model and files

The cells are a `TileMapCells` resource. The scene file holds them once, and each layer points to them:

```
[sub_resource type="TileMapCells" id="TileMapCells_walls"]
tile_map_data = PackedByteArray("AAAAAAAAAAABAAAAAAABAAAAAAABAAAAAAA=")

[node name="WallShadow" type="TileMapLayer" parent="."]
shared_cells = SubResource("TileMapCells_walls")

[node name="Walls" type="TileMapLayer" parent="."]
shared_cells = SubResource("TileMapCells_walls")
```

A layer that does not share is saved as before. Old scenes load unchanged.

## Use it

### 1. Share the cells of a painted layer

1. Select `Walls`. In the inspector, open the menu of **Shared Cells** and choose **New TileMapCells**. The painted cells move along.
2. Duplicate `Walls` with Ctrl+D and name the copy `WallShadow`. It shares the cells from the start.
3. Move `WallShadow` above `Walls` in the scene tree, set its color to a dark, half transparent one and its position to `(5, 5)`. Switch **Collision** off.

Each step is one undo step. In code:

**GDScript**
```gdscript
$Walls.shared_cells = $Walls.copy_cells()
$WallShadow.shared_cells = $Walls.shared_cells
```

**C#**
```csharp
walls.SharedCells = walls.CopyCells();
shadow.SharedCells = walls.SharedCells;
```

Position, color, TileSet, collision, navigation and scene tiles stay separate for each layer.

### 2. Paint

Paint in any of the layers. The others follow at once, and one undo takes the stroke back in all of them. Terrains, patterns, fill and paste work the same way.

![Walls painted in one layer get their shadow at once, until the layer is made unique](images/Shared-Tile-Cells/shared-cells-viewport.png)

### 3. Break a wall in the game

A bomb removes two cells of `Walls`. The shadow and the minimap have the hole in the same frame:

```gdscript
func explode(cell: Vector2i) -> void:
	$Walls.erase_cell(cell)
	$Walls.erase_cell(cell + Vector2i.DOWN)
	print($WallShadow.get_cell_source_id(cell))  # -1
```

```csharp
private void Explode(Vector2I cell)
{
    _walls.EraseCell(coords: cell);
    _walls.EraseCell(coords: cell + Vector2I.Down);
    GD.Print(_shadow.GetCellSourceId(coords: cell));  // -1
}
```

When the level starts again, the wall is back. Every start gets its own copy of the cells.

![Walls, shadow and minimap before and after the bomb, after a restart and in winter](images/Shared-Tile-Cells/shared-cells-game.png)

### 4. Show them in another scene

If the minimap is part of the HUD scene, give it the cells of the running level:

```gdscript
$HUD/Minimap.shared_cells = $Level/Walls.shared_cells
```

```csharp
minimap.SharedCells = walls.SharedCells;
```

### 5. Give the same walls a winter look

Set another TileSet on one of the layers. The cells stay shared, only the pictures change. Both TileSets need the same tiles at the same places. A cell without a tile shows nothing and is not lost.

If you change the coordinate system or the tile layout of both TileSets, the editor asks once for each. Choose **Convert** for the first one and **Keep Coordinates** for the second. Converting again would move the shared cells twice. (decided by me, 2026-12-22)

### 6. Make one layer differ

In the inspector:

- **Make Unique** gives this layer its own copy. Later changes stay apart.
- **Clear** ends the sharing. The layer keeps what it shows and is saved as before.

```gdscript
$Walls.shared_cells = $Walls.copy_cells()  # Make Unique
$Walls.shared_cells = null                 # stop sharing, the cells stay
```

```csharp
walls.SharedCells = walls.CopyCells();  // Make Unique
walls.SharedCells = null;               // stop sharing, the cells stay
```

### 7. Keep the cells in their own file

**Save As...** in the menu of **Shared Cells** writes a file such as `walls.tres`. Drag it onto **Shared Cells** of a layer in another scene. Painting then changes every scene that uses the file.

A game can save a map that the player built:

```gdscript
ResourceSaver.save($Walls.shared_cells, "user://my_map.tres")

$Walls.shared_cells = ResourceLoader.load("user://my_map.tres", "", ResourceLoader.CACHE_MODE_IGNORE)
```

```csharp
ResourceSaver.Save(resource: walls.SharedCells, path: "user://my_map.tres");

walls.SharedCells = ResourceLoader.Load<TileMapCells>(path: "user://my_map.tres", typeHint: "", cacheMode: ResourceLoader.CacheMode.Ignore);
```

Load only files you trust: a `.tres` file can contain scripts. For maps from other players, send `tile_map_data`, which is only bytes.

### 8. Find paths

Exits painted in the TileMap editor are shared too. Every `TileMapPathGraph` with `auto_update` follows, on each layer that shows the cells. See [[Tile-Map-Pathfinding]].

```gdscript
var options := TileMapPathGraphOptions.new()
options.auto_update = true
var graph := TileMapPathGraph.create($Walls, options)
```

```csharp
var options = new TileMapPathGraphOptions { AutoUpdate = true };
var graph = TileMapPathGraph.Create(layer: walls, options: options);
```

### 9. Build a map on a loading screen

Fill the cells without a layer, also in a thread, and give them to the layers at the end:

```gdscript
func build_map() -> TileMapCells:  # runs in a thread
	var cells := TileMapCells.new()
	for x in 100:
		cells.set_cell(Vector2i(x, 0), 0, Vector2i(1, 0))
	return cells

func show_map(cells: TileMapCells) -> void:  # runs on the main thread
	$Walls.shared_cells = cells
	$WallShadow.shared_cells = cells
```

```csharp
private TileMapCells BuildMap()  // runs in a thread
{
    var cells = new TileMapCells();
    for (int x = 0; x < 100; x++)
    {
        cells.SetCell(coords: new Vector2I(x: x, y: 0), sourceId: 0, atlasCoords: new Vector2I(x: 1, y: 0));
    }
    return cells;
}

private void ShowMap(TileMapCells cells)  // runs on the main thread
{
    _walls.SharedCells = cells;
    _shadow.SharedCells = cells;
}
```

### When something goes wrong

The console shows an error and the game goes on.

| Situation | Result |
|---|---|
| A cell at `x = 40000` | refused, nothing changes |
| `tile_map_data` is assigned to a sharing layer before it is in the scene tree | a warning, and this layer no longer shares. Assign it after `add_child()`, or to the cells |
| A broken `tile_map_data` | refused, the cells from before stay |
| The level inherits the cells from `base_level.tscn` | the tools are grey, the note says what to do. No error |
| The coordinate system of the TileSet changed | the editor asks as before and converts shared cells once. No error. If a second TileSet uses the same cells, choose **Keep Coordinates** for it, see step 5 (decided by me, 2026-12-22) |

### C++ (GDExtension)

<!-- chapter 3: C++ example -->

## Example

<!-- chapter 3: link to the level in the test project -->

## Further

- Works the same on Windows, Linux, macOS, Android, iOS and the web. The web export builds maps without a thread.
- Sharing saves disk space and loading time compared to copied layers, but no memory: each layer still draws and collides on its own.
- A scene with shared cells cannot be opened in plain Godot. Stop sharing first.
- Cells go from -32,768 to 32,767 in both directions.
- The old `TileMap` node cannot share cells.
- Related: [[Class-TileMapPathGraph]], [[Tile-Map-Quadrants]], [[TileSet-Coordinate-Axes]]
- Issue: [#1013](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1013)

## Measurements

<!-- chapter 3: measurements of REQ-19 -->
