# BinaryRecordWriter

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Writes records into a binary layout file.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Planned changes](#planned-changes)<br>
3\. [Methods](#methods)<br>
4\. [Method descriptions](#method-descriptions)<br>
&emsp;4.1\. [close](#close)<br>
&emsp;4.2\. [get_result](#get_result)<br>
&emsp;4.3\. [is_open](#is_open)<br>
&emsp;4.4\. [open](#open)<br>
&emsp;4.5\. [write_record](#write_record)<br>
&emsp;4.6\. [write_records](#write_records)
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
var writer = BinaryRecordWriter.Open(path: "user://statistics.bin", layout: layout);
writer.WriteRecord(record: new Godot.Collections.Dictionary { { "id", "kills" }, { "score", 3 } });
writer.Close();
```

## Planned changes

> **Status:** 🟡 Planned · Contract: [#1106](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1106) · Version: 0.4.0

- **Does:** writes records step by step, in the order the layout names.
- **Does not:** choose the order. That is `order` of [BinaryLayout](Class-BinaryLayout#planned-changes).

No new call. With `BinaryLayout.ORDER_FIELDS` the calls behave like this:

| Call | Behaviour |
|---|---|
| `open()` | A block of more than 64 MiB fails with `ERR_OUT_OF_MEMORY`. The message names `records_per_block`. |
| `write_record()` | Collects the record. When `records_per_block` records are there, the block goes to the temp file. |
| `close()` | Writes the last, shorter block and puts the file in place. |

- Memory: one block. With the default of 4096 records of 117 bytes that is 479 KB.
- A wrong value stops the writer as before, with the number of the record. The old file stays.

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
