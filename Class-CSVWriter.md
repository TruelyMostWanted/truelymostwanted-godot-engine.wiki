# CSVWriter

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#537](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/537) [!560](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/560)

**Inherits:** RecordWriter < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Writes a CSV table file record by record.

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

[CSVWriter](Class-CSVWriter) writes a CSV file ([RFC 4180](https://www.rfc-editor.org/rfc/rfc4180), UTF-8): a header row with the column names (see [`CSV.headers`](Class-CSV#headers)), then one line per record. The delimiter comes from [`CSV.delimiter`](Class-CSV#delimiter). An absent cell is an empty field; an empty text is `""`, so the reader can tell them apart. The header is written with the first record: after it, a record with a field that is no column is an error. CSV has no comments: `RecordWriter.write_comment()` returns `ERR_UNAVAILABLE`.

See RecordWriter for the writing methods, the temporary file and errors.

See the guide [Record readers and writers](Text-Serialization).

## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.0 | static CSVWriter | [open](#open)(String path, SerializerOptions options = null, CSV format = null) |
| 0.3.0 | static CSVWriter | [open_buffer](#open_buffer)(SerializerOptions options = null, CSV format = null) |

## Method Descriptions

### open

`static CSVWriter open(String path, SerializerOptions options = null, CSV format = null)`

Opens `path` for writing. The records go to `path.tmp`; `RecordWriter.close()` replaces the file at `path` with it. `options` `null` uses the defaults. Returns `null` and prints an error if the file cannot be opened.

### open_buffer

`static CSVWriter open_buffer(SerializerOptions options = null, CSV format = null)`

Opens a writer that keeps the output in memory: read it with `RecordWriter.get_text()` or `RecordWriter.get_buffer()` after `RecordWriter.close()`.

## Example

**GDScript**
```gdscript
var writer = CSVWriter.open("user://items.csv")
writer.write_record({"Name": "Sword", "Level": 3})
writer.write_record({"Name": "Shield", "Level": 5})
writer.close()
```

**C#**
```csharp
var writer = CsvWriter.Open("user://items.csv");
writer.WriteRecord(new Godot.Collections.Dictionary { { "Name", "Sword" }, { "Level", 3 } });
writer.WriteRecord(new Godot.Collections.Dictionary { { "Name", "Shield" }, { "Level", 5 } });
writer.Close();
```

## Guides

- [Files, formats and loading](Files-Formats-And-Loading)
