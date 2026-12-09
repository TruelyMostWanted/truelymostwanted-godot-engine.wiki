# SceneTree

**Inherits:** [MainLoop](https://docs.godotengine.org/en/stable/classes/class_mainloop.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Manages the game loop via a hierarchy of nodes.

> This page lists only what this engine adds to `SceneTree`. Everything else is described in the official [SceneTree](https://docs.godotengine.org/en/stable/classes/class_scenetree.html) class reference.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Method Descriptions](#method-descriptions)<br>
&emsp;3.1\. [change_scene_with_transition](#change_scene_with_transition)
<!-- /toc -->

## Description

This engine adds [`change_scene_with_transition()`](#change_scene_with_transition). See the guide [Scene Transitions](Scene-Transitions).

## Methods

| Return | Signature |
|---|---|
| `Error` | [change_scene_with_transition](#change_scene_with_transition)(path: `String`, transition_scene: `PackedScene` = `null`) |

## Method Descriptions

### change_scene_with_transition
`Error` **change_scene_with_transition**(path: `String`, transition_scene: `PackedScene` = `null`)

Changes the running scene to the scene at `path` behind a [TransitionScreen](Class-TransitionScreen): the root of `transition_scene` (a [TransitionScreen](Class-TransitionScreen), [LoadingScreen](Class-LoadingScreen) or [SplashScreen](Class-SplashScreen)) is instantiated, its [`TransitionScreen.next_scene`](Class-TransitionScreen#next_scene) is set to `path`, and it is added to the root on the next frame. It fades in over the current scene, loads `path` in the background, changes the scene while it is fully visible, fades out over the new scene and frees itself. If `transition_scene` is `null`, a black fade is used.

Returns `OK` on success, `ERR_CANT_OPEN` if no resource exists at `path` (like `change_scene_to_file()`), `ERR_BUSY` if a transition is already running (also the boot splash), `ERR_CANT_CREATE` if `transition_scene` cannot be instantiated, or `ERR_INVALID_PARAMETER` if `path` is empty or the root of `transition_scene` is not a [TransitionScreen](Class-TransitionScreen). A load that fails later emits [`TransitionScreen.load_failed`](Class-TransitionScreen#load_failederror-error).

**GDScript**
```gdscript
get_tree().change_scene_with_transition("res://levels/level_2.tscn", preload("res://ui/loading_screen.tscn"))
```

**C#**
```csharp
GetTree().ChangeSceneWithTransition("res://levels/level_2.tscn", GD.Load<PackedScene>("res://ui/loading_screen.tscn"));
```
