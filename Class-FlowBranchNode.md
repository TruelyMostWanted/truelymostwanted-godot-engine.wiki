# FlowBranchNode

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#255](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/255)

**Inherits:** [FlowNode](Class-FlowNode) < [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Continues with one of two flow outputs depending on a condition.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Example](#example)<br>
3\. [Guides](#guides)
<!-- /toc -->

## Description


The branch node has the flow input `in`, the data input `condition` (a `bool`, default `false`) and two flow outputs, `true` and `false`. The execution continues at the output that matches the value of `condition`. Connect the condition from a data output such as the `value` of a [FlowGetVariableNode](Class-FlowGetVariableNode) or the `result` of a [FlowExpressionNode](Class-FlowExpressionNode).

At runtime the node reads `condition` when it is entered and continues at `true` if the value is true, else at `false`. An unconnected `condition` reads its default value, `false`. See [FlowGraphPlayback](Class-FlowGraphPlayback).

**C++ (GDExtension)**
```cpp
Ref<FlowBranchNode> branch;
branch.instantiate();
int branch_id = graph->add_node(branch);
graph->connect_nodes(start_id, "out", branch_id, "in");
graph->connect_nodes(has_key_id, "value", branch_id, "condition");
graph->connect_nodes(branch_id, "true", open_id, "in");
graph->connect_nodes(branch_id, "false", locked_id, "in");
```

## Example

**GDScript**
```gdscript
var branch_id := graph.add_node(FlowBranchNode.new())
graph.connect_nodes(start_id, "out", branch_id, "in")
graph.connect_nodes(has_key_id, "value", branch_id, "condition")
graph.connect_nodes(branch_id, "true", open_id, "in")
graph.connect_nodes(branch_id, "false", locked_id, "in")
```

**C#**
```csharp
int branchId = graph.AddNode(new FlowBranchNode());
graph.ConnectNodes(startId, "out", branchId, "in");
graph.ConnectNodes(hasKeyId, "value", branchId, "condition");
graph.ConnectNodes(branchId, "true", openId, "in");
graph.ConnectNodes(branchId, "false", lockedId, "in");
```

## Guides

- [Dialogue graphs](Dialogue-Graphs)
- [Flow graph formats](Flow-Graph-Formats)
- [Guide: Flow Graphs](Flow-Graphs)
