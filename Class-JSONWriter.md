# JSONWriter

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#537](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/537) [!560](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/560)

**Inherits:** RecordWriter < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Writes a JSON table file record by record.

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

[JSONWriter](Class-JSONWriter) writes a JSON file: an array of objects, or an object of objects keyed by the key column (`RecordWriter.set_key_column()`); under the table name with [`JSON.root_key`](Class-JSON#root_key). Each record is written with [`JSON.stringify()`](Class-JSON#stringify) and the indentation of [`JSON.indent`](Class-JSON#indent). With `SerializerOptions.sort_keys` the keys of a record are sorted; the records stay in the order they are written. JSON has no comments: `RecordWriter.write_comment()` returns `ERR_UNAVAILABLE`.



See RecordWriter for the writing methods, the temporary file and errors.

See the guide [Record readers and writers](Text-Serialization).

## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.0 | static JSONWriter | [open](#open)(String path, SerializerOptions options = null) |
| 0.3.0 | static JSONWriter | [open_buffer](#open_buffer)(SerializerOptions options = null) |

## Method Descriptions

### open

`static JSONWriter open(String path, SerializerOptions options = null)`

Opens `path` for writing. The records go to `path.tmp`; `RecordWriter.close()` replaces the file at `path` with it. `options` `null` uses the defaults. Returns `null` and prints an error if the file cannot be opened.

### open_buffer

`static JSONWriter open_buffer(SerializerOptions options = null)`

Opens a writer that keeps the output in memory: read it with `RecordWriter.get_text()` or `RecordWriter.get_buffer()` after `RecordWriter.close()`.

## Example
**GDScript**

```gdscript
var writer = JSONWriter.open("user://items.json")
writer.write_record({"Name": "Sword", "Level": 3})
writer.close()
```

**C#**

```csharp
var writer = JsonWriter.Open("user://items.json");
writer.WriteRecord(new Godot.Collections.Dictionary { { "Name", "Sword" }, { "Level", 3 } });
writer.Close();
```

## Guides

- No guide yet.

