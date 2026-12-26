# XMLDeserializer

> [!IMPORTANT]
> **CREATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **LAST UPDATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#810](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/810)

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Reads XML text or files as objects and values.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Method Descriptions](#method-descriptions)<br>
&emsp;3.1\. [deserialize](#deserialize)<br>
&emsp;3.2\. [deserialize_from_file](#deserialize_from_file)<br>
&emsp;3.3\. [deserialize_from_file_into](#deserialize_from_file_into)<br>
&emsp;3.4\. [deserialize_into](#deserialize_into)<br>
&emsp;3.5\. [request_deserialize_from_file_into](#request_deserialize_from_file_into)<br>
&emsp;3.6\. [try_deserialize](#try_deserialize)<br>
&emsp;3.7\. [try_deserialize_from_file_into](#try_deserialize_from_file_into)<br>
&emsp;3.8\. [try_deserialize_into](#try_deserialize_into)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)<br>
6\. [Planned Changes](#planned-changes)<br>
&emsp;6.1\. [Version 0.4.0](#version-040)
<!-- /toc -->

## Description

[XMLDeserializer](Class-XMLDeserializer) reads XML text. It is static; the caller names the type (a class, a script, a typed array such as `Array[Item]`). Without a type (`null`) every value is text, or typed by [XMLOptions](Class-XMLOptions) `layout`; a layout file `<name>_data_layout.xml` next to the file is used before it. The top element is the object for a class or script; for an array or dictionary type the child elements are the records, whatever their names. A `Dictionary` type reads the attribute `key` of each entry as its key. Without a type, a top element with an attribute is one record, else every child element is one.

Values come from text: `3` reads as an `int` into an `int` variable, `melee,metal` as a list into an array variable. Text and CDATA of foreign files are read as the value `text`; namespace prefixes stay in the name. A `DOCTYPE` is skipped with a warning and never expanded. Names of 0.3.2 files (`$type`) are unknown names. See [XML](XML).

## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.3 | `Variant` | [deserialize](#deserialize)(text: String, type: Variant, options: XMLOptions = null) static |
| 0.3.3 | `Variant` | [deserialize_from_file](#deserialize_from_file)(path: String, type: Variant, options: XMLOptions = null) static |
| 0.3.3 | `Error` | [deserialize_from_file_into](#deserialize_from_file_into)(path: String, target: Variant, options: XMLOptions = null) static |
| 0.3.3 | `Error` | [deserialize_into](#deserialize_into)(text: String, target: Variant, options: XMLOptions = null) static |
| 0.3.3 | `LoadRequest` | [request_deserialize_from_file_into](#request_deserialize_from_file_into)(path: String, target: Variant, options: XMLOptions = null) static |
| 0.3.3 | `DataResult` | [try_deserialize](#try_deserialize)(text: String, type: Variant, options: XMLOptions = null) static |
| 0.3.3 | `DataResult` | [try_deserialize_from_file_into](#try_deserialize_from_file_into)(path: String, target: Variant, options: XMLOptions = null) static |
| 0.3.3 | `DataResult` | [try_deserialize_into](#try_deserialize_into)(text: String, target: Variant, options: XMLOptions = null) static |

## Method Descriptions

### deserialize
Reads `text` as `type`. Prints the error and returns `null` on failure.

### deserialize_from_file
Like [deserialize](#deserialize) for a file.

### deserialize_from_file_into
Fills `target` (an object, a typed array or a dictionary) from a file.

### deserialize_into
Fills `target` from `text`.

### request_deserialize_from_file_into
Reads the file on a worker thread and fills `target` on the main thread, or on the worker with `build_on_worker`. `LoadRequest.get_result` of the request returns the `DataResult`.

### try_deserialize
Like [deserialize](#deserialize); the result holds the value, or the error with its line, and the warnings.

### try_deserialize_from_file_into
Like [deserialize_from_file_into](#deserialize_from_file_into), with the details in the result.

### try_deserialize_into
Like [deserialize_into](#deserialize_into), with the details in the result.

## Example

**GDScript**
```gdscript
var items = XMLDeserializer.deserialize_from_file("user://items.xml", Array[Item])
```

**C#**
```csharp
var items = XmlDeserializer.DeserializeFromFile("user://items.xml", typeof(Item[]));
```

## Guides

- [Data tables](Data-Tables)

## Planned Changes

### Version 0.4.0

Features: [#919](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/919) (Frozen). When a feature is released, its rows and texts move into the sections above.

#### Feature #919

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#919](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/919)

- **List types:** for an array or dictionary type, a top element with attributes and no child element is no list and gives `ERR_INVALID_DATA`; the target stays as it was.
