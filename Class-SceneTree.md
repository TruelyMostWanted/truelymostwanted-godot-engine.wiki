# SceneTree

**Inherits:** [MainLoop](https://docs.godotengine.org/en/stable/classes/class_mainloop.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Manages the game loop via a hierarchy of nodes.

> This page lists only what this engine adds to `SceneTree`. Everything else is described in the official [SceneTree](https://docs.godotengine.org/en/stable/classes/class_scenetree.html) class reference.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Planned changes](#planned-changes)<br>
&emsp;2.1\. [Responsibility](#responsibility)<br>
&emsp;2.2\. [Decisions](#decisions)<br>
3\. [Methods](#methods)<br>
4\. [Method Descriptions](#method-descriptions)<br>
&emsp;4.1\. [change_scene_with_transition](#change_scene_with_transition)
<!-- /toc -->

## Description

This engine adds [`change_scene_with_transition()`](#change_scene_with_transition). See the guide [Scene Transitions](Scene-Transitions).

## Planned changes

> **Status:** 🟡 Planned · Contract: [#944](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/944) · Version: 0.4.0

### Responsibility

- **Does:** says when the game goes to the background and when it is back, the same on every platform.
- **Does not:** pause the game, stop the sound or save my data. The script that listens does that.
- **Used by:** scripts, [StatisticsServer](Class-StatisticsServer) and [AchievementsServer](Class-AchievementsServer) for their auto-save.
- **Guide:** [App in the background](App-In-Background)

In the background means: the system has paused the game, or no window of it can be seen.

| Platform | In the background |
|---|---|
| Android | another app, home screen, locked screen, also behind a permission dialog |
| iOS | another app, home screen, locked screen |
| Web | another tab, minimized browser, closed tab |
| Windows, Linux (X11) | all windows minimized |
| macOS | all windows minimized, hidden or fully covered |
| Linux (Wayland) | the desktop reports that the window is not shown; not every desktop does |

A click into another window is not the background. Picture-in-picture is not either, the game is still visible. The editor and a server without a window never report it.

**GDScript**
```gdscript
func _ready() -> void:
	get_tree().application_background_entered.connect(save_game)
	get_tree().application_background_exited.connect(show_pause_menu)
```

**C#**
```csharp
public override void _Ready()
{
    GetTree().ApplicationBackgroundEntered += SaveGame;
    GetTree().ApplicationBackgroundExited += ShowPauseMenu;
}

public override void _ExitTree()
{
    GetTree().ApplicationBackgroundEntered -= SaveGame;
    GetTree().ApplicationBackgroundExited -= ShowPauseMenu;
}
```

| Signal | Parameters |
|---|---|
| `application_background_entered` | none |
| `application_background_exited` | none |

| Return | Method |
|---|---|
| `bool` | `is_application_in_background()` const |

**`application_background_entered`**: emitted once when the game goes to the background.

- Save here, directly in the function. Deferred calls still run. Code after an `await` runs when the player is back, or never.
- Be quick. iOS ends a game that needs more than about 5 seconds.
- Statistics and achievements save right after the signal, unless their auto-save is `Never`.
- Not emitted when the game closes. Use `NOTIFICATION_WM_CLOSE_REQUEST` for that.
- An error in one connected function does not stop the others.

**`application_background_exited`**: emitted once when the player is back. It never comes without `application_background_entered` before it. If the system ended the game, the game starts anew and the signal does not come.

**`is_application_in_background()`**: `true` from just before the first signal until just before the second one. `false` at the start, in the editor and on a server without a window.

All signals come on the main thread.

**Changed notifications:** the web also sends `NOTIFICATION_APPLICATION_PAUSED` and `NOTIFICATION_APPLICATION_RESUMED`. The desktop does not, because a minimized game runs on.

### Decisions

#### Why not only Godot's notification?

A minimized desktop game is not paused. `PAUSED` would be wrong there and would stop old scripts.

```gdscript
func _notification(what: int) -> void:
	if what == NOTIFICATION_APPLICATION_PAUSED:
		print("Phone or web")  # never on the desktop
```

#### Why `application_background_entered`?

Godot says "application" for the whole program, as in `NOTIFICATION_APPLICATION_PAUSED`, and "entered" and "exited" for pairs, as in `mouse_entered`.

#### How does a script play it without a phone?

With the button **Simulate Background** in the Game workspace, or by sending the notification:

```gdscript
get_tree().notification(NOTIFICATION_APPLICATION_PAUSED)
print(get_tree().is_application_in_background())  # true
get_tree().notification(NOTIFICATION_APPLICATION_RESUMED)
```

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
