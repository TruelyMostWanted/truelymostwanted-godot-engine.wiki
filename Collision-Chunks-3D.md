# Collision Chunks 3D

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#961](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/961)

A collision chunk turns many small boxes into a few large ones, so physics has less to do and nothing bumps at the seams. You keep building with single plates and blocks, here for a dungeon. Every name is explained in [[Class-CollisionChunk3D]]. For 2D, see [[Collision-Chunks]].

<!-- toc -->
**Contents**

1\. [When to use it](#when-to-use-it)<br>
2\. [Where you see it](#where-you-see-it)<br>
3\. [Data model and files](#data-model-and-files)<br>
4\. [Use it](#use-it)<br>
&emsp;4.1\. [1. Give every piece a box](#1-give-every-piece-a-box)<br>
&emsp;4.2\. [2. Add the chunk](#2-add-the-chunk)<br>
&emsp;4.3\. [3. See what stayed single](#3-see-what-stayed-single)<br>
&emsp;4.4\. [4. Merge walls by group](#4-merge-walls-by-group)<br>
&emsp;4.5\. [5. Find out what was hit](#5-find-out-what-was-hit)<br>
&emsp;4.6\. [6. Break, move and add walls](#6-break-move-and-add-walls)<br>
&emsp;4.7\. [7. Compare](#7-compare)<br>
&emsp;4.8\. [When something goes wrong](#when-something-goes-wrong)<br>
&emsp;4.9\. [C++ (GDExtension)](#c-gdextension)<br>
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

![The dungeon in the 3D view: green, wood and stone boxes, door, rock, crate and pillar stay single](images/Collision-Chunks-3D/dungeon.png)

## Data model and files

There is no extra file. The scene:

- `Level` (Node3D)
  - `Walls` (Node3D)
    - `Plate1`, `Plate2`, `Door` (StaticBody3D)
  - `CollisionChunk3D`

## Use it

### 1. Give every piece a box

Only pieces with a `BoxShape3D` are merged. To give a mesh a box:

- **In a scene:** select the `MeshInstance3D`, open **Mesh > Create Collision Shape...** and take "Bounding Box".
- **In an imported scene:** open the import settings of the file, turn on "Physics" for the mesh and set "Shape Type" to "Box".

Place the pieces with snapping: only gaps up to 1 mm are closed.

### 2. Add the chunk

1. Add a `CollisionChunk3D` to the node that holds all walls, here `Level`.
2. Drag the handles until the area covers the walls. The center of a wall has to be inside.
3. The merged boxes appear at once.

For a large level, put several chunks side by side. A wall on the border belongs to one of them.

### 3. See what stayed single

Select the chunk. The inspector lists the walls that stayed single. A click on a name selects the wall.

![The inspector of the dungeon: 3 shapes instead of 48, a row for each group, and the four walls that stay single with their reasons](images/Collision-Chunks-3D/inspector.png)

| Reason | What you can do |
|---|---|
| It has a script, metadata, a node tag or a signal | Right for doors. |
| It is in a group that is not listed | Write the group into "Collider Groups", see step 4. |
| It is in two listed groups | Take one of them away. |
| It has a joint or a collision exception | Nothing, the other body has to pass through it. |
| Its shape is not a box | If it looks like a box, give it one, see step 1. |
| It is a conveyor belt | Nothing, it would work differently. |
| A shape is switched off | Switch it on or delete it. |
| It fits to no other box | Nothing, or move it until both sides have the same size. Layers, friction and bounce have to be the same too. |

### 4. Merge walls by group

A step on wood sounds different from a step on stone, so your walls are in groups. They stay single until you list the groups:

1. Select the chunk and open "Collider Groups".
2. Click "Add Element" for each group and type its name, here `wood` and `stone`. The field suggests the global groups of the project.
3. Each group gets a color in the view. The inspector shows its walls and shapes.

![Sketch of the view with an empty list, with two groups, with a group that is not listed, and of a hit in the game](images/Collision-Chunks-3D/groups-viewport.png)

![A misspelled group name: wod shows 0 walls in the warning color, and the node has a warning sign in the Scene dock](images/Collision-Chunks-3D/wrong-group.png)

Walls without a group are merged as before. The other reasons of step 3 still count, also in a listed group.

In code, for example when a script makes the level:

**GDScript**
```gdscript
func merge_floors() -> void:
	var chunk: CollisionChunk3D = $CollisionChunk3D
	chunk.collider_groups = [&"wood", &"stone"]
	chunk.bake()
```

**C#**
```csharp
public void MergeFloors()
{
    var chunk = GetNode<CollisionChunk3D>(path: "CollisionChunk3D");
    chunk.ColliderGroups = new Godot.Collections.Array<StringName> { "wood", "stone" };
    chunk.Bake();
}
```

**C++ (GDExtension)**
```cpp
// Needs <godot_cpp/variant/typed_array.hpp>.
void Level::merge_floors() {
	TypedArray<StringName> groups;
	groups.push_back(StringName("wood"));
	groups.push_back(StringName("stone"));
	Node *chunk = get_node<Node>("CollisionChunk3D");
	chunk->set("collider_groups", groups);
	chunk->call("bake");
}
```

### 5. Find out what was hit

Ask for the group. It works the same for merged and single walls:

**GDScript**
```gdscript
extends CharacterBody3D

func _physics_process(_delta: float) -> void:
	move_and_slide()
	for i in get_slide_collision_count():
		var collider := get_slide_collision(i).get_collider() as Node
		if collider.is_in_group(&"wood"):
			print("a step on wood")
		elif collider.is_in_group(&"doors"):
			print("a door")
		elif collider is CollisionChunk3D:
			print("a wall without a group")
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
            var collider = (Node)GetSlideCollision(slideIdx: i).GetCollider();
            if (collider.IsInGroup(group: "wood"))
                GD.Print("a step on wood");
            else if (collider.IsInGroup(group: "doors"))
                GD.Print("a door");
            else if (collider is CollisionChunk3D)
                GD.Print("a wall without a group");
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
			if (!node) {
				continue;
			}
			if (node->is_in_group("wood")) {
				UtilityFunctions::print("a step on wood");
			} else if (node->is_in_group("doors")) {
				UtilityFunctions::print("a door");
			} else if (node->is_class("CollisionChunk3D")) {
				UtilityFunctions::print("a wall without a group");
			}
		}
	}
};
```

A hit tells the group, not the single wall. A wall that your game has to find, such as a door or a crate that breaks, needs a script or a group that is not in the list.

The collider of a group is in the group too. If you go through all walls of a group, leave it out:

**GDScript**
```gdscript
func paint_wood(color: Color) -> void:
	for wall in get_tree().get_nodes_in_group(&"wood"):
		if wall.get_parent() is CollisionChunk3D:
			continue
		wall.get_node("Mesh").set_instance_shader_parameter(&"tint", color)
```

**C#**
```csharp
public void PaintWood(Color color)
{
    foreach (Node wall in GetTree().GetNodesInGroup(group: "wood"))
    {
        if (wall.GetParent() is CollisionChunk3D)
            continue;
        wall.GetNode<GeometryInstance3D>(path: "Mesh").SetInstanceShaderParameter(name: "tint", value: color);
    }
}
```

**C++ (GDExtension)**
```cpp
// Needs <godot_cpp/classes/scene_tree.hpp> and <godot_cpp/classes/geometry_instance3d.hpp>.
void Level::paint_wood(const Color &p_color) {
	TypedArray<Node> walls = get_tree()->get_nodes_in_group("wood");
	for (int i = 0; i < walls.size(); i++) {
		Node *wall = Object::cast_to<Node>(walls[i]);
		if (wall->get_parent()->is_class("CollisionChunk3D")) {
			continue;
		}
		wall->get_node<GeometryInstance3D>("Mesh")->set_instance_shader_parameter("tint", p_color);
	}
}
```

### 6. Break, move and add walls

A wall that you free or move leaves the chunk by itself. New walls keep their own collider until you call `bake()`:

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

### 7. Compare

Turn off "Enabled", run the game again and compare "Physics Process" in the debugger under Monitors. "Collision Pairs" of "Physics 3D" works only with Godot Physics, Jolt shows 0 there.

### When something goes wrong

| What you see | Why |
|---|---|
| A warning at the chunk: nothing is merged | No wall has its center in the area, the walls are not below the parent of the chunk, or all stayed single. |
| Walls of an imported level stay single | Their shapes are triangle meshes, see step 1. |
| A script no longer finds the wall it hit | The wall is merged. List its group to find the group, or give the wall a script to find the wall. |
| `add_collision_exception_with()` no longer works for a wall | The wall is merged. Give it a group that is not in the list, then it stays single. |
| A door gets stuck at its wall | The joint was added after the chunk was built. Call `bake()`. |
| It is not faster | Few bodies touch the walls, or the walls stand in single rows and not in a closed floor. |
| A group has one node more than walls | It is the collider of the group, see step 5. |
| A group in the list has 0 walls | The name is written differently at the walls, or its walls are outside the area. |
| A wall got a group in the game, and a hit does not know it | Call `bake()`. |
| A short stop when many walls break | The chunk is large. Use several smaller ones. |
| Jolt reports too many bodies | Merged walls still count. Raise `physics/jolt_physics_3d/limits/max_bodies`. |

### C++ (GDExtension)

godot-cpp knows `CollisionChunk3D` by name only if you regenerate `extension_api.json` with this engine. Until then use `is_class()`, `set()` and `call()`, as above.

## Example

The dungeon of this page in GDScript and C#: [`minimal-test-projects/collision-chunks-3d`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/collision-chunks-3d)

## Further

- Works on Windows, Linux, macOS, Android, iOS and the web, with the same boxes in Godot Physics and Jolt.
- The chunk is built when the level starts. That costs a little time, more on the web and on phones.
- A seam stays where two chunks or two groups meet, and where two merged boxes meet.
- Borders between groups add shapes. Large fields of one group are better than a colorful mix.
- Related: [[Collision-Chunks]], [GridMap](https://docs.godotengine.org/en/stable/classes/class_gridmap.html)
- Issue: #961

## Measurements

Windows, editor build with C#, no window, 2026-12-26, one run. A closed floor of 96 x 96 plates with 200 characters.

| Case | Expected, Jolt | Measured, Jolt | Expected, Godot Physics | Measured, Godot Physics |
|---|---|---|---|---|
| 200 characters, single plates | 5.3 to 6.0 ms | 4.50 ms | 24.4 to 29.0 ms | 24.01 ms |
| 200 characters, with a chunk | at most 3.15 ms (70 %) | 2.68 ms | at most 16.81 ms (70 %) | 9.46 ms |
| 1 group | baseline | 2.73 ms | baseline | 9.26 ms |
| 4 groups | at most 3.00 ms (10 % more) | 2.71 ms | at most 10.19 ms (10 % more) | 9.68 ms |
| 12 groups | at most 3.00 ms (10 % more) | 2.97 ms | at most 10.19 ms (10 % more) | 9.61 ms |
| `bake()` of 9,216 plates, Jolt at most 1.5 times a `GridMap` | at most 74.49 ms | 9.93 ms | at most 25 ms | 21.97 ms |
