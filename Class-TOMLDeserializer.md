# TOMLDeserializer

> [!IMPORTANT]
> **CREATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **LAST UPDATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#810](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/810)

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Reads TOML text or files as objects and values.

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
4\. [Guides](#guides)
<!-- /toc -->

## Description

[TOMLDeserializer](Class-TOMLDeserializer) reads TOML text. It is static; the caller names the type (a class, a script, a typed array such as `Array[Item]`). Without a type (`null`) every value is text, or typed by `TOMLOptions.layout`; a layout file `<name>_data_layout.toml` next to the file is used before it. A file that is one record (the top table, or the table of `TOMLOptions.name`) gives a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html), else an [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) of records.
Values keep their TOML type: `3` is an [int], `["melee", "metal"]` an array. Dates and times are text. Names of 0.3.2 files (`$type`) are unknown names.


**GDScript**
```gdscript
var items = TOMLDeserializer.deserialize_from_file("user://items.toml", Array[Item])
```

**C#**
```csharp
var items = TomlDeserializer.DeserializeFromFile("user://items.toml", typeof(Item[]));
```

See [TOML](TOML).


## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.3 | `Variant` | [deserialize](#deserialize)(text: String, type: Variant, options: TOMLOptions = null) static |
| 0.3.3 | `Variant` | [deserialize_from_file](#deserialize_from_file)(path: String, type: Variant, options: TOMLOptions = null) static |
| 0.3.3 | `int` | [deserialize_from_file_into](#deserialize_from_file_into)(path: String, target: Variant, options: TOMLOptions = null) static |
| 0.3.3 | `int` | [deserialize_into](#deserialize_into)(text: String, target: Variant, options: TOMLOptions = null) static |
| 0.3.3 | `LoadRequest` | [request_deserialize_from_file_into](#request_deserialize_from_file_into)(path: String, target: Variant, options: TOMLOptions = null) static |
| 0.3.3 | `DataResult` | [try_deserialize](#try_deserialize)(text: String, type: Variant, options: TOMLOptions = null) static |
| 0.3.3 | `DataResult` | [try_deserialize_from_file_into](#try_deserialize_from_file_into)(path: String, target: Variant, options: TOMLOptions = null) static |
| 0.3.3 | `DataResult` | [try_deserialize_into](#try_deserialize_into)(text: String, target: Variant, options: TOMLOptions = null) static |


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
Reads the file on a worker thread and fills `target` on the main thread, or on the worker with `TOMLOptions.build_on_worker`. `LoadRequest.get_result` of the request returns the [DataResult](Class-DataResult).

### try_deserialize
Like [deserialize](#deserialize); the result holds the value, or the error with its line, and the warnings.

### try_deserialize_from_file_into
Like [deserialize_from_file_into](#deserialize_from_file_into), with the details in the result.

### try_deserialize_into
Like [deserialize_into](#deserialize_into), with the details in the result.


## Guides

- [Data tables](Data-Tables)

