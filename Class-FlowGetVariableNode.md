# FlowGetVariableNode

**Inherits:** [FlowVariableNode](Class-FlowVariableNode) < [FlowNode](Class-FlowNode) < [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Outputs the value of a variable.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)
<!-- /toc -->

## Description

The get variable node has no flow ports and one data output, `value` (any type). It reads the variable [`FlowVariableNode.variable_name`](Class-FlowVariableNode#variable_name) from the blackboard when another node reads its `value`.

Its runtime behavior comes with the playback, which is a later feature; until then the node only has its properties and ports.

**GDScript**
```gdscript
var get_gold := FlowGetVariableNode.new()
get_gold.variable_name = &"gold"
var get_id := graph.add_node(get_gold)
```

**C#**
```csharp
var getGold = new FlowGetVariableNode { VariableName = "gold" };
int getId = graph.AddNode(getGold);
```

**C++ (GDExtension)**
```cpp
Ref<FlowGetVariableNode> get_gold;
get_gold.instantiate();
get_gold->set_variable_name("gold");
int get_id = graph->add_node(get_gold);
```

## Tutorials

- [Guide: 255-feature-flow-graph](Flow-Graphs)
