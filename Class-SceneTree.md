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
3\. [Planned changes](#planned-changes-1)<br>
&emsp;3.1\. [Responsibility](#responsibility-1)<br>
&emsp;3.2\. [get_nodes_with_all_tags](#get_nodes_with_all_tags)<br>
&emsp;3.3\. [get_nodes_with_any_tag](#get_nodes_with_any_tag)<br>
&emsp;3.4\. [When is a group faster?](#when-is-a-group-faster)<br>
4\. [Methods](#methods)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [change_scene_with_transition](#change_scene_with_transition)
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

## Planned changes

> **Status:** 🟡 Planned · Contract: [#922](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/922) · Version: 0.4.0

The tree lists its nodes by tag. The tags themselves are on [Node](Class-Node#node_tags). See the guide [Node Tags](Node-Tags).

### Responsibility

- **Does:** lists the nodes in the tree that have any or all of some tags.
- **Does not:** set, check or name tags (that is [Node](Class-Node#node_tags)).
- **Used by:** scripts.
- **Data model:** [#1059](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1059)

| Return | Signature |
|---|---|
| `Array[Node]` | [get_nodes_with_all_tags](#get_nodes_with_all_tags)(mask: `int`) |
| `Array[Node]` | [get_nodes_with_any_tag](#get_nodes_with_any_tag)(mask: `int`) |

Both return a new list, from top to bottom of the tree. You may change tags and free nodes while you walk through it. Both read every node that has a tag, and no other node. In C# they return `Godot.Collections.Array<Node>`, and `mask` is a `ulong`. Threads: as `get_nodes_in_group()`. The web is the same.

### get_nodes_with_all_tags
`Array[Node]` **get_nodes_with_all_tags**(mask: `int`)

All nodes in the tree that have every tag in `mask`. Nodes outside the tree are missing.

On invalid input: with `0` the list is empty, without an error. It is also empty if no node fits.

### get_nodes_with_any_tag
`Array[Node]` **get_nodes_with_any_tag**(mask: `int`)

All nodes in the tree that have at least one tag in `mask`. Nodes outside the tree are missing.

On invalid input: with `0` the list is empty, without an error. It is also empty if no node fits.

**GDScript**
```gdscript
var targets := Node.get_node_tag_mask(["flying", "burning"])
for enemy in get_tree().get_nodes_with_any_tag(targets):
	print(enemy.name)
```

**C#**
```csharp
ulong targets = Node.GetNodeTagMask(names: new[] { "flying", "burning" });
foreach (Node enemy in GetTree().GetNodesWithAnyTag(mask: targets))
{
    GD.Print(enemy.Name);
}
```

### When is a group faster?

When many nodes have tags and I look for a few. With 10,000 tagged bullets and 10 enemies, put the enemies into a group as well. One list per tag would make every change of a tag slower. (decided by the agent, 2026-12-19)

```gdscript
var enemies := get_tree().get_nodes_in_group("enemies")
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
GetTree().ChangeSceneWithTransition(path: "res://levels/level_2.tscn", transitionScene: GD.Load<PackedScene>(path: "res://ui/loading_screen.tscn"));
```
