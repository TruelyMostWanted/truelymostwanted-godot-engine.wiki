# JSONDeserializer

> [!IMPORTANT]
> **CREATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **LAST UPDATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#810](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/810)

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Reads JSON into objects, typed arrays and values.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Method Descriptions](#method-descriptions)<br>
&emsp;3.1\. [deserialize](#deserialize)<br>
&emsp;3.2\. [deserialize_from_file](#deserialize_from_file)<br>
&emsp;3.3\. [deserialize_from_file_into](#deserialize_from_file_into)<br>
&emsp;3.4\. [deserialize_into](#deserialize_into)<br>
&emsp;3.5\. [load_layout](#load_layout)<br>
&emsp;3.6\. [request_deserialize_from_file_into](#request_deserialize_from_file_into)<br>
&emsp;3.7\. [try_deserialize](#try_deserialize)<br>
&emsp;3.8\. [try_deserialize_from_file](#try_deserialize_from_file)<br>
&emsp;3.9\. [try_deserialize_from_file_into](#try_deserialize_from_file_into)<br>
&emsp;3.10\. [try_deserialize_into](#try_deserialize_into)<br>
&emsp;3.11\. [try_load_layout](#try_load_layout)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description

[JSONDeserializer](Class-JSONDeserializer) reads JSON text or a file with [JSONReader](Class-JSONReader) and builds the target with [DataMapper](Class-DataMapper). The file never names its type: the caller passes a class, a script or a typed target. Into a typed [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) of objects a list file streams record by record, so the list never sits in memory twice. Without a type the plain values come back, typed by `JSONOptions.layout` or by the layout file next to the data.

The `try_` forms return a [DataResult](Class-DataResult); an error has line and column (JSON syntax) or the variable path (mapping).




See [JSON](JSON).

## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.3 | `Variant` | [deserialize](#deserialize)(text: String, type: Variant = null, options: JSONOptions = null) static |
| 0.3.3 | `Variant` | [deserialize_from_file](#deserialize_from_file)(path: String, type: Variant = null, options: JSONOptions = null) static |
| 0.3.3 | `int` | [deserialize_from_file_into](#deserialize_from_file_into)(path: String, target: Variant, options: JSONOptions = null) static |
| 0.3.3 | `int` | [deserialize_into](#deserialize_into)(text: String, target: Variant, options: JSONOptions = null) static |
| 0.3.3 | `DataLayout` | [load_layout](#load_layout)(data_path: String, table: String = "") static |
| 0.3.3 | `LoadRequest` | [request_deserialize_from_file_into](#request_deserialize_from_file_into)(path: String, target: Variant, options: JSONOptions = null) static |
| 0.3.3 | `DataResult` | [try_deserialize](#try_deserialize)(text: String, type: Variant = null, options: JSONOptions = null) static |
| 0.3.3 | `DataResult` | [try_deserialize_from_file](#try_deserialize_from_file)(path: String, type: Variant = null, options: JSONOptions = null) static |
| 0.3.3 | `DataResult` | [try_deserialize_from_file_into](#try_deserialize_from_file_into)(path: String, target: Variant, options: JSONOptions = null) static |
| 0.3.3 | `DataResult` | [try_deserialize_into](#try_deserialize_into)(text: String, target: Variant, options: JSONOptions = null) static |
| 0.3.3 | `DataResult` | [try_load_layout](#try_load_layout)(data_path: String, table: String = "") static |

## Method Descriptions

### deserialize
Reads `text`. `type` is a class name or script for the result, or `null` for plain values.

### deserialize_from_file
Like [deserialize](#deserialize) for a file.

### deserialize_from_file_into
Reads a file into `target`: an object, a typed array or a typed dictionary.

### deserialize_into
Reads `text` into `target`.

### load_layout
Loads the layout file of `data_path`. Returns `null` and prints the error if the file is missing or invalid. `type` of a column becomes `DataLayoutColumn.value_type`.

### request_deserialize_from_file_into
Reads a file into `target` in slices of the frame. The options are copied before the request starts.

### try_deserialize
Like [deserialize](#deserialize), returns a [DataResult](Class-DataResult).

### try_deserialize_from_file
Like [deserialize_from_file](#deserialize_from_file), returns a [DataResult](Class-DataResult).

### try_deserialize_from_file_into
Like [deserialize_from_file_into](#deserialize_from_file_into), returns a [DataResult](Class-DataResult).

### try_deserialize_into
Like [deserialize_into](#deserialize_into), returns a [DataResult](Class-DataResult).

### try_load_layout
Like [load_layout](#load_layout); the value of the result is the [DataLayout](Class-DataLayout). A missing file is `ERR_FILE_NOT_FOUND`.

## Example
**GDScript**

```gdscript
var entries: Array[Statistic] = []
JSONDeserializer.deserialize_from_file_into("user://statistics.json", entries)
```

**C#**

```csharp
var entries = new Godot.Collections.Array<Statistic>();
JsonDeserializer.DeserializeFromFileInto("user://statistics.json", entries);
```

## Guides

- [Data tables](Data-Tables)

