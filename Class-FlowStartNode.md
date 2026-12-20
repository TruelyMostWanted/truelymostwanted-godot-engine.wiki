# FlowStartNode

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#255](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/255)

**Inherits:** [FlowNode](Class-FlowNode) < [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

The entry point of a [FlowGraph](Class-FlowGraph).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Example](#example)<br>
3\. [Guides](#guides)
<!-- /toc -->

## Description

The start node is where the execution of a graph begins. It has no input ports and one flow output port, `out`. [`FlowGraph.add_node()`](Class-FlowGraph#add_node) makes the first `FlowStartNode` added to a graph the start node of the graph ([`FlowGraph.start_node_id`](Class-FlowGraph#start_node_id)) if none is set yet. A graph should have exactly one start node that is set as its start.

At runtime the node does nothing and continues at `out`. [`FlowGraphPlayback.start()`](Class-FlowGraphPlayback#start) and [`FlowGraphPlayer.play()`](Class-FlowGraphPlayer#play) begin at [`FlowGraph.start_node_id`](Class-FlowGraph#start_node_id) unless another node id is given.

## Example

**GDScript**
```gdscript
var start_id := graph.add_node(FlowStartNode.new())
```

**C#**
```csharp
int startId = graph.AddNode(new FlowStartNode());
```

**C++ (GDExtension)**
```cpp
Ref<FlowStartNode> start_node;
start_node.instantiate();
int start_id = graph->add_node(start_node);
```

## Guides

- [Guide: Flow Graphs](Flow-Graphs)
- [Dialogue graphs](Dialogue-Graphs)
- [Flow graph formats](Flow-Graph-Formats)
