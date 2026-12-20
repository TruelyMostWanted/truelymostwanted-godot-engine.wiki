# Collision Chunks

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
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
| Many single `StaticBody2D` walls, and many bodies that touch them | `CollisionChunk2D` |
| Walls on a grid | `TileMapLayer`, it merges by itself |
| A few walls, or walls that nothing touches | Nothing, it would not be faster |

## Where you see it

![Sketch of the 2D view: walls without a chunk, merged, with a door that stays single, an empty area and a chunk that is switched off](images/Collision-Chunks/viewport-states.png)

<!-- chapter 3: screenshot images/Collision-Chunks/castle.png -->

## Data model and files

- There is no extra file. The scene holds the node with its size.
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

![Sketch of the inspector with numbers and reasons, and of the warning in the Scene dock](images/Collision-Chunks/inspector-and-warnings.png)

| Reason | What you can do |
|---|---|
| It has a script, a group, metadata or a signal | Right for doors. If all walls are in the group `walls`, take them out and put the chunk into the group. |
| Its shape is round or a line | Nothing, it stays exact this way. |
| It is a one-way platform or a conveyor belt | Nothing, it would work differently. |
| A shape is switched off | Switch it on or delete it. |

### 3. Make painted walls solid

If a wall is only a `Polygon2D` below a `StaticBody2D`, turn on "Bake Polygons". Check the outline: painted grass becomes solid too.

### 4. Find out what was hit

A hit returns the chunk, not the wall. Walls that your game asks for need a script or a group, then they stay single:

**GDScript**
```gdscript
extends CharacterBody2D

func _physics_process(_delta: float) -> void:
	move_and_slide()
	for i in get_slide_collision_count():
		var collider := get_slide_collision(i).get_collider()
		if collider is CollisionChunk2D:
			print("a wall")
		elif collider.is_in_group(&"doors"):
			print("a door")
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
            GodotObject collider = GetSlideCollision(slideIdx: i).GetCollider();
            if (collider is CollisionChunk2D)
                GD.Print("a wall");
            else if (collider is Node node && node.IsInGroup(group: "doors"))
                GD.Print("a door");
        }
    }
}
```

### 5. Break, move and add walls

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

![Sketch of a game with visible collision shapes: merged walls, a bomb breaks one, the chunk without it](images/Collision-Chunks/game-wall-breaks.png)

### 6. Compare

Turn off "Enabled" and run the game again. Every wall has its own collider then. Compare "Physics Process", and "Collision Pairs" of "Physics 2D", in the debugger under Monitors.

### When something goes wrong

| What you see | Why |
|---|---|
| A warning at the chunk: nothing is merged | No wall has its center in the area, the walls are not below the parent of the chunk, or all stayed single. |
| A script no longer finds the wall it hit | The hit is the chunk. Give the wall a group, then it stays single. |
| It is not faster | Few bodies touch the walls, or most walls stayed single. |
| A short stop when many walls break | The chunk is large. Use several smaller ones. |

### C++ (GDExtension)

<!-- chapter 3: example that adds a chunk and calls bake() -->

## Example

<!-- chapter 3: link to the folder collision_chunks in the test project -->

## Further

- Chunks work on Windows, Linux, macOS, Android, iOS and the web, also without threads.
- The chunk is built when the level starts. That costs a little time, on the web and on phones more than on a PC.
- A seam stays where two chunks meet, and where the outline is cut into shapes. The thin lines in the 2D view show the cuts.
- Related: [[Class-CollisionChunk2D]], [TileMapLayer](https://docs.godotengine.org/en/stable/classes/class_tilemaplayer.html)
- Issue: #934

## Measurements

<!-- chapter 3: 720 walls with 100 and 400 characters, single and merged; time of bake() -->
