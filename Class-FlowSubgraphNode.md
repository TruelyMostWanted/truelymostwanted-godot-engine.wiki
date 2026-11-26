# FlowSubgraphNode

**Inherits:** [FlowNode](Class-FlowNode) < [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Runs another [FlowGraph](Class-FlowGraph) from its start node and continues when it ends.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [exit_names](#exit_names)<br>
&emsp;4.2\. [graph](#graph)
<!-- /toc -->

## Description

The subgraph node reuses a graph inside another graph. It has the flow input `in`, the flow output `out` and one flow output per name in `exit_names`. When the execution reaches it, the [FlowGraphPlayback](Class-FlowGraphPlayback) pushes the graph in `graph` and runs it from its start node, with the same blackboard (variables the inner graph declares are added). When the inner graph ends at a [FlowEndNode](Class-FlowEndNode), the playback returns to this node and continues at `out`. Add names to `exit_names` to get more flow outputs: if the [`end_name`](Class-FlowEndNode#end_name) of the inner end node is one of them, the execution continues at the output of that name instead. A missing graph is a configuration warning; at runtime a missing graph (or one without a start node) fails the run with `ERR_INVALID_DATA`.

**GDScript**
```gdscript
var subgraph := FlowSubgraphNode.new()
subgraph.graph = preload("res://graphs/shop.tres")
subgraph.exit_names = PackedStringArray(["bought", "left"])
graph.add_node(subgraph)
```

**C#**
```csharp
var subgraph = new FlowSubgraphNode
{
    Graph = GD.Load<FlowGraph>("res://graphs/shop.tres"),
    ExitNames = ["bought", "left"],
};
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

## Tutorials

- [Guide: Flow Graphs](Flow-Graphs)
- [Guide: Flow Graph Playback](Flow-Graph-Playback)

## Properties

| Type | Name | Default |
|---|---|---|
| `PackedStringArray` | [exit_names](#exit_names) | `[]` |
| `FlowGraph` | [graph](#graph) | `null` |

## Property Descriptions

### exit_names

`PackedStringArray` **exit_names** = `[]`
- `void set_exit_names(value: PackedStringArray)`
- `PackedStringArray get_exit_names()`

Names of extra flow outputs, one per name, next to `out`. When the inner graph ends at a [FlowEndNode](Class-FlowEndNode) whose `end_name` equals one of the names, the execution continues through that output; any other end continues through `out`. Changing the names changes the ports of the node; connections to removed outputs are reported by [`FlowGraph.validate()`](Class-FlowGraph#validate).

### graph

`FlowGraph` **graph** = `null`
- `void set_graph(value: FlowGraph)`
- `FlowGraph get_graph()`

The graph to run. It is a separate resource and keeps its own nodes, variables and start node.
