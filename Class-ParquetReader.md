# ParquetReader

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#916](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/916)

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Reads a Parquet file record by record, or one column alone.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Methods](#methods)<br>
4\. [Method Descriptions](#method-descriptions)<br>
&emsp;4.1\. [close](#close)<br>
&emsp;4.2\. [get_columns](#get_columns)<br>
&emsp;4.3\. [get_missing_records](#get_missing_records)<br>
&emsp;4.4\. [get_record_count](#get_record_count)<br>
&emsp;4.5\. [get_record_index](#get_record_index)<br>
&emsp;4.6\. [get_result](#get_result)<br>
&emsp;4.7\. [is_eof](#is_eof)<br>
&emsp;4.8\. [is_open](#is_open)<br>
&emsp;4.9\. [open](#open)<br>
&emsp;4.10\. [read_column_values](#read_column_values)<br>
&emsp;4.11\. [read_record](#read_record)<br>
&emsp;4.12\. [read_records](#read_records)<br>
&emsp;4.13\. [seek_record](#seek_record)<br>
5\. [Decisions](#decisions)<br>
&emsp;5.1\. [How do I see that a value is missing?](#how-do-i-see-that-a-value-is-missing)<br>
&emsp;5.2\. [Why "record" here and "row" in `DataTableReader`?](#why-record-here-and-row-in-datatablereader)<br>
&emsp;5.3\. [Can a script read the group size of a file?](#can-a-script-read-the-group-size-of-a-file)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** reads single records and single columns, without loading the whole file.
- **Does not:** build objects or a table (that is [ParquetDeserializer](Class-ParquetDeserializer)), or show a page of rows (that is [DataTableReader](Class-DataTableReader)).
- **Used by:** scripts that read large tables, `ParquetDeserializer`, `DataTableReader`.
- **Data model:** [#1105](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1105), ParquetColumn and ParquetGroup.

## Description

`open()` reads only the end of the file: names, types and places of the columns. After that you jump to any record, or take one column. A record is a `Dictionary`; a missing value is not in it.

With `columns` of the options the records hold only these columns, and the others are never unpacked.

`open()` also reads the group size that the writer stored, the entry `truely.records_per_group`. The Tables dock takes it when it saves the file again. Every other entry at the end of the file is skipped.

In memory is one page per column, often 1 MiB, and the list of its different values. A page or list of more than 64 MiB fails with `ERR_OUT_OF_MEMORY`.

**Threads and web:** one reader belongs to one thread at a time. On the web it works the same.

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `void` | [close](#close)() |
| 0.4.0 | `Array[DataLayoutColumn]` | [get_columns](#get_columns)() const |
| 0.4.0 | `PackedInt64Array` | [get_missing_records](#get_missing_records)(column: `String`, first: `int` = 0, count: `int` = -1) |
| 0.4.0 | `int` | [get_record_count](#get_record_count)() const |
| 0.4.0 | `int` | [get_record_index](#get_record_index)() const |
| 0.4.0 | `DataResult` | [get_result](#get_result)() const |
| 0.4.0 | `bool` | [is_eof](#is_eof)() const |
| 0.4.0 | `bool` | [is_open](#is_open)() const |
| 0.4.0 | `ParquetReader` | [open](#open)(path: `String`, options: `ParquetOptions` = null) static |
| 0.4.0 | `Variant` | [read_column_values](#read_column_values)(column: `String`, first: `int` = 0, count: `int` = -1) |
| 0.4.0 | `Variant` | [read_record](#read_record)() |
| 0.4.0 | `Array` | [read_records](#read_records)(count: `int`) |
| 0.4.0 | `Error` | [seek_record](#seek_record)(index: `int`) |

## Method Descriptions

### close
`void` **close**()

Closes the file. What you have read stays valid. There is no invalid input: a second call does nothing.

### get_columns
`Array[DataLayoutColumn]` **get_columns**() const

Returns all columns of the file with name and type, also the ones `columns` leaves out. `value_type` is `TYPE_NIL` for a column the engine cannot read. There is no invalid input: a closed reader gives an empty list.

### get_missing_records
`PackedInt64Array` **get_missing_records**(column: String, first: int = 0, count: int = -1)

Returns the numbers of the records that have no value in `column`, counted from 0. Use it with `read_column_values()`, where a missing value looks like 0. On invalid input: as in `read_column_values()`, and the array is empty. A broken page also prints an error, gives an empty array and stops the reader: ask `get_result()` before you take an empty array as "nothing is missing". (decided by me, 2026-12-22)

### get_record_count
`int` **get_record_count**() const

Returns the number of records in the file. There is no invalid input: a closed reader gives 0.

### get_record_index
`int` **get_record_index**() const

Returns the number of the record that `read_record()` gives next, counted from 0. There is no invalid input.

### get_result
`DataResult` **get_result**() const

Returns the state as a [DataResult](Class-DataResult): `OK`, or the error with record and column. The errors are the ones of [ParquetDeserializer](Class-ParquetDeserializer#description). There is no invalid input.

### is_eof
`bool` **is_eof**() const

Returns `true` after the last record, after an error and when the file is closed. There is no invalid input.

### is_open
`bool` **is_open**() const

Returns `true` if the file is open. There is no invalid input.

### open
`ParquetReader` **open**(path: String, options: ParquetOptions = null) static

Opens a file. Always returns a reader. On invalid input: `is_open()` is `false`, and `get_result()` has the reason. A column that cannot be read is no reason yet: only reading it is.

### read_column_values
`Variant` **read_column_values**(column: String, first: int = 0, count: int = -1)

Returns the values of one column. `first` is the first record, `count` the number of records, below 0 means all the rest. It does not move the place of `read_record()`, and it works for every column, also one that `columns` leaves out.

| Type of the column | You get |
|---|---|
| `int` | `PackedInt64Array` |
| `float` | `PackedFloat64Array` |
| `bool` | `PackedByteArray` with 0 and 1 |
| `String` | `PackedStringArray` |
| `PackedByteArray` | `Array` |

A missing value is 0, `false` or empty, see `get_missing_records()`. On invalid input: a column the file does not have, one that cannot be read, or a `first` below 0 or past the end prints an error and returns `null`. The reader stays usable. A broken page prints an error, returns `null` and stops the reader; `get_result()` has the record. (decided by me, 2026-12-22)

### read_record
`Variant` **read_record**()

Returns the next record as a `Dictionary`. Returns `null` at the end. On invalid input, a broken file or a column that cannot be read: `null`, and `get_result()` has the reason.

### read_records
`Array` **read_records**(count: int)

Returns the next records, at most `count`. On invalid input: a `count` below 1 gives an empty array.

### seek_record
`Error` **seek_record**(index: int)

Makes record `index` the next one. The number of records is the end of the file. On invalid input: below 0 or past the end returns `ERR_PARAMETER_RANGE_ERROR`, and the place stays.

## Decisions

### How do I see that a value is missing?

In a record its name is not there. For a whole column ask `get_missing_records()`. (decided by the agent, 2026-12-19)

```gdscript
var levels: PackedInt64Array = reader.read_column_values("level")
for index in reader.get_missing_records("level"):
    print("Record ", index, " has no level")
```

### Why "record" here and "row" in `DataTableReader`?

Each family keeps its word: the readers of a data file say record, everything about tables says row. (decided by the agent, 2026-12-19)

### Can a script read the group size of a file?

No. Only saving a file again needs it, and that is done by the Tables dock. A script that writes a new file sets `ParquetOptions.records_per_group` itself. (decided by the agent, 2026-12-23)

## Example

**GDScript**
```gdscript
var reader := ParquetReader.open("user://drops.parquet")
if reader.is_open():
    var levels: PackedInt64Array = reader.read_column_values("level")
    reader.seek_record(5000)
    var record = reader.read_record()
else:
    print(reader.get_result().get_error_message())
```

**C#**
```csharp
var reader = ParquetReader.Open(path: "user://drops.parquet");
if (reader.IsOpen())
{
    long[] levels = reader.ReadColumnValues(column: "level").AsInt64Array();
    reader.SeekRecord(index: 5000);
    var record = reader.ReadRecord();
}
else
{
    GD.Print(reader.GetResult().GetErrorMessage());
}
```

## Guides

- [Compact table files](Compact-Table-Files)
