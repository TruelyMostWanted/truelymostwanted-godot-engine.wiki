# 2D and Physics

![2D and Physics: Build 2D worlds, tile maps and rays](images/Home/header-2d-and-physics.webp)

Build 2D worlds, tile maps and rays. Choose a guide below.

<!-- toc -->
**Contents**

1\. [2D and tile maps](#2d-and-tile-maps)<br>
2\. [Physics](#physics)<br>
3\. [Coming in 0.4.0](#coming-in-040)<br>
<!-- /toc -->

## 2D and tile maps

<table>
<tr>
<td width="38%"><a href="Sprite-Sheet"><img src="images/Home/guides/Sprite-Sheet.webp" alt="Sprite sheet" width="100%"></a></td>
<td><b><a href="Sprite-Sheet">Sprite sheet</a></b><br>Sprite sheet: one texture with named regions, editor, auto slice, edit one region in the region editor.</td>
</tr>
<tr>
<td width="38%"><a href="TileSet-Coordinate-Axes"><img src="images/Home/guides/TileSet-Coordinate-Axes.webp" alt="TileSet Coordinate Axes" width="100%"></a></td>
<td><b><a href="TileSet-Coordinate-Axes">TileSet Coordinate Axes</a></b><br>Choose in which direction the cell coordinates of a tile map count: swap X and Y, or reverse X or Y.</td>
</tr>
<tr>
<td width="38%"><a href="Tile-Map-Pathfinding"><img src="images/Home/guides/Tile-Map-Pathfinding.webp" alt="Tile Map Pathfinding" width="100%"></a></td>
<td><b><a href="Tile-Map-Pathfinding">Tile Map Pathfinding</a></b><br>Find paths on a <code>TileMapLayer</code> without writing a graph yourself. <code>TileMapPathGraph</code> builds the pathfinding graph from the painted cells: neighbors follow the tile shape, walls and costs come from custom data that you paint in the TileSet editor, and a changed cell is updated on its own instead of rebuilding the whole map.</td>
</tr>
<tr>
<td width="38%"><a href="Tile-Map-Path-Graph-Debug"><img src="images/Home/guides/Tile-Map-Path-Graph-Debug.webp" alt="Tile Map Path Graph Debug" width="100%"></a></td>
<td><b><a href="Tile-Map-Path-Graph-Debug">Tile Map Path Graph Debug</a></b><br>See what a TileMapPathGraph sees: blocked cells in red, walkable cells in green that shade towards yellow with their cost, exits as green arrows and red bars, in the TileMap editor while you paint and in the running game.</td>
</tr>
<tr>
<td width="38%"><a href="Tile-Map-Quadrants"><img src="images/Home/guides/Tile-Map-Quadrants.webp" alt="Tile map quadrants" width="100%"></a></td>
<td><b><a href="Tile-Map-Quadrants">Tile map quadrants</a></b><br>A large <code>TileMapLayer</code> groups its cells into quadrants: one set of canvas items per rendering quadrant (<code>rendering_quadrant_size</code>, 16 cells) and one set of physics bodies per physics quadrant (<code>physics_quadrant_size</code>, 16 cells).</td>
</tr>
<tr>
<td width="38%"><a href="Mask2D"><img src="images/Home/guides/Mask2D.webp" alt="Mask2D" width="100%"></a></td>
<td><b><a href="Mask2D">Mask2D</a></b><br>Cut 2D children with a texture: alpha or luminance, inverted, movable.</td>
</tr>
<tr>
<td width="38%"><a href="2D-Rendering-Performance"><img src="images/Home/guides/2D-Rendering-Performance.webp" alt="2D rendering performance" width="100%"></a></td>
<td><b><a href="2D-Rendering-Performance">2D rendering performance</a></b><br>The 2D renderer skips work for canvas items that are off screen. Nothing has to be turned on; this page explains what is skipped, so you can build scenes that profit from it.</td>
</tr>
<tr>
<td width="38%"><a href="World-Space-Progress-Bars"><img src="images/Home/guides/World-Space-Progress-Bars.webp" alt="World-space progress bars" width="100%"></a></td>
<td><b><a href="World-Space-Progress-Bars">World-space progress bars</a></b><br>World-space progress bars: stock <code>ProgressBar</code> recipes and a server for hundreds of unit bars.</td>
</tr>
</table>

## Physics

<table>
<tr>
<td colspan="2"><b><a href="Physics-Intersect-Rays">Physics intersect rays</a></b><br>Cast many rays with one call to <code>intersect_rays_into()</code> on <code>PhysicsDirectSpaceState3D</code> or <code>PhysicsDirectSpaceState2D</code>.</td>
</tr>
<tr>
<td colspan="2"><b><a href="Collision-Chunks">Collision Chunks</a></b><br>Merge many single static walls into one collider, so physics has less to do.</td>
</tr>
</table>

## Coming in 0.4.0

- [Share painted tile cells between TileMapLayers](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/786)
- [Add a path graph node for free paths in 2D](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/933) · Guide: [Free Paths in 2D](Free-Paths-In-2D)
- [Draw thousands of Y-sorted sprites with one node](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/932) · Guide: [Free Sprites](Free-Sprites)
- [Add `TexturePath2D` and `TexturePath3D` for a texture band along a path](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/954) · Guide: [Texture Paths](Texture-Paths)
- [Support merging static 2D colliders into chunks](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/934) · Guide: [Collision Chunks](Collision-Chunks)
- [Support sending many draw commands to the GPU as one batch](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/935)

[Home](Home) · Previous topic: [Languages](Topic-Languages) · Next topic: [User Interface](Topic-User-Interface)
