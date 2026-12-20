# FlowVariable

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#255](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/255)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

The declaration of a variable of a [FlowGraph](Class-FlowGraph): name, type and default value.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Property Descriptions](#property-descriptions)<br>
&emsp;3.1\. [default_value](#default_value)<br>
&emsp;3.2\. [description](#description-1)<br>
&emsp;3.3\. [name](#name)<br>
&emsp;3.4\. [type](#type)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description

A `FlowVariable` declares a variable that the nodes of a [FlowGraph](Class-FlowGraph) may read and write, for example with [FlowGetVariableNode](Class-FlowGetVariableNode) and [FlowSetVariableNode](Class-FlowSetVariableNode). It only holds the declaration. The values of a running graph live in a [FlowBlackboard](Class-FlowBlackboard), which starts from the default values of these declarations when the playback creates it.

Declare variables in [`FlowGraph.variables`](Class-FlowGraph#variables). [`FlowGraph.validate()`](Class-FlowGraph#validate) reports a variable node whose [`FlowVariableNode.variable_name`](Class-FlowVariableNode#variable_name) is not declared (`FlowGraphValidation.ISSUE_KIND_UNDECLARED_VARIABLE`).

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `Variant` | [default_value](#default_value) | `null` |
| 0.1.0 | `String` | [description](#description) | `""` |
| 0.1.0 | `StringName` | [name](#name) | `&""` |
| 0.1.0 | `Variant.Type` | [type](#type) | `0` |

## Property Descriptions

### default_value
`Variant` **default_value** = `null`
- `void set_default_value(value: Variant)`
- `Variant get_default_value()`

The initial value of the variable.

### description
`String` **description** = `""`
- `void set_description(value: String)`
- `String get_description()`

A free text that tells designers what the variable is for.

### name
`StringName` **name** = `&""`
- `void set_variable_name(value: StringName)`
- `StringName get_variable_name()`

The name of the variable, used by [`FlowVariableNode.variable_name`](Class-FlowVariableNode#variable_name) and as the key in [`FlowBlackboard.variables`](Class-FlowBlackboard#variables).

### type
`Variant.Type` **type** = `0`
- `void set_variable_type(value: Variant.Type)`
- `Variant.Type get_variable_type()`

The `Variant.Type` of the variable. `TYPE_NIL` means any type.

## Example

**GDScript**
```gdscript
var variable := FlowVariable.new()
variable.name = &"gold"
variable.type = TYPE_INT
variable.default_value = 50
graph.variables = [variable]
```

**C#**
```csharp
var variable = new FlowVariable { Name = "gold", Type = Variant.Type.Int, DefaultValue = 50 };
graph.Variables = [variable];
```

**C++ (GDExtension)**
```cpp
Ref<FlowVariable> variable;
variable.instantiate();
variable->set_variable_name("gold");
variable->set_variable_type(Variant::INT);
variable->set_default_value(50);
TypedArray<FlowVariable> variables;
variables.push_back(variable);
graph->set_variables(variables);
```

## Guides

- [Guide: Flow Graphs](Flow-Graphs)
