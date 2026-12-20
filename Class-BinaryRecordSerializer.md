# BinaryRecordSerializer

> [!IMPORTANT]
> **CREATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **LAST UPDATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#810](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/810)

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Writes objects and values as binary layout bytes or files.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Method Descriptions](#method-descriptions)<br>
&emsp;3.1\. [request_serialize_to_file](#request_serialize_to_file)<br>
&emsp;3.2\. [serialize](#serialize)<br>
&emsp;3.3\. [serialize_tables](#serialize_tables)<br>
&emsp;3.4\. [serialize_to_file](#serialize_to_file)<br>
&emsp;3.5\. [try_serialize](#try_serialize)<br>
&emsp;3.6\. [try_serialize_tables](#try_serialize_tables)<br>
&emsp;3.7\. [try_serialize_to_file](#try_serialize_to_file)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description

[BinaryRecordSerializer](Class-BinaryRecordSerializer) writes objects, typed arrays, dictionaries and values as the fixed-size records of a [BinaryLayout](Class-BinaryLayout). It is static; the layout is an argument, and no type is in the file. An array is a list of records, a `Dictionary` of records gets a field `key` (or the field of `BinaryRecordOptions.key`), one object alone is one record. Enums are written as numbers, colors as four parts, a list of simple values as one text, one object inside as the presence byte and its fields with dotted names. A variable that the layout has no field for is skipped with a warning; a field that no variable fills is written as zero bytes with a warning (the warnings are in the `DataResult` of the `try_` calls).

A list of objects inside a record is a table of its own: `serialize_tables` returns `data` and `data.effects` as bytes, and `serialize_to_file` writes `items.bin` and `items.effects.bin`, all renamed together. `serialize` fails for such a value or layout with a message that names `serialize_tables`. A crash between two renames leaves files of different saves.

The `try_` calls return a `DataResult` and print nothing. The `request_` call writes the files on a worker thread (in slices of the main thread on the Web) and returns a `LoadRequest`; `LoadRequest.get_result` returns the `DataResult` when the request is finished.

## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.3 | `LoadRequest` | [request_serialize_to_file](#request_serialize_to_file)(path: String, value: Variant, layout: BinaryLayout, options: BinaryRecordOptions = null) static |
| 0.3.3 | `PackedByteArray` | [serialize](#serialize)(value: Variant, layout: BinaryLayout, options: BinaryRecordOptions = null) static |
| 0.3.3 | `Dictionary` | [serialize_tables](#serialize_tables)(value: Variant, layout: BinaryLayout, options: BinaryRecordOptions = null) static |
| 0.3.3 | `int` | [serialize_to_file](#serialize_to_file)(path: String, value: Variant, layout: BinaryLayout, options: BinaryRecordOptions = null) static |
| 0.3.3 | `DataResult` | [try_serialize](#try_serialize)(value: Variant, layout: BinaryLayout, options: BinaryRecordOptions = null) static |
| 0.3.3 | `DataResult` | [try_serialize_tables](#try_serialize_tables)(value: Variant, layout: BinaryLayout, options: BinaryRecordOptions = null) static |
| 0.3.3 | `DataResult` | [try_serialize_to_file](#try_serialize_to_file)(path: String, value: Variant, layout: BinaryLayout, options: BinaryRecordOptions = null) static |

## Method Descriptions

### request_serialize_to_file
Writes the files on a worker thread. Objects are mapped to bytes on the main thread before the request starts.

### serialize
Returns `value` as the bytes of a binary file. Prints the error and returns an empty array on failure, also for a value or layout with inner layouts.

### serialize_tables
Returns a `Dictionary` of table name to `PackedByteArray`: `data` for the records and `data.effects` for the list `effects` inside them. A list that no record holds has an empty table. Prints the error and returns an empty `Dictionary` on failure.

### serialize_to_file
Writes `value` to `path`; the lists inside it go to `<name>.<variable>.<extension>` next to it. Every file is written to a `.tmp` file first and renamed after all of them are written. Returns `OK` or the error, and prints it.

### try_serialize
Like `serialize`, and returns a `DataResult` with the bytes as its value, the error with its variable, and the warnings. Prints nothing.

### try_serialize_tables
Like `serialize_tables`, and returns a `DataResult`. Prints nothing.

### try_serialize_to_file
Like `serialize_to_file`, and returns a `DataResult`. Prints nothing.

## Example

**GDScript**
```gdscript
var layout = BinaryLayout.create_from_class(Statistic)
var bytes = BinaryRecordSerializer.serialize(statistics, layout)
BinaryRecordSerializer.serialize_to_file("user://statistics.bin", statistics, layout)
```

**C#**
```csharp
var layout = BinaryLayout.CreateFromClass("Statistic");
var bytes = BinaryRecordSerializer.Serialize(statistics, layout);
BinaryRecordSerializer.SerializeToFile("user://statistics.bin", statistics, layout);
```

## Guides

- [Binary table format](Binary-Table-Format)
