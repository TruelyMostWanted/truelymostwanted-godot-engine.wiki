# TransitionScreenTweener

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#963](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/963)

**Inherits:** [Tweener](https://docs.godotengine.org/en/stable/classes/class_tweener.html)

The step of a [Tween](Class-Tween) that runs one scene transition.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Methods](#methods)<br>
4\. [Signals](#signals)<br>
&emsp;4.1\. [finished()](#finished)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [get_error](#get_error)<br>
&emsp;5.2\. [set_covered_callback](#set_covered_callback)<br>
6\. [Decisions](#decisions)<br>
&emsp;6.1\. [What happens if the tween is killed in the middle?](#what-happens-if-the-tween-is-killed-in-the-middle)<br>
&emsp;6.2\. [Why one callback, and not two steps for out and in?](#why-one-callback-and-not-two-steps-for-out-and-in)<br>
&emsp;6.3\. [Why is the callback not called after a failed load?](#why-is-the-callback-not-called-after-a-failed-load)<br>
7\. [Example](#example)<br>
8\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** starts one transition when its turn comes, and lets the tween wait until the picture is back.
- **Does not:** draw, load or change the scene (that is [TransitionScreen](Class-TransitionScreen)).
- **Used by:** [`Tween.tween_transition_screen()`](Class-Tween#tween_transition_screen), which creates it.
- **Data model:** none, nothing is saved.

## Description

I get this object from [`Tween.tween_transition_screen()`](Class-Tween#tween_transition_screen). I never create it myself.

**A started transition always runs to its end.** The picture comes back also in these cases:

| What happens while the picture is dark | The transition | The tween |
|---|---|---|
| `Tween.kill()` | Runs to its end, also the callback and the scene change | Later steps do not run |
| `Tween.pause()`, or the game is paused | Runs to its end | Waits, then goes on |
| The node of the tween is gone | Runs to its end | Later steps do not run |
| Another script changes the scene | Runs to its end | Goes on |
| The screen is freed by a script | Ends at once | Goes on |

- `Engine.time_scale = 0.0` stops the transition too, as before. It goes on when time runs again.
- A screen with `auto_finish = false` waits for [`TransitionScreen.finish()`](Class-TransitionScreen#finish), for example for "Press any key". The tween waits with it.
- Until the picture starts to come back, the covered scene gets no input.
- In a loop, every round starts a new transition.
- Only on the main thread. Works on the web without threads.

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `Error` | [get_error](#get_error)() const |
| 0.4.0 | [TransitionScreenTweener](Class-TransitionScreenTweener) | [set_covered_callback](#set_covered_callback)(callback: `Callable`) |

## Signals

### finished()

Inherited from `Tweener`. Emitted when the picture is back, or when the step was skipped.

## Method Descriptions

### get_error
`Error` **get_error**() const

What went wrong in the last run of this step. `OK` before the start, while it runs and after a good end.

| Value | Meaning |
|---|---|
| `ERR_CANT_OPEN` | Nothing exists at the path |
| `ERR_BUSY` | Another transition was running |
| `ERR_CANT_CREATE` | The screen scene cannot be instantiated |
| `ERR_INVALID_PARAMETER` | The root of the screen scene is not a `TransitionScreen` |
| `ERR_UNAVAILABLE` | The step ran in the editor |
| `ERR_SKIP` | A script freed the screen before its end |
| Another error | The scene could not be loaded, see [`TransitionScreen.get_load_error()`](Class-TransitionScreen#get_load_error) |

### set_covered_callback
[TransitionScreenTweener](Class-TransitionScreenTweener) **set_covered_callback**(callback: `Callable`)

Calls `callback` once, without arguments, while nothing of the scene can be seen. Returns the step itself, so calls can be chained.

- With a path: it runs after the next scene is loaded, right before the old scene is left. The new scene is not in the tree yet. With `free_current_scene_before_loading` on the screen, the old one is gone already.
- Without a path: it runs as soon as the screen covers everything.
- A smooth camera or physics interpolation still slides after a jump. Call `Camera2D.reset_smoothing()` and `Node.reset_physics_interpolation()` in the callback.
- The picture comes back in the next frame. The engine does not wait for an `await` inside the callback.
- Loading failed, or the step was skipped: it is not called.
- Set twice: the last one counts. An empty `Callable()` removes it. After the start of the step, a change counts for the next round.
- On invalid input (the object of the callback was freed): error in the console, the picture comes back.

## Decisions

### What happens if the tween is killed in the middle?

The transition runs to its end. A half transition would leave the screen black, or the player in the wrong place.

```gdscript
tween.tween_transition_screen("res://garden.tscn")
tween.tween_callback(show_name)
tween.kill() # While it is dark: the garden still appears, only the name does not.
```

### Why one callback, and not two steps for out and in?

With two steps, a killed tween never reaches the second one. The screen would stay black.

### Why is the callback not called after a failed load?

It often saves or removes things of the old scene, and that scene stays.

```gdscript
var step := tween.tween_transition_screen("res://garden.tscn")
tween.tween_callback(func(): PlaceName.show_name("Garden" if step.get_error() == OK else "The door is stuck."))
```

## Example
**GDScript**
```gdscript
var tween := create_tween()
tween.tween_transition_screen().set_covered_callback(move_player_upstairs)
```

**C#**
```csharp
Tween tween = CreateTween();
tween.TweenTransitionScreen().SetCoveredCallback(callback: Callable.From(action: MovePlayerUpstairs));
```

## Guides
- [Tween Transitions](Tween-Transitions)
