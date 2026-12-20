# FlowSubgraphNode

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#255](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/255)

**Inherits:** [FlowNode](Class-FlowNode) < [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Runs another [FlowGraph](Class-FlowGraph) from its start node and continues when it ends.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Property Descriptions](#property-descriptions)<br>
&emsp;3.1\. [exit_names](#exit_names)<br>
&emsp;3.2\. [graph](#graph)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description

The subgraph node reuses a graph inside another graph. It has the flow input `in`, the flow output `out` and one flow output per name in `exit_names`. When a [FlowGraphPlayback](Class-FlowGraphPlayback) enters it, the graph in `graph` runs from its start node on a new graph level with the same blackboard. When that graph ends, the playback continues through the output named like the [`FlowEndNode.end_name`](Class-FlowEndNode#end_name) of the inner end node if that name is in `exit_names`, else through `out`. A missing graph is a configuration warning; at runtime it stops the playback with an error, as does nesting deeper than [`FlowGraphPlayback.max_subgraph_depth`](Class-FlowGraphPlayback#max_subgraph_depth).

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `PackedStringArray` | [exit_names](#exit_names) | `PackedStringArray()` |
| 0.1.0 | `FlowGraph` | [graph](#graph) |  |

## Property Descriptions

### exit_names
`PackedStringArray` **exit_names** = `PackedStringArray()`
- `void set_exit_names(value: PackedStringArray)`
- `PackedStringArray get_exit_names()`

Extra flow outputs, one per name. When the inner graph ends at a [FlowEndNode](Class-FlowEndNode) whose [`FlowEndNode.end_name`](Class-FlowEndNode#end_name) is in this list, the node continues through the output of that name; any other end continues through `out`.

### graph
`FlowGraph` **graph**
- `void set_graph(value: FlowGraph)`
- `FlowGraph get_graph()`

The graph to run. It is a separate resource and keeps its own nodes, variables and start node.

## Example

**GDScript**
```gdscript
var subgraph := FlowSubgraphNode.new()
subgraph.graph = preload("res://graphs/shop.tres")
subgraph.exit_names = PackedStringArray(["bought", "left"])
graph.add_node(subgraph)
```

**C#**
```csharp
var subgraph = new FlowSubgraphNode { Graph = GD.Load<FlowGraph>("res://graphs/shop.tres"), ExitNames = ["bought", "left"] };
graph.AddNode(subgraph);
```

**C++ (GDExtension)**
```cpp
Ref<FlowSubgraphNode> subgraph;
subgraph.instantiate();
subgraph->set_graph(ResourceLoader::get_singleton()->load("res://graphs/shop.tres"));
subgraph->set_exit_names(PackedStringArray({ "bought", "left" }));
graph->add_node(subgraph);
```

## Guides

- [Guide: Flow Graphs](Flow-Graphs)
- [Guide: Flow Graph Playback](Flow-Graph-Playback)
- [Flow graph debugger](Flow-Graph-Debugger)
