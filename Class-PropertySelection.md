# PropertySelection

> [!IMPORTANT]
> **CREATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **LAST UPDATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#810](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/810)

**Inherits:** Resource < RefCounted < Object

Chooses the variables and node classes a mapping call takes.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [classes](#classes)<br>
&emsp;4.2\. [properties](#properties-1)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [is_empty](#is_empty)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Description


An empty selection takes all stored variables. `properties` lists variable names as declared; any of the four name cases matches, and `reward.gold` selects a variable inside a nested object. `classes` lists node classes (a script `class_name` is allowed); [[Class-DataMapper]] ignores it, node records use it.

Guide: [[Property-Filter]]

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


| Version | Type | Name | Default |
|---|---|---|---|
| 0.3.3 | PackedStringArray | classes | `PackedStringArray()` |
| 0.3.3 | PackedStringArray | properties | `PackedStringArray()` |

## Methods


| Version | Return | Method |
|---|---|---|
| 0.3.3 | bool | is_empty() |

## Property Descriptions


### classes

The node classes that are taken. Ignored by [[Class-DataMapper]].

### properties

The variable names that are taken.

## Method Descriptions


### is_empty

`is_empty()`

Returns `true` if both lists are empty.

## Example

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

## Guides

- No guide yet.
