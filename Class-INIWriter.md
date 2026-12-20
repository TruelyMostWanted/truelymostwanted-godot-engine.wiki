# INIWriter

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#537](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/537) [!560](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/560)

**Inherits:** RecordWriter < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Writes an INI table file record by record.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Method Descriptions](#method-descriptions)<br>
&emsp;3.1\. [open](#open)<br>
&emsp;3.2\. [open_buffer](#open_buffer)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description

[INIWriter](Class-INIWriter) writes an INI file with one section per record: `[Items.0]`, `[Items.1]`, ... (the table name and the record number), or `[Items.sword]` with a key column. Nested [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) cells become sub-sections. The values are written as plain text or as [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html) syntax ([`INI.value_style`](Class-INI#value_style)); [`INI.list_separator`](Class-INI#list_separator) is the separator between the table name and the record number. With `SerializerOptions.sort_keys` the keys of a section are sorted; the records stay in the order they are written. `RecordWriter.write_comment()` writes a `; text` line.

See RecordWriter for the writing methods, the temporary file and errors.

See the guide [Record readers and writers](Text-Serialization).

## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.0 | static INIWriter | [open](#open)(String path, SerializerOptions options = null) |
| 0.3.0 | static INIWriter | [open_buffer](#open_buffer)(SerializerOptions options = null) |

## Method Descriptions

### open

`static INIWriter open(String path, SerializerOptions options = null)`

Opens `path` for writing. The records go to `path.tmp`; `RecordWriter.close()` replaces the file at `path` with it. `options` `null` uses the defaults. Returns `null` and prints an error if the file cannot be opened.

### open_buffer

`static INIWriter open_buffer(SerializerOptions options = null)`

Opens a writer that keeps the output in memory: read it with `RecordWriter.get_text()` or `RecordWriter.get_buffer()` after `RecordWriter.close()`.

## Example

**GDScript**
```gdscript
var writer = INIWriter.open("user://items.ini")
writer.set_table_name("Items")
writer.write_comment("Generated")
writer.write_record({"Name": "Sword", "Level": 3})
writer.close()
```

**C#**
```csharp
var writer = IniWriter.Open("user://items.ini");
writer.SetTableName("Items");
writer.WriteComment("Generated");
writer.WriteRecord(new Godot.Collections.Dictionary { { "Name", "Sword" }, { "Level", 3 } });
writer.Close();
```

## Guides

- No guide yet.
