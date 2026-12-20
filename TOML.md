# TOML

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#36](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/36) [#155](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/155) [!64](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/64) [!162](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/162) [!302](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/302) and 1 more

*Related: [Data Mapper](Data-Mapper), [Data Layout](Data-Layout), [INI](INI), [JSON](JSON), [Platforms](#errors).*

The TOML module (`modules/toml`) reads and writes records as TOML 1.0 text, without a type marker. The caller names the type. A `.toml` file also loads as a [TOML](Class-TOML) resource with its text and `data` ([Text Files](Text-Files)); `TOMLReader` and `TOMLWriter` are the reader and writer classes of this module.

<!-- toc -->
**Contents**

1\. [What a file looks like](#what-a-file-looks-like)<br>
2\. [Write and read](#write-and-read)<br>
3\. [Options](#options)<br>
4\. [Layout files](#layout-files)<br>
5\. [Errors](#errors)<br>
6\. [Measurements](#measurements)
<!-- /toc -->

## What a file looks like

| Value in your game | In the file |
|---|---|
| A list of records | one `[[name]]` table per record |
| One record alone | values at the top of the file, no table |
| A nested object | a sub-table below its record: `[items.position]` |
| A list of records inside a record | `[[items.objectives]]` |
| A value with parts (`Vector2`) | an inline table or a sub-table: `position = { x = 4, y = 2 }` |
| A list of simple values | an array: `tags = ["melee", "metal"]` |

```toml
[[quests]]
id = "first_blood"
tags = ["melee", "metal"]

[quests.reward]
gold = 50

[[quests]]
id = "survivor"
```

- Values keep their TOML type: `3` is an `int`, `["melee", "metal"]` an array. Dates and times are text.
- Without a class or a layout every value is text. With a class (`Array[Item]`) the values get the types of its variables.
- No type is written. A 0.3.2 file with `$type` or `$script`: these are unknown names.
- A null value is left out of the file. A list element that is not a record is an error (`ERR_INVALID_DATA`).
- Plain values are written before the tables, so a record never gets a value after its sub-table.

## Write and read

```gdscript
# A list of records
var quests: Array = [{"id": "first_blood", "tags": ["melee", "metal"], "reward": {"gold": 50}}, {"id": "survivor"}]
var text := TOMLSerializer.serialize(quests)
# One record alone, a value with parts
print(TOMLSerializer.serialize({"name": "Ada", "position": {"x": 4, "y": 2}}))
# Read back: without a type every value is text
var records: Array = TOMLDeserializer.deserialize(text, null)
print(records[0].reward.gold)
# A name, and a file
var options := TOMLOptions.new()
options.name = "quests"
TOMLSerializer.serialize_to_file("user://quests.toml", quests, options)
var result := TOMLDeserializer.try_deserialize(FileAccess.get_file_as_string("user://quests.toml"), null, options)
if not result.is_ok():
	print(result.get_error_message(), " at line ", result.get_error_line())
```

```csharp
var first = new Godot.Collections.Dictionary { ["id"] = "first_blood", ["tags"] = new Godot.Collections.Array { "melee", "metal" }, ["reward"] = new Godot.Collections.Dictionary { ["gold"] = 50 } };
var quests = new Godot.Collections.Array { first, new Godot.Collections.Dictionary { ["id"] = "survivor" } };
var text = TomlSerializer.Serialize(quests);
GD.Print(TomlSerializer.Serialize(new Godot.Collections.Dictionary { ["name"] = "Ada", ["position"] = new Godot.Collections.Dictionary { ["x"] = 4, ["y"] = 2 } }));
var records = TomlDeserializer.Deserialize(text, default).AsGodotArray();
GD.Print(records[0].AsGodotDictionary()["reward"]);
var options = new TomlOptions();
options.Name = "quests";
TomlSerializer.SerializeToFile("user://quests.toml", quests, options);
var result = TomlDeserializer.TryDeserialize(FileAccess.GetFileAsString("user://quests.toml"), default, options);
if (!result.IsOk())
{
    GD.Print(result.GetErrorMessage(), " at line ", result.GetErrorLine());
}
```

C++ (`TOMLWriter` / `TOMLReader`): `TOMLWriter::open(path, options)`, `write_records()`, `write_record()`, `close()`; `TOMLReader::open(path, options)`, `read_record()`, `read_records()`, `is_eof()`, `close()`.

The same code is in the test project (`minimal-test-projects/toml`, `scripts/gd/Example.gd` and `scripts/cs/Example.cs`).

## Options

| Field | Default | Meaning |
|---|---|---|
| `name` | `""` | table name: `[[items]]`; a read takes exactly that entry, a write replaces only that block |
| `blank_line` | `true` | empty line before every table except the first (Project Setting `data_files/toml/blank_line`) |
| `layout` | `null` | names and types for a read without a type |
| `build_on_worker` | `false` | `request_` calls build objects on the worker |
| `mapping` | `null` | `DataMapperOptions`: enum names, color form, name case; shared with the other formats (`data_files/mapping/*`) |

`TOMLOptions.create_from_project_settings()` fills an object with the Project Settings; `TOMLOptions.new()` has the engine defaults.

## Layout files

`serialize_to_file("user://items.toml", ...)` of typed objects also writes `items_data_layout.toml`: one record per column (`name`, `type`, `kind`, `enum_names`, `object_class`). A read without a type uses it. With `name = "items"` the file is `items.items_data_layout.toml`.

## Errors

`try_` calls return a `DataResult` and print nothing; `get_error_message()` and `get_error_line()` tell where the file failed.

| Case | Error |
|---|---|
| Text is not valid TOML 1.0 | `ERR_PARSE_ERROR`, with the line |
| A name that finds no entry in the file | `ERR_DOES_NOT_EXIST` |
| An element of a list that is not a record (Dictionary) | `ERR_INVALID_DATA` |
| A file over 256 MiB | `ERR_OUT_OF_MEMORY` |

A writer freed without `close()`, or after an error, deletes its temp file and leaves the old file as it was. Web: `request_` calls run in slices of the main thread.

## Measurements

Windows 11, AMD Ryzen 9 9900X, editor build (`target=editor`, mono, no `dev_build`), game mode, a 10 MiB file, median of 5. No exported template was measured.

| Value of the `TOML` resource | Expected | Measured |
|---|---|---|
| `load()` time | 289 ms (0.3.2 baseline) | 271 ms |
| Memory after `load()` | 155 MB (baseline 144 MB plus the 10.5 MB of kept UTF-8 text) | 158 MB |

The serializers and deserializers of this module are not measured.
