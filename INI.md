# INI

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#73](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/73)

*Related: [Data Mapper](Data-Mapper), [Data Layout](Data-Layout), [JSON](JSON), [CSV](CSV), [Platforms](#errors).*

The INI module (`modules/ini`) reads and writes INI files without a type marker. The caller names the type. An `.ini` file also loads as an [INI](Class-INI) resource ([Text Files](Text-Files)). Every value of it is text; Godot values (`Vector2(1, 2)`) and encrypted files stay with `ConfigFile`.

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
| A list of records | one numbered section per record: `[0]`, `[1]` |
| One record alone | keys without a section |
| A nested object | a section below its record: `[0/reward]` |
| A list inside a record | numbered sections: `[0/objectives/0]` |
| A value with parts (`Vector2`) | dotted keys: `position.x=4` |
| A list of simple values | one text: `tags=melee,metal` |

```ini
[0]
id=first_blood
tags=melee,metal
position.x=4
position.y=2

[0/reward]
gold=50

[1]
id=survivor
```

- Text is plain. Quotes appear only where needed: outer spaces, a line break, a `"`, or a value that starts with `;` or `#`. Keys and labels are quoted when they hold `=`, `[`, `]`, `/` or `.`.
- `;` and `#` at the start of a line are comments. A comment is never read inside a value (`#c0c0c8ff` stays a color).
- Without a class or a layout every value is text. With a class (`Array[Item]`) the values get the types of its variables.
- No `$type` is written. A 0.3.2 file with `$type`, `$script` or `$format_version`: these are unknown names.
- A file without sections is one record. Rename a 0.3.2 `.cfg` data file to `.ini`.
- Comments survive only where text is copied (other sections of a named write). A replaced block and a write of the whole file drop them.

## Write and read

```gdscript
# A list of records
var quests: Array = [{"id": "first_blood", "tags": ["melee", "metal"], "reward": {"gold": 50}}, {"id": "survivor"}]
var text := INISerializer.serialize(quests)
# One record alone, a value with parts
print(INISerializer.serialize({"name": "Ada", "position": {"x": 4, "y": 2}}))
# Read back: without a type every value is text
var records: Array = INIDeserializer.deserialize(text, null)
print(records[0].reward.gold)
# A name, and a file
var options := INIOptions.new()
options.name = "quests"
INISerializer.serialize_to_file("user://quests.ini", quests, options)
var result := INIDeserializer.try_deserialize(FileAccess.get_file_as_string("user://quests.ini"), null, options)
if not result.is_ok():
	print(result.get_error_message(), " at line ", result.get_error_line())
```

```csharp
var first = new Godot.Collections.Dictionary { ["id"] = "first_blood", ["tags"] = new Godot.Collections.Array { "melee", "metal" }, ["reward"] = new Godot.Collections.Dictionary { ["gold"] = 50 } };
var quests = new Godot.Collections.Array { first, new Godot.Collections.Dictionary { ["id"] = "survivor" } };
var text = IniSerializer.Serialize(quests);
GD.Print(IniSerializer.Serialize(new Godot.Collections.Dictionary { ["name"] = "Ada", ["position"] = new Godot.Collections.Dictionary { ["x"] = 4, ["y"] = 2 } }));
var records = IniDeserializer.Deserialize(text, default).AsGodotArray();
GD.Print(records[0].AsGodotDictionary()["reward"]);
var options = new IniOptions();
options.Name = "quests";
IniSerializer.SerializeToFile("user://quests.ini", quests, options);
var result = IniDeserializer.TryDeserialize(FileAccess.GetFileAsString("user://quests.ini"), default, options);
if (!result.IsOk())
{
    GD.Print(result.GetErrorMessage(), " at line ", result.GetErrorLine());
}
```

C++ (`INIWriter` / `INIReader`): `INIWriter::open_text()`, `write_document()`, `INIReader::open_text()`, `read_entry()`.

The same code is in the test project (`minimal-test-projects/ini`, `Example.gd` and `Example.cs`).

## Options

| Field | Default | Meaning |
|---|---|---|
| `name` | `""` | list name: `[items/0]`; a read takes exactly that list, a write replaces only that block |
| `blank_line` | `true` | empty line before every section except the first (Project Setting `data_files/ini/blank_line`) |
| `layout` | `null` | names and types for a read without a type |
| `build_on_worker` | `false` | `request_` calls build objects on the worker |
| `mapping` | `null` | never null: setting `null` gives fresh default options (`DataMapperOptions`: enum names, color form, name case) |

## Layout files

`serialize_to_file("user://items.ini", ...)` of typed objects also writes `items_data_layout.ini`: one record per column (`name`, `type`, `kind`, `enum_names`, `object_class`). A read without a type uses it. With `name = "items"` the file is `items.items_data_layout.ini`.

## Errors

`try_` calls return a `DataResult`. A section twice: `ERR_INVALID_DATA`; a sub-section away from its record: `ERR_PARSE_ERROR`; a name that finds no section: `ERR_DOES_NOT_EXIST`; one record above 16 MiB: `ERR_OUT_OF_MEMORY`. Web: `request_` calls run in slices of the main thread.

## Measurements

Windows 11, AMD Ryzen 9 9900X, editor build (`target=editor`, mono, no `dev_build`), game mode, a 10 MiB file, median of 5. No exported template was measured.

| Value of the `INI` resource | Expected | Measured |
|---|---|---|
| `load()` time | 1162 ms (0.3.2 baseline) | 731 ms |
| Memory after `load()` | 188 MB (baseline 177 MB plus the 10.5 MB of kept UTF-8 text) | 212 MB |

The serializers and deserializers of this module are not measured.
