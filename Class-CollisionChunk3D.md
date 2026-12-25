# CollisionChunk3D

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURES:** [#961](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/961)

**Inherits:** [Node3D](https://docs.godotengine.org/en/stable/classes/class_node3d.html)

Joins the boxes of static bodies inside its area into larger boxes, apart for each group in a list.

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
7\. [What Applies When](#what-applies-when)<br>
8\. [Property Descriptions](#property-descriptions)<br>
&emsp;8.1\. [collider_groups](#collider_groups)<br>
&emsp;8.2\. [enabled](#enabled)<br>
&emsp;8.3\. [size](#size)<br>
9\. [Method Descriptions](#method-descriptions)<br>
&emsp;9.1\. [bake](#bake)<br>
&emsp;9.2\. [get_merged_bodies](#get_merged_bodies)<br>
&emsp;9.3\. [get_shape_count](#get_shape_count)<br>
&emsp;9.4\. [get_skip_reason](#get_skip_reason)<br>
&emsp;9.5\. [get_skipped_bodies](#get_skipped_bodies)<br>
10\. [Decisions](#decisions)<br>
11\. [Example](#example)<br>
12\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** finds the `StaticBody3D` nodes in its area, joins their boxes and replaces them in the physics engine.
- **Does not:** merge 2D walls (that is [CollisionChunk2D](Class-CollisionChunk2D)), build levels from cells (that is [GridMap](https://docs.godotengine.org/en/stable/classes/class_gridmap.html)), merge meshes for drawing, or detect bodies (that is [Area3D](https://docs.godotengine.org/en/stable/classes/class_area3d.html)).
- **Used by:** scenes with floors and walls made of many single boxes.
- **Data model:** [#1513](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1513), `CollisionChunk3D`.

## Description

Put the node next to the walls and set its [size](#size). It joins the boxes of every `StaticBody3D` below its parent that is in the area.

- Only `BoxShape3D` is joined, and only if two boxes form exactly one larger box.
- The game plays as before. So a body keeps its own collider if it cannot be merged safely, see [SkipReason](#skipreason).
- Walls in a group stay single, unless the group is in [collider_groups](#collider_groups).
- Merging happens before the first physics step, and nothing is saved in the scene.
- It works the same in Godot Physics and in Jolt, on all platforms and on the web. Use it from the main thread only.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `Array[StringName]` | [collider_groups](#collider_groups) = `[]` |
| 0.4.0 | `bool` | [enabled](#enabled) = `true` |
| 0.4.0 | `Vector3` | [size](#size) = `Vector3(20, 20, 20)` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `void` | [bake](#bake)() |
| 0.4.0 | `Array[StaticBody3D]` | [get_merged_bodies](#get_merged_bodies)() const |
| 0.4.0 | `int` | [get_shape_count](#get_shape_count)() const |
| 0.4.0 | `SkipReason` | [get_skip_reason](#get_skip_reason)(body: StaticBody3D) const |
| 0.4.0 | `Array[StaticBody3D]` | [get_skipped_bodies](#get_skipped_bodies)() const |

## Signals

### baked
**baked**()

Emitted after the chunk was built: at the start, after [bake](#bake), and after a body left it. Also emitted when nothing was merged.

## Enumerations

### SkipReason

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.4.0 | `SKIP_REASON_NONE` | 0 | The body is merged. |
| 0.4.0 | `SKIP_REASON_OUTSIDE` | 1 | The body is not in the area, not below the parent, new since the last build, or an `AnimatableBody3D`. |
| 0.4.0 | `SKIP_REASON_OTHER_CHUNK` | 2 | Another chunk has the body. |
| 0.4.0 | `SKIP_REASON_TAGGED` | 3 | The body or one of its shapes has a script, metadata, a node tag or a connected signal, one of its shapes is in a group, or the body has a collision exception. A joint makes one, unless `exclude_nodes_from_collision` is off. Metadata that starts with `_` does not count, so walls that are locked or grouped in the editor are merged. |
| 0.4.0 | `SKIP_REASON_SHAPE` | 4 | A shape is not a box, the box is skewed or flat, or there is no shape. |
| 0.4.0 | `SKIP_REASON_DISABLED` | 6 | A shape is switched off, so the game may want to switch it on. |
| 0.4.0 | `SKIP_REASON_SURFACE_VELOCITY` | 7 | The body is a conveyor belt: it has a constant velocity. |
| 0.4.0 | `SKIP_REASON_CHANGED` | 8 | The body moved or changed in the game, or a script freed the collider of its group. |
| 0.4.0 | `SKIP_REASON_NO_GAIN` | 9 | No box of the body can be joined with another one. |
| 0.4.0 | `SKIP_REASON_GROUP` | 10 | The body is in a group that is not in [collider_groups](#collider_groups), or in two that are. |

## What Applies When

| When | What applies |
|---|---|
| A `StaticBody3D` below the parent of the chunk | The chunk looks at every one. A body belongs to the chunk if the center of the box around all its shapes is in the area. It is never cut. |
| An `AnimatableBody3D` | It is never taken, because it moves. |
| Two areas overlap | The chunk that comes first in the scene tree takes the body. |
| Two boxes lie side by side, with the same size at the seam and the same rotation | They are joined: they form exactly one larger box. A turn by 90° counts as the same rotation. |
| A gap between two boxes | Gaps up to 1 mm are closed, larger ones stay open. |
| A box inside another one | It disappears. |
| A shape that is not a `BoxShape3D` | It stays single, because merging does not make them faster. |
| Bodies with other layers, masks, priority, friction, bounce, shape margin, solver bias or `input_ray_pickable` | They are merged separately. |
| A wall in a group that is not in [collider_groups](#collider_groups) | It stays single, because a script may ask for the group at a hit. |
| A wall in a group of [collider_groups](#collider_groups) | The walls of the group become a collider of their own. |
| After merging | The single nodes stay in the tree with their meshes, joints and navigation. Their properties do not change, only their shapes rest. |
| Jolt | Resting bodies still count for the project setting `physics/jolt_physics_3d/limits/max_bodies`. |
| A body changes, is freed, or moves against the parent of the chunk | It leaves the chunk. Then the chunk is built again once, before the next physics step. |
| A body is added later | It keeps its own collider until [bake](#bake) is called. |
| The parent of the chunk moves | The colliders follow it, so a whole level can move. |
| In the editor | The 3D view shows the merged boxes with a color per group, and the inspector shows the numbers and the reasons. |
| In the editor, nothing is merged | The Scene dock warns: "No wall is merged. Move the area over static bodies with box shapes that are below the parent of this node." |
| A hit on a wall without a group | It returns the chunk as the collider. An `Area3D` reports it too. A collision exception or a ray that leaves out a single wall does not work on a merged one. Layer and mask of the hit body come from `PhysicsServer3D`, as with `GridMap`. |
| A hit on a wall of a listed group | It returns a hidden child of the chunk: a `StaticBody3D` in that group, so `collider.is_in_group(&"wood")` works the same for merged and single walls. |
| The hidden child of a listed group | It has the layer, mask, priority and physics material of its walls. If they differ inside a group, there is one child per kind, all in the group. `get_tree().get_nodes_in_group()` returns it too. Its parent is the chunk. It exists only in the running game. It is not saved, not duplicated, and `get_children()` leaves it out. |
| A script frees the hidden child | Its walls get their own colliders back before the next physics step. |

## Property Descriptions

### collider_groups
`Array[StringName]` **collider_groups**

The groups whose walls are merged, each into a collider of its own. The order does not matter. If the list is empty, every wall in a group stays single. A wall in two listed groups, or in a listed and another one, stays single too. The inspector suggests the global groups of the project.

Write the group into the list, and its walls become a collider of their own. Only groups of the body itself count, not groups of its parent. Groups that start with `_` belong to the engine and do not count.

Assign a new list to change it in the game. `append()` on the returned one changes nothing. It takes effect with the next [bake](#bake). On invalid input: an empty name, a double one, or one that starts with `_` is ignored, the others work. A group without walls is no error. In the editor, the Scene dock warns: "Collider Groups has an empty, double or reserved name. It is ignored."

### enabled
`bool` **enabled**

If `false`, every body has its own collider. Switch it to compare, or to find out if a problem comes from merging. Changed in the game, it takes effect before the next physics step. There is no invalid input.

### size
`Vector3` **size**

Width, height and depth of the area in meters, around the position of the node. The area turns and scales with the node. Changed in the game, it takes effect with the next [bake](#bake). On invalid input: a negative number gives an error and the old value stays. With a zero in one direction, nothing is merged.

## Method Descriptions

### bake
`void` **bake**()

Looks at all bodies again and builds the chunk before the next physics step. Takes in new bodies and bodies with `SKIP_REASON_CHANGED`. Also call it after a merged wall got a joint, or after groups changed. Several calls in one frame build once. On invalid input: there are no arguments. Outside the tree it does nothing, the chunk is built when it enters.

### get_merged_bodies
`Array[StaticBody3D]` **get_merged_bodies**() const

Returns the bodies whose shapes are merged, of all groups. Not the hidden colliders of the groups. Empty before the first [baked](#baked) and while [enabled](#enabled) is `false`. There is no invalid input.

### get_shape_count
`int` **get_shape_count**() const

Returns the number of merged boxes in the physics engine, of all groups together. 0 if nothing is merged. There is no invalid input.

### get_skip_reason
`SkipReason` **get_skip_reason**(body: StaticBody3D) const

Returns why `body` keeps its own collider. The first reason that fits counts, in the order of [SkipReason](#skipreason). On invalid input: `null` gives an error and `SKIP_REASON_OUTSIDE`.

### get_skipped_bodies
`Array[StaticBody3D]` **get_skipped_bodies**() const

Returns the bodies in the area that keep their own collider. Freed bodies are not in it. There is no invalid input.

## Decisions

| Question | Decision | Example |
|---|---|---|
| Why the name `CollisionChunk3D`? | It is the 3D half of `CollisionChunk2D`, with the same calls. (decided by me, 2026-12-20) | `$CollisionChunk3D.bake()` |
| Why only boxes? | Only larger boxes were faster. One large triangle mesh was slower in Godot Physics. (decided by me, 2026-12-20) | `SKIP_REASON_SHAPE` |
| Why do walls with a joint stay single? | The door on the hinge would get stuck on the merged wall. (decided by the agent, 2026-12-20) | `chunk.get_skip_reason(body)` |
| Why is there no reason with the number 5? | The numbers are the ones of `CollisionChunk2D`. There, 5 is a one-way platform, which 3D does not have. (decided by the agent, 2026-12-20) | `SKIP_REASON_DISABLED` is 6 |
| Why a `Node3D` and not a `StaticBody3D`? | It holds several bodies, one per kind of wall. `GridMap` does the same. (decided by the agent, 2026-12-20) | `collision.get_collider() is CollisionChunk3D` |
| Why does a changed body stay out? | A wall that moves every frame would build the chunk every frame. (decided by the agent, 2026-12-20) | `chunk.bake()` |
| Why is there no `bake_polygons`? | 3D levels have no painted walls without a collider. A mesh gets its box in the editor. (decided by the agent, 2026-12-20) | Mesh > Create Collision Shape... |
| Why a list of groups? | Each group becomes a collider of its own, so a hit can tell the group. (my idea, 2026-12-20) | `[&"wood", &"stone"]` |
| Why not just `groups`? | `Node` has a method `get_groups()` already, the getter would have the same name. (decided by the agent, 2026-12-20) | `chunk.collider_groups` |
| Why is the collider of a group a `StaticBody3D`? | Scripts that ask a hit for its group or layer go on working. An exception with it counts for all walls of the group. (decided by the agent, 2026-12-20) | `collider is StaticBody3D` |
| Why does a wall in two listed groups stay single? | The collider of one group would hide the other group. (decided by the agent, 2026-12-20) | `SKIP_REASON_GROUP` |
| Why does a wall with a node tag stay single? | A script may ask for the tag at a hit, see [Node Tags](Node-Tags). (decided by the agent, 2026-12-20) | `collider.has_node_tag("wood")` |

## Example

**GDScript**
```gdscript
@onready var chunk: CollisionChunk3D = $CollisionChunk3D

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
    var chunk = GetNode<CollisionChunk3D>(path: "CollisionChunk3D");
    await ToSignal(source: chunk, signal: CollisionChunk3D.SignalName.Baked);
    GD.Print($"{chunk.GetMergedBodies().Count} walls, {chunk.GetShapeCount()} shapes");
    foreach (StaticBody3D body in chunk.GetSkippedBodies())
    {
        GD.Print($"{body.Name} stays single: {chunk.GetSkipReason(body: body)}");
    }
}
```

## Guides

- [Collision-Chunks-3D](Collision-Chunks-3D)
