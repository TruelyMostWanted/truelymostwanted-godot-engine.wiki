# INI

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#73](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/73)

**Inherits:** [TextFile](Class-TextFile) < [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

An INI file as a resource, with its text and its sections.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Property Descriptions](#property-descriptions)<br>
&emsp;3.1\. [data](#data)<br>
&emsp;3.2\. [text](#text)<br>
4\. [What differs from the other formats](#what-differs-from-the-other-formats)<br>
5\. [A file that does not load](#a-file-that-does-not-load)<br>
6\. [Notes](#notes)<br>
7\. [Measurements](#measurements)<br>
8\. [Example](#example)<br>
9\. [Guides](#guides)
<!-- /toc -->

## Description

An `.ini` file loads as an [INI](Class-INI) resource. `data` is the whole file as a `Dictionary`. INI has no types, so every value is a `String`; typed values come from [INIDeserializer](Class-INIDeserializer).

The file is read when it loads. `load("a.yaml") as INI` is `null` for a file of another format. A field `@export var x: INI` accepts only INI files. The text is the truth and `data` is a view of it: they always match. Typed objects come from [INIDeserializer](Class-INIDeserializer); writing comes from [INISerializer](Class-INISerializer); large files from [INIReader](Class-INIReader). The members `get_text()`, `set_text()`, `load()`, `save()`, `get_error_message()`, `get_error_line()` and `get_error_column()` are those of [TextFile](Class-TextFile).

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `Variant` | [data](#data) | read-only |
| 0.3.3 | `String` | [text](#text) | `""` |

## Property Descriptions

### data
The whole file as a `Dictionary` in the order of the file. Keys before the first section are at the top. It is read-only at every level and not stored. After a parse error, and without a text, it is `{}`. For a copy that can be changed use `duplicate(true)`.

### text
The text of the file with its comments, through `get_text()` and `set_text()`. Setting it parses the text, fills `data` and emits `changed`. It is stored, so `duplicate()` keeps it, and it is hidden in the Inspector. When the text is not valid, `get_error_message()`, `get_error_line()` (1-based, `0` = none or unknown) and `get_error_column()` tell why.

## What differs from the other formats

- **Nesting:** `/` in the name of a section and `.` in a key nest: `window.width=800` in `[video]` is `data["video"]["window"]["width"]`.
- **Lists:** `[items/0]`, `[items/1]` become an `Array`. A top section `[0]` stays the key `"0"`.
- **Values:** all are `String`. Values of Godot such as `Vector2(1, 2)` and encrypted files are the job of `ConfigFile`.

## A file that does not load

- a name that is a value and a section (`size=1` beside `size.x=2`),
- a list that skips an index (`[items/1]` without `[items/0]`),
- an empty name as in `[res://a]`,
- a value over several lines.

In a game, `load()` prints the error with its line and gives `null`, as for `JSON`. The editor gives the resource with its error, so you can repair the file. `load(path)` on an existing resource returns the error and sets the message; `text` and `data` stay as they were.

## Notes

- **Section `[Audiobus.Music]`:** it is one record with that label. Write `[Audiobus/Music]` to put it below `Audiobus`.
- **Settings files:** INI text of settings and localization catalogs is unchanged, no byte differs.
- **Change a value:** make a deep copy of `data`, change it, write it with [INISerializer](Class-INISerializer). The new text has no comments. To keep comments, change `text` and call `save()`.
- **Saving** writes `text` unchanged. A UTF-8 byte order mark (BOM) of the file is kept; `text` does not show it, and `duplicate()` has none. A file that could not be read (for example not valid UTF-8) is never overwritten: `save()` to its path returns `ERR_FILE_CANT_WRITE` until it was read.
- **Read again in a game:** `x.load(x.resource_path)`. The editor does this after an outside edit.
- **Threads:** the text is parsed on load, so `ResourceLoader.load_threaded_request()` parses on a worker thread.
- **Export:** like `JSON`, by "Export all resources" or as a dependency of a scene. This also packs private files of this type: name them in the exclude filter of the export preset.
- **Web:** `data` makes one read-only `Dictionary` or `Array` per node of the file, and a frame stops while the file is parsed (no threads). Read large files with [INIReader](Class-INIReader).
- **Module off:** the class does not exist and `load()` fails. `FileAccess` still reads the text.

See also [TextFile](Class-TextFile), [Migrate From 0.3.2 To 0.3.3](Migrate-From-0.3.2-To-0.3.3).

## Measurements

Windows 11, AMD Ryzen 9 9900X, editor build (`target=editor`, mono, no `dev_build`), game mode, a 10 MiB file, median of 5. No exported template was measured.

| Value of the `INI` resource | Expected | Measured |
|---|---|---|
| `load()` time | 1162 ms (0.3.2 baseline) | 731 ms |
| Memory after `load()` | 188 MB (baseline 177 MB plus the 10.5 MB of kept UTF-8 text) | 212 MB |

## Example

**GDScript**
```gdscript
@export var config: INI # Accepts only INI files.

func _ready():
	print(config.data["video"]["width"].to_int()) # Prints 800

	var values = config.data.duplicate(true)
	values["video"]["width"] = 1280
	INISerializer.serialize_to_file("user://config.ini", values)
```

**C#**
```csharp
[Export]
public Ini Config { get; set; } // Accepts only INI files.

public override void _Ready()
{
	var video = Config.Data.AsGodotDictionary()["video"].AsGodotDictionary();
	GD.Print(video["width"].AsString().ToInt()); // Prints 800

	var values = Config.Data.AsGodotDictionary().Duplicate(true);
	values["video"].AsGodotDictionary()["width"] = 1280;
	IniSerializer.SerializeToFile("user://config.ini", values);
}
```

**C++ (GDExtension)**
```cpp
Ref<INI> file = ResourceLoader::get_singleton()->load("res://data/file.ini");
if (file.is_valid()) {
	Variant data = file->get_data(); // read-only
	UtilityFunctions::print(file->get_text());
} else {
	// Not a valid INI file: load() gave null and printed the error with its line.
}
```

## Guides

- [Data File Inspector](Data-File-Inspector)
- [Files, formats and loading](Files-Formats-And-Loading)
- [INI](INI)
- [Migrate From 0.3.2 To 0.3.3](Migrate-From-0.3.2-To-0.3.3)
- [Text Serialization](Text-Serialization)
