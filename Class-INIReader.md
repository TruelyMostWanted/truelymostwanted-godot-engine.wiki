# INIReader

**Inherits:** [RecordReader](Class-RecordReader) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Reads an INI table file record by record.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Method descriptions](#method-descriptions)<br>
&emsp;3.1\. [open](#open)<br>
&emsp;3.2\. [open_buffer](#open_buffer)
<!-- /toc -->

## Description

[INIReader](Class-INIReader) reads an INI table file, one section at a time. The records are the sections of the table: `[Items.0]` and `[Items.1]` (the numbered rows of a table, the prefix `Items` is the table name), or `[Items.sword]` (a record with its key in the cell `Key`). The sub-sections `[Items.0.Stats]` of a record are nested cells ([Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html)) of the record. Values are read as `ConfigFile.get_value()` does (`SerializerOptions.INI_VALUE_SYNTAX_GODOT_VARIANT`) or as plain text (`SerializerOptions.INI_VALUE_SYNTAX_PLAIN`), see [`SerializerOptions.ini_value_style`](Class-SerializerOptions#ini_value_style). The format is the one [INIWriter](Class-INIWriter) and [`DataTable.save()`](Class-DataTable#save) write.

On open the reader scans the section lines once (bytes only) to find the table name and to see whether the sections of a record stay together; then it reads one section at a time. If the sections of a record are spread over the file, the file is parsed once ([`RecordReader.is_streamed()`](Class-RecordReader#is_streamed) returns `false`).

**GDScript**
```gdscript
var reader = INIReader.open("user://items.ini")
while not reader.is_eof():
	var record = reader.read_record()
	print(record["Name"])
```

**C#**
```csharp
var reader = IniReader.Open("user://items.ini");
while (!reader.IsEof())
{
    var record = reader.ReadRecord();
    GD.Print(record["Name"]);
}
```

See [RecordReader](Class-RecordReader) for reading, seeking, errors and the whole file fallback.

See the guide [Record readers and writers](Record-Readers-And-Writers).

## Methods

| Return | Method |
|---|---|
| static INIReader | [open](#open)(String path, SerializerOptions options = null) |
| static INIReader | [open_buffer](#open_buffer)(PackedByteArray bytes, SerializerOptions options = null) |

## Method descriptions

### open

`static INIReader open(String path, SerializerOptions options = null)`

Opens the file at `path` and reads what comes before the first record. `options` `null` uses the defaults. Returns `null` and prints an error if the file cannot be opened or holds no table.

### open_buffer

`static INIReader open_buffer(PackedByteArray bytes, SerializerOptions options = null)`

Like [`open()`](#open), for a document that is already in memory, for example from a download. The bytes are kept until the reader is closed.
