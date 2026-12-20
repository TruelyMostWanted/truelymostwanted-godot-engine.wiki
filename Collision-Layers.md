# Collision Layers

<!-- no version box -->

Collision layers say what meets what. This page puts a trap on layer 4, lets the player find it, and shows what to do when your layers are full. Everything here is part of Godot. For rays, see also [[Class-PhysicsRayQueryParameters3D]] and [[Class-PhysicsRayQueryParameters2D]].

<!-- toc -->
**Contents**

1\. [Where you see it](#where-you-see-it)<br>
2\. [Data model and files](#data-model-and-files)<br>
3\. [Use it](#use-it)<br>
&emsp;3.1\. [1. Name the layers](#1-name-the-layers)<br>
&emsp;3.2\. [2. Put the trap on layer 4](#2-put-the-trap-on-layer-4)<br>
&emsp;3.3\. [3. See the trap before you step on it](#3-see-the-trap-before-you-step-on-it)<br>
&emsp;3.4\. [4. Let the designer choose the layers](#4-let-the-designer-choose-the-layers)<br>
&emsp;3.5\. [When something goes wrong](#when-something-goes-wrong)<br>
4\. [More kinds than layers](#more-kinds-than-layers)<br>
&emsp;4.1\. [One layer per job](#one-layer-per-job)<br>
&emsp;4.2\. [Tell them apart with groups](#tell-them-apart-with-groups)<br>
&emsp;4.3\. [Let two bodies ignore each other](#let-two-bodies-ignore-each-other)<br>
&emsp;4.4\. [2D and 3D count separately](#2d-and-3d-count-separately)<br>
5\. [Further](#further)
<!-- /toc -->

## Where you see it

Select a body or an area and open **Collision** in the inspector. Each number is one of the 32 layers. Click the small arrow to unfold all of them.

## Data model and files

Each object has two numbers: `collision_layer` says where it is, `collision_mask` says what it scans. One bit is one layer, and layer 4 is bit 3. A scene file stores the number:

```ini
[node name="Trap" type="Area3D"]
collision_layer = 8
collision_mask = 2
```

The names are in `project.godot`:

```ini
[layer_names]
3d_physics/layer_2="Player"
3d_physics/layer_4="Traps"
```

## Use it

### 1. Name the layers

Open **Project > Project Settings > Layer Names > 3D Physics** and type `Player` for layer 2 and `Traps` for layer 4. 2D and 3D have their own lists.

You can also right-click a layer in the inspector and rename it there.

### 2. Put the trap on layer 4

In the inspector, open **Layer** and click 4. In **Mask**, click 2, so that the trap scans the player. Switch layer 1 off in both. The three dots open a list with all named layers.

- Drag over the grid to switch several layers.
- Ctrl+click keeps only one layer.

The same in a script:

**GDScript**
```gdscript
# trap.gd
extends Area3D

func _ready() -> void:
	set_collision_layer_value(1, false)
	set_collision_layer_value(4, true)   # Traps
	set_collision_mask_value(1, false)
	set_collision_mask_value(2, true)    # Player
	body_entered.connect(func(body: Node3D) -> void: print("%s is in the trap" % body.name))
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
        SetCollisionLayerValue(layerNumber: 4, value: true);   // Traps
        SetCollisionMaskValue(layerNumber: 1, value: false);
        SetCollisionMaskValue(layerNumber: 2, value: true);    // Player
        BodyEntered += (body) => GD.Print($"{body.Name} is in the trap");
    }
}
```

Put the player on layer 2. Run the game and walk into the trap: the console prints `Player is in the trap`.

### 3. See the trap before you step on it

A ray sees only the layers of its mask. This one looks for traps:

```gdscript
# player.gd
extends CharacterBody3D

func _physics_process(_delta: float) -> void:
	var query := PhysicsRayQueryParameters3D.create(position, position + Vector3(0, 0, -5), 1 << 3)
	query.collide_with_areas = true  # the trap is an Area3D
	if get_world_3d().direct_space_state.intersect_ray(query):
		print("Trap ahead")
```

```csharp
// Player.cs
using Godot;

public partial class Player : CharacterBody3D
{
    public override void _PhysicsProcess(double delta)
    {
        var query = PhysicsRayQueryParameters3D.Create(from: Position, to: Position + new Vector3(x: 0, y: 0, z: -5), collisionMask: 1u << 3);
        query.CollideWithAreas = true;  // the trap is an Area3D
        if (GetWorld3D().DirectSpaceState.IntersectRay(parameters: query).Count > 0)
        {
            GD.Print("Trap ahead");
        }
    }
}
```

- Without a mask, the ray sees all 32 layers.
- `RayCast3D` and `ShapeCast3D` have the same grid in the inspector and `set_collision_mask_value()`.

### 4. Let the designer choose the layers

Export a variable, and the inspector shows the same grid with the same names.

```gdscript
@export_flags_3d_physics var targets: int = 1 << 3
```

```csharp
[Export(PropertyHint.Layers3DPhysics)]
public uint Targets { get; set; } = 1u << 3;
```

### When something goes wrong

A wrong layer number shows an error in the debugger, and the game goes on.

| Input | Result |
|---|---|
| `set_collision_layer_value(33, true)` | error, nothing changes |
| `set_collision_layer_value(0, true)` | error, layers count from 1 |
| `get_collision_mask_value(33)` | error, `false` |
| `collision_mask = 0` | no error, the object scans nothing |

The trap does not react? Check these three:

1. The trap scans the layer of the player, not its own.
2. Both have a `CollisionShape3D` with a shape.
3. For a ray: `collide_with_areas` is on.

## More kinds than layers

32 layers sound few. These four ways keep them free.

### One layer per job

A layer answers one question: who needs to find this? Fire, spikes and poison are all found by the same player, so they share the layer `Traps`. Do not make a layer for each.

| Instead of | Take |
|---|---|
| Spikes, Fire, Poison | `Traps` |
| Coins, Keys, Potions | `Loot` |
| Orc, Goblin, Dragon | `Enemies` |

### Tell them apart with groups

Add the trap to the group `fire` in the **Groups** dock. When the two meet, ask for it:

```gdscript
func _on_trap_detector_area_entered(area: Area3D) -> void:
	if area.is_in_group("fire"):
		print("It burns")
```

```csharp
private void OnTrapDetectorAreaEntered(Area3D area)
{
    if (area.IsInGroup(group: "fire"))
    {
        GD.Print("It burns");
    }
}
```

The engine still finds every trap of the layer, then your script sorts. With thousands of contacts per step, a layer of its own is faster.

### Let two bodies ignore each other

A bullet must not hit the one who shot it. This needs no layer:

```gdscript
bullet.add_collision_exception_with(shooter)
```

```csharp
bullet.AddCollisionExceptionWith(body: shooter);
```

It works for bodies, not for areas. Use it for a few pairs. For a whole team, take a layer.

### 2D and 3D count separately

A game with a 3D world and a 2D minigame has a full list for each.

## Further

- Bodies, areas, tile sets, grid maps and CSG shapes use the same layers.
- Render, light, navigation and avoidance layers are lists of their own.
- For marks on nodes that have nothing to do with collisions, node tags are planned ([#922](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/922)).
- More than 32 layers are on hold ([#945](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/945)).
