# DataLayoutColumn

> [!IMPORTANT]
> **CREATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **LAST UPDATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#810](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/810)

**Inherits:** Resource < RefCounted < Object

One column of a [[Class-DataLayout]].

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Enumerations](#enumerations)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [enum_names](#enum_names)<br>
&emsp;5.2\. [kind](#kind)<br>
&emsp;5.3\. [name](#name)<br>
&emsp;5.4\. [object_class](#object_class)<br>
&emsp;5.5\. [value_type](#value_type)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [get_property_info](#get_property_info)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Description

A name, a type and an optional kind. A pair of type and kind that is not valid acts as `KIND_NONE` with a warning.

Guide: [[Data-Layout]]

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.3.3 | PackedStringArray | enum_names | `PackedStringArray()` |
| 0.3.3 | int | kind | `0` |
| 0.3.3 | StringName | name | `&""` |
| 0.3.3 | StringName | object_class | `&""` |
| 0.3.3 | int | value_type | `0` |

## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.3 | Dictionary | get_property_info() |

## Enumerations

- `ColumnKind.KIND_NONE` = 0: No kind: the type says it all.
- `ColumnKind.KIND_ENUM` = 1: An `int` that is an enum; see `enum_names`.
- `ColumnKind.KIND_FLAGS` = 2: An `int` that holds flags; see `enum_names`.
- `ColumnKind.KIND_RESOURCE_PATH` = 3: A path to a resource: `TYPE_OBJECT` with a class, or `TYPE_STRING` for a file.
- `ColumnKind.KIND_NODE_PATH` = 4: A node held as a path: `TYPE_OBJECT` with a node class.

## Property Descriptions

### enum_names

The names of an enum or flags column, as `weapon` or `weapon:5`.

### kind

The kind of the column.

### name

The name, in snake_case. Matched in any of the four cases.

### object_class

The engine class or `class_name` of an object, node path or inner table column.

### value_type

The value type. `TYPE_NIL` means no type: the value stays as read. `TYPE_MAX` is refused.

## Method Descriptions

### get_property_info

`get_property_info()`

Returns the column as a property description (name, type, hint, hint_string, class_name) that the stock editors take.

## Guides

- [Data tables](Data-Tables)
