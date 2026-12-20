# FlowPort

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#255](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/255)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A named input or output of a [FlowNode](Class-FlowNode).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Enumerations](#enumerations)<br>
&emsp;4.1\. [enum PortKind](#enum-portkind)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [class_hint](#class_hint)<br>
&emsp;5.2\. [default_value](#default_value)<br>
&emsp;5.3\. [kind](#kind)<br>
&emsp;5.4\. [label](#label)<br>
&emsp;5.5\. [name](#name)<br>
&emsp;5.6\. [type](#type)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [create_data](#create_data)<br>
&emsp;6.2\. [create_flow](#create_flow)<br>
7\. [Example](#example)<br>
8\. [Guides](#guides)
<!-- /toc -->

## Description


A `FlowPort` describes one connection point of a [FlowNode](Class-FlowNode). There are two kinds (`PortKind`). A **flow** port (`PORT_KIND_FLOW`) carries the execution from one node to the next. A **data** port (`PORT_KIND_DATA`) carries a value and has a `type` and a `default_value`.

Ports are returned by [`FlowNode.get_input_ports()`](Class-FlowNode#get_input_ports) and [`FlowNode.get_output_ports()`](Class-FlowNode#get_output_ports) and are created in code with `create_flow()` and `create_data()`. Ports are addressed by their `name`, which is unique among the inputs and unique among the outputs of one node. The built-in nodes use the names `in` and `out` for their flow ports.

A data output can be connected to a data input if the types are equal, if either side has the type `TYPE_NIL` (any type), or if an `int` output goes into a `float` input. A flow port can only be connected to a flow port.

**C++ (GDExtension)**
```cpp
Ref<FlowPort> port = FlowPort::create_data("amount", Variant::INT, 1, "Amount");
UtilityFunctions::print(port->get_kind() == FlowPort::PORT_KIND_DATA); // true
```

## Properties


| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `StringName` | [class_hint](#class_hint) | `&""` |
| 0.1.0 | `Variant` | [default_value](#default_value) | `null` |
| 0.1.0 | `PortKind` | [kind](#kind) | `0` |
| 0.1.0 | `String` | [label](#label) | `""` |
| 0.1.0 | `StringName` | [name](#name) | `&""` |
| 0.1.0 | `Variant.Type` | [type](#type) | `0` |

## Methods


| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `FlowPort` | [create_data](#create_data)(name: `StringName`, type: `Variant.Type`, default_value: `Variant` = `null`, label: `String` = `""`) static |
| 0.1.0 | `FlowPort` | [create_flow](#create_flow)(name: `StringName`, label: `String` = `""`) static |

## Enumerations


### enum PortKind

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.1.0 | `PORT_KIND_FLOW` | 0 | The port carries the execution. |
| 0.1.0 | `PORT_KIND_DATA` | 1 | The port carries a value. |
| 0.1.0 | `PORT_KIND_MAX` | 2 | Represents the size of the `PortKind` enum. |

## Property Descriptions


### class_hint
`StringName` **class_hint** = `&""`
- `void set_class_hint(value: StringName)`
- `StringName get_class_hint()`

The class of the values when `type` is `TYPE_OBJECT`, for example [Texture2D](https://docs.godotengine.org/en/stable/classes/class_texture2d.html). Only a hint for editors; connections are not checked against it.

### default_value
`Variant` **default_value** = `null`
- `void set_default_value(value: Variant)`
- `Variant get_default_value()`

The value of a data input that has no connection. Ignored by flow ports.

### kind
`PortKind` **kind** = `0`
- `void set_kind(value: PortKind)`
- `PortKind get_kind()`

Whether the port carries the execution (flow) or a value (data). See `PortKind`.

### label
`String` **label** = `""`
- `void set_label(value: String)`
- `String get_label()`

Text shown in the graph editor instead of `name`. If empty, the name is shown.

### name
`StringName` **name** = `&""`
- `void set_port_name(value: StringName)`
- `StringName get_port_name()`

The name of the port, used in [`FlowGraph.connect_nodes()`](Class-FlowGraph#connect_nodes) and in saved connections. It must be unique among the inputs, and among the outputs, of one node.

### type
`Variant.Type` **type** = `0`
- `void set_port_type(value: Variant.Type)`
- `Variant.Type get_port_type()`

The `Variant.Type` of the values of a data port. `TYPE_NIL` means any type. Ignored by flow ports.

## Method Descriptions


### create_data
`FlowPort` **create_data**(name: `StringName`, type: `Variant.Type`, default_value: `Variant` = `null`, label: `String` = `""`) static

Creates a data port named `name` that carries values of `type`. Use `TYPE_NIL` for a port that accepts any type. `default_value` is the value an unconnected input uses. `label` is shown in the graph editor instead of the name when it is not empty.

### create_flow
`FlowPort` **create_flow**(name: `StringName`, label: `String` = `""`) static

Creates a flow port named `name`. `label` is shown in the graph editor instead of the name when it is not empty.

## Example

**GDScript**
```gdscript
var port := FlowPort.create_data("amount", TYPE_INT, 1, "Amount")
print(port.kind == FlowPort.PORT_KIND_DATA) # true
```

**C#**
```csharp
FlowPort port = FlowPort.CreateData("amount", Variant.Type.Int, 1, "Amount");
GD.Print(port.Kind == FlowPort.PortKind.Data); // True
```

## Guides

- [Guide: Flow Graphs](Flow-Graphs)
