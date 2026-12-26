# ParquetDeserializer

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#916](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/916)

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Reads a Parquet file into objects, records or a table.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Methods](#methods)<br>
4\. [Method Descriptions](#method-descriptions)<br>
&emsp;4.1\. [deserialize](#deserialize)<br>
&emsp;4.2\. [deserialize_from_file](#deserialize_from_file)<br>
&emsp;4.3\. [deserialize_from_file_into](#deserialize_from_file_into)<br>
&emsp;4.4\. [deserialize_into](#deserialize_into)<br>
&emsp;4.5\. [request_deserialize_from_file_into](#request_deserialize_from_file_into)<br>
&emsp;4.6\. [try_deserialize](#try_deserialize)<br>
&emsp;4.7\. [try_deserialize_from_file](#try_deserialize_from_file)<br>
&emsp;4.8\. [try_deserialize_from_file_into](#try_deserialize_from_file_into)<br>
&emsp;4.9\. [try_deserialize_into](#try_deserialize_into)<br>
5\. [Decisions](#decisions)<br>
&emsp;5.1\. [One column cannot be read. Do I get the others?](#one-column-cannot-be-read-do-i-get-the-others)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** reads a whole Parquet file, or the columns you name, into one value.
- **Does not:** read record by record or one column alone (that is [ParquetReader](Class-ParquetReader)), or write (that is [ParquetSerializer](Class-ParquetSerializer)).
- **Used by:** scripts, the dialog Deserialize From.
- **Data model:** [#1105](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1105), the table of types.

## Description

All calls are static. You say what you want to get: a script class, the name of a class, a typed `Array` or `Dictionary`, or a [DataTable](Class-DataTable). Without a type you get a list of `Dictionary`, one per record. The `_into` calls fill a list or table you already have.

- Columns find their variable in any name case: `item_name`, `itemName` and `ItemName` are the same.
- A missing value keeps the default of the class. In a `Dictionary` the name is not there, in a `DataTable` the cell is absent.
- A column without a variable is skipped. A variable without a column keeps its default.
- It reads every file that [ParquetSerializer](Class-ParquetSerializer), [ParquetWriter](Class-ParquetWriter) and the Tables dock write.
- Another file opens too if it uses only the same types, encodings and compressions.

**When a file cannot be read**, the target stays as it was and the message says why:

| Reason | Error |
|---|---|
| The file does not exist | `ERR_FILE_NOT_FOUND` |
| It is no Parquet file | `ERR_FILE_UNRECOGNIZED` |
| It is cut or broken | `ERR_FILE_CORRUPT` |
| A column is nested, or uses a type, compression or encoding we do not read | `ERR_UNAVAILABLE`, names the column. Read the others with `columns` of the options. |
| A value does not fit its variable | `ERR_INVALID_DATA`, names record and column |
| The list of columns, a page or its list of different values takes more than 64 MiB, or the values do not fit into memory (decided by me, 2026-12-22) | `ERR_OUT_OF_MEMORY` |
| `columns` of the options names a column the file does not have (decided by me, 2026-12-22) | `ERR_DOES_NOT_EXIST` |

**Threads and web:** the `request_` call reads on a worker thread and builds the objects on the main thread. On the web it works in small steps.

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `Variant` | [deserialize](#deserialize)(bytes: `PackedByteArray`, type: `Variant` = null, options: `ParquetOptions` = null) static |
| 0.4.0 | `Variant` | [deserialize_from_file](#deserialize_from_file)(path: `String`, type: `Variant` = null, options: `ParquetOptions` = null) static |
| 0.4.0 | `Error` | [deserialize_from_file_into](#deserialize_from_file_into)(path: `String`, target: `Variant`, options: `ParquetOptions` = null) static |
| 0.4.0 | `Error` | [deserialize_into](#deserialize_into)(bytes: `PackedByteArray`, target: `Variant`, options: `ParquetOptions` = null) static |
| 0.4.0 | `LoadRequest` | [request_deserialize_from_file_into](#request_deserialize_from_file_into)(path: `String`, target: `Variant`, options: `ParquetOptions` = null) static |
| 0.4.0 | `DataResult` | [try_deserialize](#try_deserialize)(bytes: `PackedByteArray`, type: `Variant` = null, options: `ParquetOptions` = null) static |
| 0.4.0 | `DataResult` | [try_deserialize_from_file](#try_deserialize_from_file)(path: `String`, type: `Variant` = null, options: `ParquetOptions` = null) static |
| 0.4.0 | `DataResult` | [try_deserialize_from_file_into](#try_deserialize_from_file_into)(path: `String`, target: `Variant`, options: `ParquetOptions` = null) static |
| 0.4.0 | `DataResult` | [try_deserialize_into](#try_deserialize_into)(bytes: `PackedByteArray`, target: `Variant`, options: `ParquetOptions` = null) static |

## Method Descriptions

### deserialize
`Variant` **deserialize**(bytes: PackedByteArray, type: Variant = null, options: ParquetOptions = null) static

Returns the records in `bytes` as `type`. A class gives one object and wants exactly one record. On invalid input: prints the error and returns `null`.

### deserialize_from_file
`Variant` **deserialize_from_file**(path: String, type: Variant = null, options: ParquetOptions = null) static

Like `deserialize()`, from a file. On invalid input: prints the error and returns `null`.

### deserialize_from_file_into
`Error` **deserialize_from_file_into**(path: String, target: Variant, options: ParquetOptions = null) static

Fills `target` from a file: a list, a `Dictionary`, a `DataTable` or one object. What was in a list, `Dictionary` or table before is replaced. A list without a type gets a `Dictionary` per record. Returns `OK`. On invalid input: prints and returns the error, `target` stays as it was.

### deserialize_into
`Error` **deserialize_into**(bytes: PackedByteArray, target: Variant, options: ParquetOptions = null) static

Like `deserialize_from_file_into()`, from bytes. On invalid input: prints and returns the error, `target` stays as it was.

### request_deserialize_from_file_into
`LoadRequest` **request_deserialize_from_file_into**(path: String, target: Variant, options: ParquetOptions = null) static

Like `deserialize_from_file_into()`, in the background. It returns a running [LoadRequest](Class-LoadRequest#planned-changes) with progress and `cancel()`. The target is filled in the last step. On invalid input: the request fails, `get_result()` has the reason, `target` stays as it was.

### try_deserialize
`DataResult` **try_deserialize**(bytes: PackedByteArray, type: Variant = null, options: ParquetOptions = null) static

Like `deserialize()`, returns a [DataResult](Class-DataResult) with the value. On invalid input: prints nothing, the result has the error.

### try_deserialize_from_file
`DataResult` **try_deserialize_from_file**(path: String, type: Variant = null, options: ParquetOptions = null) static

Like `deserialize_from_file()`, returns a [DataResult](Class-DataResult) with the value. On invalid input: prints nothing, the result has the error.

### try_deserialize_from_file_into
`DataResult` **try_deserialize_from_file_into**(path: String, target: Variant, options: ParquetOptions = null) static

Like `deserialize_from_file_into()`, returns a [DataResult](Class-DataResult). On invalid input: prints nothing, the result has the error.

### try_deserialize_into
`DataResult` **try_deserialize_into**(bytes: PackedByteArray, target: Variant, options: ParquetOptions = null) static

Like `deserialize_into()`, returns a [DataResult](Class-DataResult). On invalid input: prints nothing, the result has the error.

## Decisions

### One column cannot be read. Do I get the others?

Only when you name them. Otherwise a column would be gone without a word. (decided by the agent, 2026-12-19)

```gdscript
var options := ParquetOptions.new()
options.columns = ["item_name", "price"]
var rows: Array = ParquetDeserializer.deserialize_from_file("user://drops.parquet", null, options)
```

## Example

**GDScript**
```gdscript
var drops: Array[DroppedItem] = []
ParquetDeserializer.deserialize_from_file_into("user://drops.parquet", drops)
```

**C#**
```csharp
var drops = new Godot.Collections.Array<DroppedItem>();
ParquetDeserializer.DeserializeFromFileInto(path: "user://drops.parquet", target: Variant.From(from: drops));
```

## Guides

- [Compact table files](Compact-Table-Files)
