# PropertySelection

> [!IMPORTANT]
> **VERSION:** [0.3.3](Whats-New-0.3.3)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#810](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/810) [!882](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/882)

**Inherits:** Resource < RefCounted < Object

Chooses the variables and node classes a mapping call takes.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Property descriptions](#property-descriptions)<br>
&emsp;4.1\. [classes](#classes)<br>
&emsp;4.2\. [properties](#properties-1)<br>
5\. [Method descriptions](#method-descriptions)<br>
&emsp;5.1\. [is_empty](#is_empty)
<!-- /toc -->

## Description

An empty selection takes all stored variables. `properties` lists variable names as declared; any of the four name cases matches, and `reward.gold` selects a variable inside a nested object. `classes` lists node classes (a script `class_name` is allowed); [[Class-DataMapper]] ignores it, node records use it.

Guide: [[Property-Filter]]

**GDScript**
```gdscript
var selection := PropertySelection.new()
selection.properties = PackedStringArray(["power", "reward.gold"])
var options := DataMapperOptions.new()
options.selection = selection
```

**C#**
```csharp
var selection = new PropertySelection();
selection.Properties = ["power", "reward.gold"];
var options = new DataMapperOptions { Selection = selection };
```

**C++ (GDExtension)** (not compiled yet; the calls are the bound ones)
```cpp
Ref<PropertySelection> selection;
selection.instantiate();
selection->set_properties(PackedStringArray({ "power", "reward.gold" }));
Ref<DataMapperOptions> options;
options.instantiate();
options->set_selection(selection);
```

## Properties

| Type | Name | Default |
|---|---|---|
| PackedStringArray | classes | `PackedStringArray()` |
| PackedStringArray | properties | `PackedStringArray()` |

## Methods

| Return | Method |
|---|---|
| bool | is_empty() |

## Property descriptions

### classes

The node classes that are taken. Ignored by [[Class-DataMapper]].

### properties

The variable names that are taken.

## Method descriptions

### is_empty

`is_empty()`

Returns `true` if both lists are empty.

