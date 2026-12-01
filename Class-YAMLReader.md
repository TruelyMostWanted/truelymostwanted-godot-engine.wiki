# YAMLReader

**Inherits:** [RecordReader](Class-RecordReader) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Reads a YAML table file record by record.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Method descriptions](#method-descriptions)<br>
&emsp;3.1\. [open](#open)<br>
&emsp;3.2\. [open_buffer](#open_buffer)
<!-- /toc -->

## Description

[YAMLReader](Class-YAMLReader) reads a YAML table file, one record at a time. The table is a block sequence of mappings at the root, or a block sequence or a mapping of mappings under one root key (`Items:`); the key of each entry of a mapping becomes the cell `Key`. It is the format [YAMLWriter](Class-YAMLWriter) and [`DataTable.save()`](Class-DataTable#save) write. The reader cuts each record out of the file by its indentation and parses only that record with [YAML](Class-YAML).

Other layouts (flow style, several root keys or documents) cannot be cut: the file is parsed once ([`RecordReader.is_streamed()`](Class-RecordReader#is_streamed) returns `false`).

**GDScript**
```gdscript
var reader = YAMLReader.open("user://items.yaml")
var first_page = reader.read_records(50)
```

**C#**
```csharp
var reader = YamlReader.Open("user://items.yaml");
var firstPage = reader.ReadRecords(50);
```

See [RecordReader](Class-RecordReader) for reading, seeking, errors and the whole file fallback.

See the guide [Record readers and writers](Record-Readers-And-Writers).

## Methods

| Return | Method |
|---|---|
| static YAMLReader | [open](#open)(String path, SerializerOptions options = null) |
| static YAMLReader | [open_buffer](#open_buffer)(PackedByteArray bytes, SerializerOptions options = null) |

## Method descriptions

### open

`static YAMLReader open(String path, SerializerOptions options = null)`

Opens the file at `path` and reads what comes before the first record. `options` `null` uses the defaults. Returns `null` and prints an error if the file cannot be opened or holds no table.

### open_buffer

`static YAMLReader open_buffer(PackedByteArray bytes, SerializerOptions options = null)`

Like [`open()`](#open), for a document that is already in memory, for example from a download. The bytes are kept until the reader is closed.
