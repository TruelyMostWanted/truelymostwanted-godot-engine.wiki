# Tween

> [!IMPORTANT]
> **CREATED IN:** Godot<br>
> **LAST UPDATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#963](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/963)

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html)

Animates values and runs steps one after the other from a script. This page lists only what this fork adds. For the other members, see the [Godot class reference](https://docs.godotengine.org/en/stable/classes/class_tween.html).

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Methods](#methods)<br>
4\. [Method Descriptions](#method-descriptions)<br>
&emsp;4.1\. [tween_transition_screen](#tween_transition_screen)<br>
5\. [Decisions](#decisions)<br>
&emsp;5.1\. [Why a step of the tween, and not only a call?](#why-a-step-of-the-tween-and-not-only-a-call)<br>
&emsp;5.2\. [Why is it called tween_transition_screen?](#why-is-it-called-tween_transition_screen)<br>
&emsp;5.3\. [Why is an empty path allowed here?](#why-is-an-empty-path-allowed-here)<br>
&emsp;5.4\. [Do speed and easing of the tween change the transition?](#do-speed-and-easing-of-the-tween-change-the-transition)<br>
6\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** adds a step that runs a whole scene transition.
- **Does not:** run the transition (that is [TransitionScreen](Class-TransitionScreen)). It does not keep the settings of the step either (that is [TransitionScreenTweener](Class-TransitionScreenTweener)).
- **Used by:** my own scripts.
- **Data model:** none, nothing is saved.

## Description

[tween_transition_screen](#tween_transition_screen) covers the picture, changes the scene behind it and shows the picture again. The next step of the tween starts when the picture is back.

**GDScript**
```gdscript
var tween := get_tree().create_tween()
tween.tween_property($Door, "rotation", PI / 2, 0.4)
tween.tween_transition_screen("res://garden.tscn")
tween.tween_callback(PlaceName.show_name.bind("Garden"))
```

**C#**
```csharp
Tween tween = GetTree().CreateTween();
tween.TweenProperty(@object: GetNode(path: "Door"), property: "rotation", finalVal: Mathf.Pi / 2, duration: 0.4);
tween.TweenTransitionScreen(path: "res://garden.tscn");
tween.TweenCallback(callback: Callable.From(action: () => PlaceName.Instance.ShowName(place: "Garden")));
```

Use `get_tree().create_tween()` when steps follow the scene change. A tween made with `create_tween()` belongs to its node and ends when the scene of that node is left.

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | [TransitionScreenTweener](Class-TransitionScreenTweener) | [tween_transition_screen](#tween_transition_screen)(path: `String` = "", transition_scene: `PackedScene` = null) |

## Method Descriptions

### tween_transition_screen
[TransitionScreenTweener](Class-TransitionScreenTweener) **tween_transition_screen**(path: `String` = "", transition_scene: `PackedScene` = null)

Adds a step that runs one transition and waits for its end. The parameters are the same as in [`SceneTree.change_scene_with_transition()`](Class-SceneTree#change_scene_with_transition).

- `path`: path or UID of the next scene. It loads in the background. Empty: the scene stays, see [`TransitionScreenTweener.set_covered_callback()`](Class-TransitionScreenTweener#set_covered_callback).
- `transition_scene`: my own screen, its root is a [TransitionScreen](Class-TransitionScreen). Without it: a black fade.

The path and the screen are checked when the step starts, not when it is added. On invalid input:

| Wrong | What happens |
|---|---|
| Nothing exists at `path` | Error, the step is skipped, the picture stays |
| Another transition is running | Error, the step is skipped, the other one runs on |
| The root of `transition_scene` is not a `TransitionScreen`, or it cannot be instantiated | Error, the step is skipped |
| The scene exists but cannot be loaded | Error, the scene stays, the picture comes back |
| `path` is empty and there is nothing else to do behind the screen | Warning, the screen still runs |
| The tween is bound to a node of the scene that is left, and more steps follow | Warning, the scene changes, the later steps do not run |
| The tween has ended already | Error, returns `null`, as for every other step |
| In the editor (`@tool`) | Error, the step is skipped |

After a skipped step the tween goes on. [`TransitionScreenTweener.get_error()`](Class-TransitionScreenTweener#get_error) tells what went wrong.

## Decisions

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#963](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/963)

### Why a step of the tween, and not only a call?

`tween_callback()` can start a transition already. The next step then runs at once, while the picture is still getting dark.

```gdscript
tween.tween_callback(get_tree().change_scene_with_transition.bind("res://garden.tscn"))
tween.tween_callback(show_name) # Too early: the house is still on the screen.
```

### Why is it called tween_transition_screen?

It runs a [TransitionScreen](Class-TransitionScreen). In a tween, "transition" alone already means the easing curve, as in `set_trans()` and `TransitionType`. A shorter `tween_transition()` would read like one of those.

```gdscript
tween.set_trans(Tween.TRANS_SINE) # The curve of a movement.
tween.tween_transition_screen("res://garden.tscn") # The dark screen.
```

### Why is an empty path allowed here?

Stairs or a teleporter do not change the scene. `change_scene_with_transition()` still reports an empty path as an error, because its name promises a scene.

### Do speed and easing of the tween change the transition?

No. The screen has its own durations and animations, so it looks the same everywhere in the game.

## Guides

- [Tween Transitions](Tween-Transitions)
