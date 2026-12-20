# FlowExpressionNode

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#255](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/255)

**Inherits:** [FlowNode](Class-FlowNode) < [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Evaluates a Godot [Expression](https://docs.godotengine.org/en/stable/classes/class_expression.html) and outputs the result.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Property Descriptions](#property-descriptions)<br>
&emsp;3.1\. [expression](#expression)<br>
&emsp;3.2\. [input_names](#input_names)<br>
&emsp;3.3\. [result_type](#result_type)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description


The expression node computes a value from its inputs. `expression` is a Godot [Expression](https://docs.godotengine.org/en/stable/classes/class_expression.html); every name in `input_names` becomes a data input port of that name (type: any), and can be used as a variable in the expression. The single data output port is `result`, with the type `result_type`. The node has no flow ports, so it is evaluated on demand when another node reads its `result`.

The ports follow `input_names` and `result_type` automatically. If you change them while connections exist, connections to ports that no longer exist are reported by [`FlowGraph.validate()`](Class-FlowGraph#validate) as `FlowGraphValidation.ISSUE_KIND_UNKNOWN_PORT`. An empty or unparsable expression is reported as a configuration warning ([`FlowNode.get_configuration_warnings()`](Class-FlowNode#get_configuration_warnings)).

At runtime the expression is evaluated on demand, each time a node reads `result` through [FlowGraphPlayback](Class-FlowGraphPlayback). An input that is connected reads the connected data output. An unconnected input reads the blackboard variable of the same name if it exists, otherwise `null`, so `gold >= 10` works without a [FlowGetVariableNode](Class-FlowGetVariableNode). The [Expression](https://docs.godotengine.org/en/stable/classes/class_expression.html) is parsed once and cached; it is parsed again after `expression` or `input_names` change. It runs without a base instance, so it sees its inputs and global functions only. A parse error prints an error; a failed execution gives `null`.

**C++ (GDExtension)**
```cpp
Ref<FlowExpressionNode> expression;
expression.instantiate();
expression->set_input_names(PackedStringArray({ "gold", "price" }));
expression->set_expression("gold >= price");
expression->set_result_type(Variant::BOOL);
int expression_id = graph->add_node(expression);
graph->connect_nodes(expression_id, "result", branch_id, "condition");
```

## Properties


| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `String` | [expression](#expression) | `""` |
| 0.1.0 | `PackedStringArray` | [input_names](#input_names) | `PackedStringArray()` |
| 0.1.0 | `Variant.Type` | [result_type](#result_type) | `0` |

## Property Descriptions


### expression
`String` **expression** = `""`
- `void set_expression(value: String)`
- `String get_expression()`

The expression text, in the syntax of [Expression](https://docs.godotengine.org/en/stable/classes/class_expression.html). Shown as a single line in the graph node.

### input_names
`PackedStringArray` **input_names** = `PackedStringArray()`
- `void set_input_names(value: PackedStringArray)`
- `PackedStringArray get_input_names()`

The names of the input variables. One data input port is created per name. Changing the array refreshes the ports of the node.

### result_type
`Variant.Type` **result_type** = `0`
- `void set_result_type(value: Variant.Type)`
- `Variant.Type get_result_type()`

The `Variant.Type` of the data output `result`. `TYPE_NIL` means any type. Connections to typed inputs are only accepted when the types fit, so set it for expressions that feed a typed input such as the `condition` of a [FlowBranchNode](Class-FlowBranchNode).

## Example

**GDScript**
```gdscript
var expression := FlowExpressionNode.new()
expression.input_names = PackedStringArray(["gold", "price"])
expression.expression = "gold >= price"
expression.result_type = TYPE_BOOL
var expression_id := graph.add_node(expression)
graph.connect_nodes(expression_id, "result", branch_id, "condition")
```

**C#**
```csharp
var expression = new FlowExpressionNode
{
    InputNames = ["gold", "price"],
    Expression = "gold >= price",
    ResultType = Variant.Type.Bool,
};
int expressionId = graph.AddNode(expression);
graph.ConnectNodes(expressionId, "result", branchId, "condition");
```

## Guides

- [Dialogue graphs](Dialogue-Graphs)
- [Flow graph playback](Flow-Graph-Playback)
- [Guide: Flow Graphs](Flow-Graphs)
