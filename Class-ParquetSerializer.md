# ParquetSerializer

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURES:** [#916](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/916)

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Writes a list of objects, records or a table as Apache Parquet.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Methods](#methods)<br>
4\. [Method Descriptions](#method-descriptions)<br>
&emsp;4.1\. [request_serialize_to_file](#request_serialize_to_file)<br>
&emsp;4.2\. [serialize](#serialize)<br>
&emsp;4.3\. [serialize_to_file](#serialize_to_file)<br>
&emsp;4.4\. [try_serialize](#try_serialize)<br>
&emsp;4.5\. [try_serialize_to_file](#try_serialize_to_file)<br>
5\. [Decisions](#decisions)<br>
&emsp;5.1\. [What happens with a list of objects inside a record?](#what-happens-with-a-list-of-objects-inside-a-record)<br>
&emsp;5.2\. [Why is there no `serialize_tables()` as in CSV?](#why-is-there-no-serialize_tables-as-in-csv)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** writes one whole value as a Parquet file or as bytes.
- **Does not:** write record by record (that is [ParquetWriter](Class-ParquetWriter)), or read (that is [ParquetDeserializer](Class-ParquetDeserializer)).
- **Used by:** scripts, the dialog Serialize As.
- **Data model:** [#1105](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1105), the table of types.

## Description

[Apache Parquet](https://parquet.apache.org/) is a file format for flat tables. The file knows its column names and types, and it is small. Take it for logs, statistics and large tables that a game writes once and reads often. A script cannot change a single cell in it: for that take [SQLite](SQLite) or a [binary file](Class-BinaryRecordWriter#planned-changes). In the editor you change it in the Tables dock.

All calls are static. The value can be:

| Value | In the file |
|---|---|
| `Array[DroppedItem]`, or a list of `Dictionary` | one record per entry |
| `Dictionary` of records | one record per entry, the key in its own column |
| [DataTable](Class-DataTable) | its columns and types, also empty ones |
| one object | one record |
| a list of simple values | one column `value` |

- An object inside an object becomes columns such as `reward.gold`.
- `Color`, `Vector2`, `TimeSpan`, `DateTime` and a list of simple values become text, as in CSV.
- A value that is `null` or not there is stored as missing.
- A column with whole numbers and floats becomes `float`. A column with texts and numbers is an error that names it.

**Threads and web:** call it from any thread, as long as nobody changes the value. On the web a `request_` call works in small steps.

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `LoadRequest` | [request_serialize_to_file](#request_serialize_to_file)(path: `String`, value: `Variant`, options: `ParquetOptions` = null) static |
| 0.4.0 | `PackedByteArray` | [serialize](#serialize)(value: `Variant`, options: `ParquetOptions` = null) static |
| 0.4.0 | `Error` | [serialize_to_file](#serialize_to_file)(path: `String`, value: `Variant`, options: `ParquetOptions` = null) static |
| 0.4.0 | `DataResult` | [try_serialize](#try_serialize)(value: `Variant`, options: `ParquetOptions` = null) static |
| 0.4.0 | `DataResult` | [try_serialize_to_file](#try_serialize_to_file)(path: `String`, value: `Variant`, options: `ParquetOptions` = null) static |

## Method Descriptions

### request_serialize_to_file
`LoadRequest` **request_serialize_to_file**(path: String, value: Variant, options: ParquetOptions = null) static

Like `serialize_to_file()`, in the background. It returns a running [LoadRequest](Class-LoadRequest#planned-changes) with progress and `cancel()`. The values are copied inside the call. On invalid input: the request fails, `get_result()` has the reason. The old file stays.

### serialize
`PackedByteArray` **serialize**(value: Variant, options: ParquetOptions = null) static

Returns the file as bytes. An empty list gives a file without records; its columns are there if the list is typed. On invalid input, such as a list of objects inside a record: prints an error that names the variable and returns an empty array.

### serialize_to_file
`Error` **serialize_to_file**(path: String, value: Variant, options: ParquetOptions = null) static

Writes the file. It is written as `<path>.tmp` first and put in place at the end. Returns `OK`. On invalid input: prints and returns the error, the old file stays. `ERR_INVALID_DATA` for a value that does not fit, `ERR_FILE_CANT_WRITE` for a path that cannot be written, such as `res://` in an exported game.

### try_serialize
`DataResult` **try_serialize**(value: Variant, options: ParquetOptions = null) static

Like `serialize()`, returns a [DataResult](Class-DataResult) with the bytes, and the warnings. On invalid input: prints nothing, the result has the error.

### try_serialize_to_file
`DataResult` **try_serialize_to_file**(path: String, value: Variant, options: ParquetOptions = null) static

Like `serialize_to_file()`, returns a [DataResult](Class-DataResult). On invalid input: prints nothing, the result has the error.

## Decisions

### What happens with a list of objects inside a record?

An error, and nothing is written. A Parquet file is one flat table. The message names the variable and the way out. (decided by the agent, 2026-12-19)

```gdscript
# "effects" holds a list of objects. Leave it out, or use JSON or SQLite.
ParquetSerializer.serialize_to_file("user://drops.parquet", drops)
```

### Why is there no `serialize_tables()` as in CSV?

CSV and the binary records write lists of objects as files next to the main one. A Parquet file stands for one table. For lists inside a record take one of the other formats. (decided by the agent, 2026-12-19)

## Example

**GDScript**
```gdscript
ParquetSerializer.serialize_to_file("user://drops.parquet", drops)
```

**C#**
```csharp
ParquetSerializer.SerializeToFile(path: "user://drops.parquet", value: Variant.From(from: drops));
```

## Guides

- [Compact table files](Compact-Table-Files)
