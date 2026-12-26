# CollisionChunk2D

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#934](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/934)

**Inherits:** [Node2D](https://docs.godotengine.org/en/stable/classes/class_node2d.html)

Merges the static walls inside its area into one collider, and into one more for each group in a list.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Signals](#signals)<br>
&emsp;5.1\. [baked](#baked)<br>
6\. [Enumerations](#enumerations)<br>
&emsp;6.1\. [SkipReason](#skipreason)<br>
7\. [Property Descriptions](#property-descriptions)<br>
&emsp;7.1\. [bake_polygons](#bake_polygons)<br>
&emsp;7.2\. [collider_groups](#collider_groups)<br>
&emsp;7.3\. [enabled](#enabled)<br>
&emsp;7.4\. [size](#size)<br>
8\. [Method Descriptions](#method-descriptions)<br>
&emsp;8.1\. [bake](#bake)<br>
&emsp;8.2\. [get_merged_bodies](#get_merged_bodies)<br>
&emsp;8.3\. [get_shape_count](#get_shape_count)<br>
&emsp;8.4\. [get_skip_reason](#get_skip_reason)<br>
&emsp;8.5\. [get_skipped_bodies](#get_skipped_bodies)<br>
9\. [Decisions](#decisions)<br>
10\. [Example](#example)<br>
11\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** finds the `StaticBody2D` nodes in its area, merges their shapes and replaces them in the physics engine.
- **Does not:** merge tiles (that is [TileMapLayer](https://docs.godotengine.org/en/stable/classes/class_tilemaplayer.html)), move, or detect bodies (that is [Area2D](https://docs.godotengine.org/en/stable/classes/class_area2d.html)).
- **Used by:** scenes with many single walls.
- **Data model:** [#1205](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1205), `CollisionChunk2D`.

## Description

Put the node next to the walls and set its [size](#size). It looks at every `StaticBody2D` below its parent. A body belongs to the chunk if the center of its outline is in the area. It is never cut. An `AnimatableBody2D` is never taken, because it moves. If two areas overlap, the chunk that comes first in the scene tree takes the body.

The game plays as before. So a body keeps its own collider if it cannot be merged safely, see [SkipReason](#skipreason). Bodies with other layers, masks, priority, friction or bounce are merged separately.

Walls in a group stay single, because a script may ask for the group at a hit. Write the group into [collider_groups](#collider_groups), and its walls become a collider of their own. A hit on it returns a `StaticBody2D` in that group, so `collider.is_in_group(&"wood")` works the same for merged and single walls. Only groups of the body itself count, not groups of its parent. Groups that start with `_` belong to the engine and do not count.

Merging happens before the first physics step, and nothing is saved in the scene. The single nodes stay in the tree with their pictures, joints and navigation. Their properties do not change, only their shapes rest.

A body that changes, is freed, or moves against the parent of the chunk leaves the chunk. Then the chunk is built again once, before the next physics step. Bodies that are added later keep their own collider until [bake](#bake) is called. The colliders follow the parent of the chunk, so a whole level can move.

In the editor, the 2D view shows the merged outline with a color per group, and the inspector shows the numbers and the reasons. If nothing is merged, the Scene dock warns: "No wall is merged. Move the area over static bodies that are below the parent of this node." A second warning says: "Collider Groups has an empty, double or reserved name. It is ignored."

For walls without a group, a hit returns the chunk as the collider. An `Area2D` reports it too. Layer and mask of the hit body come from `PhysicsServer2D`, as with `TileMapLayer`.

For a listed group, a hit returns a hidden child of the chunk:

- It has the layer, mask, priority and physics material of its walls. If they differ inside a group, there is one child per kind, all in the group.
- `get_tree().get_nodes_in_group()` returns it too. Its parent is the chunk.
- It exists only in the running game. It is not saved, not duplicated, and `get_children()` leaves it out.
- If a script frees it, its walls get their own colliders back before the next physics step.

It works the same on all platforms and on the web. Use it from the main thread only.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `bool` | [bake_polygons](#bake_polygons) = `false` |
| 0.4.0 | `Array[StringName]` | [collider_groups](#collider_groups) = `[]` |
| 0.4.0 | `bool` | [enabled](#enabled) = `true` |
| 0.4.0 | `Vector2` | [size](#size) = `Vector2(1024, 1024)` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `void` | [bake](#bake)() |
| 0.4.0 | `Array[StaticBody2D]` | [get_merged_bodies](#get_merged_bodies)() const |
| 0.4.0 | `int` | [get_shape_count](#get_shape_count)() const |
| 0.4.0 | `SkipReason` | [get_skip_reason](#get_skip_reason)(body: StaticBody2D) const |
| 0.4.0 | `Array[StaticBody2D]` | [get_skipped_bodies](#get_skipped_bodies)() const |

## Signals

### baked
**baked**()

Emitted after the chunk was built: at the start, after [bake](#bake), and after a body left it. Also emitted when nothing was merged.

## Enumerations

### SkipReason

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.4.0 | `SKIP_REASON_NONE` | 0 | The body is merged. |
| 0.4.0 | `SKIP_REASON_OUTSIDE` | 1 | The body is not in the area, not below the parent, new since the last build, or an `AnimatableBody2D`. |
| 0.4.0 | `SKIP_REASON_OTHER_CHUNK` | 2 | Another chunk has the body. |
| 0.4.0 | `SKIP_REASON_TAGGED` | 3 | The body or one of its shapes has a script, metadata, a node tag or a connected signal, one of its shapes is in a group, the body can be picked with the mouse, or it has a collision exception. A joint makes one, unless `disable_collision` is off. Metadata that starts with `_` does not count, so walls that are locked or grouped in the editor are merged. |
| 0.4.0 | `SKIP_REASON_SHAPE` | 4 | A shape is round, a line, or crosses itself, or there is no shape. |
| 0.4.0 | `SKIP_REASON_ONE_WAY` | 5 | A shape lets bodies through from one side. |
| 0.4.0 | `SKIP_REASON_DISABLED` | 6 | A shape is switched off, so the game may want to switch it on. |
| 0.4.0 | `SKIP_REASON_SURFACE_VELOCITY` | 7 | The body is a conveyor belt: it has a constant velocity. |
| 0.4.0 | `SKIP_REASON_CHANGED` | 8 | The body moved or changed in the game, or a script freed the collider of its group. |
| 0.4.0 | `SKIP_REASON_NO_GAIN` | 9 | Merging would not save a shape. |
| 0.4.0 | `SKIP_REASON_GROUP` | 10 | The body is in a group that is not in [collider_groups](#collider_groups), or in two that are. |

## Property Descriptions

### bake_polygons
`bool` **bake_polygons**

If `true`, a visible `Polygon2D` directly below a static body counts as a shape too. Use it for walls that are only painted. Grass in front of a wall would become solid as well, so it is off by default. The group of the static body counts. If the painted polygon itself is in a group, the wall stays single. If a painted wall moves or gets another outline in the game, it stays solid with a collider of its own until the next [bake](#bake); a hidden or freed polygon is not solid. Changed in the game, it takes effect with the next [bake](#bake). On invalid input: a polygon with fewer than three points is ignored.

### collider_groups
`Array[StringName]` **collider_groups**

The groups whose walls are merged, each into a collider of its own. The order does not matter. If the list is empty, every wall in a group stays single. A wall in two listed groups, or in a listed and another one, stays single too. The inspector suggests the global groups of the project.

Assign a new list to change it in the game. `append()` on the returned one changes nothing. It takes effect with the next [bake](#bake). On invalid input: an empty name, a double one, or one that starts with `_` is ignored, the others work. A group without walls is no error.

### enabled
`bool` **enabled**

If `false`, every body has its own collider. Switch it to compare, or to find out if a problem comes from merging. Changed in the game, it takes effect before the next physics step. There is no invalid input.

### size
`Vector2` **size**

Width and height of the area in pixels, around the position of the node. The area turns and scales with the node. Changed in the game, it takes effect with the next [bake](#bake). On invalid input: a negative number gives an error and the old value stays. With a zero, nothing is merged.

## Method Descriptions

### bake
`void` **bake**()

Looks at all bodies again and builds the chunk before the next physics step. Takes in new bodies and bodies with `SKIP_REASON_CHANGED`. Also call it after a merged wall got a joint, or after groups changed. Several calls in one frame build once. On invalid input: there are no arguments. Outside the tree it does nothing, the chunk is built when it enters.

### get_merged_bodies
`Array[StaticBody2D]` **get_merged_bodies**() const

Returns the bodies whose shapes are merged, of all groups. Not the hidden colliders of the groups. Empty before the first [baked](#baked) and while [enabled](#enabled) is `false`. There is no invalid input.

### get_shape_count
`int` **get_shape_count**() const

Returns the number of merged shapes in the physics engine, of all groups together. 0 if nothing is merged. There is no invalid input.

### get_skip_reason
`SkipReason` **get_skip_reason**(body: StaticBody2D) const

Returns why `body` keeps its own collider. The first reason that fits counts, in the order of [SkipReason](#skipreason). On invalid input: `null` gives an error and `SKIP_REASON_OUTSIDE`.

### get_skipped_bodies
`Array[StaticBody2D]` **get_skipped_bodies**() const

Returns the bodies in the area that keep their own collider. Freed bodies are not in it. There is no invalid input.

## Decisions

| Question | Decision | Example |
|---|---|---|
| Why a `Node2D` and not a `StaticBody2D`? | It holds several bodies, one per kind of wall. `TileMapLayer` does the same. (decided by the agent, 2026-12-19) | `collision.get_collider() is CollisionChunk2D` |
| Why does a changed body stay out? | A wall that moves every frame would build the chunk every frame. (decided by the agent, 2026-12-19) | `chunk.bake()` |
| Why can I ask for the reason? | A wall that stays single is no error, but I want to know why. (decided by the agent, 2026-12-19) | `chunk.get_skip_reason($Door)` |
| Why no list of bodies to leave out? | A group that is not in the list does it. (decided by the agent, 2026-12-20) | `wall.add_to_group(&"single")` |
| Why a list of groups? | Each group becomes a collider of its own, so a hit can tell the group. (my idea, 2026-12-20) | `[&"wood", &"stone"]` |
| Why not just `groups`? | `Node` has a method `get_groups()` already, the getter would have the same name. (decided by the agent, 2026-12-20) | `chunk.collider_groups` |
| Why is the collider of a group a `StaticBody2D`? | Scripts that ask a hit for its group or layer go on working. An exception with it counts for all walls of the group. (decided by the agent, 2026-12-20) | `collider is StaticBody2D` |
| Why does a wall in two listed groups stay single? | The collider of one group would hide the other group. (decided by the agent, 2026-12-20) | `SKIP_REASON_GROUP` |
| Why does a wall with a node tag stay single? | A script may ask for the tag at a hit, see [Node Tags](Node-Tags). (decided by the agent, 2026-12-20) | `collider.has_node_tag("wood")` |

## Example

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

## Guides

- [Collision-Chunks](Collision-Chunks)
