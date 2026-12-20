# Collision Chunks 3D

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#961](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/961)

A collision chunk turns many small boxes into a few large ones, so physics has less to do and nothing bumps at the seams. You keep building with single plates and blocks. This page does it for a dungeon. Every name is explained in [[Class-CollisionChunk3D]]. For 2D, see [[Collision-Chunks]].

<!-- toc -->
**Contents**

1\. [When to use it](#when-to-use-it)<br>
2\. [Where you see it](#where-you-see-it)<br>
3\. [Data model and files](#data-model-and-files)<br>
4\. [Use it](#use-it)<br>
&emsp;4.1\. [1. Give every piece a box](#1-give-every-piece-a-box)<br>
&emsp;4.2\. [2. Add the chunk](#2-add-the-chunk)<br>
&emsp;4.3\. [3. See what stayed single](#3-see-what-stayed-single)<br>
&emsp;4.4\. [4. Find out what was hit](#4-find-out-what-was-hit)<br>
&emsp;4.5\. [5. Break, move and add walls](#5-break-move-and-add-walls)<br>
&emsp;4.6\. [6. Compare](#6-compare)<br>
&emsp;4.7\. [When something goes wrong](#when-something-goes-wrong)<br>
&emsp;4.8\. [C++ (GDExtension)](#c-gdextension)<br>
5\. [Example](#example)<br>
6\. [Further](#further)<br>
7\. [Measurements](#measurements)
<!-- /toc -->

## When to use it

| You have | Take |
|---|---|
| A floor or walls of many single `StaticBody3D` boxes, and many bodies that touch them | `CollisionChunk3D` |
| Balls or boxes that jump at the seams of a floor | `CollisionChunk3D` |
| One floor that never changes | One large `BoxShape3D`, it is just as fast |
| Triangle meshes, convex or round shapes | Nothing, merging does not make them faster |
| A `GridMap` | Nothing, the chunk does not look into it |

## Where you see it

![Sketch of the 3D view: plates and blocks without a chunk, merged, with a door that stays single, an empty area and a chunk that is switched off](images/Collision-Chunks-3D/viewport-states.png)

<!-- chapter 3: screenshot images/Collision-Chunks-3D/dungeon.png -->

## Data model and files

- There is no extra file. The scene holds the node with its size.
  - `Level` (Node3D)
    - `Walls` (Node3D)
      - `Plate1`, `Plate2`, `Door` (StaticBody3D)
    - `CollisionChunk3D`

## Use it

### 1. Give every piece a box

Only pieces with a `BoxShape3D` are merged. To give a mesh a box:

- **In a scene:** select the `MeshInstance3D`, open **Mesh > Create Collision Shape...** and take "Bounding Box".
- **In an imported scene:** open the import settings of the file, turn on "Physics" for the mesh and set "Shape Type" to "Box".

Use snapping when you place the pieces. Gaps up to 1 mm are closed, larger ones stay open.

### 2. Add the chunk

1. Add a `CollisionChunk3D` to the node that holds all walls, here `Level`.
2. Drag the handles until the area covers the walls. The center of a wall has to be inside.
3. The merged boxes appear at once. They follow every change.

For a large level, put several chunks side by side. A wall on the border belongs to one of them.

### 3. See what stayed single

Select the chunk. The inspector shows how many shapes are left and which walls stayed single. A click on a name selects the wall.

![Sketch of the inspector with numbers and reasons, and of the warning in the Scene dock](images/Collision-Chunks-3D/inspector-and-warnings.png)

| Reason | What you can do |
|---|---|
| It has a script, a group, metadata or a signal | Right for doors. If all walls are in the group `walls`, take them out and put the chunk into the group. |
| It has a joint or a collision exception | Nothing, the other body has to pass through it. |
| Its shape is not a box | If it looks like a box, give it one, see step 1. |
| It is a conveyor belt | Nothing, it would work differently. |
| A shape is switched off | Switch it on or delete it. |
| It fits to no other box | Nothing, or move it until both sides have the same size. Layers, friction and bounce have to be the same too. |

### 4. Find out what was hit

A hit returns the chunk, not the wall. Walls that your game asks for need a script or a group, then they stay single:

**GDScript**
```gdscript
extends CharacterBody3D

func _physics_process(_delta: float) -> void:
	move_and_slide()
	for i in get_slide_collision_count():
		var collider := get_slide_collision(i).get_collider()
		if collider is CollisionChunk3D:
			print("a wall")
		elif collider.is_in_group(&"doors"):
			print("a door")
```

**C#**
```csharp
using Godot;

public partial class Player : CharacterBody3D
{
    public override void _PhysicsProcess(double delta)
    {
        MoveAndSlide();
        for (int i = 0; i < GetSlideCollisionCount(); i++)
        {
            GodotObject collider = GetSlideCollision(slideIdx: i).GetCollider();
            if (collider is CollisionChunk3D)
                GD.Print("a wall");
            else if (collider is Node node && node.IsInGroup(group: "doors"))
                GD.Print("a door");
        }
    }
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/character_body3d.hpp>
#include <godot_cpp/classes/kinematic_collision3d.hpp>
#include <godot_cpp/variant/utility_functions.hpp>

using namespace godot;

class Player : public CharacterBody3D {
	GDCLASS(Player, CharacterBody3D)

protected:
	static void _bind_methods() {}

public:
	void _physics_process(double p_delta) override {
		move_and_slide();
		for (int i = 0; i < get_slide_collision_count(); i++) {
			Node *node = Object::cast_to<Node>(get_slide_collision(i)->get_collider());
			if (node && node->is_class("CollisionChunk3D")) {
				UtilityFunctions::print("a wall");
			} else if (node && node->is_in_group("doors")) {
				UtilityFunctions::print("a door");
			}
		}
	}
};
```

### 5. Break, move and add walls

A wall that you free or move leaves the chunk by itself. No invisible wall stays. New walls work at once with their own collider. Call `bake()` to merge them too:

**GDScript**
```gdscript
func build_wall(at: Vector3) -> void:
	var wall: StaticBody3D = preload("res://wall.tscn").instantiate()
	wall.position = at
	$Walls.add_child(wall)
	$CollisionChunk3D.bake()
```

**C#**
```csharp
public void BuildWall(Vector3 at)
{
    var wall = GD.Load<PackedScene>(path: "res://wall.tscn").Instantiate<StaticBody3D>();
    wall.Position = at;
    GetNode(path: "Walls").AddChild(node: wall);
    GetNode<CollisionChunk3D>(path: "CollisionChunk3D").Bake();
}
```

**C++ (GDExtension)**
```cpp
// Needs <godot_cpp/classes/packed_scene.hpp>, <godot_cpp/classes/resource_loader.hpp> and <godot_cpp/classes/static_body3d.hpp>.
void Level::build_wall(const Vector3 &p_at) {
	Ref<PackedScene> scene = ResourceLoader::get_singleton()->load("res://wall.tscn");
	StaticBody3D *wall = Object::cast_to<StaticBody3D>(scene->instantiate());
	wall->set_position(p_at);
	get_node<Node>("Walls")->add_child(wall);
	get_node<Node>("CollisionChunk3D")->call("bake");
}
```

![Sketch of a game with visible collision shapes: merged blocks, a bomb breaks one, the chunk without it](images/Collision-Chunks-3D/game-wall-breaks.png)

### 6. Compare

Turn off "Enabled" and run the game again. Every wall has its own collider then. Compare "Physics Process" in the debugger under Monitors. "Collision Pairs" of "Physics 3D" works only with Godot Physics, Jolt shows 0 there.

### When something goes wrong

| What you see | Why |
|---|---|
| A warning at the chunk: nothing is merged | No wall has its center in the area, the walls are not below the parent of the chunk, or all stayed single. |
| Walls of an imported level stay single | Their shapes are triangle meshes. Set "Shape Type" to "Box" in the import settings. |
| A script no longer finds the wall it hit | The hit is the chunk. Give the wall a group, then it stays single. |
| `add_collision_exception_with()` no longer works for a wall | The wall is merged. Give it a group, then it stays single. |
| A door gets stuck at its wall | The joint was added after the chunk was built. Call `bake()`. |
| It is not faster | Few bodies touch the walls, or the walls stand in single rows and not in a closed floor. |
| A short stop when many walls break | The chunk is large. Use several smaller ones. |
| Jolt reports too many bodies | Merged walls still count. Raise `physics/jolt_physics_3d/limits/max_bodies`. |

### C++ (GDExtension)

The C++ examples above reach the chunk with `is_class()` and `call()`. godot-cpp knows `CollisionChunk3D` by name only if you regenerate `extension_api.json` with this engine.

<!-- chapter 3: embed of the C++ example -->

## Example

<!-- chapter 3: link to the folder collision_chunks_3d in the test project -->

## Further

- Chunks work on Windows, Linux, macOS, Android, iOS and the web, also without threads.
- Godot Physics and Jolt give the same merged boxes.
- The chunk is built when the level starts. That costs a little time, on the web and on phones more than on a PC.
- A seam stays where two chunks meet, and where two merged boxes meet.
- Related: [[Class-CollisionChunk3D]], [[Collision-Chunks]], [GridMap](https://docs.godotengine.org/en/stable/classes/class_gridmap.html)
- Issue: #961

## Measurements

<!-- chapter 3: closed floor of 96 x 96 plates with 200 characters, single and merged, Godot Physics and Jolt; time of bake() -->
