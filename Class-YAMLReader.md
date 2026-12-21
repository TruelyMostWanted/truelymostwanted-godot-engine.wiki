# YAMLReader

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#537](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/537) [!560](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/560)

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Reads a YAML file record by record. Guide: [YAML](YAML).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Method Descriptions](#method-descriptions)<br>
4\. [Measurements](#measurements)<br>
5\. [Example](#example)<br>
6\. [Guides](#guides)
<!-- /toc -->

## Description

- Reads the top sequence, or the sequence under `YAMLOptions.name`, one record at a time. The first document is read; `read_documents()` gives all of them.
- Only `true` and `false` are booleans; only `null`, `~` and an empty value are `null`. `yes`, `on`, `True` are text.
- Tags are ignored, one warning per tag. Anchors and aliases are read; an alias is a copy. Merge keys `<<` are read.
- `open()` always returns a reader. After a failed open, `is_open()` is `false` and `get_result()` holds the error.
- After an error, `read_record()` returns `null` and `is_eof()` is `true`.

```cpp
Ref<YAMLReader> reader = YAMLReader::open("user://statistics.yaml");
while (!reader->is_eof()) {
	Dictionary record = reader->read_record();
}
reader->close();
```

## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.0 | `void` | `close()` |
| 0.3.0 | `int` | `get_line()` |
| 0.3.3 | `DataResult` | `get_result()` |
| 0.3.0 | `bool` | `is_eof()` |
| 0.3.0 | `bool` | `is_open()` |
| 0.3.0 | `YAMLReader` | `open(path: String, options: YAMLOptions = null)` static |
| 0.3.3 | `Array` | `read_documents()` |
| 0.3.0 | `Variant` | `read_record()` |
| 0.3.0 | `Array` | `read_records()` |

## Method Descriptions

- `open(path, options)`: `null` options use the Project Settings.
- `get_line()`: 1-based line of the last error, `0` without one.
- `get_result()`: error with line and column, and the warnings. The result never has a value.
- `read_documents()`: all documents as plain values; `YAMLOptions.name` and `YAMLOptions.layout` are not applied. Works only before any record is read; otherwise it returns an empty array and `get_result()` holds `ERR_UNAVAILABLE`.
- `read_record()`: next record as plain values, or `null` at the end and after an error.
- `close()`: closes the file.

## Measurements

Not measured yet: the baseline comes first.

## Example

**GDScript**
```gdscript
var reader := YAMLReader.open("user://statistics.yaml")
while not reader.is_eof():
	var record: Dictionary = reader.read_record()
reader.close()
```

**C#**
```csharp
var reader = YamlReader.Open("user://statistics.yaml");
while (!reader.IsEof())
{
    var record = (Godot.Collections.Dictionary)reader.ReadRecord();
}
reader.Close();
```

## Guides

- [Binary table format](Binary-Table-Format)
- [Large data tables](Large-Data-Tables)
