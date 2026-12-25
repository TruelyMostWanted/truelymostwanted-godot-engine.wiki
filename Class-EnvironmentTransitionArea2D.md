# EnvironmentTransitionArea2D

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟡 Planned<br>
> **FEATURES:** [#3011](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3011)

**Inherits:** [Area2D](https://docs.godotengine.org/en/stable/classes/class_area2d.html) < [CollisionObject2D](https://docs.godotengine.org/en/stable/classes/class_collisionobject2d.html) < [Node2D](https://docs.godotengine.org/en/stable/classes/class_node2d.html) < [CanvasItem](https://docs.godotengine.org/en/stable/classes/class_canvasitem.html) < [Node](https://docs.godotengine.org/en/stable/classes/class_node.html)

A 2D area that changes the look of the world softly when bodies walk in or out.

**Not to be confused with:**
- [EnvironmentTransitionArea3D](Class-EnvironmentTransitionArea3D): the same node for 3D. Its page holds the full text.
- [AudioStreamTransitionArea2D](Class-AudioStreamTransitionArea2D): changes the sound of a place, not its look. It uses the same trigger.
- [Area2D](https://docs.godotengine.org/en/stable/classes/class_area2d.html) with `gravity_space_override`: changes something for who is inside, by position and `priority`. Here the change runs over time, and the last event wins.
- [EnvironmentTransition](Class-EnvironmentTransition): the file that says how long a change takes. This node says where and when it starts.
- `transition_to()` of [WorldEnvironment](Class-WorldEnvironment#transition_to): the call that runs one change. This node makes that call for you.
- `CanvasModulate`: tints a 2D canvas at once, with one color.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [enter_environment](#enter_environment)<br>
&emsp;4.2\. [enter_transition](#enter_transition)<br>
&emsp;4.3\. [exit_environment](#exit_environment)<br>
&emsp;4.4\. [exit_transition](#exit_transition)<br>
&emsp;4.5\. [required_bodies](#required_bodies)<br>
5\. [Decisions](#decisions)<br>
&emsp;5.1\. [Which area decides when a 2D and a 3D area start in one frame?](#which-area-decides-when-a-2d-and-a-3d-area-start-in-one-frame)<br>
&emsp;5.2\. [Which warnings does the editor show in 2D?](#which-warnings-does-the-editor-show-in-2d)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** counts the 2D character bodies and rigid bodies inside and starts the change of On Enter or of On Exit.
- **Does not:** mix the values (that is `transition_to()` of [WorldEnvironment](Class-WorldEnvironment#transition_to)), say how long it takes (that is [EnvironmentTransition](Class-EnvironmentTransition)), remember the look that was before, or change the look by the position inside.
- **Used by:** level scenes, set in the inspector with no script, and the user's scripts.
- **Data model:** [#3011](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3011#issuecomment-8069057069), `EnvironmentTransitionAreaInternal`

## Description

It works as [EnvironmentTransitionArea3D](Class-EnvironmentTransitionArea3D) does: the same two events, the same trigger, the same cases and the same rules for several places. Every member below has the same name, type and default. This page only says what differs in 2D.

- **What is seen:** in 2D an `Environment` only shows with the background mode Canvas, mostly glow and color adjustments. They change softly, for example at a door.
- **Where the change runs:** in the same `WorldEnvironment`, the one of the world of its viewport. A scene without one gets it added, as in 3D.
- **Cases, order and warnings:** [Decisions](#decisions), at the end of the page.
- **Engine:** it needs an engine with 2D physics, as `Area2D` does. A build without 3D has no `WorldEnvironment`, and so none of these classes.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `Environment` | [enter_environment](#enter_environment) = `null` |
| 0.4.0 | `EnvironmentTransition` | [enter_transition](#enter_transition) = `null` |
| 0.4.0 | `Environment` | [exit_environment](#exit_environment) = `null` |
| 0.4.0 | `EnvironmentTransition` | [exit_transition](#exit_transition) = `null` |
| 0.4.0 | `int` | [required_bodies](#required_bodies) = `1` |

## Property Descriptions

### enter_environment
`Environment` **enter_environment** = `null`
- `void set_enter_environment(value: Environment)`
- `Environment get_enter_environment()`

As [enter_environment](Class-EnvironmentTransitionArea3D#enter_environment) of the 3D node. Its background mode should be Canvas.

On invalid input: the same as there.

### enter_transition
`EnvironmentTransition` **enter_transition** = `null`
- `void set_enter_transition(value: EnvironmentTransition)`
- `EnvironmentTransition get_enter_transition()`

As [enter_transition](Class-EnvironmentTransitionArea3D#enter_transition) of the 3D node.

On invalid input: the same as there.

### exit_environment
`Environment` **exit_environment** = `null`
- `void set_exit_environment(value: Environment)`
- `Environment get_exit_environment()`

As [exit_environment](Class-EnvironmentTransitionArea3D#exit_environment) of the 3D node. Its background mode should be Canvas.

On invalid input: the same as there.

### exit_transition
`EnvironmentTransition` **exit_transition** = `null`
- `void set_exit_transition(value: EnvironmentTransition)`
- `EnvironmentTransition get_exit_transition()`

As [exit_transition](Class-EnvironmentTransitionArea3D#exit_transition) of the 3D node.

On invalid input: the same as there.

### required_bodies
`int` **required_bodies** = `1`
- `void set_required_bodies(value: int)`
- `int get_required_bodies()`

As [required_bodies](Class-EnvironmentTransitionArea3D#required_bodies) of the 3D node, with the bodies of 2D:

- **Bodies that count:** only a `CharacterBody2D` and a `RigidBody2D`, and every class built on them, such as `PhysicalBone2D`, chosen by collision layer and mask.
- **Never count:** a `StaticBody2D`, an `AnimatableBody2D`, a `TileMapLayer` and other areas.

On invalid input: the same as there.

## Decisions

Every question of [the 3D node](Class-EnvironmentTransitionArea3D#decisions) holds here too. Two points belong to 2D.

### Which area decides when a 2D and a 3D area start in one frame?

2D and 3D areas with an event in the same frame run in the one order of [the 3D node](Class-EnvironmentTransitionArea3D#which-area-decides-when-two-overlap).

### Which warnings does the editor show in 2D?

Three problems of its own give a warning line in the editor. The line for two empty events is the one of [the 3D node](Class-EnvironmentTransitionArea3D#which-warnings-does-the-editor-show).

| Problem | The line |
|---|---|
| The environment of an event has another background mode than Canvas | "On Enter: the Environment has the background mode Sky. In 2D an Environment only shows with the mode Canvas." It names the event and the mode, one line per event. |
| A shape of the area is a `ConcavePolygonShape2D` | "The shape of "Walls" is a ConcavePolygonShape2D. It is hollow: only its edges are found, not a body in the middle. Use a CollisionPolygon2D in the build mode Solids or a RectangleShape2D instead." It names the node of the shape. |
| A `CollisionPolygon2D` of the area has the build mode Segments | ""Outline" is a CollisionPolygon2D in the build mode Segments. It is hollow: only its edges are found, not a body in the middle. Set Build Mode to Solids." It names the polygon. |

- **No warning:** rectangles, circles and a `CollisionPolygon2D` in the build mode Solids.
- **The texts:** they are the ones of the MOCKUP [#3015](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3015), block "The warning texts, word for word".

## Example

**GDScript**
```gdscript
func add_door_area() -> void:
	var area := EnvironmentTransitionArea2D.new()
	var shape := CollisionShape2D.new()
	var rectangle := RectangleShape2D.new()
	rectangle.size = Vector2(320.0, 180.0)
	shape.shape = rectangle
	area.add_child(shape)

	var in_3s := EnvironmentTransition.new()
	in_3s.duration = 3.0

	area.enter_environment = preload("res://looks/shop_glow.tres") # Background mode: Canvas.
	area.enter_transition = in_3s
	area.exit_environment = preload("res://looks/street.tres")
	add_child(area)
```

**C#**
```csharp
public void AddDoorArea()
{
    var area = new EnvironmentTransitionArea2D();
    var shape = new CollisionShape2D
    {
        Shape = new RectangleShape2D { Size = new Vector2(x: 320.0f, y: 180.0f) },
    };
    area.AddChild(node: shape);

    // Both files have the background mode Canvas.
    area.EnterEnvironment = GD.Load<Godot.Environment>(path: "res://looks/shop_glow.tres");
    area.EnterTransition = new EnvironmentTransition { Duration = 3.0f };
    area.ExitEnvironment = GD.Load<Godot.Environment>(path: "res://looks/street.tres");
    AddChild(node: area);
}
```

## Guides

- [Environment transition areas](Environment-Transition-Areas)
