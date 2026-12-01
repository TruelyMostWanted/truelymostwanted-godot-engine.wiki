# TOMLWriter

**Inherits:** [RecordWriter](Class-RecordWriter) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Writes a TOML table file record by record.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Method descriptions](#method-descriptions)<br>
&emsp;3.1\. [open](#open)<br>
&emsp;3.2\. [open_buffer](#open_buffer)
<!-- /toc -->

## Description

[TOMLWriter](Class-TOMLWriter) writes a TOML file: `[[Items](https://docs.godotengine.org/en/stable/classes/class_items.html)]` tables, or `[Items.sword]` tables with a key column ([`RecordWriter.set_key_column()`](Class-RecordWriter#set_key_column)). Each record is emitted by [TOML](Class-TOML) the same way as in a whole document. TOML has no null: cells that are `null` are left out. [`RecordWriter.write_comment()`](Class-RecordWriter#write_comment) writes a `# text` line.

**GDScript**
```gdscript
var writer = TOMLWriter.open("user://items.toml")
writer.write_record({"Name": "Sword", "Level": 3})
writer.close()
```

**C#**
```csharp
var writer = TomlWriter.Open("user://items.toml");
writer.WriteRecord(new Godot.Collections.Dictionary { { "Name", "Sword" }, { "Level", 3 } });
writer.Close();
```

See [RecordWriter](Class-RecordWriter) for the writing methods, the temporary file and errors.

See the guide [Record readers and writers](Record-Readers-And-Writers).

## Methods

| Return | Method |
|---|---|
| static TOMLWriter | [open](#open)(String path, SerializerOptions options = null) |
| static TOMLWriter | [open_buffer](#open_buffer)(SerializerOptions options = null) |

## Method descriptions

### open

`static TOMLWriter open(String path, SerializerOptions options = null)`

Opens `path` for writing. The records go to `path.tmp`; [`RecordWriter.close()`](Class-RecordWriter#close) replaces the file at `path` with it. `options` `null` uses the defaults. Returns `null` and prints an error if the file cannot be opened.

### open_buffer

`static TOMLWriter open_buffer(SerializerOptions options = null)`

Opens a writer that keeps the output in memory: read it with [`RecordWriter.get_text()`](Class-RecordWriter#get_text) or [`RecordWriter.get_buffer()`](Class-RecordWriter#get_buffer) after [`RecordWriter.close()`](Class-RecordWriter#close).
