# TOML

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#36](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/36)

**Inherits:** [TextFile](Class-TextFile) < [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A TOML file as a resource, with its text and its tables.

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


A `.toml` file loads as a [TOML](Class-TOML) resource. `data` is the whole file as a `Dictionary`.

The file is read when it loads. `load("a.yaml") as TOML` is `null` for a file of another format. A field `@export var x: TOML` accepts only TOML files. The text is the truth and `data` is a view of it: they always match. Typed objects come from [TOMLDeserializer](Class-TOMLDeserializer); writing comes from [TOMLSerializer](Class-TOMLSerializer); large files from [TOMLReader](Class-TOMLReader). The members `get_text()`, `set_text()`, `load()`, `save()`, `get_error_message()`, `get_error_line()` and `get_error_column()` are those of [TextFile](Class-TextFile).



**C++ (GDExtension)**

## Properties


| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `Variant` | [data](#data) | read-only |
| 0.3.3 | `String` | [text](#text) | `""` |

## Property Descriptions


### data
The whole file as a `Dictionary` in the order of the file. Dates and times are `String`s, as they are written in the file. It is read-only at every level and not stored. After a parse error, and without a text, it is `{}`. For a copy that can be changed use `duplicate(true)`.

### text
The text of the file with its comments, through `get_text()` and `set_text()`. Setting it parses the text, fills `data` and emits `changed`. It is stored, so `duplicate()` keeps it, and it is hidden in the Inspector. When the text is not valid, `get_error_message()`, `get_error_line()` (1-based, `0` = none or unknown) and `get_error_column()` tell why.

## What differs from the other formats


- **TOML 1.0:** a file that is not valid [TOML 1.0](https://toml.io/en/v1.0.0) does not load.
- **Tables:** `data["server"]["port"]` instead of `get_value("server", "port")` of 0.3.2.

## A file that does not load


- a file that is not valid TOML 1.0.

In a game, `load()` prints the error with its line and gives `null`, as for `JSON`. The editor gives the resource with its error, so you can repair the file. `load(path)` on an existing resource returns the error and sets the message; `text` and `data` stay as they were.

## Notes


- **Change a value:** make a deep copy of `data`, change it, write it with [TOMLSerializer](Class-TOMLSerializer). The new text has no comments. To keep comments, change `text` and call `save()`.
- **Saving** writes `text` unchanged. A UTF-8 byte order mark (BOM) of the file is kept; `text` does not show it, and `duplicate()` has none. A file that could not be read (for example not valid UTF-8) is never overwritten: `save()` to its path returns `ERR_FILE_CANT_WRITE` until it was read.
- **Read again in a game:** `x.load(x.resource_path)`. The editor does this after an outside edit.
- **Threads:** the text is parsed on load, so `ResourceLoader.load_threaded_request()` parses on a worker thread.
- **Export:** like `JSON`, by "Export all resources" or as a dependency of a scene. This also packs private files of this type: name them in the exclude filter of the export preset.
- **Web:** `data` makes one read-only `Dictionary` or `Array` per node of the file, and a frame stops while the file is parsed (no threads). Read large files with [TOMLReader](Class-TOMLReader).
- **Module off:** the class does not exist and `load()` fails. `FileAccess` still reads the text.

See also [TextFile](Class-TextFile), [Migrate From 0.3.2 To 0.3.3](Migrate-From-0.3.2-To-0.3.3).

## Measurements


Windows 11, AMD Ryzen 9 9900X, editor build (`target=editor`, mono, no `dev_build`), game mode, a 10 MiB file, median of 5. No exported template was measured.

| Value of the `TOML` resource | Expected | Measured |
|---|---|---|
| `load()` time | 289 ms (0.3.2 baseline) | 271 ms |
| Memory after `load()` | 155 MB (baseline 144 MB plus the 10.5 MB of kept UTF-8 text) | 158 MB |

## Example

**GDScript**

```gdscript
@export var config: TOML # Accepts only TOML files.

func _ready():
	print(config.data["server"]["port"]) # Prints 8080

	var values = config.data.duplicate(true)
	values["server"]["port"] = 9000
	TOMLSerializer.serialize_to_file("user://server.toml", values)

	var custom = TOML.new()
	if custom.load("user://server.toml") != OK:
		print("Line %d: %s" % [custom.get_error_line(), custom.get_error_message()])
```

**C#**

```csharp
[Export]
public Toml Config { get; set; } // Accepts only TOML files.

public override void _Ready()
{
	var server = Config.Data.AsGodotDictionary()["server"].AsGodotDictionary();
	GD.Print(server["port"]); // Prints 8080

	var values = Config.Data.AsGodotDictionary().Duplicate(true);
	values["server"].AsGodotDictionary()["port"] = 9000;
	TomlSerializer.SerializeToFile("user://server.toml", values);

	var custom = new Toml();
	if (custom.Load("user://server.toml") != Error.Ok)
	{
		GD.Print($"Line {custom.GetErrorLine()}: {custom.GetErrorMessage()}");
	}
}
```

**C++**

```cpp
Ref<TOML> file = ResourceLoader::get_singleton()->load("res://data/file.toml");
if (file.is_valid()) {
	Variant data = file->get_data(); // read-only
	UtilityFunctions::print(file->get_text());
} else {
	// Not a valid TOML file: load() gave null and printed the error with its line.
}
```

## Guides


- [Data File Inspector](Data-File-Inspector)
- [Migrate From 0.3.2 To 0.3.3](Migrate-From-0.3.2-To-0.3.3)
- [Text Serialization](Text-Serialization)
- [TOML](TOML)
