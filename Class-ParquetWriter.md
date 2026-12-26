# ParquetWriter

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#916](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/916)

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Writes a Parquet file record by record.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Methods](#methods)<br>
4\. [Method Descriptions](#method-descriptions)<br>
&emsp;4.1\. [close](#close)<br>
&emsp;4.2\. [get_result](#get_result)<br>
&emsp;4.3\. [is_open](#is_open)<br>
&emsp;4.4\. [open](#open)<br>
&emsp;4.5\. [write_record](#write_record)<br>
&emsp;4.6\. [write_records](#write_records)<br>
5\. [Decisions](#decisions)<br>
&emsp;5.1\. [Column `level` first appears in record 70,000. What happens?](#column-level-first-appears-in-record-70000-what-happens)<br>
&emsp;5.2\. [Can I add records to a file that exists?](#can-i-add-records-to-a-file-that-exists)<br>
&emsp;5.3\. [Which group size has a file after it is saved again?](#which-group-size-has-a-file-after-it-is-saved-again)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** writes records one after the other, and keeps only one group of them in memory.
- **Does not:** turn objects into records (that is [ParquetSerializer](Class-ParquetSerializer)), or add records to a file that exists.
- **Used by:** scripts that write large tables, `ParquetSerializer`.
- **Data model:** [#1105](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1105), ParquetColumn and ParquetGroup.

## Description

Take it when the records do not fit into memory, or come one by one. A record is a `Dictionary` with the column names as keys. The writer collects `records_per_group` records, packs them and writes them to `<path>.tmp`. `close()` puts the file in place.

**The columns** come from `layout` of the options. Without a layout they come from the first group: all names and types in it. After that a new column is an error, because the first group is already written.

**The group size** stays in the file: `close()` writes `records_per_group` as the entry `truely.records_per_group` into the list of entries at the end of the file. So a file that is saved again keeps its group size, also when it holds only one group.

**Without `close()`** nothing is there: a writer that is freed or that had an error deletes the temp file, and the old file stays.

**Threads and web:** one writer belongs to one thread at a time. On the web it works the same.

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `Error` | [close](#close)() |
| 0.4.0 | `DataResult` | [get_result](#get_result)() const |
| 0.4.0 | `bool` | [is_open](#is_open)() const |
| 0.4.0 | `ParquetWriter` | [open](#open)(path: `String`, options: `ParquetOptions` = null) static |
| 0.4.0 | `Error` | [write_record](#write_record)(record: `Dictionary`) |
| 0.4.0 | `Error` | [write_records](#write_records)(records: `Array`) |

## Method Descriptions

### close
`Error` **close**()

Writes the last group and puts the file in place. Returns `OK`, or the first error of the writer. On invalid input: after an error the old file stays. A second call does nothing and returns the same.

### get_result
`DataResult` **get_result**() const

Returns the state as a [DataResult](Class-DataResult): the first error with the number of its record, and the warnings. There is no invalid input.

### is_open
`bool` **is_open**() const

Returns `true` until `close()` or the first error. There is no invalid input.

### open
`ParquetWriter` **open**(path: String, options: ParquetOptions = null) static

Starts a file. Always returns a writer. On invalid input, such as a folder that does not exist: `is_open()` is `false` and `get_result()` has the reason.

### write_record
`Error` **write_record**(record: Dictionary)

Adds one record. Returns `OK`, or the first error of the writer. A name that is not there, or has `null`, is stored as missing. After an error every call returns it. On invalid input `ERR_INVALID_DATA`, the message names the column:

- a text in a column of numbers, or a float in a column of whole numbers after the first group
- a new column after the first group
- a nested `Dictionary`, or a list that holds one

With a `layout` a name that is no column is left out, with a warning.

### write_records
`Error` **write_records**(records: Array)

Adds the records one after the other. Returns `OK`, or the first error of the writer. On invalid input: stops at the first wrong record.

## Decisions

### Column `level` first appears in record 70,000. What happens?

An error that says: name the columns with `layout`. In a small file the first group takes it. (decided by the agent, 2026-12-19)

```gdscript
var options := ParquetOptions.new()
options.layout = DataLayout.create_from_class(DroppedItem)
var writer := ParquetWriter.open("user://drops.parquet", options)
```

### Can I add records to a file that exists?

No. The list of groups is at the end of the file, so it has to be written again. Write one file per day or match. In the editor, Edit Mode of the Tables dock adds rows and writes the file again. (decided by the agent, 2026-12-19)

### Which group size has a file after it is saved again?

The one of its entry `truely.records_per_group`. A file without it gets, with one group, the larger of its record count and 65,536, and with several groups the record count of the largest. The same holds for an entry that is no whole number from 1 to 1048576, or that is smaller than one of the groups. (decided by me, 2026-12-23)

## Example

**GDScript**
```gdscript
var writer := ParquetWriter.open("user://drops.parquet")
writer.write_record({ "item_name": "Sword", "level": 3, "price": 10 })
writer.write_record({ "item_name": "Axe", "price": 12 }) # level is missing
writer.close()
```

**C#**
```csharp
var writer = ParquetWriter.Open(path: "user://drops.parquet");
writer.WriteRecord(record: new Godot.Collections.Dictionary { { "item_name", "Sword" }, { "level", 3 }, { "price", 10 } });
writer.WriteRecord(record: new Godot.Collections.Dictionary { { "item_name", "Axe" }, { "price", 12 } }); // level is missing
writer.Close();
```

## Guides

- [Compact table files](Compact-Table-Files)
