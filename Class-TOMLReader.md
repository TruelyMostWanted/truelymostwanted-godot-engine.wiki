# TOMLReader

**Inherits:** [RecordReader](Class-RecordReader) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Reads a TOML table file record by record.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Method descriptions](#method-descriptions)<br>
&emsp;3.1\. [open](#open)<br>
&emsp;3.2\. [open_buffer](#open_buffer)
<!-- /toc -->

## Description

[TOMLReader](Class-TOMLReader) reads a TOML table file, one record at a time. The records are the array tables `[[Items](https://docs.godotengine.org/en/stable/classes/class_items.html)]`, or the tables `[Items.sword]` (a record with its key in the cell `Key`), with their sub-tables. It is the format [TOMLWriter](Class-TOMLWriter) and [`DataTable.save()`](Class-DataTable#save) write. The reader cuts each record out of the file at its header line and parses only that record with [TOML](Class-TOML).

Other layouts (inline arrays, keys at the root, several tables) cannot be cut: the file is parsed once ([`RecordReader.is_streamed()`](Class-RecordReader#is_streamed) returns `false`).

**GDScript**
```gdscript
var reader = TOMLReader.open("user://items.toml")
var first_page = reader.read_records(50)
```

**C#**
```csharp
var reader = TomlReader.Open("user://items.toml");
var firstPage = reader.ReadRecords(50);
```

See [RecordReader](Class-RecordReader) for reading, seeking, errors and the whole file fallback.

See the guide [Record readers and writers](Record-Readers-And-Writers).

## Methods

| Return | Method |
|---|---|
| static TOMLReader | [open](#open)(String path, SerializerOptions options = null) |
| static TOMLReader | [open_buffer](#open_buffer)(PackedByteArray bytes, SerializerOptions options = null) |

## Method descriptions

### open

`static TOMLReader open(String path, SerializerOptions options = null)`

Opens the file at `path` and reads what comes before the first record. `options` `null` uses the defaults. Returns `null` and prints an error if the file cannot be opened or holds no table.

### open_buffer

`static TOMLReader open_buffer(PackedByteArray bytes, SerializerOptions options = null)`

Like [`open()`](#open), for a document that is already in memory, for example from a download. The bytes are kept until the reader is closed.
