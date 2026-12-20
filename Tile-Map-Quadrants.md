# Tile map quadrants

> [!IMPORTANT]
> **VERSION:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#613](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/613)

A large `TileMapLayer` groups its cells into quadrants: one set of canvas items per rendering quadrant (`rendering_quadrant_size`, 16 cells) and one set of physics bodies per physics quadrant (`physics_quadrant_size`, 16 cells). You can turn a single quadrant off. A rendering quadrant that is off is not drawn and the 2D renderer skips it at once. A physics quadrant that is off does not collide. The cells stay, and so do navigation and `TileMapPathGraph`, so pathfinding and simulation keep running outside the screen.

![Disabled quadrants tinted in the TileMap editor](images/Tile-Map-Quadrants/2_tilemap_editor.png)

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Turn a quadrant off](#turn-a-quadrant-off)<br>
3\. [Find the quadrant of a cell](#find-the-quadrant-of-a-cell)<br>
4\. [Turn a block of quadrants off](#turn-a-block-of-quadrants-off)<br>
5\. [Edit the lists in the Inspector](#edit-the-lists-in-the-inspector)<br>
6\. [Y-sorted layers](#y-sorted-layers)<br>
7\. [Measurements](#measurements)<br>
8\. [Further](#further)<br>
&emsp;8.1\. [Platforms](#platforms)<br>
&emsp;8.2\. [Limitations](#limitations)<br>
&emsp;8.3\. [Related](#related)
<!-- /toc -->

## How it works

- Rendering off: the canvas items of the quadrant are hidden (`canvas_item_set_visible`). Nothing is rebuilt when you turn it on again.
- Physics off: the bodies of the quadrant leave the physics space and come back without a rebuild.
- Cells painted into a disabled quadrant take its state.
- The state is two lists on the layer, `disabled_rendering_quadrants` and `disabled_physics_quadrants`. They are saved in the scene.
- Changing `rendering_quadrant_size` or `physics_quadrant_size` clears the matching list with one warning, because the coordinates no longer fit.

Full API: [TileMapLayer](Class-TileMapLayer).

## Turn a quadrant off

GDScript:

```gdscript
$Ground.set_rendering_quadrant_enabled(Vector2i(3, 2), false)  # not drawn
$Ground.set_physics_quadrant_enabled(Vector2i(3, 2), false)    # no collision
print($Ground.is_rendering_quadrant_enabled(Vector2i(3, 2)))   # false
```

C#:

```csharp
Ground.SetRenderingQuadrantEnabled(new Vector2I(3, 2), false);
Ground.SetPhysicsQuadrantEnabled(new Vector2I(3, 2), false);
GD.Print(Ground.IsRenderingQuadrantEnabled(new Vector2I(3, 2)));
```

C++ (GDExtension):

```cpp
ground->call("set_rendering_quadrant_enabled", Vector2i(3, 2), false);
ground->call("set_physics_quadrant_enabled", Vector2i(3, 2), false);
```

## Find the quadrant of a cell

`get_rendering_quadrant_at(cell)` and `get_physics_quadrant_at(cell)` return the quadrant that contains a cell. `get_rendering_quadrant_rect(quadrant)` and `get_physics_quadrant_rect(quadrant)` return its cells as a `Rect2i`.

```gdscript
var quadrant := $Ground.get_physics_quadrant_at(Vector2i(40, 5))
$Ground.set_physics_quadrant_enabled(quadrant, false)
print($Ground.get_physics_quadrant_rect(quadrant))
```

```csharp
Vector2I quadrant = Ground.GetPhysicsQuadrantAt(new Vector2I(40, 5));
Ground.SetPhysicsQuadrantEnabled(quadrant, false);
GD.Print(Ground.GetPhysicsQuadrantRect(quadrant));
```

```cpp
Vector2i quadrant = ground->call("get_physics_quadrant_at", Vector2i(40, 5));
ground->call("set_physics_quadrant_enabled", quadrant, false);
```

## Turn a block of quadrants off

`set_rendering_quadrants_enabled(rect, enabled)` and `set_physics_quadrants_enabled(rect, enabled)` take a `Rect2i` in quadrant coordinates.

```gdscript
$Ground.set_rendering_quadrants_enabled(Rect2i(0, 0, 4, 4), false)
```

```csharp
Ground.SetRenderingQuadrantsEnabled(new Rect2I(0, 0, 4, 4), false);
```

```cpp
ground->call("set_rendering_quadrants_enabled", Rect2i(0, 0, 4, 4), false);
```

## Edit the lists in the Inspector

The group **Quadrants** has `disabled_rendering_quadrants` and `disabled_physics_quadrants`. They are typed arrays, `Array[Vector2i]` in GDScript and `Godot.Collections.Array<Vector2I>` in C#, sorted when you read them. Add or remove entries to turn quadrants off or on.

In the TileMap editor, the quadrant grid is drawn over the selected layer. Disabled rendering quadrants are tinted red, disabled physics quadrants blue, so the effect is visible at once.

## Y-sorted layers

Godot groups the tiles of a Y-sorted layer by row: one canvas item set per row, so draw order between tiles of different rows stays correct. A row has no quadrants in the square sense.

While at least one rendering quadrant is disabled, this engine splits each row by x into pieces of `rendering_quadrant_size` cells, so a quadrant is a square and can be hidden. The draw order stays the same. A piece is hidden or shown by the smallest quadrant of its cells, whatever the order the cells were set in (tiles with a different `y_sort_origin` can put cells of two quadrants into one piece). Disabling the first quadrant rebuilds the layer once; enabling the last one rebuilds it back to whole rows. A layer that never uses the feature keeps Godot's row grouping and its speed.

## Measurements

2000 x 2000 cells, one layer, camera on about 1 % of the map, 800 x 450 window, Windows, editor build with the Mono module, Forward+ on an NVIDIA GeForce RTX 3080, AMD Ryzen 9 9900X. Mean of 120 frames, render CPU time of the viewport. Base branch = `truely-godot-engine` at 36aefadc09, same build type.

| Case | Expected | Measured |
|---|---|---|
| base branch (no quadrants), not Y-sorted | baseline | 3.82 ms, 4 draw calls |
| base branch, Y-sorted | baseline | 9.22 ms, 20 draw calls |
| not Y-sorted, all on | same as base (no overhead) | 3.96 ms |
| not Y-sorted, off-screen off | < all on | 2.67 ms |
| Y-sorted, size 16, all on (rows not split) | same as base | 9.08 ms, 20 draw calls |
| Y-sorted, size 16, off-screen off (rows split) | < all on | 8.60 ms, 3 draw calls |
| Y-sorted, size 2000, all on | same as base | 9.31 ms |
| Y-sorted, size 2000, off-screen off | < 2 ms | 1.96 ms, 0 draw calls |

Before the split was limited to layers with a disabled quadrant, a Y-sorted layer with size 16 took 50.3 ms with all quadrants on. Differences of about 1 ms between runs are noise. The expected values of my earlier runs (> 1 ms, < 0.3 ms, 9.1 ms) were estimates without a measurement of the base branch; this run measures the base branch first (same machine, same session, base build of `truely-godot-engine` without the feature). With the feature unused the cost equals the base branch. Turning quadrants off helps much less than I estimated: without Y-sort 3.96 to 2.67 ms, with Y-sort and size 16 only 9.08 to 8.60 ms (size 2000: 9.31 to 1.96 ms). The remaining time is not in the quadrants; I have not profiled it, #620 covers 2D canvas culling and Y-sorting.

## Further

### Platforms

Windows, Linux, macOS, Android and iOS: no limits. Web: works, it only toggles visibility and the physics space.

### Limitations

- Navigation has no quadrants and is not turned off. `TileMapPathGraph` ignores the lists.
- On a Y-sorted layer with many columns and a disabled quadrant, a small `rendering_quadrant_size` makes many canvas items. Use a larger size there.
- Disabling the first quadrant of a Y-sorted layer, or enabling the last one, rebuilds the layer once.

### Related

- [TileMapLayer](Class-TileMapLayer), [Tile map pathfinding](Tile-Map-Pathfinding)
