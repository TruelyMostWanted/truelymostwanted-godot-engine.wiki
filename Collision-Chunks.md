# Collision Chunks

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#934](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/934)

A collision chunk merges many single walls into one collider, so physics has less to do. You keep building with single walls. This page does it for a castle. Every name is explained in [[Class-CollisionChunk2D]].

<!-- toc -->
**Contents**

1\. [When to use it](#when-to-use-it)<br>
2\. [Where you see it](#where-you-see-it)<br>
3\. [Data model and files](#data-model-and-files)<br>
4\. [Use it](#use-it)<br>
&emsp;4.1\. [1. Add the chunk](#1-add-the-chunk)<br>
&emsp;4.2\. [2. See what stayed single](#2-see-what-stayed-single)<br>
&emsp;4.3\. [3. Make painted walls solid](#3-make-painted-walls-solid)<br>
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
| Many single `StaticBody2D` walls, and many bodies that touch them | `CollisionChunk2D` |
| Walls on a grid | `TileMapLayer`, it merges by itself |
| A few walls, or walls that nothing touches | Nothing, it would not be faster |

## Where you see it

![The 2D view: a castle of 23 walls as 4 shapes, a door and a rock stay single](images/Collision-Chunks/merged.png)

## Data model and files

- There is no extra file. The scene holds the node with its size and its list of groups.
  - `Level` (Node2D)
    - `Walls` (Node2D)
      - `Wall1`, `Wall2`, `Door` (StaticBody2D)
    - `CollisionChunk2D`

## Use it

### 1. Add the chunk

1. Add a `CollisionChunk2D` to the node that holds all walls, here `Level`.
2. Drag the handles until the area covers the walls. The center of a wall has to be inside.
3. The merged outline appears at once. It follows every change.

For a large level, put several chunks side by side. A wall on the border belongs to one of them.

### 2. See what stayed single

Select the chunk. The inspector shows how many shapes are left and which walls stayed single. A click on a name selects the wall.

![The inspector: shapes left, and the walls that stayed single with the reason](images/Collision-Chunks/inspector.png)

| Reason | What you can do |
|---|---|
| It has a script, metadata, a node tag or a signal | Right for doors. |
| It is in a group that is not listed | Write the group into "Collider Groups", see step 4. |
| It is in two listed groups | Take one of them away. |
| It has a joint or a collision exception | Nothing, the other body has to pass through it. |
| Its shape is round or a line | Nothing, it stays exact this way. |
| It is a one-way platform or a conveyor belt | Nothing, it would work differently. |
| A shape is switched off | Switch it on or delete it. |

### 3. Make painted walls solid

If a wall is only a `Polygon2D` below a `StaticBody2D`, turn on "Bake Polygons". Check the outline: painted grass becomes solid too.

### 4. Merge walls by group

A step on wood sounds different from a step on stone. Your walls are in groups for that. So far they stay single, because the chunk does not know if your game needs the group.

1. Select the chunk and open "Collider Groups".
2. Click "Add Element" for each group and type its name, here `wood` and `stone`. The field suggests the global groups of the project.
3. Each group gets a color in the view. The inspector shows its walls and shapes.

![Two groups: each has its color in the view and its walls and shapes in the inspector](images/Collision-Chunks/groups.png)

- Walls without a group are merged as before.
- A wall in a group that is not in the list stays single, also a wall in two listed groups.
- A wall with a script stays single, also in a listed group.

With a script, for example when the level is made by code:

**GDScript**
```gdscript
func merge_floors() -> void:
	var chunk: CollisionChunk2D = $CollisionChunk2D
	chunk.collider_groups = [&"wood", &"stone"]
	chunk.bake()
```

**C#**
```csharp
public void MergeFloors()
{
    var chunk = GetNode<CollisionChunk2D>(path: "CollisionChunk2D");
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
	Node *chunk = get_node<Node>("CollisionChunk2D");
	chunk->set("collider_groups", groups);
	chunk->call("bake");
}
```

### 5. Find out what was hit

Ask for the group, as with single walls. It makes no difference if the wall is merged:

**GDScript**
```gdscript
extends CharacterBody2D

func _physics_process(_delta: float) -> void:
	move_and_slide()
	for i in get_slide_collision_count():
		var collider := get_slide_collision(i).get_collider() as Node
		if collider.is_in_group(&"wood"):
			print("a step on wood")
		elif collider.is_in_group(&"doors"):
			print("a door")
		elif collider is CollisionChunk2D:
			print("a wall without a group")
```

**C#**
```csharp
using Godot;

public partial class Player : CharacterBody2D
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
            else if (collider is CollisionChunk2D)
                GD.Print("a wall without a group");
        }
    }
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/character_body2d.hpp>
#include <godot_cpp/classes/kinematic_collision2d.hpp>
#include <godot_cpp/variant/utility_functions.hpp>

using namespace godot;

class Player : public CharacterBody2D {
	GDCLASS(Player, CharacterBody2D)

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
			} else if (node->is_class("CollisionChunk2D")) {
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
		if wall.get_parent() is CollisionChunk2D:
			continue
		wall.modulate = color
```

**C#**
```csharp
public void PaintWood(Color color)
{
    foreach (Node wall in GetTree().GetNodesInGroup(group: "wood"))
    {
        if (wall.GetParent() is CollisionChunk2D)
            continue;
        ((CanvasItem)wall).Modulate = color;
    }
}
```

**C++ (GDExtension)**
```cpp
// Needs <godot_cpp/classes/scene_tree.hpp>.
void Level::paint_wood(const Color &p_color) {
	TypedArray<Node> walls = get_tree()->get_nodes_in_group("wood");
	for (int i = 0; i < walls.size(); i++) {
		Node *wall = Object::cast_to<Node>(walls[i]);
		if (wall->get_parent()->is_class("CollisionChunk2D")) {
			continue;
		}
		Object::cast_to<CanvasItem>(wall)->set_modulate(p_color);
	}
}
```

### 6. Break, move and add walls

A wall that you free or move leaves the chunk by itself. No invisible wall stays. New walls work at once with their own collider. Call `bake()` to merge them too:

**GDScript**
```gdscript
func build_wall(at: Vector2) -> void:
	var wall: StaticBody2D = preload("res://wall.tscn").instantiate()
	wall.position = at
	$Walls.add_child(wall)
	$CollisionChunk2D.bake()
```

**C#**
```csharp
public void BuildWall(Vector2 at)
{
    var wall = GD.Load<PackedScene>(path: "res://wall.tscn").Instantiate<StaticBody2D>();
    wall.Position = at;
    GetNode(path: "Walls").AddChild(node: wall);
    GetNode<CollisionChunk2D>(path: "CollisionChunk2D").Bake();
}
```

**C++ (GDExtension)**
```cpp
// Needs <godot_cpp/classes/packed_scene.hpp>, <godot_cpp/classes/resource_loader.hpp> and <godot_cpp/classes/static_body2d.hpp>.
void Level::build_wall(const Vector2 &p_at) {
	Ref<PackedScene> scene = ResourceLoader::get_singleton()->load("res://wall.tscn");
	StaticBody2D *wall = Object::cast_to<StaticBody2D>(scene->instantiate());
	wall->set_position(p_at);
	get_node<Node>("Walls")->add_child(wall);
	get_node<Node>("CollisionChunk2D")->call("bake");
}
```

### 7. Compare

Turn off "Enabled" and run the game again. Every wall has its own collider then. Compare "Physics Process", and "Collision Pairs" of "Physics 2D", in the debugger under Monitors.

### When something goes wrong

| What you see | Why |
|---|---|
| A warning at the chunk: nothing is merged | No wall has its center in the area, the walls are not below the parent of the chunk, or all stayed single. |
| A script no longer finds the wall it hit | The wall is merged. List its group to find the group, or give the wall a script to find the wall. |
| It is not faster | Few bodies touch the walls, or most walls stayed single. |
| A group has one node more than walls | It is the collider of the group, see step 5. |
| A group in the list has 0 walls | The name is written differently at the walls, or its walls are outside the area. |
| A wall got a group in the game, and a hit does not know it | Call `bake()`. |
| A short stop when many walls break | The chunk is large. Use several smaller ones. |

### C++ (GDExtension)

The C++ examples above reach the chunk with `is_class()`, `set()` and `call()`. godot-cpp knows `CollisionChunk2D` by name only if you regenerate `extension_api.json` with this engine.

## Example

The folder [collision-chunks](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/unit-test-projects/collision-chunks) of the test project has the castle in GDScript and C#.

## Further

- Chunks work on Windows, Linux, macOS, Android, iOS and the web, also without threads.
- The chunk is built when the level starts. That costs a little time, on the web and on phones more than on a PC.
- A seam stays where two chunks or two groups meet, and where the outline is cut into shapes. The thin lines in the 2D view show the cuts.
- One more group costs nearly nothing. Many borders between groups cost, because they add shapes. Large fields of one group are better than a colorful mix.
- Related: [[Class-CollisionChunk2D]], [TileMapLayer](https://docs.godotengine.org/en/stable/classes/class_tilemaplayer.html)
- Issue: #934

## Measurements

Windows, editor build with C#, no window, 2026-12-26. The times vary a lot from run to run.

| Case | Expected | Measured |
|---|---|---|
| `move_and_slide()` of 100 characters, 720 single walls | 3.0 to 3.1 ms | 3.77 and 3.81 ms |
| The same with chunks | 1.9 ms up to the single walls | 2.92 and 2.73 ms |
| `bake()` of 720 walls against a `TileMapLayer`, median of 5 runs | at most 1.5 times | 0.98 times (0.78 to 1.50) |
| 400 characters, 1 group | baseline | 11.72 and 11.42 ms |
| 400 characters, 4 groups | at most 10 % more | 10.95 and 11.33 ms |
| 400 characters, 12 groups | at most 10 % more | 10.83 and 12.29 ms |
