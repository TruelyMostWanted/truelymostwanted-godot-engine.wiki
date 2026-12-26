# EnvironmentTransitionArea3D

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#3011](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3011)

**Inherits:** [Area3D](https://docs.godotengine.org/en/stable/classes/class_area3d.html) < [CollisionObject3D](https://docs.godotengine.org/en/stable/classes/class_collisionobject3d.html) < [Node3D](https://docs.godotengine.org/en/stable/classes/class_node3d.html) < [Node](https://docs.godotengine.org/en/stable/classes/class_node.html)

An area that changes the look of the world softly when bodies walk in or out.

**Not to be confused with:**
- [EnvironmentTransitionArea2D](Class-EnvironmentTransitionArea2D): the same node for 2D.
- [AudioStreamTransitionArea3D](Class-AudioStreamTransitionArea3D): changes the sound of a place, with the same trigger.
- [Area3D](https://docs.godotengine.org/en/stable/classes/class_area3d.html) with `gravity_space_override` or `reverb_bus_enabled`: changes something for who is inside, by position and `priority`. Here the change runs over time, and the last event wins.
- [EnvironmentTransition](Class-EnvironmentTransition): the file that says how long a change takes.
- `transition_to()` of [WorldEnvironment](Class-WorldEnvironment#transition_to): the call that runs one change. This node makes it for you.
- `FogVolume`, `ReflectionProbe`: a local look by position. They work beside this node.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [What Applies When](#what-applies-when)<br>
&emsp;4.1\. [What starts in which case?](#what-starts-in-which-case)<br>
&emsp;4.2\. [Which area decides when two overlap?](#which-area-decides-when-two-overlap)<br>
&emsp;4.3\. [Where does the change run?](#where-does-the-change-run)<br>
&emsp;4.4\. [Which warnings does the editor show?](#which-warnings-does-the-editor-show)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [enter_environment](#enter_environment)<br>
&emsp;5.2\. [enter_transition](#enter_transition)<br>
&emsp;5.3\. [exit_environment](#exit_environment)<br>
&emsp;5.4\. [exit_transition](#exit_transition)<br>
&emsp;5.5\. [required_bodies](#required_bodies)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** counts the character bodies and rigid bodies inside and starts the change of On Enter or of On Exit.
- **Does not:** mix the values or the sky (that is `transition_to()` of [WorldEnvironment](Class-WorldEnvironment#transition_to)), say how long it takes (that is [EnvironmentTransition](Class-EnvironmentTransition)), remember the look that was before, or change the look by the position inside.
- **Used by:** level scenes, set in the inspector with no script, and the user's scripts.
- **Data model:** [#3011](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3011#issuecomment-8069057069), `EnvironmentTransitionAreaInternal`

## Description

Lay one area with a collision shape over a place, such as a city. Fog, light and sky change softly when bodies walk in or out. No script is needed.

- **Two events:** **On Enter** names the look that comes when bodies walk in, **On Exit** when they walk out.
- **The change:** the area calls [transition_to](Class-WorldEnvironment#transition_to) of its world's `WorldEnvironment`. The end is a signal there, the area has none of its own.
- **Nothing is remembered:** On Exit names what comes, never "what was before".

All platforms and the web export. It needs 3D physics. Main thread only.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `Environment` | [enter_environment](#enter_environment) = `null` |
| 0.4.0 | `EnvironmentTransition` | [enter_transition](#enter_transition) = `null` |
| 0.4.0 | `Environment` | [exit_environment](#exit_environment) = `null` |
| 0.4.0 | `EnvironmentTransition` | [exit_transition](#exit_transition) = `null` |
| 0.4.0 | `int` | [required_bodies](#required_bodies) = `1` |

## What Applies When

### What starts in which case?

The area checks only while it is inside the scene tree and can process, see `process_mode`. When it can process again, it waits two physics frames and checks once. An idle area runs no code per frame.

| Case | What starts |
|---|---|
| The scene starts with a body inside | On Enter, with its transition. |
| The scene starts with a body inside two areas, one inside the other | On Enter of both: the look of the lower one in the scene tree comes. |
| A teleport | It counts as walking in or out. |
| A teleport from an inner place into another place | On Exit of the inner and the outer area, then On Enter of the new place: its look comes. |
| A body inside is freed | It counts as walking out. |
| The area or its level is removed with a body inside | Nothing. A running change goes on, and the look stays. |
| The area enters the tree again, also below another parent | It starts at zero: a body inside starts On Enter again. |
| The game pauses, or the area is switched off (`process_mode` Disabled), and goes on, the body stays | Nothing. |
| A body leaves or is freed during that time | On Exit, once, afterwards. |
| `monitoring` is set to `false` with a body inside | On Exit, once. Set to `true` with the body still inside: On Enter, once. If it left meanwhile: nothing more. |
| The scene changes during a change | Nothing. The new scene shows its own look from its first frame. |
| The scene is open in the editor | Nothing, ever. |
| A body is set in and out again within one frame | Nothing. |
| A body is inside for exactly one frame | On Enter, and On Exit one frame later. |
| A body goes from one collision shape of the area into the next | Nothing. Several shapes in one area are one place. |

### Which area decides when two overlap?

The one whose event came last. There is no priority. Areas with an event in the same frame, 2D and 3D together, run in one order:

1. Every On Exit, from the bottom of the scene tree to the top.
2. Every On Enter, from the top to the bottom.

So an inner place stands below its outer place, as a later sibling or a child, and names the look of the outer place in On Exit. How to lay out several places: [Several places](Environment-Transition-Areas#several-places).

### Where does the change run?

In the `WorldEnvironment` of the world of the area, for every camera of that world. A camera with its own `Environment` shows no change.

If the world has no `WorldEnvironment` with an `Environment`, the area adds one to the current scene, as an internal node. It starts at the look that was shown, see [transition_to](Class-WorldEnvironment#transition_to). It stays when the area is removed, and goes with the scene. For an area in a viewport with a world of its own, or with no current scene, it is added to that viewport.

### Which warnings does the editor show?

![The warnings of the area in the editor](https://raw.githubusercontent.com/wiki/TruelyMostWanted/truelymostwanted-godot-engine/images/Environment-Transition-Areas/warnings-v2.png)

| Problem | The line |
|---|---|
| On Enter and On Exit have no environment | "On Enter and On Exit have no Environment, so this area changes nothing. Set an Environment in one of them." |
| A shape of the area is a `ConcavePolygonShape3D` | "The shape of "Walls" is a ConcavePolygonShape3D. It is hollow: only its surface is found, not a body in the middle. Use a CollisionPolygon3D or a BoxShape3D instead." It names the node of the shape. |

One event set, and solid shapes: no warning.

## Property Descriptions

### enter_environment
`Environment` **enter_environment** = `null`
- `void set_enter_environment(value: Environment)`
- `Environment get_enter_environment()`

The look that comes when On Enter starts. The file is never changed.

- **Read at the event:** a field that is set while bodies are inside counts from the next event on.
- **The same look again:** a look that is shown or coming is not started again.
- **In the inspector:** On Enter and On Exit are always open. The group Trigger stands last and is closed.

On invalid input: `null` means that On Enter does nothing, with no error, with or without a transition. The look stays.

![The Scene dock and the inspector of the area: On Enter, On Exit and the group Trigger, opened here, with the data type of every field](https://raw.githubusercontent.com/wiki/TruelyMostWanted/truelymostwanted-godot-engine/images/Environment-Transition-Areas/inspector-filled-v3.png)

### enter_transition
`EnvironmentTransition` **enter_transition** = `null`
- `void set_enter_transition(value: EnvironmentTransition)`
- `EnvironmentTransition get_enter_transition()`

How long the way in takes, and with which curve. Without [enter_environment](#enter_environment) it is not used. On invalid input: `null` means evenly, within 1 second.

### exit_environment
`Environment` **exit_environment** = `null`
- `void set_exit_environment(value: Environment)`
- `Environment get_exit_environment()`

The look that comes when On Exit starts. It works as [enter_environment](#enter_environment). On invalid input: `null` means that On Exit does nothing, with no error: the look of On Enter stays outside.

### exit_transition
`EnvironmentTransition` **exit_transition** = `null`
- `void set_exit_transition(value: EnvironmentTransition)`
- `EnvironmentTransition get_exit_transition()`

How long the way out takes, and with which curve. Without [exit_environment](#exit_environment) it is not used. On invalid input: `null` means evenly, within 1 second.

### required_bodies
`int` **required_bodies** = `1`
- `void set_required_bodies(value: int)`
- `int get_required_bodies()`

How many bodies must be inside. On Enter starts when the count reaches it, On Exit when the count falls below it again. More bodies start nothing. The count is compared once, at the end of a frame.

- **Bodies that count:** only a `CharacterBody3D` and a `RigidBody3D`, and every class built on them, such as `VehicleBody3D`. Collision layer and mask choose among them.
- **Never count:** a `StaticBody3D`, an `AnimatableBody3D`, a `GridMap`, a CSG shape with collision, a `PhysicalBone3D`, a `SoftBody3D` and other areas.
- **Set by script:** it checks at once, for this area alone: from 2 to 1 with one body inside starts On Enter, from 1 to 2 starts On Exit. While the area cannot check, the new value counts at its next check.

On invalid input: a value below 1 is stored as 1, with no error.

```gdscript
$GateArea.required_bodies = 2 # The look changes when both players are inside.
```

## Example

**GDScript**
```gdscript
func add_city_area() -> void:
	var area := EnvironmentTransitionArea3D.new()
	var shape := CollisionShape3D.new()
	var box := BoxShape3D.new()
	box.size = Vector3(40.0, 10.0, 40.0)
	shape.shape = box
	area.add_child(shape)

	var in_3s := EnvironmentTransition.new()
	in_3s.duration = 3.0
	var out_8s := EnvironmentTransition.new()
	out_8s.duration = 8.0

	area.enter_environment = preload("res://looks/city.tres")
	area.enter_transition = in_3s
	area.exit_environment = preload("res://looks/field.tres")
	area.exit_transition = out_8s
	add_child(area)
```

**C#**
```csharp
public void AddCityArea()
{
    var area = new EnvironmentTransitionArea3D();
    var shape = new CollisionShape3D
    {
        Shape = new BoxShape3D { Size = new Vector3(x: 40.0f, y: 10.0f, z: 40.0f) },
    };
    area.AddChild(node: shape);

    // Godot.Environment: with "using System;" the short name means System.Environment.
    area.EnterEnvironment = GD.Load<Godot.Environment>(path: "res://looks/city.tres");
    area.EnterTransition = new EnvironmentTransition { Duration = 3.0f };
    area.ExitEnvironment = GD.Load<Godot.Environment>(path: "res://looks/field.tres");
    area.ExitTransition = new EnvironmentTransition { Duration = 8.0f };
    AddChild(node: area);
}
```

## Guides

- [Environment transition areas](Environment-Transition-Areas)
