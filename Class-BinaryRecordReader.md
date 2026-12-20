# BinaryRecordReader

> [!IMPORTANT]
> **CREATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **LAST UPDATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#810](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/810)

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Reads a binary layout file record by record.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Method Descriptions](#method-descriptions)<br>
&emsp;3.1\. [close](#close)<br>
&emsp;3.2\. [get_record_count](#get_record_count)<br>
&emsp;3.3\. [get_record_index](#get_record_index)<br>
&emsp;3.4\. [get_result](#get_result)<br>
&emsp;3.5\. [is_eof](#is_eof)<br>
&emsp;3.6\. [is_open](#is_open)<br>
&emsp;3.7\. [open](#open)<br>
&emsp;3.8\. [read_record](#read_record)<br>
&emsp;3.9\. [read_records](#read_records)<br>
&emsp;3.10\. [seek_record](#seek_record)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)<br>
6\. [Planned Changes](#planned-changes)<br>
&emsp;6.1\. [Version 0.4.0](#version-040)
<!-- /toc -->

## Description

[BinaryRecordReader](Class-BinaryRecordReader) reads the fixed-size records of a binary file as described by a [BinaryLayout](Class-BinaryLayout). It copies the fields of the layout when the file is opened, so a later change of the layout does not move the offsets of an open file. The record count is the file size divided by the record size; a file with bytes left over fails with `ERR_FILE_CORRUPT`, an empty file has no records. `seek_record` is one seek of the file, so record 5000 is read without the 4999 before it. Memory is one chunk of 64 KiB (or one record, if larger) and one record, also on the Web.

A record is a flat `Dictionary` with one entry per field, in the order of the layout. A `BinaryLayout.FIELD_OBJECT` field is `true` if the object is there and `null` if not; the fields of an object that is not there are left out and not checked. A byte of a bool that is not `0` or `1`, a text that is no valid UTF-8 and a `BinaryLayout.FIELD_UINT64` above the largest `int` fail with `ERR_INVALID_DATA`; the line of the error is the number of the record (1-based) and the column is the offset of the field plus one.

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.3.3 | `void` | [close](#close)() |
| 0.3.3 | `int` | [get_record_count](#get_record_count)() const |
| 0.3.3 | `int` | [get_record_index](#get_record_index)() const |
| 0.3.3 | `DataResult` | [get_result](#get_result)() const |
| 0.3.3 | `bool` | [is_eof](#is_eof)() const |
| 0.3.3 | `bool` | [is_open](#is_open)() const |
| 0.3.3 | `BinaryRecordReader` | [open](#open)(path: String, layout: BinaryLayout) static |
| 0.3.3 | `Variant` | [read_record](#read_record)() |
| 0.3.3 | `Array` | [read_records](#read_records)(count: int) |
| 0.3.3 | `int` | [seek_record](#seek_record)(index: int) |

## Method Descriptions

### close
Closes the file. Records already read stay valid.

### get_record_count
Returns the number of records of the file.

### get_record_index
Returns the index (0-based) of the record that `read_record` returns next.

### get_result
Returns the state of the reader: the error with the number of the record and the offset of the field, or `OK`.

### is_eof
Returns `true` after the last record, after an error and if the file is not open.

### is_open
Returns `true` if the file is open.

### open
Opens the file at `path`. Always returns a reader; after a failed open `is_open` is `false` and `get_result` holds the error: `ERR_UNCONFIGURED` for a layout without fields, `ERR_OUT_OF_MEMORY` for a record of more than 16 MiB, `ERR_FILE_CORRUPT` for a file that is no whole number of records.

### read_record
Returns the next record as a `Dictionary`, or `null` at the end and after an error.

### read_records
Returns up to `count` records.

### seek_record
Makes the record at `index` the next one to read. `index` equal to the record count is the end of the file. Returns `ERR_PARAMETER_RANGE_ERROR` past it.

## Example

**GDScript**
```gdscript
var reader = BinaryRecordReader.open("user://statistics.bin", layout)
reader.seek_record(5000)
var record = reader.read_record()
```

**C#**
```csharp
var reader = BinaryRecordReader.Open(path: "user://statistics.bin", layout: layout);
reader.SeekRecord(index: 5000);
var record = reader.ReadRecord();
```

## Guides

- [Compact table files](Compact-Table-Files)

## Planned Changes

### Version 0.4.0

Features: [#916](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/916) (Frozen). When a feature is released, its rows and texts move into the sections above.

#### Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `Variant` | [read_field_values](#read_field_values)(field: `String`, first: `int` = 0, count: `int` = -1) |

#### Method descriptions

##### read_field_values
> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#916](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/916)

`Variant` **read_field_values**(field: `String`, first: `int` = 0, count: `int` = -1)

Returns the values of one field, without building a record. `first` is the first record, `count` the number of records, below 0 means all the rest. If fewer records are left, you get fewer values. It does not move the place of `read_record()`.

| Kind of the field | You get |
|---|---|
| all `FIELD_INT` and `FIELD_UINT` kinds | `PackedInt64Array` |
| `FIELD_FLOAT32`, `FIELD_FLOAT64` | `PackedFloat64Array` |
| `FIELD_BOOL`, `FIELD_OBJECT` | `PackedByteArray` with 0 and 1 |
| `FIELD_TEXT` | `PackedStringArray` |
| `FIELD_VECTOR2`, `FIELD_VECTOR3`, `FIELD_COLOR` | `PackedVector2Array`, `PackedVector3Array`, `PackedColorArray` |

- It works in both orders. With `ORDER_FIELDS` only the bytes of this field are read. With `ORDER_RECORDS` the whole file passes by, but nothing is built from it.
- The field name matches in any of the four cases. A field of an object is `"reward.gold"`. Where the object is missing, its fields are 0 or empty: read `"reward"` to see where it is there.
- On invalid input: a field the layout does not have, or a `first` below 0 or past the end, prints an error and returns `null`. The reader stays usable. `first` at the end gives an empty array.
- A broken value in the file, such as a text that is no UTF-8, returns `null` and stops the reader. `get_result()` says the record.

#### Feature #916

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#916](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/916)

- **Does:** reads records in both orders, and one field alone.
- **Does not:** build objects. That is [BinaryRecordDeserializer](Class-BinaryRecordDeserializer).

Members: [read_field_values](#read_field_values).

With `ORDER_FIELDS` the old calls read one block at a time:

- `seek_record()` jumps to the block, `read_record()` picks the values from it.
- `open()` fails with `ERR_OUT_OF_MEMORY` for a block of more than 64 MiB.
- Thread: one reader belongs to one thread at a time. Web: works the same.

**GDScript**
```gdscript
var reader := BinaryRecordReader.open("user://drops.bin", layout)
if reader.is_open():
    var levels: PackedInt64Array = reader.read_field_values("level")
    print(levels.size())
```

**C#**
```csharp
var reader = BinaryRecordReader.Open(path: "user://drops.bin", layout: layout);
if (reader.IsOpen())
{
    long[] levels = reader.ReadFieldValues(field: "level").AsInt64Array();
    GD.Print(levels.Length);
}
```

##### Decisions
| Question | Decision |
|---|---|
| Why does it return a packed array? | 100,000 numbers are one block of memory, not 100,000 values. (decided by the agent, 2026-12-19) |
| Does it only work in field order? | No, in both. Only the speed differs. (decided by the agent, 2026-12-19) |
