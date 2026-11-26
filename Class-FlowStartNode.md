# FlowStartNode

**Inherits:** [FlowNode](Class-FlowNode) < [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

The entry point of a [FlowGraph](Class-FlowGraph).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)
<!-- /toc -->

## Description

The start node is where the execution of a graph begins. It has no input ports and one flow output port, `out`. [`FlowGraph.add_node()`](Class-FlowGraph#add_node) makes the first [FlowStartNode](Class-FlowStartNode) added to a graph the start node of the graph ([`FlowGraph.start_node_id`](Class-FlowGraph#start_node_id)) if none is set yet. A graph should have exactly one start node that is set as its start.

Its runtime behavior comes with the playback, which is a later feature; until then the node only has its properties and ports.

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

## Tutorials

- [Guide: 255-feature-flow-graph](Flow-Graphs)
