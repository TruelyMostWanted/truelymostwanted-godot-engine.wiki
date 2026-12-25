# EnvironmentTransitionArea3D

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟡 Planned<br>
> **FEATURES:** [#3011](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3011)

**Inherits:** [Area3D](https://docs.godotengine.org/en/stable/classes/class_area3d.html) < [CollisionObject3D](https://docs.godotengine.org/en/stable/classes/class_collisionobject3d.html) < [Node3D](https://docs.godotengine.org/en/stable/classes/class_node3d.html) < [Node](https://docs.godotengine.org/en/stable/classes/class_node.html)

An area that changes the look of the world softly when bodies walk in or out.

**Not to be confused with:**
- [EnvironmentTransitionArea2D](Class-EnvironmentTransitionArea2D): the same node for 2D.
- [AudioStreamTransitionArea3D](Class-AudioStreamTransitionArea3D): changes the sound of a place, not its look. It uses the same trigger.
- [Area3D](https://docs.godotengine.org/en/stable/classes/class_area3d.html) with `gravity_space_override` or `reverb_bus_enabled`: changes something for who is inside, by position and `priority`. Here the change runs over time, and the last event wins.
- [EnvironmentTransition](Class-EnvironmentTransition): the file that says how long a change takes. This node says where and when it starts.
- `transition_to()` of [WorldEnvironment](Class-WorldEnvironment#transition_to): the call that runs one change. This node makes that call for you.
- `FogVolume`, `ReflectionProbe`: a local look by position. They work beside this node.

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
&emsp;5.1\. [Why is there no choice of an action per event?](#why-is-there-no-choice-of-an-action-per-event)<br>
&emsp;5.2\. [Does the area remember the look that was before?](#does-the-area-remember-the-look-that-was-before)<br>
&emsp;5.3\. [Which area decides when two overlap?](#which-area-decides-when-two-overlap)<br>
&emsp;5.4\. [Is there a signal when a change starts?](#is-there-a-signal-when-a-change-starts)<br>
&emsp;5.5\. [What starts in which case?](#what-starts-in-which-case)<br>
&emsp;5.6\. [Where does the change run?](#where-does-the-change-run)<br>
&emsp;5.7\. [How are several places laid out?](#how-are-several-places-laid-out)<br>
&emsp;5.8\. [Which warnings does the editor show?](#which-warnings-does-the-editor-show)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** counts the character bodies and rigid bodies inside and starts the change of On Enter or of On Exit.
- **Does not:** mix the values or the sky (that is `transition_to()` of [WorldEnvironment](Class-WorldEnvironment#transition_to)), say how long it takes (that is [EnvironmentTransition](Class-EnvironmentTransition)), remember the look that was before, or change the look by the position inside.
- **Used by:** level scenes, set in the inspector with no script, and the user's scripts.
- **Data model:** [#3011](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3011#issuecomment-8069057069), `EnvironmentTransitionAreaInternal`

## Description

Lay one area over a whole place, such as a city, and give it a collision shape. Fog, light and sky then change softly over time when bodies walk in or out, also while the player stands still. No script is needed.

- **Two events:** **On Enter** names the look that comes when bodies walk in ([enter_environment](#enter_environment)), **On Exit** the one that comes when they walk out ([exit_environment](#exit_environment)). How many bodies: [required_bodies](#required_bodies).
- **An event:** an environment and a transition. With no environment it does nothing, with no error.
- **The change:** the area calls the `WorldEnvironment` of its world. What mixes, what switches and how the sky fades stands in [transition_to](Class-WorldEnvironment#transition_to).
- **Nothing is remembered:** On Exit names what comes then. There is no "back to what was before".
- **Edge cases and warnings:** at the end of the page, under [Decisions](#decisions).

It works on all platforms and in the web export. It needs an engine with 3D physics, as `Area3D` does. Use it from the main thread.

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

The look that comes when On Enter starts. The file is never changed.

- **Read at the event:** a field that is set while bodies are inside counts from the next event on.
- **The same look again:** an event that names the look that is shown or coming changes nothing. A running change is not started again.

On invalid input: `null` means that On Enter does nothing, with no error.

**What an event does.** Each of the two events has an environment and a transition.

| Environment | Transition | What the event does |
|---|---|---|
| set | set | Calls [transition_to](Class-WorldEnvironment#transition_to)(environment, transition) |
| set | `null` | The same call: the look changes evenly within 1 second |
| `null` | set or `null` | Nothing, with no error. The look stays as it is |

- **In the inspector:** On Enter and On Exit are always open and have no arrow. The group Trigger with Required Bodies stands last and is closed. All four fields of a new node are empty.

![The inspector of the area: On Enter, On Exit, Trigger](https://raw.githubusercontent.com/wiki/TruelyMostWanted/truelymostwanted-godot-engine/images/Environment-Transition-Areas/inspector-filled-v2.png)

### enter_transition
`EnvironmentTransition` **enter_transition** = `null`
- `void set_enter_transition(value: EnvironmentTransition)`
- `EnvironmentTransition get_enter_transition()`

How long the way in takes, and with which curve, see [EnvironmentTransition](Class-EnvironmentTransition). On invalid input: `null` means 1 second and even. Without [enter_environment](#enter_environment) it is not used.

### exit_environment
`Environment` **exit_environment** = `null`
- `void set_exit_environment(value: Environment)`
- `Environment get_exit_environment()`

The look that comes when On Exit starts. The file is never changed. What an event does, and when its fields are read: [enter_environment](#enter_environment).

On invalid input: `null` means that On Exit does nothing, with no error: the look of On Enter stays outside.

### exit_transition
`EnvironmentTransition` **exit_transition** = `null`
- `void set_exit_transition(value: EnvironmentTransition)`
- `EnvironmentTransition get_exit_transition()`

How long the way out takes, and with which curve. On invalid input: `null` means 1 second and even. Without [exit_environment](#exit_environment) it is not used.

### required_bodies
`int` **required_bodies** = `1`
- `void set_required_bodies(value: int)`
- `int get_required_bodies()`

How many bodies must be inside. On Enter starts when the count reaches it, On Exit when the count falls below it again.

- **With 1:** a second body starts nothing.
- **With 2:** a co-op gate waits for both players, a third body starts nothing, and On Exit starts when only one is left.
- **The count:** `body_entered` adds one, `body_exited` takes one off.
- **Bodies that count:** only a `CharacterBody3D` and a `RigidBody3D`, and every class built on them, such as `VehicleBody3D`. Collision layer and mask choose among the bodies that count.
- **Never count:** a `StaticBody3D`, an `AnimatableBody3D`, a `GridMap`, a CSG shape with collision, a `PhysicalBone3D`, a `SoftBody3D` and other areas.
- **Compared once, at the end of a frame:** reached, and not entered yet: On Enter starts. No longer reached, and entered: On Exit starts.
- **Set by script:** it checks at once and for this area alone, not at the end of the frame: from 2 to 1 with one body inside starts On Enter, from 1 to 2 starts On Exit. While the area is outside the scene tree, cannot process or still waits its two physics frames, the new value counts at its next check.
- **The same trigger:** as [required_bodies](Class-AudioStreamTransitionArea3D#required_bodies) of [AudioStreamTransitionArea3D](Class-AudioStreamTransitionArea3D).
- **Every other case:** [What starts in which case?](#what-starts-in-which-case)

On invalid input: a value below 1 is stored as 1, with no error.

```gdscript
$GateArea.required_bodies = 2 # The look changes when both players are inside.
```

## Decisions

### Why is there no choice of an action per event?

An event with no environment does nothing. That is the whole choice, so the inspector needs no list.

### Does the area remember the look that was before?

No. On Exit names what comes then. A look that is remembered is wrong after a teleport, or when two places overlap.

```gdscript
$TavernArea.enter_environment = preload("res://looks/tavern.tres")
$TavernArea.exit_environment = preload("res://looks/city.tres") # The look outside the tavern.
```

### Which area decides when two overlap?

The one whose event came last. There is no priority number: it would need a rule for every pair of places.

Areas with an event in the same frame run in one order:

1. Every On Exit, from the bottom of the scene tree to the top.
2. Every On Enter, from the top to the bottom.

The last one decides the look. So an inner place stands below its outer place. 2D and 3D areas share this order. It is the one of [AudioStreamTransitionArea3D](Class-AudioStreamTransitionArea3D#which-area-wins-in-one-frame).

### Is there a signal when a change starts?

No, and the area has no signal of its own. The change belongs to the `WorldEnvironment`: it emits [transition_finished](Class-WorldEnvironment#transition_finishedenvironment-environment) at the end, and [is_transitioning](Class-WorldEnvironment#is_transitioning) tells if one runs.

### What starts in which case?

The trigger is the one of [AudioStreamTransitionArea3D](Class-AudioStreamTransitionArea3D#what-starts-in-which-case). Here a look starts, not a stream.

- The check runs only while the area is inside the scene tree and can process, see `process_mode`.
- When the area can process again, it waits two physics frames and then checks once.
- An area that no body walks into or out of runs no code per frame.

| Case | What starts |
|---|---|
| The scene starts with a body inside | On Enter, with its transition. |
| The scene starts with a body inside two areas, one inside the other | On Enter of both in one frame, the upper area first: the look of the lower one comes. |
| A body is set from an inner place into another place in one step | On Exit of the inner area, On Exit of the outer one, then On Enter of the new place: its look comes. |
| A static body, an animatable body or a grid map lies inside | Nothing: it is not counted. |
| A body inside is freed | It counts as walking out. |
| The area or its level is removed with a body inside | Nothing. A running change goes on to its end, and the look stays. |
| The area enters the tree again, also below another parent | It starts at zero: a body inside starts On Enter again. |
| The game pauses and goes on, the body stays | Nothing. A running change stands still during the pause. |
| A body is moved out or freed during the pause | On Exit, once, after the game goes on. |
| The area or a node above it is switched off (`process_mode` Disabled) and on again, the body stays | Nothing. |
| A body leaves or is freed while the area is switched off | On Exit, once, after it is on again. |
| `monitoring` is set to `false` with a body inside | On Exit, once. Set to `true` again with the body still inside: On Enter, once. If the body left meanwhile: nothing more. |
| The scene changes during a change | Nothing. The new scene shows its own look from its first frame. |
| The scene is open in the editor | Nothing, ever. |
| A body is set in and out again within one frame | Nothing. |
| A body is inside for exactly one frame | On Enter, and On Exit one frame later. |
| A body walks or jumps from one collision shape of the area into the next | Nothing. Several collision shapes in one area are one place. |
| A teleport | It counts as walking in or out. |

### Where does the change run?

In the `WorldEnvironment` of the world of the area.

- **No environment in the scene:** if the world has no `WorldEnvironment` with an `Environment`, the area adds one to the current scene, as an internal node. It starts at the look that was shown: the fallback environment of the world (the project setting `rendering/environment/defaults/default_environment`), else an empty `Environment`. It stays when the area or its level is removed, and goes with the scene.
- **One look for all:** the look changes for every camera of the world, also in split screen. A camera with its own `Environment` shows no change.

### How are several places laid out?

- **One area, one place:** the area covers the place, not its gate.
- **Places side by side:** each area only has On Enter. Leave a gap between them that is wider than a body. Without the gap, who turns around in the overlap never left the first area, and no new enter starts.
- **Open land around a place:** On Exit names the look of that land. Only On Enter fits where every way out leads into a neighbour. The walk out, back and across a gap: [Open land and a neighbour](Environment-Transition-Areas#open-land-and-a-neighbour).
- **A place inside a place:** the inner area names the look of the outer place in On Exit. The outer area is never left, so it starts nothing meanwhile. The inner area stands below the outer one in the scene tree: a later sibling, or a child.
- **Two areas that overlap:** the event that came last decides, see [Which area decides when two overlap?](#which-area-decides-when-two-overlap)

### Which warnings does the editor show?

In the editor, the node shows a warning sign with one line per problem.

![The warnings of the area in the editor](https://raw.githubusercontent.com/wiki/TruelyMostWanted/truelymostwanted-godot-engine/images/Environment-Transition-Areas/warnings-v2.png)

| Problem | The line |
|---|---|
| On Enter and On Exit have no environment | "On Enter and On Exit have no Environment, so this area changes nothing. Set an Environment in one of them." |
| A shape of the area is a `ConcavePolygonShape3D` | "The shape of "Walls" is a ConcavePolygonShape3D. It is hollow: only its surface is found, not a body in the middle. Use a CollisionPolygon3D or a BoxShape3D instead." It names the node of the shape. |

- **One event set:** no warning, with or without a transition.
- **Hollow shapes:** a `ConcavePolygonShape3D` finds a body only while it touches the surface: with Jolt from both sides, with Godot Physics only from outside. In the middle it is never found. So the place would count as empty while somebody stands in it.
- **No warning:** boxes, `CollisionPolygon3D` and all other solid shapes.
- **The texts:** they are the ones of the MOCKUP [#3015](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3015), block "The warning texts, word for word".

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
