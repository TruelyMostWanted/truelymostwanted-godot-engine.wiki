# INIDeserializer

> [!IMPORTANT]
> **CREATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **LAST UPDATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#810](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/810)

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Reads INI text or files as objects and values.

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
&emsp;3.7\. [try_deserialize_from_file](#try_deserialize_from_file)<br>
&emsp;3.8\. [try_deserialize_from_file_into](#try_deserialize_from_file_into)<br>
&emsp;3.9\. [try_deserialize_into](#try_deserialize_into)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description

[INIDeserializer](Class-INIDeserializer) reads INI text. It is static; the caller names the type (a class, a script, a typed array such as `Array[Item]`). Without a type (`null`) every value is text, or typed by `INIOptions.layout`; a layout file `<name>_data_layout.ini` next to the file is used before it. A file without sections is one record: a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html), else an [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) of records.
Values come from text: `3` reads as an [int] into an [int] variable, `melee,metal` as a list into an array variable. An empty value keeps the default of the variable. Names of 0.3.2 files (`$type`) are unknown names.

See [INI](INI).

## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.3 | `Variant` | [deserialize](#deserialize)(text: String, type: Variant, options: INIOptions = null) static |
| 0.3.3 | `Variant` | [deserialize_from_file](#deserialize_from_file)(path: String, type: Variant, options: INIOptions = null) static |
| 0.3.3 | `int` | [deserialize_from_file_into](#deserialize_from_file_into)(path: String, target: Variant, options: INIOptions = null) static |
| 0.3.3 | `int` | [deserialize_into](#deserialize_into)(text: String, target: Variant, options: INIOptions = null) static |
| 0.3.3 | `LoadRequest` | [request_deserialize_from_file_into](#request_deserialize_from_file_into)(path: String, target: Variant, options: INIOptions = null) static |
| 0.3.3 | `DataResult` | [try_deserialize](#try_deserialize)(text: String, type: Variant, options: INIOptions = null) static |
| 0.3.3 | `DataResult` | [try_deserialize_from_file](#try_deserialize_from_file)(path: String, type: Variant, options: INIOptions = null) static |
| 0.3.3 | `DataResult` | [try_deserialize_from_file_into](#try_deserialize_from_file_into)(path: String, target: Variant, options: INIOptions = null) static |
| 0.3.3 | `DataResult` | [try_deserialize_into](#try_deserialize_into)(text: String, target: Variant, options: INIOptions = null) static |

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
Reads the file on a worker thread and fills `target` on the main thread, or on the worker with `INIOptions.build_on_worker`. `LoadRequest.get_result` of the request returns the [DataResult](Class-DataResult).

### try_deserialize
Like [deserialize](#deserialize); the result holds the value, or the error with its line, and the warnings.

### try_deserialize_from_file
Like [deserialize_from_file](#deserialize_from_file), but returns a [DataResult](Class-DataResult) and prints nothing. Without a `type` (`null`), the values are typed by the layout file `<name>_data_layout` next to the file, so `12` reads as an `int` and not as the text "12".

### try_deserialize_from_file_into
Like [deserialize_from_file_into](#deserialize_from_file_into), with the details in the result.

### try_deserialize_into
Like [deserialize_into](#deserialize_into), with the details in the result.

## Example

**GDScript**
```gdscript
var items = INIDeserializer.deserialize_from_file("user://items.ini", Array[Item])
```

**C#**
```csharp
var items = IniDeserializer.DeserializeFromFile("user://items.ini", typeof(Item[]));
```

## Guides

- [Data tables](Data-Tables)
