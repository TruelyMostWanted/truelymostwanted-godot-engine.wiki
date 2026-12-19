# CollisionObject3D

**Inherits:** Node3D < Node < Object

Abstract base class of the 3D physics objects: bodies and areas. This page lists only what this fork changes. For the other members, see the Godot class reference.

<!-- toc -->
**Contents**

1\. [Planned changes](#planned-changes)<br>
&emsp;1.1\. [Responsibility](#responsibility)<br>
&emsp;1.2\. [collision_layer](#collision_layer)<br>
&emsp;1.3\. [collision_mask](#collision_mask)<br>
&emsp;1.4\. [get_collision_layer_value](#get_collision_layer_value)<br>
&emsp;1.5\. [get_collision_mask_value](#get_collision_mask_value)<br>
&emsp;1.6\. [set_collision_layer_value](#set_collision_layer_value)<br>
&emsp;1.7\. [set_collision_mask_value](#set_collision_mask_value)<br>
&emsp;1.8\. [C#: lines to look at](#c-lines-to-look-at)<br>
&emsp;1.9\. [All classes with the same change](#all-classes-with-the-same-change)<br>
&emsp;1.10\. [Platforms](#platforms)<br>
&emsp;1.11\. [Decisions](#decisions)
<!-- /toc -->

## Planned changes

> **Status:** 🟡 Planned · Contract: [#945](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/945) · Version: 0.4.0

An object can be on 64 collision layers instead of 32, and scan 64. No name changes and no member is new. The work starts only if a measurement shows that it costs nothing a player can notice. Guide: [Collision Layers](Collision-Layers).

### Responsibility

- **Does:** says on which layers an object is, and which layers it scans.
- **Does not:** choose what a ray sees (that is [PhysicsRayQueryParameters3D](Class-PhysicsRayQueryParameters3D#planned-changes)).
- **Used by:** `StaticBody3D`, `CharacterBody3D`, `RigidBody3D`, `Area3D`, the inspector and my scripts.

**GDScript**
```gdscript
# trap.gd
extends Area3D

func _ready() -> void:
	set_collision_layer_value(1, false)
	set_collision_layer_value(40, true)  # the trap is on layer 40
	set_collision_mask_value(1, false)
	set_collision_mask_value(2, true)    # it scans layer 2, the player
```

**C#**
```csharp
// Trap.cs
using Godot;

public partial class Trap : Area3D
{
    public override void _Ready()
    {
        SetCollisionLayerValue(layerNumber: 1, value: false);
        SetCollisionLayerValue(layerNumber: 40, value: true);  // the trap is on layer 40
        SetCollisionMaskValue(layerNumber: 1, value: false);
        SetCollisionMaskValue(layerNumber: 2, value: true);    // it scans layer 2, the player
    }
}
```

| Type | Name | Default |
|---|---|---|
| `int` | [collision_layer](#collision_layer) | `1` |
| `int` | [collision_mask](#collision_mask) | `1` |

| Return | Signature |
|---|---|
| `bool` | [get_collision_layer_value](#get_collision_layer_value)(layer_number: `int`) const |
| `bool` | [get_collision_mask_value](#get_collision_mask_value)(layer_number: `int`) const |
| `void` | [set_collision_layer_value](#set_collision_layer_value)(layer_number: `int`, value: `bool`) |
| `void` | [set_collision_mask_value](#set_collision_mask_value)(layer_number: `int`, value: `bool`) |

### collision_layer
`int` **collision_layer** = `1`
- `void set_collision_layer(value: int)`
- `int get_collision_layer()`

The layers this object is on, one bit per layer. Layer `n` is bit `n - 1`, so layer 40 is `1 << 39`.

- Every `int` is valid. `0` is no layer, `-1` is all 64 layers.
- Layer 64 is the sign bit. A value with it prints as a negative number, the layers are right.
- `4294967295` still means layers 1 to 32.
- In C# the type is `ulong` instead of `uint`.

### collision_mask
`int` **collision_mask** = `1`
- `void set_collision_mask(value: int)`
- `int get_collision_mask()`

The layers this object scans. The same rules as for `collision_layer`.

### get_collision_layer_value
`bool` **get_collision_layer_value**(layer_number: `int`) const

Returns `true` if the object is on this layer, 1 to 64. On invalid input: an error and `false`.

### get_collision_mask_value
`bool` **get_collision_mask_value**(layer_number: `int`) const

Returns `true` if the object scans this layer, 1 to 64. On invalid input: an error and `false`.

### set_collision_layer_value
`void` **set_collision_layer_value**(layer_number: `int`, value: `bool`)

Switches one layer on or off, 1 to 64. The other layers stay as they are. On invalid input: an error, and nothing changes.

```
Collision layer number must be between 1 and 64 inclusive.
```

### set_collision_mask_value
`void` **set_collision_mask_value**(layer_number: `int`, value: `bool`)

Switches one scanned layer on or off, 1 to 64. On invalid input: the same error, and nothing changes.

### C#: lines to look at

| Line | What happens | Write instead |
|---|---|---|
| `uint mask = body.CollisionMask;` | The build stops here. | `ulong mask = body.CollisionMask;` |
| `body.CollisionLayer = 1 << 39;` | Layer 8, because `1` has only 32 bits. No error. | `1UL << 39` |
| `body.CollisionMask &= ~(1u << 3);` | Layer 4 goes off, and layers 33 to 64 too. No error. | `body.SetCollisionMaskValue(layerNumber: 4, value: false);` |
| `[Export(PropertyHint.Layers3DPhysics)] public uint Targets` | The inspector shows 64 layers, but the variable keeps only 1 to 32. | `public ulong Targets` |

A game that uses only layers 1 to 32 has to change the first line, the others act as before.

### All classes with the same change

Everything that shows physics layers today takes 64. The names stay.

| Class | Members |
|---|---|
| `CollisionObject2D`, `CollisionObject3D`, `SoftBody3D`, `GridMap`, `CSGShape3D` | `collision_layer`, `collision_mask` and their `_value` methods |
| `RayCast2D`, `RayCast3D`, `ShapeCast2D`, `ShapeCast3D` | `collision_mask` and its `_value` methods |
| `SpringArm3D`, `SkeletonModification2DJiggle` | `collision_mask` |
| `PhysicsRayQueryParameters2D` and `3D`, `PhysicsShapeQueryParameters2D` and `3D`, `PhysicsPointQueryParameters2D` and `3D` | `collision_mask`, default all 64 layers |
| `CharacterBody2D`, `CharacterBody3D` | `platform_floor_layers`, `platform_wall_layers` |
| `TileSet` | `set_physics_layer_collision_layer()`, `set_physics_layer_collision_mask()` and their getters |
| `NavigationMesh`, `NavigationPolygon` | `geometry_collision_mask`, `parsed_collision_mask` and their `_value` methods |
| `AudioStreamPlayer2D`, `AudioStreamPlayer3D` | `area_mask` |
| `PhysicsServer2D`, `PhysicsServer3D`, `PhysicsDirectBodyState2D` and `3D` | every layer and mask of areas, bodies and soft bodies |
| 3D scene import | `physics/layer`, `physics/mask` |
| `@export_flags_2d_physics`, `@export_flags_3d_physics` | the grid in the inspector |

- `PhysicsServer2DExtension`, `PhysicsServer3DExtension` and their state classes: an addon with its own physics engine sees layers 1 to 32 until it is rebuilt.
- Render, light, navigation and avoidance layers do not change.

### Platforms

- The same on Windows, Linux, macOS, Android, iOS and the web. Threads: as today.
- Plain Godot drops layers 33 to 64 when it opens the scene.
- Jolt still takes at most 8192 different pairs of layer and mask, then its error appears.

### Decisions

#### Why no second property for layers 33 to 64?

One thing has one property. Old scenes and scripts stay as they are. (decided by the agent, 2026-12-19)

```gdscript
trap.collision_layer = (1 << 3) | (1 << 39)  # layers 4 and 40
```

#### Why does layer 64 give a negative number?

The `int` of a script has a sign, and layer 64 is that bit. Leaving the layer out would be one more exception to learn. (decided by the agent, 2026-12-19)

```gdscript
trap.collision_layer = 1 << 63
print(trap.get_collision_layer_value(64))  # true
```

#### Why is the old "all" only 32 layers?

A saved `4294967295` is 32 layers switched on. Nothing new may switch on by itself. (decided by the agent, 2026-12-19)

```gdscript
trap.collision_mask = 4294967295  # layers 1 to 32
trap.collision_mask = -1          # all 64
```
