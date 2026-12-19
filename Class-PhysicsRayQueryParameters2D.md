# PhysicsRayQueryParameters2D

**Inherits:** RefCounted < Object

Provides parameters for `PhysicsDirectSpaceState2D.intersect_ray()`. This page lists only what this fork changes: the parameters are also the shared settings of `intersect_rays_into()`. For the other members, see the Godot class reference.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Planned changes](#planned-changes)<br>
&emsp;2.1\. [Responsibility](#responsibility)<br>
&emsp;2.2\. [collision_mask](#collision_mask)<br>
&emsp;2.3\. [create](#create)<br>
&emsp;2.4\. [Decisions](#decisions)<br>
3\. [Properties](#properties)<br>
4\. [Property descriptions](#property-descriptions)<br>
5\. [Measurements](#measurements)
<!-- /toc -->

## Description
`PhysicsDirectSpaceState2D.intersect_rays_into()` takes the mask, the shared `exclude` set and the flags (`collide_with_areas`, `collide_with_bodies`, `hit_from_inside`, `hit_back_faces` where they exist) from this object. Guide: [[Physics-Intersect-Rays]]. Related: [[Class-PhysicsDirectSpaceState2D]].

## Planned changes

> **Status:** 🟡 Planned · Contract: [#945](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/945) · Version: 0.4.0

A ray can look for 64 collision layers instead of 32. No name changes. The work starts only if a measurement shows that it costs nothing a player can notice. Guide: [Collision Layers](Collision-Layers).

### Responsibility

- **Does:** says from where to where a ray goes and which layers it sees.
- **Does not:** put an object on a layer (that is [CollisionObject2D](Class-CollisionObject2D#planned-changes)).
- **Used by:** `PhysicsDirectSpaceState2D.intersect_ray()` and [intersect_rays_into()](Class-PhysicsDirectSpaceState2D).

**GDScript**
```gdscript
# player.gd, in _physics_process()
var query := PhysicsRayQueryParameters2D.create(position, position + Vector2(200, 0), 1 << 39)  # only layer 40
query.collide_with_areas = true  # the trap is an Area2D
var hit := get_world_2d().direct_space_state.intersect_ray(query)
if hit:
	print("Trap ahead")
```

**C#**
```csharp
// Player.cs, in _PhysicsProcess()
var query = PhysicsRayQueryParameters2D.Create(from: Position, to: Position + new Vector2(x: 200, y: 0), collisionMask: 1UL << 39);  // only layer 40
query.CollideWithAreas = true;  // the trap is an Area2D
var hit = GetWorld2D().DirectSpaceState.IntersectRay(parameters: query);
if (hit.Count > 0)
{
    GD.Print("Trap ahead");
}
```

| Type | Name | Default |
|---|---|---|
| `int` | [collision_mask](#collision_mask) | `-1` |

| Return | Signature |
|---|---|
| `PhysicsRayQueryParameters2D` | [create](#create)(from: `Vector2`, to: `Vector2`, collision_mask: `int` = -1, exclude: `Array[RID]` = []) static |

### collision_mask
`int` **collision_mask** = `-1`
- `void set_collision_mask(value: int)`
- `int get_collision_mask()`

The layers the ray sees, one bit per layer. `-1` is all 64 layers, before it was `4294967295`.

- Every `int` is valid. With `0` the ray sees nothing, without an error.
- `4294967295` means layers 1 to 32.
- In C# the type is `ulong`, all layers are `ulong.MaxValue`.

### create
`PhysicsRayQueryParameters2D` **create**(from: `Vector2`, to: `Vector2`, collision_mask: `int` = -1, exclude: `Array[RID]` = []) static

Returns new parameters. Without a mask the ray sees all 64 layers.

- On invalid input: every mask is valid, as for `collision_mask`. The other parameters work as today.
- In C#, `1 << 39` is layer 8 and gives no error. Write `1UL << 39`.
- An addon built for Godot 4.8 keeps working. Its own default is the old one, so its rays see layers 1 to 32 until it is rebuilt.

### Decisions

#### Why does the default change to `-1`?

A ray without a mask finds everything. With the old number it would miss a trap on layer 40. (decided by the agent, 2026-12-19)

```gdscript
PhysicsRayQueryParameters2D.create(from, to)              # all 64 layers
PhysicsRayQueryParameters2D.create(from, to, 4294967295)  # layers 1 to 32
```

## Properties
| Type | Name | Note |
|---|---|---|
| Vector2 | from | Ignored by `intersect_rays_into()` |
| Vector2 | to | Ignored by `intersect_rays_into()` |

## Property descriptions
- **from**: starting point of the ray in global coordinates. Ignored by `PhysicsDirectSpaceState2D.intersect_rays_into()`, which takes its rays from two arrays.
- **to**: ending point of the ray in global coordinates. Ignored by `PhysicsDirectSpaceState2D.intersect_rays_into()`, which takes its rays from two arrays.

## Measurements
No timings of its own; see the [Measurements of Physics-Intersect-Rays](Physics-Intersect-Rays#measurements).
