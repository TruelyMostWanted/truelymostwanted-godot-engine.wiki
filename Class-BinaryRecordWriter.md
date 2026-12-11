# BinaryRecordWriter

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Writes records into a binary layout file.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Method descriptions](#method-descriptions)<br>
&emsp;3.1\. [close](#close)<br>
&emsp;3.2\. [get_result](#get_result)<br>
&emsp;3.3\. [is_open](#is_open)<br>
&emsp;3.4\. [open](#open)<br>
&emsp;3.5\. [write_record](#write_record)<br>
&emsp;3.6\. [write_records](#write_records)
<!-- /toc -->

## Description

[BinaryRecordWriter](Class-BinaryRecordWriter) writes flat records as the fixed-size records of a [BinaryLayout](Class-BinaryLayout). It writes `<path>.tmp` and renames it over the file in `close`; a writer that is freed without `close`, or after an error, deletes the temp file and leaves the old file as it was. One buffer of 64 KiB and one record are in memory. The layout is copied when the file is opened.

A record is a `Dictionary` with the names of the fields as keys (any of the four cases). A field the record does not have is written as zero bytes; a key that is no field is skipped; both are counted in the warnings of `get_result`. An integer that does not fit its field and a text that holds U+0000 or is too long (without `BinaryLayout.truncate`) fail with `ERR_INVALID_DATA`; nothing is clamped. Rounding to 32 bits (a `float` in a `BinaryLayout.FIELD_FLOAT32`, the parts of a vector or color) is accepted; a finite value that is too large for 32 bits fails. For a `BinaryLayout.FIELD_OBJECT` field the value is `true` (the object is there) or `false` and `null`; the fields of an object that is not there are written as zero bytes.

**GDScript**
```gdscript
var writer = BinaryRecordWriter.open("user://statistics.bin", layout)
writer.write_record({ "id": "kills", "score": 3 })
writer.close()
```

**C#**
```csharp
var writer = BinaryRecordWriter.Open("user://statistics.bin", layout);
writer.WriteRecord(new Godot.Collections.Dictionary { { "id", "kills" }, { "score", 3 } });
writer.Close();
```

## Methods

| Return | Method |
|---|---|
| `int` | [close](#close)() |
| `DataResult` | [get_result](#get_result)() const |
| `bool` | [is_open](#is_open)() const |
| `BinaryRecordWriter` | [open](#open)(path: String, layout: BinaryLayout) static |
| `int` | [write_record](#write_record)(record: Variant) |
| `int` | [write_records](#write_records)(records: Array) |

## Method descriptions

### close
Writes what is left and renames the temp file over the file. Returns the first error of the writer, or `OK`.

### get_result
Returns the state of the writer: the first error, or `OK`, and the warnings.

### is_open
Returns `true` if the file is open for writing.

### open
Opens the temp file of `path` for writing. Always returns a writer; after a failed open `is_open` is `false` and `get_result` holds the error.

### write_record
Writes one record, a `Dictionary`. Returns the first error of the writer, or `OK`. After an error every call returns it and the file is not changed.

### write_records
Writes the records of `records` one after the other. Stops at the first error.
