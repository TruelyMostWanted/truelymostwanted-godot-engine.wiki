# FlowEndNode

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#255](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/255)

**Inherits:** [FlowNode](Class-FlowNode) < [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Ends a [FlowGraph](Class-FlowGraph), or returns from a [FlowSubgraphNode](Class-FlowSubgraphNode).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Property Descriptions](#property-descriptions)<br>
&emsp;3.1\. [end_name](#end_name)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description


The end node has one flow input port, `in`, and no outputs. When the execution reaches it, the graph is finished. The optional `end_name` tells the caller which end was reached, which is useful when a graph has several ends, for example a dialogue with different outcomes. When a graph runs as a [FlowSubgraphNode](Class-FlowSubgraphNode), its end nodes are where it returns to the calling graph.

At runtime the node ends the graph: [`FlowGraphPlayback.finished`](Class-FlowGraphPlayback#finishedend_node_id-int) is emitted with the id of this node and the playback stops playing. Inside a [FlowSubgraphNode](Class-FlowSubgraphNode) it only ends the inner graph; the outer graph continues at the output of the subgraph node that matches `end_name` (see [`FlowSubgraphNode.exit_names`](Class-FlowSubgraphNode#exit_names)), or at `out`.

**C++ (GDExtension)**
```cpp
Ref<FlowEndNode> end_node;
end_node.instantiate();
end_node->set_end_name("won");
graph->add_node(end_node);
```

## Properties


| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `StringName` | [end_name](#end_name) | `&""` |

## Property Descriptions


### end_name
`StringName` **end_name** = `&""`
- `void set_end_name(value: StringName)`
- `StringName get_end_name()`

The name of this end. It is shown in the graph node and is available to the playback to tell which end was reached. May be empty.

## Example

**GDScript**
```gdscript
var end_node := FlowEndNode.new()
end_node.end_name = &"won"
graph.add_node(end_node)
```

**C#**
```csharp
var endNode = new FlowEndNode { EndName = "won" };
graph.AddNode(endNode);
```

## Guides

- [Dialogue graphs](Dialogue-Graphs)
- [Flow graph formats](Flow-Graph-Formats)
- [Flow graph playback](Flow-Graph-Playback)
- [Guide: Flow Graphs](Flow-Graphs)
