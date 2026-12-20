# FlowBlackboard

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#255](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/255)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

The variable values of a running graph.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Signals](#signals)<br>
&emsp;4.1\. [variable_changed(name: `StringName`, value: `Variant`)](#variable_changedname-stringname-value-variant)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [variables](#variables)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [get_variable](#get_variable)<br>
&emsp;6.2\. [get_variable_names](#get_variable_names)<br>
&emsp;6.3\. [has_variable](#has_variable)<br>
&emsp;6.4\. [remove_variable](#remove_variable)<br>
&emsp;6.5\. [set_variable](#set_variable)<br>
7\. [Example](#example)<br>
8\. [Guides](#guides)
<!-- /toc -->

## Description


A `FlowBlackboard` stores the current values of the variables of a [FlowGraph](Class-FlowGraph) under their names. A playback of a graph owns one blackboard, or several playbacks share one to exchange state, for example quest or dialogue state. The declarations (name, type, default) are [FlowVariable](Class-FlowVariable)s in [`FlowGraph.variables`](Class-FlowGraph#variables); the blackboard does not check names or types against them.

`variable_changed` is emitted for every change, which lets a user interface follow the state. The blackboard is a [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html), so it can be saved and loaded like one.

**C++ (GDExtension)**
```cpp
Ref<FlowBlackboard> blackboard;
blackboard.instantiate();
blackboard->set_variable("gold", 50);
UtilityFunctions::print(blackboard->get_variable("gold", 0)); // 50
UtilityFunctions::print(blackboard->get_variable("silver", 0)); // 0
```

## Properties


| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `Dictionary` | [variables](#variables) | `{}` |

## Methods


| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `Variant` | [get_variable](#get_variable)(name: `StringName`, default: `Variant` = `null`) const |
| 0.1.0 | `StringName[]` | [get_variable_names](#get_variable_names)() const |
| 0.1.0 | `bool` | [has_variable](#has_variable)(name: `StringName`) const |
| 0.1.0 | `void` | [remove_variable](#remove_variable)(name: `StringName`) |
| 0.1.0 | `void` | [set_variable](#set_variable)(name: `StringName`, value: `Variant`) |

## Signals


### variable_changed(name: `StringName`, value: `Variant`)

Emitted when `set_variable()` sets a value, and when `remove_variable()` removes one (then `value` is `null`).

## Property Descriptions


### variables
`Dictionary` **variables** = `{}`
- `void set_variables(value: Dictionary)`
- `Dictionary get_variables()`

All values, keyed by variable name. Assigning a dictionary replaces all values and does not emit `variable_changed`. Prefer `set_variable()` to change single values.

## Method Descriptions


### get_variable
`Variant` **get_variable**(name: `StringName`, default: `Variant` = `null`) const

Returns the value of the variable `name`, or `default` if there is no such variable.

### get_variable_names
`StringName[]` **get_variable_names**() const

Returns the names of all variables that currently have a value.

### has_variable
`bool` **has_variable**(name: `StringName`) const

Returns `true` if the variable `name` has a value.

### remove_variable
`void` **remove_variable**(name: `StringName`)

Removes the variable `name`. Does nothing if it has no value. Emits `variable_changed` with a `null` value if the variable existed.

### set_variable
`void` **set_variable**(name: `StringName`, value: `Variant`)

Sets the value of the variable `name` and emits `variable_changed`. An empty `name` is an error and changes nothing.

## Example

**GDScript**
```gdscript
var blackboard := FlowBlackboard.new()
blackboard.variable_changed.connect(func(name, value): print(name, " = ", value))
blackboard.set_variable("gold", 50)
print(blackboard.get_variable("gold", 0)) # 50
print(blackboard.get_variable("silver", 0)) # 0
```

**C#**
```csharp
var blackboard = new FlowBlackboard();
blackboard.VariableChanged += (name, value) => GD.Print(name, " = ", value);
blackboard.SetVariable("gold", 50);
GD.Print(blackboard.GetVariable("gold", 0)); // 50
GD.Print(blackboard.GetVariable("silver", 0)); // 0
```

## Guides

- [Flow graph playback](Flow-Graph-Playback)
- [Guide: Flow Graphs](Flow-Graphs)
