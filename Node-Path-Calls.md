# Node Path Calls

> [!IMPORTANT]
> **VERSION:** [0.3.3](Whats-New-0.3.3)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#810](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/810)

*Related: [Node records](Node-Records).*

`Node` has seven new calls for paths. They are the reverse of `get_path_to()`. The anchor is the root of the tree, the nearest `Window` or the nearest `Viewport`. The node itself counts as its own anchor.

Godot already has `get_path()` and `get_path_to(node)`. Both stay.

<!-- toc -->
**Contents**

1\. [The Calls](#the-calls)<br>
2\. [GDScript](#gdscript)<br>
3\. [C#](#c)<br>
4\. [Outside the Tree](#outside-the-tree)<br>
5\. [Measurements](#measurements)
<!-- /toc -->

## The Calls

Example: `Player` is at `/root/Level/Player`. `Level` is a child of the root.

| Call | Result for Player | Meaning |
|---|---|---|
| `get_path_from_node(node)` | `get_path_from_node(level)` gives `Player` | the path from `node` down or across to this node |
| `get_path_from_root()` | `Level/Player` | the same, from the root of the tree |
| `get_path_from_window()` | `Level/Player` | the same, from the nearest `Window` above |
| `get_path_from_viewport()` | `Level/Player` | the same, from the nearest `Viewport` above |
| `get_path_to_root()` | `../..` | the path from this node to the root of the tree |
| `get_path_to_window()` | `../..` | the path from this node to the nearest `Window` above |
| `get_path_to_viewport()` | `../..` | the path from this node to the nearest `Viewport` above |

A file holds a path from an anchor. `anchor.get_node(path)` finds the node again.

## GDScript

```gdscript
print($Level/Spawners/RatSpawner.get_path_from_root())
print($Level/Spawners/RatSpawner.get_path_to_root())
```

`get_path_from_node(node)` is not in the test project example; as a call: `print(player.get_path_from_node($Level))`.

## C#

```csharp
GD.Print(GetNode("Level/Spawners/RatSpawner").GetPathFromRoot());
GD.Print(GetNode("Level/Spawners/RatSpawner").GetPathToRoot());
// code only: GD.Print(player.GetPathFromNode(GetNode("Level")));
```

## Outside the Tree

A node that is not in the tree has no root, window or viewport. The calls print an error and return an empty `NodePath`. I check that the node is in the tree before I call them.

## Measurements

Not measured yet: the baseline comes first.
