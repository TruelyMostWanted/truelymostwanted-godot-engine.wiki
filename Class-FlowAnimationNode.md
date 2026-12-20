# FlowAnimationNode

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#486](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/486) [!517](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/517) [!516](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/516)

**Inherits:** [FlowNode](Class-FlowNode) < [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Plays an animation of the current scene from a flow graph.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Property Descriptions](#property-descriptions)<br>
&emsp;3.1\. [animation](#animation)<br>
&emsp;3.2\. [wait_until_finished](#wait_until_finished)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description


A small building block for gameplay animations that are not cutscenes: a door, a puzzle, the game's own state machines. It is not skippable and does not take over the screen; use a [FlowCutsceneNode](Class-FlowCutsceneNode) for that. The node has the flow input `in` and the flow output `out`.

With `FlowGraphPlayer.animation_player` set, [FlowGraphPlayer](Class-FlowGraphPlayer) plays `animation` on it and continues through `out` when `AnimationMixer.animation_finished` reports it (a looping animation never ends). Leaving the node early, for example with `FlowGraphPlayback.advance()`, lets the animation run on. Without an animation player, the node waits and the game handles `FlowGraphPlayer.node_waiting`. Restoring a [FlowGraphState](Class-FlowGraphState) plays the animation again from its start.

**C++ (GDExtension)**
```cpp
Ref<FlowAnimationNode> node;
node.instantiate();
node->set_animation("door/open");
node->set_wait_until_finished(false); // Start it and go on.
int id = graph->add_node(node);
graph->connect_nodes(line_id, "out", id, "in");
```

## Properties


| Version | Type | Name | Default |
|---|---|---|---|
| 0.3.0 | `StringName` | [animation](#animation) | `&""` |
| 0.3.0 | `bool` | [wait_until_finished](#wait_until_finished) | `true` |

## Property Descriptions


### animation
`StringName` **animation** = `&""`
- `void set_animation(value: StringName)`
- `StringName get_animation()`

The name of the animation in the libraries of `FlowGraphPlayer.animation_player`, for example `&"door/open"`.

### wait_until_finished
`bool` **wait_until_finished** = `true`
- `void set_wait_until_finished(value: bool)`
- `bool is_wait_until_finished()`

If `true`, the graph waits until the animation ends. If `false`, the animation starts when the node is entered and the graph continues at once.

## Example

**GDScript**
```gdscript
var node := FlowAnimationNode.new()
node.animation = &"door/open"
node.wait_until_finished = false # Start it and go on.
var id := graph.add_node(node)
graph.connect_nodes(line_id, "out", id, "in")
```

**C#**
```csharp
var node = new FlowAnimationNode();
node.Animation = "door/open";
node.WaitUntilFinished = false; // Start it and go on.
int id = graph.AddNode(node);
graph.ConnectNodes(lineId, "out", id, "in");
```

## Guides

- [Guide: Dialogue and Cutscenes](Dialogue-And-Cutscenes)
