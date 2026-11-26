# FlowSubgraphNode

**Inherits:** [FlowNode](Class-FlowNode) < [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Runs another [FlowGraph](Class-FlowGraph) from its start node and continues when it ends.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [graph](#graph)
<!-- /toc -->

## Description

The subgraph node reuses a graph inside another graph. It has the flow input `in` and the flow output `out`. When the execution reaches it, the graph in `graph` runs from its start node; when that graph reaches a [FlowEndNode](Class-FlowEndNode), the execution continues at `out`. How the ends of the inner graph map to the outputs of the node is part of the playback. A missing graph is a configuration warning.

Its runtime behavior comes with the playback, which is a later feature; until then the node only has its properties and ports.

**GDScript**
```gdscript
var subgraph := FlowSubgraphNode.new()
subgraph.graph = preload("res://graphs/shop.tres")
graph.add_node(subgraph)
```

**C#**
```csharp
var subgraph = new FlowSubgraphNode { Graph = GD.Load<FlowGraph>("res://graphs/shop.tres") };
graph.AddNode(subgraph);
```

**C++ (GDExtension)**
```cpp
Ref<FlowSubgraphNode> subgraph;
subgraph.instantiate();
subgraph->set_graph(ResourceLoader::get_singleton()->load("res://graphs/shop.tres"));
graph->add_node(subgraph);
```

## Tutorials

- [Guide: 255-feature-flow-graph](Flow-Graphs)

## Properties

| Type | Name | Default |
|---|---|---|
| `FlowGraph` | [graph](#graph) | `null` |

## Property Descriptions

### graph

`FlowGraph` **graph** = `null`
- `void set_graph(value: FlowGraph)`
- `FlowGraph get_graph()`

The graph to run. It is a separate resource and keeps its own nodes, variables and start node.
