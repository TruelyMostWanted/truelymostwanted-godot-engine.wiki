# FlowCutsceneNode

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#486](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/486) [!517](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/517) [!516](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/516)

**Inherits:** [FlowNode](Class-FlowNode) < [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Plays a [Cutscene](Class-Cutscene) from a flow graph and waits until it ends.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Property Descriptions](#property-descriptions)<br>
&emsp;3.1\. [cutscene](#cutscene)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description


Branching around cutscenes belongs in the graph: line, cutscene, choice, cutscene. The node has the flow input `in` and the flow output `out`. With `FlowGraphPlayer.cutscene_player` set, [FlowGraphPlayer](Class-FlowGraphPlayer) plays `cutscene` on that [CutscenePlayer](Class-CutscenePlayer) and continues through `out` on `CutscenePlayer.finished`, whether the cutscene played to its end or was skipped. A cutscene that cannot play prints an error and the graph continues in the next frame. Leaving the node early (for example `FlowGraphPlayer.stop()`) stops the cutscene. Without a cutscene player, the node waits and the game handles `FlowGraphPlayer.node_waiting`.

Restoring a [FlowGraphState](Class-FlowGraphState) plays the cutscene again from its start: its position is not saved.

**C++ (GDExtension)**
```cpp
Ref<FlowCutsceneNode> node;
node.instantiate();
node->set_cutscene(ResourceLoader::get_singleton()->load("res://cutscenes/intro_door.tres"));
int id = graph->add_node(node);
graph->connect_nodes(line_id, "out", id, "in");
graph->connect_nodes(id, "out", choice_id, "in");
```

## Properties


| Version | Type | Name | Default |
|---|---|---|---|
| 0.3.0 | `Cutscene` | [cutscene](#cutscene) | |

## Property Descriptions


### cutscene
`Cutscene` **cutscene**
- `void set_cutscene(value: Cutscene)`
- `Cutscene get_cutscene()`

The cutscene to play. Its `Cutscene.validate()` problems are the configuration warnings of the node.

## Example

**GDScript**
```gdscript
var node := FlowCutsceneNode.new()
node.cutscene = preload("res://cutscenes/intro_door.tres")
var id := graph.add_node(node)
graph.connect_nodes(line_id, "out", id, "in")
graph.connect_nodes(id, "out", choice_id, "in")
```

**C#**
```csharp
var node = new FlowCutsceneNode();
node.Cutscene = GD.Load<Cutscene>("res://cutscenes/intro_door.tres");
int id = graph.AddNode(node);
graph.ConnectNodes(lineId, "out", id, "in");
graph.ConnectNodes(id, "out", choiceId, "in");
```

## Guides

- [Guide: Dialogue and Cutscenes](Dialogue-And-Cutscenes)
