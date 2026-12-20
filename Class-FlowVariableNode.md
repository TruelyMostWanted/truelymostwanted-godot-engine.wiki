# FlowVariableNode

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#255](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/255)

**Inherits:** [FlowNode](Class-FlowNode) < [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Base class of the nodes that access a variable of a [FlowGraph](Class-FlowGraph).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [variable_name](#variable_name)
<!-- /toc -->

## Description

`FlowVariableNode` holds the name of a variable. It is the base class of [FlowGetVariableNode](Class-FlowGetVariableNode) and [FlowSetVariableNode](Class-FlowSetVariableNode) and can't be instantiated itself. The name must be declared in [`FlowGraph.variables`](Class-FlowGraph#variables); otherwise [`FlowGraph.validate()`](Class-FlowGraph#validate) reports `FlowGraphValidation.ISSUE_KIND_UNDECLARED_VARIABLE`. An empty name is a configuration warning of the node.

## Tutorials

- [Guide: Flow Graphs](Flow-Graphs)

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `StringName` | [variable_name](#variable_name) | `&""` |

## Property Descriptions

### variable_name
`StringName` **variable_name** = `&""`
- `void set_variable_name(value: StringName)`
- `StringName get_variable_name()`

The name of the variable, as declared by a [FlowVariable](Class-FlowVariable) in [`FlowGraph.variables`](Class-FlowGraph#variables).
