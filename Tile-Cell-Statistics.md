# Tile Cell Statistics

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#2729](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2729)

The inspector shows what a `TileMapLayer` or a `TileMapCells` file holds: how many cells are painted, from where to where, and which tiles how often. This page reads the numbers of one level, finds the cells of a tile and opens a cells file alone. Related: [[Shared-Tile-Cells]], [[Class-TileMapCells]], [[Class-TileMapLayer]].

<!-- toc -->
**Contents**

1\. [Where you see it](#where-you-see-it)<br>
2\. [Data model and files](#data-model-and-files)<br>
3\. [Use it](#use-it)<br>
&emsp;3.1\. [1. Read what a layer holds](#1-read-what-a-layer-holds)<br>
&emsp;3.2\. [2. Switch between pictures and names](#2-switch-between-pictures-and-names)<br>
&emsp;3.3\. [3. Find the cells of a tile](#3-find-the-cells-of-a-tile)<br>
&emsp;3.4\. [4. Find cells that show nothing](#4-find-cells-that-show-nothing)<br>
&emsp;3.5\. [5. Open a cells file alone](#5-open-a-cells-file-alone)<br>
&emsp;3.6\. [6. Paint and watch](#6-paint-and-watch)<br>
&emsp;3.7\. [7. Large maps](#7-large-maps)<br>
&emsp;3.8\. [Keyboard](#keyboard)<br>
&emsp;3.9\. [Count in a game](#count-in-a-game)<br>
&emsp;3.10\. [C++ (GDExtension)](#c-gdextension)<br>
4\. [Example](#example)<br>
5\. [Further](#further)<br>
6\. [Measurements](#measurements)
<!-- /toc -->

## Where you see it

**In the inspector** of a `TileMapLayer`, below **Shared Cells**, and at the top of a `TileMapCells` file. Look at the section **Cell Statistics**.

![Cell Statistics in the inspector of a layer: pictures, names, missing tiles and folded](images/Tile-Cell-Statistics/cell-statistics-inspector-built.png)

## Data model and files

Nothing is saved for the statistics. The cells stay as compact as they are: a coordinate, a source, an atlas position and an alternative per cell. Names, pictures and shares are worked out in the editor, from the TileSet of the layer that shows the cells.

The level of this page: the layer `Ground` uses `forest.tres` and has 1,250 cells from (0, 0) to (49, 29).

| Source | Tile | Cells | Share |
|---|---|---|---|
| forest.png (ID: 0) | grass (0, 0) | 500 | 40.0 % |
| forest.png (ID: 0) | tree (1, 0) | 300 | 24.0 % |
| forest.png (ID: 0) | water (2, 0) | 100 | 8.0 % |
| walls.png (ID: 1) | wall (0, 0) | 350 | 28.0 % |

Only two choices are remembered, per project on your computer, in the project metadata of the editor: pictures or names, and whether the section is folded.

## Use it

### 1. Read what a layer holds

1. Select `Ground`. The section **Cell Statistics** stands below **Shared Cells**. It is there for a layer with its own cells and for one that shares them.
2. Read the top: **Cells** 1,250, **Smallest Coords** (0, 0), **Largest Coords** (49, 29).
3. **Filled** says how much of that rectangle is painted: 83.3 % of 50 x 30.
4. **Path Exits** counts the cells with painted exits for pathfinding, here 12 cells. Without such cells the line is not there.
5. The list has one row per source, named as in the TileMap editor, and below it one row per tile. Most cells come first. **Share** is the part of all painted cells, so forest.png (ID: 0) has 900 cells and 72.0 %.

Nothing in the section can be edited. An empty layer shows **Cells** 0 and "No painted cells.". With several layers selected there is no section.

### 2. Switch between pictures and names

Tiles show as pictures. The two buttons at the right of the section title switch to names and back: grass becomes "(0, 0)", its atlas position. An alternative tile is "(0, 0), alternative 1" and has its own row. A scene tile has the file name of its scene. A flipped or rotated tile counts as the tile it is made of.

The choice is still there after you restart the editor.

### 3. Find the cells of a tile

1. Hold the mouse over the water row. The tooltip says "forest.png (ID: 0), tile (2, 0)" and "100 cells, 8.0 %".
2. Click the row. The TileMap editor switches to **Tiles** and the Selection tool, and the 100 water cells are selected in the map.
3. Go on as with a selection made by hand: move, copy or press Delete. One undo brings the cells back.

A click on a source row selects all cells of that source.

![The water row is selected, next to it the level with its 100 water cells](images/Tile-Cell-Statistics/cell-statistics-select-built.png)

### 4. Find cells that show nothing

Remove the water tile from `forest.tres`. The 100 cells stay saved, but the layer shows nothing there. The list now starts with the group **Not in forest.tres**, with a warning icon: 100 cells, 8.0 %, and the row "Source 0, (2, 0)". Click the row to select these cells, then paint over them or delete them.

### 5. Open a cells file alone

1. Save the cells of `Ground` as `ground_cells.tres` (see [[Shared-Tile-Cells]], step 7) and double click the file. The numbers are the same.
2. A cells file knows no TileSet. Pictures and names come from a layer of an open scene that shows these cells. **Shown With** names it: "forest.tres (Ground, GroundShadow)".
3. If a second layer shows the same cells with `winter.tres`, **Shown With** has a second entry, "winter.tres (GroundWinter)". Choose it: pictures and names change, the numbers stay.
4. If no open scene shows the cells, the list has numbers only, "Source 0" and "(0, 0)", and a line says "No open scene shows these cells. Open one to see pictures and names.".

A click on a row selects nothing here, because no layer is edited. **Shown With** starts with the first layer of the scene tab in front and does not remember your choice.

![A cells file opened alone: Shown With forest.tres, Shown With winter.tres, and no open scene](images/Tile-Cell-Statistics/cell-statistics-cells-file-built.png)

### 6. Paint and watch

The numbers follow on their own. Paint 10 more grass cells: within half a second **Cells** is 1,260 and grass 510. Undo brings 1,250 and 500 back. While the section is folded, nothing is counted.

### 7. Large maps

A list with more than 12 rows scrolls inside the section. Numbers from 1,000 have separators, such as 160,000. A share below 0.05 % reads "< 0.1 %".

### Keyboard

Tab reaches the switch, **Shown With** and the list. The arrow keys move through the rows, Enter does what a click does.

### Count in a game

The section is a part of the editor, a game has no function for it. A script counts with the functions of [[Class-TileMapCells]]:

**GDScript**
```gdscript
func count_tiles(cells: TileMapCells) -> Dictionary:
	var counts := {}
	for coords in cells.get_used_cells():
		var key := [cells.get_cell_source_id(coords), cells.get_cell_atlas_coords(coords)]
		counts[key] = counts.get(key, 0) + 1
	return counts  # { [0, Vector2i(0, 0)]: 500, [0, Vector2i(1, 0)]: 300, ... }
```

**C#**
```csharp
public static Dictionary<(int, Vector2I), int> CountTiles(TileMapCells cells)
{
    var counts = new Dictionary<(int, Vector2I), int>();
    foreach (Vector2I coords in cells.GetUsedCells())
    {
        var key = (cells.GetCellSourceId(coords: coords), cells.GetCellAtlasCoords(coords: coords));
        counts[key] = counts.GetValueOrDefault(key: key, defaultValue: 0) + 1;
    }
    return counts;
}
```

### C++ (GDExtension)

```cpp
HashMap<Vector2i, int> count_tiles_of_source(const Ref<TileMapCells> &p_cells, int p_source_id) {
	HashMap<Vector2i, int> counts;
	TypedArray<Vector2i> used = p_cells->get_used_cells();
	for (int i = 0; i < used.size(); i++) {
		if (p_cells->get_cell_source_id(used[i]) == p_source_id) {
			counts[p_cells->get_cell_atlas_coords(used[i])]++;
		}
	}
	return counts;
}
```

## Example

The test project has the folder `tile-cell-statistics` with the level of this page.

## Further

- Platforms: wherever the editor runs. Exported games do not contain the section.
- A scene opens in plain Godot as before, because nothing is saved for the statistics.
- The old `TileMap` node has no section.
- Related classes: [[Class-TileMapCells]], [[Class-TileMapLayer]]. Issue: [#2729](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2729)

## Measurements

Counting 160,000 cells with 214 different tiles. Ryzen 9 9900X, Windows 11, editor build with .NET, headless, median of 3 runs, each the best of 10.

| What | Expected (`get_used_cells()`) | Measured |
|---|---|---|
| Count | 1.12 ms | 0.63 ms |
| Count with the coordinates of every tile, as in the inspector of a layer | 1.12 ms | 1.06 ms |
