# BinaryRecordReader

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Reads a binary layout file record by record.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Method descriptions](#method-descriptions)<br>
&emsp;3.1\. [close](#close)<br>
&emsp;3.2\. [get_record_count](#get_record_count)<br>
&emsp;3.3\. [get_record_index](#get_record_index)<br>
&emsp;3.4\. [get_result](#get_result)<br>
&emsp;3.5\. [is_eof](#is_eof)<br>
&emsp;3.6\. [is_open](#is_open)<br>
&emsp;3.7\. [open](#open)<br>
&emsp;3.8\. [read_record](#read_record)<br>
&emsp;3.9\. [read_records](#read_records)<br>
&emsp;3.10\. [seek_record](#seek_record)
<!-- /toc -->

## Description

[BinaryRecordReader](Class-BinaryRecordReader) reads the fixed-size records of a binary file as described by a [BinaryLayout](Class-BinaryLayout). It copies the fields of the layout when the file is opened, so a later change of the layout does not move the offsets of an open file. The record count is the file size divided by the record size; a file with bytes left over fails with `ERR_FILE_CORRUPT`, an empty file has no records. `seek_record` is one seek of the file, so record 5000 is read without the 4999 before it. Memory is one chunk of 64 KiB (or one record, if larger) and one record, also on the Web.

A record is a flat `Dictionary` with one entry per field, in the order of the layout. A `BinaryLayout.FIELD_OBJECT` field is `true` if the object is there and `null` if not; the fields of an object that is not there are left out and not checked. A byte of a bool that is not `0` or `1`, a text that is no valid UTF-8 and a `BinaryLayout.FIELD_UINT64` above the largest `int` fail with `ERR_INVALID_DATA`; the line of the error is the number of the record (1-based) and the column is the offset of the field plus one.

**GDScript**
```gdscript
var reader = BinaryRecordReader.open("user://statistics.bin", layout)
reader.seek_record(5000)
var record = reader.read_record()
```

**C#**
```csharp
var reader = BinaryRecordReader.Open("user://statistics.bin", layout);
reader.SeekRecord(5000);
var record = reader.ReadRecord();
```

## Methods

| Return | Method |
|---|---|
| `void` | [close](#close)() |
| `int` | [get_record_count](#get_record_count)() const |
| `int` | [get_record_index](#get_record_index)() const |
| `DataResult` | [get_result](#get_result)() const |
| `bool` | [is_eof](#is_eof)() const |
| `bool` | [is_open](#is_open)() const |
| `BinaryRecordReader` | [open](#open)(path: String, layout: BinaryLayout) static |
| `Variant` | [read_record](#read_record)() |
| `Array` | [read_records](#read_records)(count: int) |
| `int` | [seek_record](#seek_record)(index: int) |

## Method descriptions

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
