# JSONReader

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#537](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/537) [!560](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/560)

**Inherits:** RecordReader < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Reads a JSON table file record by record.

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

[JSONReader](Class-JSONReader) reads a JSON table file, one object at a time. The table is an array of objects, or an object of objects (a dictionary of records: the key of each entry becomes the cell `Key`), at the root or under one root key (see [`JSON.root_key`](Class-JSON#root_key)). It is the format [JSONWriter](Class-JSONWriter) and [`DataTable.save()`](Class-DataTable#save) write.

On open the reader scans the root entries once (bytes only) to choose the table the same way [`DataTable.load()`](Class-DataTable#load) does; then it cuts one object at a time out of the file and parses only that object with [JSON](Class-JSON). A document that holds no list of records is an error (`ERR_INVALID_DATA`).



See RecordReader for reading, seeking, errors and the whole file fallback.

See the guide [Record readers and writers](Text-Serialization).

## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.0 | static JSONReader | [open](#open)(String path, SerializerOptions options = null) |
| 0.3.0 | static JSONReader | [open_buffer](#open_buffer)(PackedByteArray bytes, SerializerOptions options = null) |

## Method Descriptions

### open

`static JSONReader open(String path, SerializerOptions options = null)`

Opens the file at `path` and reads what comes before the first record. `options` `null` uses the defaults. Returns `null` and prints an error if the file cannot be opened or holds no table.

### open_buffer

`static JSONReader open_buffer(PackedByteArray bytes, SerializerOptions options = null)`

Like [`open()`](#open), for a document that is already in memory, for example from a download. The bytes are kept until the reader is closed.

## Example
**GDScript**

```gdscript
var reader = JSONReader.open("user://items.json")
print(reader.get_table_name()) # "Items" for {"Items": [ ... ]}.
var records = reader.read_records(100)
```

**C#**

```csharp
var reader = JsonReader.Open("user://items.json");
GD.Print(reader.GetTableName()); // "Items" for {"Items": [ ... ]}.
var records = reader.ReadRecords(100);
```

## Guides

- No guide yet.

