# YAMLWriter

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#537](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/537) [!560](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/560)

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Writes a YAML file record by record. Guide: [YAML](YAML).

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

- Writes the sequence of a YAML file through a 64 KiB buffer, in block style with `YAMLOptions.indent_width` spaces.
- Never writes tags, anchors, merge keys, its own comments, `---` or inline style.
- `null` leaves the name of a record out. An empty list is `[]`, an empty record `{}`.
- A text that would read back as a number, `true`, `null` or `yes` is quoted.
- Writes `<path>.tmp` and renames it on `close()`. A writer freed without `close()`, or after an error, deletes the temp file and leaves an old file untouched.
- With `YAMLOptions.name`, the other top entries of an existing file are copied line by line with their `#` comments; the entry of that name is replaced in place (the comment lines above `name:` stay); a new one is appended.
- The write fails with `ERR_INVALID_DATA` and the old file stays untouched if the old file is no valid YAML, has more than one document, has a top mapping in inline style or a top that is no mapping, or holds an anchor inside the replaced entry.
- Writing to `res://` in an exported game fails with `ERR_FILE_CANT_WRITE`.

```cpp
Ref<YAMLWriter> writer = YAMLWriter::open("user://statistics.yaml");
writer->write_record(Dictionary({ { "id", "kills" }, { "value", 3 } }));
writer->close();
```

## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.0 | `int` (Error) | `close()` |
| 0.3.0 | `YAMLWriter` | `open(path: String, options: YAMLOptions = null)` static |
| 0.3.0 | `int` (Error) | `write_record(record: Variant)` |
| 0.3.0 | `int` (Error) | `write_records(records: Array)` |

## Method Descriptions

- `open(path, options)`: a failed open shows in `close()`. `null` options use the Project Settings.
- `write_record(record)`: returns `OK` or the first error.
- `write_records(records)`: writes every element as a record.
- `close()`: finishes the file and renames the temp file. Returns `OK` or the first error.

## Measurements

Not measured yet: the baseline comes first.

## Example

**GDScript**
```gdscript
var writer := YAMLWriter.open("user://statistics.yaml")
writer.write_record({"id": "kills", "value": 3})
writer.close()
```

**C#**
```csharp
var writer = YamlWriter.Open("user://statistics.yaml");
writer.WriteRecord(new Godot.Collections.Dictionary { { "id", "kills" }, { "value", 3 } });
writer.Close();
```

## Guides

- [Keep Comments When Writing YAML](Keep-Comments-YAML)
