# SceneTree

> [!IMPORTANT]
> **EXTENDED IN:** [0.2.2](Whats-New-0.2.2)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#399](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/399) [!432](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/432)

**Inherits:** [MainLoop](https://docs.godotengine.org/en/stable/classes/class_mainloop.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Manages the game loop via a hierarchy of nodes.

> This page lists only what this engine adds to `SceneTree`. Everything else is described in the official [SceneTree](https://docs.godotengine.org/en/stable/classes/class_scenetree.html) class reference.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Planned changes](#planned-changes)<br>
&emsp;2.1\. [Responsibility](#responsibility)<br>
&emsp;2.2\. [When is a group faster?](#when-is-a-group-faster)<br>
3\. [Methods](#methods)<br>
4\. [Method Descriptions](#method-descriptions)<br>
&emsp;4.1\. [change_scene_with_transition](#change_scene_with_transition)<br>
&emsp;4.2\. [get_nodes_with_all_tags](#get_nodes_with_all_tags)<br>
&emsp;4.3\. [get_nodes_with_any_tag](#get_nodes_with_any_tag)
<!-- /toc -->

## Description

This engine adds [`change_scene_with_transition()`](#change_scene_with_transition). See the guide [Scene Transitions](Scene-Transitions).

## Planned changes

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#922](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/922)

The tree lists its nodes by tag. The tags themselves are on [Node](Class-Node#node_tags). See the guide [Node Tags](Node-Tags).

### Responsibility

- **Does:** lists the nodes in the tree that have any or all of some tags.
- **Does not:** set, check or name tags (that is [Node](Class-Node#node_tags)).
- **Used by:** scripts.
- **Data model:** [#1059](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1059)

Members: [get_nodes_with_all_tags](#get_nodes_with_all_tags), [get_nodes_with_any_tag](#get_nodes_with_any_tag).
Both return a new list, from top to bottom of the tree. You may change tags and free nodes while you walk through it. Both read every node that has a tag, and no other node. In C# they return `Godot.Collections.Array<Node>`, and `mask` is a `ulong`. Threads: as `get_nodes_in_group()`. The web is the same.

### When is a group faster?

When many nodes have tags and I look for a few. With 10,000 tagged bullets and 10 enemies, put the enemies into a group as well. One list per tag would make every change of a tag slower. (decided by the agent, 2026-12-19)

```gdscript
var enemies := get_tree().get_nodes_in_group("enemies")
```

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `Error` | [change_scene_with_transition](#change_scene_with_transition)(path: `String`, transition_scene: `PackedScene` = `null`) |
| 0.4.0 | `Array[Node]` | [get_nodes_with_all_tags](#get_nodes_with_all_tags)(mask: `int`) |
| 0.4.0 | `Array[Node]` | [get_nodes_with_any_tag](#get_nodes_with_any_tag)(mask: `int`) |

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

### get_nodes_with_all_tags

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#922](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/922)
`Array[Node]` **get_nodes_with_all_tags**(mask: `int`)

All nodes in the tree that have every tag in `mask`. Nodes outside the tree are missing.

On invalid input: with `0` the list is empty, without an error. It is also empty if no node fits.

### get_nodes_with_any_tag

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#922](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/922)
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

