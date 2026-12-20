# FlowSetVariableNode

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#255](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/255)

**Inherits:** [FlowVariableNode](Class-FlowVariableNode) < [FlowNode](Class-FlowNode) < [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Writes a value into a variable.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Example](#example)<br>
3\. [Guides](#guides)
<!-- /toc -->

## Description

The set variable node has the flow input `in`, the data input `value` (any type) and the flow output `out`. When the execution reaches it, the value of `value` is stored in the variable [`FlowVariableNode.variable_name`](Class-FlowVariableNode#variable_name) of the blackboard and the execution continues at `out`.

At runtime the node reads `value` when it is entered, writes it to the variable [`FlowVariableNode.variable_name`](Class-FlowVariableNode#variable_name) of the blackboard of the [FlowGraphPlayback](Class-FlowGraphPlayback) (which emits [`FlowGraphPlayback.variable_changed`](Class-FlowGraphPlayback#variable_changedname-stringname-value-variant)) and continues at `out`.

## Example

**GDScript**
```gdscript
var set_gold := FlowSetVariableNode.new()
set_gold.variable_name = &"gold"
var set_id := graph.add_node(set_gold)
graph.connect_nodes(expression_id, "result", set_id, "value")
```

**C#**
```csharp
var setGold = new FlowSetVariableNode { VariableName = "gold" };
int setId = graph.AddNode(setGold);
graph.ConnectNodes(expressionId, "result", setId, "value");
```

**C++ (GDExtension)**
```cpp
Ref<FlowSetVariableNode> set_gold;
set_gold.instantiate();
set_gold->set_variable_name("gold");
int set_id = graph->add_node(set_gold);
graph->connect_nodes(expression_id, "result", set_id, "value");
```

## Guides

- [Guide: Flow Graphs](Flow-Graphs)
- [Dialogue graphs](Dialogue-Graphs)
- [Flow graph playback](Flow-Graph-Playback)
