# CollisionChunk2D

> **Status:** 🟡 Planned · Contract: [##1204](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/#1204) · Version: 0.4.0

**Inherits:** [Node2D](https://docs.godotengine.org/en/stable/classes/class_node2d.html)

Merges the static walls inside its area into one collider.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Tutorials](#tutorials)<br>
4\. [Properties](#properties)<br>
5\. [Methods](#methods)<br>
6\. [Signals](#signals)<br>
&emsp;6.1\. [baked](#baked)<br>
7\. [Enumerations](#enumerations)<br>
&emsp;7.1\. [SkipReason](#skipreason)<br>
8\. [Property Descriptions](#property-descriptions)<br>
&emsp;8.1\. [bake_polygons](#bake_polygons)<br>
&emsp;8.2\. [enabled](#enabled)<br>
&emsp;8.3\. [size](#size)<br>
9\. [Method Descriptions](#method-descriptions)<br>
&emsp;9.1\. [bake](#bake)<br>
&emsp;9.2\. [get_merged_bodies](#get_merged_bodies)<br>
&emsp;9.3\. [get_shape_count](#get_shape_count)<br>
&emsp;9.4\. [get_skip_reason](#get_skip_reason)<br>
&emsp;9.5\. [get_skipped_bodies](#get_skipped_bodies)<br>
10\. [Open Names](#open-names)<br>
11\. [Decisions](#decisions)
<!-- /toc -->

## Responsibility

- **Does:** finds the `StaticBody2D` nodes in its area, merges their shapes and replaces them in the physics engine.
- **Does not:** merge tiles (that is [TileMapLayer](https://docs.godotengine.org/en/stable/classes/class_tilemaplayer.html)), move, or detect bodies (that is [Area2D](https://docs.godotengine.org/en/stable/classes/class_area2d.html)).
- **Used by:** scenes with many single walls.
- **Data model:** [##1205](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/#1205), `CollisionChunk2D`.

## Description

Put the node next to the walls and set its [size](#size). It looks at every `StaticBody2D` below its parent. A body belongs to the chunk if the center of its outline is in the area. It is never cut. An `AnimatableBody2D` is never taken, because it moves. If two areas overlap, the chunk that comes first in the scene tree takes the body.

The game plays as before. So a body keeps its own collider if it cannot be merged safely, see [SkipReason](#skipreason). Bodies with other layers, masks, priority, friction or bounce are merged separately.

Merging happens before the first physics step, and nothing is saved in the scene. The single nodes stay in the tree with their pictures, joints and navigation. Their properties do not change, only their shapes rest.

A body that changes, is freed, or moves against the parent of the chunk leaves the chunk. Then the chunk is built again once, before the next physics step. Bodies that are added later keep their own collider until [bake](#bake) is called. The colliders follow the parent of the chunk, so a whole level can move.

In the editor, the 2D view shows the merged outline, and the inspector shows the numbers and the reasons. If nothing is merged, the Scene dock warns: "No wall is merged. Move the area over static bodies that are below the parent of this node."

A hit returns the chunk as the collider. An `Area2D` reports it too. Layer and mask of the hit body come from `PhysicsServer2D`, as with `TileMapLayer`.

It works the same on all platforms and on the web. Use it from the main thread only.

**GDScript**
```gdscript
@onready var chunk: CollisionChunk2D = $CollisionChunk2D

func _ready() -> void:
	await chunk.baked
	print(chunk.get_merged_bodies().size(), " walls, ", chunk.get_shape_count(), " shapes")
	for body in chunk.get_skipped_bodies():
		print(body.name, " stays single: ", chunk.get_skip_reason(body))
```

**C#**
```csharp
public override async void _Ready()
{
    var chunk = GetNode<CollisionChunk2D>(path: "CollisionChunk2D");
    await ToSignal(source: chunk, signal: CollisionChunk2D.SignalName.Baked);
    GD.Print($"{chunk.GetMergedBodies().Count} walls, {chunk.GetShapeCount()} shapes");
    foreach (StaticBody2D body in chunk.GetSkippedBodies())
    {
        GD.Print($"{body.Name} stays single: {chunk.GetSkipReason(body: body)}");
    }
}
```

## Tutorials

- [Collision-Chunks](Collision-Chunks)

## Properties

| Type | Name | Default |
|---|---|---|
| `bool` | [bake_polygons](#bake_polygons) | `false` |
| `bool` | [enabled](#enabled) | `true` |
| `Vector2` | [size](#size) | `Vector2(1024, 1024)` |

## Methods

| Return | Signature |
|---|---|
| `void` | [bake](#bake)() |
| `Array[StaticBody2D]` | [get_merged_bodies](#get_merged_bodies)() const |
| `int` | [get_shape_count](#get_shape_count)() const |
| `SkipReason` | [get_skip_reason](#get_skip_reason)(body: StaticBody2D) const |
| `Array[StaticBody2D]` | [get_skipped_bodies](#get_skipped_bodies)() const |

## Signals

### baked
**baked**()

Emitted after the chunk was built: at the start, after [bake](#bake), and after a body left it. Also emitted when nothing was merged.

## Enumerations

### SkipReason

| Constant | Value | Description |
|---|---|---|
| `SKIP_REASON_NONE` | 0 | The body is merged. |
| `SKIP_REASON_OUTSIDE` | 1 | The body is not in the area, not below the parent, new since the last build, or an `AnimatableBody2D`. |
| `SKIP_REASON_OTHER_CHUNK` | 2 | Another chunk has the body. |
| `SKIP_REASON_TAGGED` | 3 | The body or one of its shapes has a script, a group, metadata or a connected signal, or the body can be picked with the mouse. Metadata that starts with `_` does not count, so walls that are locked or grouped in the editor are merged. |
| `SKIP_REASON_SHAPE` | 4 | A shape is round, a line, or crosses itself, or there is no shape. |
| `SKIP_REASON_ONE_WAY` | 5 | A shape lets bodies through from one side. |
| `SKIP_REASON_DISABLED` | 6 | A shape is switched off, so the game may want to switch it on. |
| `SKIP_REASON_SURFACE_VELOCITY` | 7 | The body is a conveyor belt: it has a constant velocity. |
| `SKIP_REASON_CHANGED` | 8 | The body moved or changed in the game. |
| `SKIP_REASON_NO_GAIN` | 9 | Merging would not save a shape. |

## Property Descriptions

### bake_polygons
`bool` **bake_polygons**

If `true`, a visible `Polygon2D` directly below a static body counts as a shape too. Use it for walls that are only painted. Grass in front of a wall would become solid as well, so it is off by default. On invalid input: a polygon with fewer than three points is ignored.

### enabled
`bool` **enabled**

If `false`, every body has its own collider. Switch it to compare, or to find out if a problem comes from merging. Changed in the game, it takes effect before the next physics step. There is no invalid input.

### size
`Vector2` **size**

Width and height of the area in pixels, around the position of the node. The area turns and scales with the node. Changed in the game, it takes effect with the next [bake](#bake). On invalid input: a negative number gives an error and the old value stays. With a zero, nothing is merged.

## Method Descriptions

### bake
`void` **bake**()

Looks at all bodies again and builds the chunk before the next physics step. Takes in new bodies and bodies with `SKIP_REASON_CHANGED`. Several calls in one frame build once. On invalid input: there are no arguments. Outside the tree it does nothing, the chunk is built when it enters.

### get_merged_bodies
`Array[StaticBody2D]` **get_merged_bodies**() const

Returns the bodies whose shapes are in the chunk. Empty before the first [baked](#baked) and while [enabled](#enabled) is `false`. There is no invalid input.

### get_shape_count
`int` **get_shape_count**() const

Returns the number of merged shapes in the physics engine. 0 if nothing is merged. There is no invalid input.

### get_skip_reason
`SkipReason` **get_skip_reason**(body: StaticBody2D) const

Returns why `body` keeps its own collider. The first reason that fits counts, in the order of [SkipReason](#skipreason). On invalid input: `null` gives an error and `SKIP_REASON_OUTSIDE`.

### get_skipped_bodies
`Array[StaticBody2D]` **get_skipped_bodies**() const

Returns the bodies in the area that keep their own collider. Freed bodies are not in it. There is no invalid input.

## Open Names

- `CollisionChunk2D`: the name from #934. One alternative: `CollisionRegion2D` from #961, closer to `NavigationRegion2D`.
- `bake()`: as in `NavigationRegion2D`. One alternative: `rebuild()`, because nothing is saved.
- `get_skipped_bodies()`: one alternative is `get_single_bodies()`.

## Decisions

| Question | Decision | Example |
|---|---|---|
| Why a `Node2D` and not a `StaticBody2D`? | It holds several bodies, one per kind of wall. `TileMapLayer` does the same. (decided by the agent, 2026-12-19) | `collision.get_collider() is CollisionChunk2D` |
| Why does a changed body stay out? | A wall that moves every frame would build the chunk every frame. (decided by the agent, 2026-12-19) | `chunk.bake()` |
| Why can I ask for the reason? | A wall that stays single is no error, but I want to know why. (decided by the agent, 2026-12-19) | `chunk.get_skip_reason($Door)` |
| Why no list of bodies to leave out? | A group on the wall does it. (decided by the agent, 2026-12-19) | `wall.add_to_group(&"single")` |
