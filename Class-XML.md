# XML

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#73](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/73)

**Inherits:** [TextFile](Class-TextFile) < [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

An XML file as a resource, with its text and its elements.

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

An `.xml` file loads as an [XML](Class-XML) resource. `data` is the root element as a `Dictionary`. Typed values come from [XMLDeserializer](Class-XMLDeserializer).

The file is read when it loads. `load("a.yaml") as XML` is `null` for a file of another format. A field `@export var x: XML` accepts only XML files. The text is the truth and `data` is a view of it: they always match. Typed objects come from [XMLDeserializer](Class-XMLDeserializer); writing comes from [XMLSerializer](Class-XMLSerializer); large files from [XMLReader](Class-XMLReader). The members `get_text()`, `set_text()`, `load()`, `save()`, `get_error_message()`, `get_error_line()` and `get_error_column()` are those of [TextFile](Class-TextFile).

**C++ (GDExtension)**
```cpp
Ref<XML> file = ResourceLoader::get_singleton()->load("res://data/file.xml");
if (file.is_valid()) {
	Variant data = file->get_data(); // read-only
	UtilityFunctions::print(file->get_text());
} else {
	// Not a valid XML file: load() gave null and printed the error with its line.
}
```

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `Variant` | [data](#data) | read-only |
| 0.3.3 | `String` | [text](#text) | `""` |

## Property Descriptions

### data
The root element as a `Dictionary` with the keys `name`, `attributes` (name to `String`), `children` (child elements and the texts between them, in the order of the file; a text is a `String`) and `text` (the texts of the element in one `String`). It is read-only at every level and not stored. After a parse error, and without a text, it is `{}`. For a copy that can be changed use `duplicate(true)`.

### text
The text of the file with its comments, through `get_text()` and `set_text()`. Setting it parses the text, fills `data` and emits `changed`. It is stored, so `duplicate()` keeps it, and it is hidden in the Inspector. When the text is not valid, `get_error_message()`, `get_error_line()` (1-based, `0` = none or unknown) and `get_error_column()` tell why.

## What differs from the other formats

- **Element tree:** `<level><spawn x="4"/>Go</level>` has the `children` `[{ "name": "spawn", "attributes": { "x": "4" }, "children": [], "text": "" }, "Go"]` and the `text` `"Go"`.
- **Read only:** [XMLSerializer](Class-XMLSerializer) does not write the element tree back. To change a foreign XML file, change `text` and call `save()`. The Tables and Tree docks still edit XML files.

## A file that does not load

- a file that is not valid XML.

In a game, `load()` prints the error with its line and gives `null`, as for `JSON`. The editor gives the resource with its error, so you can repair the file. `load(path)` on an existing resource returns the error and sets the message; `text` and `data` stay as they were.

## Notes

- **Module off:** settings files in XML (`<resource>`) and the text of the `TextValues` table need the xml module. In a build with `module_xml_enabled=no` such a settings file gives `ERR_UNAVAILABLE`.
- **Change a value:** make a deep copy of `data`, change it, write it with [XMLSerializer](Class-XMLSerializer). The new text has no comments. To keep comments, change `text` and call `save()`.
- **Saving** writes `text` unchanged. A UTF-8 byte order mark (BOM) of the file is kept; `text` does not show it, and `duplicate()` has none. A file that could not be read (for example not valid UTF-8) is never overwritten: `save()` to its path returns `ERR_FILE_CANT_WRITE` until it was read.
- **Read again in a game:** `x.load(x.resource_path)`. The editor does this after an outside edit.
- **Threads:** the text is parsed on load, so `ResourceLoader.load_threaded_request()` parses on a worker thread.
- **Export:** like `JSON`, by "Export all resources" or as a dependency of a scene. This also packs private files of this type: name them in the exclude filter of the export preset.
- **Web:** `data` makes one read-only `Dictionary` or `Array` per node of the file, and a frame stops while the file is parsed (no threads). Read large files with [XMLReader](Class-XMLReader).
- **Module off:** the class does not exist and `load()` fails. `FileAccess` still reads the text.

See also [TextFile](Class-TextFile), [Migrate From 0.3.2 To 0.3.3](Migrate-From-0.3.2-To-0.3.3).

## Measurements

Windows 11, AMD Ryzen 9 9900X, editor build (`target=editor`, mono, no `dev_build`), game mode, a 10 MiB file, median of 5. No exported template was measured.

| Value of the `XML` resource | Expected | Measured |
|---|---|---|
| `load()` time | 822 ms (0.3.2 baseline) | 833 ms |
| Memory after `load()` | 509 MB (baseline 499 MB plus the 10.5 MB of kept UTF-8 text) | 534 MB |

## Example

**GDScript**
```gdscript
@export var level: XML # Accepts only XML files.

func _ready():
	# <level name="Cave"><spawn x="4"/></level>
	print(level.data["attributes"]["name"]) # Prints Cave
	for child in level.data["children"]:
		if child is Dictionary and child["name"] == "spawn":
			print(child["attributes"]["x"].to_int()) # Prints 4
```

**C#**
```csharp
[Export]
public Xml Level { get; set; } // Accepts only XML files.

public override void _Ready()
{
	// <level name="Cave"><spawn x="4"/></level>
	var root = Level.Data.AsGodotDictionary();
	GD.Print(root["attributes"].AsGodotDictionary()["name"]); // Prints Cave
	foreach (var child in root["children"].AsGodotArray())
	{
		if (child.VariantType == Variant.Type.Dictionary && child.AsGodotDictionary()["name"].AsString() == "spawn")
		{
			GD.Print(child.AsGodotDictionary()["attributes"].AsGodotDictionary()["x"].AsString().ToInt()); // Prints 4
		}
	}
}
```

## Guides

- [Data File Inspector](Data-File-Inspector)
- [Migrate From 0.3.2 To 0.3.3](Migrate-From-0.3.2-To-0.3.3)
- [Text Serialization](Text-Serialization)
- [XML](XML)
