# Collision Layers

> **Status:** 🟡 Planned · Docs: [#945](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/945) · Version: 0.4.0

Collision layers say what meets what. This page puts a trap on layer 40, lets the player find it, and shows what to do when your layers are full. Every call is explained in [[Class-CollisionObject3D]], [[Class-CollisionObject2D]], [[Class-PhysicsRayQueryParameters3D]] and [[Class-PhysicsRayQueryParameters2D]].

Layers 33 to 64 are planned and come only if a measurement shows that they cost nothing a player can notice. The part [More kinds than layers](#more-kinds-than-layers) works today, with 32.

<!-- toc -->
**Contents**

1\. [Where you see it](#where-you-see-it)<br>
2\. [Data model and files](#data-model-and-files)<br>
3\. [Use it](#use-it)<br>
&emsp;3.1\. [1. Name the layers](#1-name-the-layers)<br>
&emsp;3.2\. [2. Put the trap on layer 40](#2-put-the-trap-on-layer-40)<br>
&emsp;3.3\. [3. See the trap before you step on it](#3-see-the-trap-before-you-step-on-it)<br>
&emsp;3.4\. [4. Let the designer choose the layers](#4-let-the-designer-choose-the-layers)<br>
&emsp;3.5\. [5. Use layer 64](#5-use-layer-64)<br>
&emsp;3.6\. [6. Save a mask](#6-save-a-mask)<br>
&emsp;3.7\. [7. Bring an old project along](#7-bring-an-old-project-along)<br>
&emsp;3.8\. [When something goes wrong](#when-something-goes-wrong)<br>
&emsp;3.9\. [C++ (GDExtension)](#c-gdextension)<br>
4\. [More kinds than layers](#more-kinds-than-layers)<br>
&emsp;4.1\. [One layer per job](#one-layer-per-job)<br>
&emsp;4.2\. [Tell them apart with groups](#tell-them-apart-with-groups)<br>
&emsp;4.3\. [Let two bodies ignore each other](#let-two-bodies-ignore-each-other)<br>
&emsp;4.4\. [2D and 3D count separately](#2d-and-3d-count-separately)<br>
5\. [Example](#example)<br>
6\. [Further](#further)<br>
7\. [Measurements](#measurements)
<!-- /toc -->

## Where you see it

Select a body or an area and open **Collision** in the inspector. Click the small arrow to unfold all 64 layers. Layers 1 to 32 sit where they always were.

![Sketch of the inspector: the layer grid folded, unfolded with 64 layers and read-only, with a trap on layers 4 and 40](images/Collision-Layers/inspector-grid.png)

<!-- chapter 3: screenshot images/Collision-Layers/inspector.png -->

## Data model and files

Each object has two numbers: `collision_layer` says where it is, `collision_mask` says what it scans. One bit is one layer, and layer 40 is bit 39. A scene file stores the number:

```ini
[node name="Trap" type="Area3D"]
collision_layer = 549755813888
collision_mask = 2
```

The names are in `project.godot`:

```ini
[layer_names]
3d_physics/layer_2="Player"
3d_physics/layer_40="Traps"
```

## Use it

### 1. Name the layers

Open **Project > Project Settings > Layer Names > 3D Physics** and type `Player` for layer 2 and `Traps` for layer 40. 2D and 3D have their own lists.

![Sketch of the project settings with the names of layers 33 to 64](images/Collision-Layers/project-settings-names.png)

You can also right-click a layer in the inspector and rename it there.

### 2. Put the trap on layer 40

In the inspector, unfold **Layer** and click 40. In **Mask**, click 2, so that the trap scans the player. Switch layer 1 off in both. The three dots open a list with all named layers.

- Drag over the grid to switch several layers.
- Ctrl+click keeps only one layer.

![Sketch of the tooltip of a layer, the menu with the named layers and the rename window](images/Collision-Layers/inspector-names.png)

The same in a script:

**GDScript**
```gdscript
# trap.gd
extends Area3D

func _ready() -> void:
	set_collision_layer_value(1, false)
	set_collision_layer_value(40, true)  # Traps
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
        SetCollisionLayerValue(layerNumber: 40, value: true);  // Traps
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
	var query := PhysicsRayQueryParameters3D.create(position, position + Vector3(0, 0, -5), 1 << 39)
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
        var query = PhysicsRayQueryParameters3D.Create(from: Position, to: Position + new Vector3(x: 0, y: 0, z: -5), collisionMask: 1UL << 39);
        query.CollideWithAreas = true;  // the trap is an Area3D
        if (GetWorld3D().DirectSpaceState.IntersectRay(parameters: query).Count > 0)
        {
            GD.Print("Trap ahead");
        }
    }
}
```

- In C#, write `1UL << 39`. With `1 << 39` you get layer 8, without an error.
- Without a mask, the ray sees all 64 layers.
- `RayCast3D` and `ShapeCast3D` have the same grid in the inspector and `set_collision_mask_value()`.

### 4. Let the designer choose the layers

Export a variable, and the inspector shows the same grid with the same names.

```gdscript
@export_flags_3d_physics var targets: int = 1 << 39
```

```csharp
[Export(PropertyHint.Layers3DPhysics)]
public ulong Targets { get; set; } = 1UL << 39;
```

In C#, take `ulong`. A `uint` forgets layers 33 to 64.

### 5. Use layer 64

Layer 64 works like the others. Only its number looks odd, because an `int` has a sign:

```gdscript
set_collision_layer_value(64, true)
print(collision_layer < 0)            # true
print(get_collision_layer_value(64))  # true
```

```csharp
SetCollisionLayerValue(layerNumber: 64, value: true);
GD.Print(GetCollisionLayerValue(layerNumber: 64));  // True
```

So never ask `collision_layer > 0`. Ask `collision_layer != 0`.

### 6. Save a mask

Scenes, resources and `ConfigFile` keep all 64 layers. JSON does not: its numbers are exact only up to layer 53. Save the mask as text there:

```gdscript
var json := JSON.stringify({"mask": str(collision_mask)})
var data: Dictionary = JSON.parse_string(json)
collision_mask = int(data["mask"])
```

```csharp
string text = ((long)CollisionMask).ToString();
CollisionMask = (ulong)long.Parse(s: text);
```

### 7. Bring an old project along

| You have | What happens |
|---|---|
| Scenes with layers 1 to 32 | They play as before and are saved without a change. |
| A mask with all 32 layers on | It stays layers 1 to 32. |
| GDScript | Nothing to change. |
| C# that stores a mask in a `uint` | The build stops at this line. Write `ulong`. |
| C# with `CollisionMask &= ~(1u << 3)` | It also clears layers 33 to 64. Use `SetCollisionMaskValue()`. |
| An addon built for Godot 4.8 | It loads and works with layers 1 to 32. |
| The scene opened in plain Godot | Layers 33 to 64 are dropped. Save there only if you do not need them. |

### When something goes wrong

A wrong layer number shows an error in the debugger, and the game goes on.

![Sketch of the debugger with the error for a wrong layer number, and empty](images/Collision-Layers/debugger-errors.png)

| Input | Result |
|---|---|
| `set_collision_layer_value(65, true)` | error, nothing changes |
| `set_collision_layer_value(0, true)` | error, layers count from 1 |
| `get_collision_mask_value(65)` | error, `false` |
| `collision_mask = 0` | no error, the object scans nothing |

The trap does not react? Check these three:

1. The trap scans the layer of the player, not its own.
2. Both have a `CollisionShape3D` with a shape.
3. For a ray: `collide_with_areas` is on.

### C++ (GDExtension)

<!-- chapter 3: C++ example -->

## More kinds than layers

This part needs no layer above 32 and works in every Godot 4 project.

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

## Example

<!-- chapter 3: link to the trap scene in the test project, GDScript and C# -->

## Further

- Works the same on Windows, Linux, macOS, Android, iOS and the web.
- Bodies, areas, tile sets, grid maps, CSG shapes, imported 3D scenes and more take 64 layers: [all classes](Class-CollisionObject3D#all-classes-with-the-same-change).
- Render, light, navigation and avoidance layers stay as they are.
- Jolt takes at most 8192 different pairs of layer and mask.
- For marks on nodes that have nothing to do with collisions, see node tags ([#922](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/922)). For a grid of bits inside your game, see `BitmaskEdit` ([#946](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/946)). Both are planned.
- Issue: [#945](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/945)

## Measurements

<!-- chapter 3: measurements -->
