# BinaryRecordDeserializer

> [!IMPORTANT]
> **CREATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **LAST UPDATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#810](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/810)

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Reads binary layout bytes and files into objects and values.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Method Descriptions](#method-descriptions)<br>
&emsp;3.1\. [deserialize](#deserialize)<br>
&emsp;3.2\. [deserialize_from_file](#deserialize_from_file)<br>
&emsp;3.3\. [deserialize_from_file_into](#deserialize_from_file_into)<br>
&emsp;3.4\. [deserialize_into](#deserialize_into)<br>
&emsp;3.5\. [deserialize_tables_into](#deserialize_tables_into)<br>
&emsp;3.6\. [request_deserialize_from_file_into](#request_deserialize_from_file_into)<br>
&emsp;3.7\. [try_deserialize](#try_deserialize)<br>
&emsp;3.8\. [try_deserialize_from_file](#try_deserialize_from_file)<br>
&emsp;3.9\. [try_deserialize_from_file_into](#try_deserialize_from_file_into)<br>
&emsp;3.10\. [try_deserialize_into](#try_deserialize_into)<br>
&emsp;3.11\. [try_deserialize_tables_into](#try_deserialize_tables_into)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description

[BinaryRecordDeserializer](Class-BinaryRecordDeserializer) reads the records of a binary file with a [BinaryLayout](Class-BinaryLayout) and builds objects from them. It is static; the layout is an argument, and the type comes from the call, never from the file. The type is a script class, the name of a class, a typed `Array` or `Dictionary`, or `null` for the flat records as [BinaryRecordReader](Class-BinaryRecordReader) gives them. The `_into` calls fill a typed target you already have. A variable that the layout has no field for keeps its default; a field that no variable takes is skipped. For a `Dictionary` the field of `BinaryRecordOptions.key` (else a field `key`) is the key.

A layout with `BinaryLayout.inner_layouts` needs several tables. `deserialize` and `deserialize_into` refuse it with `ERR_INVALID_PARAMETER` and fill nothing; `deserialize_from_file` reads `items.effects.bin` next to `items.bin`, and `deserialize_tables_into` takes the tables as a `Dictionary` of name to `PackedByteArray`: the shortest name is the main table, the others start with its name and a dot, and the rest is the key of `BinaryLayout.inner_layouts`. A missing inner table fails with `ERR_FILE_NOT_FOUND`. The line of an error is the number of the record (1-based) and the column is the offset of the field plus one.

The `try_` calls return a `DataResult` and print nothing. The `request_` call reads on a worker thread (in slices of the main thread on the Web); objects are built on the main thread unless `BinaryRecordOptions.build_on_worker` is set and the target is an `Array` or `Dictionary`. The request keeps its own copy of the layout.

## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.3 | `Variant` | [deserialize](#deserialize)(bytes: PackedByteArray, type: Variant, layout: BinaryLayout, options: BinaryRecordOptions = null) static |
| 0.3.3 | `Variant` | [deserialize_from_file](#deserialize_from_file)(path: String, type: Variant, layout: BinaryLayout, options: BinaryRecordOptions = null) static |
| 0.3.3 | `int` | [deserialize_from_file_into](#deserialize_from_file_into)(path: String, target: Variant, layout: BinaryLayout, options: BinaryRecordOptions = null) static |
| 0.3.3 | `int` | [deserialize_into](#deserialize_into)(bytes: PackedByteArray, target: Variant, layout: BinaryLayout, options: BinaryRecordOptions = null) static |
| 0.3.3 | `int` | [deserialize_tables_into](#deserialize_tables_into)(tables: Dictionary, target: Variant, layout: BinaryLayout, options: BinaryRecordOptions = null) static |
| 0.3.3 | `LoadRequest` | [request_deserialize_from_file_into](#request_deserialize_from_file_into)(path: String, target: Variant, layout: BinaryLayout, options: BinaryRecordOptions = null) static |
| 0.3.3 | `DataResult` | [try_deserialize](#try_deserialize)(bytes: PackedByteArray, type: Variant, layout: BinaryLayout, options: BinaryRecordOptions = null) static |
| 0.3.3 | `DataResult` | [try_deserialize_from_file](#try_deserialize_from_file)(path: String, type: Variant, layout: BinaryLayout, options: BinaryRecordOptions = null) static |
| 0.3.3 | `DataResult` | [try_deserialize_from_file_into](#try_deserialize_from_file_into)(path: String, target: Variant, layout: BinaryLayout, options: BinaryRecordOptions = null) static |
| 0.3.3 | `DataResult` | [try_deserialize_into](#try_deserialize_into)(bytes: PackedByteArray, target: Variant, layout: BinaryLayout, options: BinaryRecordOptions = null) static |
| 0.3.3 | `DataResult` | [try_deserialize_tables_into](#try_deserialize_tables_into)(tables: Dictionary, target: Variant, layout: BinaryLayout, options: BinaryRecordOptions = null) static |

## Method Descriptions

### deserialize
Reads `bytes` into a new value of `type`. Prints the error and returns `null` on failure.

### deserialize_from_file
Reads the file at `path` into a new value of `type`, with the inner files of the layout next to it. Prints the error and returns `null` on failure.

### deserialize_from_file_into
Reads the file at `path` into `target`. Returns `OK` or the error, and prints it.

### deserialize_into
Reads `bytes` into `target`. Returns `OK` or the error, and prints it.

### deserialize_tables_into
Reads the tables (`data`, `data.effects`, as from `BinaryRecordSerializer.serialize_tables`) into `target`. Returns `OK` or the error, and prints it.

### request_deserialize_from_file_into
Reads the file into `target` in a request. `LoadRequest.get_result` returns the `DataResult` when it is finished.

### try_deserialize
Like `deserialize`, and returns a `DataResult` with the value, the error with its record and field, and the warnings. Prints nothing.

### try_deserialize_from_file
Like `deserialize_from_file`, and returns a `DataResult`. Prints nothing.

### try_deserialize_from_file_into
Like `deserialize_from_file_into`, and returns a `DataResult`. Prints nothing.

### try_deserialize_into
Like `deserialize_into`, and returns a `DataResult`. Prints nothing.

### try_deserialize_tables_into
Like `deserialize_tables_into`, and returns a `DataResult`. Prints nothing.

## Example

**GDScript**
```gdscript
var layout = BinaryLayout.create_from_class(Statistic)
var statistics: Array[Statistic] = []
BinaryRecordDeserializer.deserialize_from_file_into("user://statistics.bin", statistics, layout)
```

**C#**
```csharp
var layout = BinaryLayout.CreateFromClass("Statistic");
var statistics = new Godot.Collections.Array<Statistic>();
BinaryRecordDeserializer.DeserializeFromFileInto("user://statistics.bin", Variant.From(statistics), layout);
```

## Guides

- [Binary table format](Binary-Table-Format)
