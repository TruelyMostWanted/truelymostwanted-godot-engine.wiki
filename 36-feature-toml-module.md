# TOML module: read and write any Resource as TOML

<!-- toc -->
**Contents**

1\. [Introduction](#introduction)<br>
2\. [References](#references)<br>
3\. [What is not covered](#what-is-not-covered)<br>
4\. [Saving and loading a file](#saving-and-loading-a-file)<br>
5\. [The file layout](#the-file-layout)<br>
6\. [Converting strings](#converting-strings)<br>
7\. [Reading any TOML document](#reading-any-toml-document)<br>
8\. [Writing a Dictionary as TOML](#writing-a-dictionary-as-toml)<br>
9\. [Building without the module](#building-without-the-module)<br>
10\. [Limitations](#limitations)
<!-- /toc -->

## Introduction

The module `modules/toml` adds [TOML 1.0](https://toml.io/en/v1.0.0), a configuration format that is easy for people to read and edit. Any `Resource` can be saved and loaded as a `.toml` file with `ResourceSaver` and `ResourceLoader`, and the class `TOML` reads and writes any TOML document as a `Dictionary`.

TOML uses the same property mapping as the JSON format of [#5](05-feature-resource-text-formats): the same type marker `"$type"`, the same rules for enums, vectors, colors, sub-resources and external resources. Only the syntax is new.

The reader and the writer are written for the engine (no third-party library): no exceptions, key order kept, errors with line and column.

## References

- [Class-TOML](Class-TOML), [Class-ResourceTextSerializer](Class-ResourceTextSerializer)
- Issue: [#36](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/36), decisions in concept [#4](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/4), based on [#5](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/5)
- Checks: [`36-feature-toml-module/`](https://github.com/TruelyMostWanted/godot-custom-build-project/tree/main/godot-project/36-feature-toml-module) in godot-custom-build-project

## What is not covered

- YAML (not planned, see #4).
- Writing comments: comments in a hand-edited file are read and skipped, but not kept when the resource is saved again.
- A date or time type: TOML dates and times are read as strings.

## Saving and loading a file

**GDScript**
```gdscript
var settings := GameSettings.new() # class_name GameSettings extends Resource
settings.volume = 0.8
ResourceSaver.save(settings, "user://settings.toml")
var loaded := ResourceLoader.load("user://settings.toml") as GameSettings
```

**C#**
```csharp
var settings = new GameSettings(); // [GlobalClass] Resource
settings.Volume = 0.8f;
ResourceSaver.Save(settings, "user://settings.toml");
var loaded = ResourceLoader.Load<GameSettings>("user://settings.toml");
```

**C++ (GDExtension)**
```cpp
Ref<GameSettings> settings;
settings.instantiate();
settings->set_volume(0.8);
ResourceSaver::get_singleton()->save(settings, "user://settings.toml");
Ref<GameSettings> loaded = ResourceLoader::get_singleton()->load("user://settings.toml");
```

A file with the key `"$type"` loads without a type hint. A hand-written file without it loads with a type hint: `ResourceLoader.load("user://settings.toml", "GameSettings")`.

## The file layout

```toml
"$type" = "GameSettings"
"$format_version" = 1
volume = 0.8
title = "Main menu"
quality = "High"          # enum as name
spare = ""                # null (TOML has no null)
numbers = [4, -7]         # PackedInt32Array
tint = "#ff0000ff"        # Color

[main]                    # sub-resource in the property "main"
name = "Ann"
offset = [0.1, -2.5]      # Vector2

[main.child]              # sub-resource of the sub-resource
name = "Ann's child"

[[entries]]               # Array[Entry], one table per element
name = "Bob"

[[entries]]
name = "Cleo"

[extra]                   # Dictionary
difficulty = "hard"
```

- Keys keep the property order. In each table the plain keys come first, then the sub-tables and arrays of tables, because TOML does not allow a key of a table after the header of one of its sub-tables.
- A sub-resource has a `"$type"` key only if its class differs from the declared type of the property.
- `null` is written as `""`. When loading, `""` sets an object property to `null`, and keeps the default of a number or `bool` property.
- Strings with line breaks are written as multi-line strings (`"""…"""`).
- Floats are written in the shortest form that reads back exactly; `inf`, `-inf` and `nan` are written as such.

## Converting strings

`TOML.resource_to_toml()` and `TOML.toml_to_resource()` do the same without a file, for example to send a resource over the network. The option `"enums_as_names"` (`bool`) writes enums as numbers when `false`.

**GDScript**
```gdscript
var text := TOML.resource_to_toml(settings)
var copy := TOML.toml_to_resource(text) as GameSettings
var numbers := TOML.resource_to_toml(settings, { "enums_as_names": false })
```

**C#**
```csharp
string text = Toml.ResourceToToml(settings);
var copy = (GameSettings)Toml.TomlToResource(text);
string numbers = Toml.ResourceToToml(settings, new Godot.Collections.Dictionary { { "enums_as_names", false } });
```

**C++ (GDExtension)**
```cpp
String text = TOML::resource_to_toml(settings);
Ref<GameSettings> copy = TOML::toml_to_resource(text);
```

## Reading any TOML document

`parse()` reads a document and reports errors with line and column; `parse_string()` is the short form that returns an empty `Dictionary` and prints the error. Tables are nested `Dictionary`s, arrays and arrays of tables are `Array`s, keys keep the file order. Dates and times are `String`s.

**GDScript**
```gdscript
var toml := TOML.new()
if toml.parse(FileAccess.get_file_as_string("res://mod/mod.toml")) == OK:
	var data: Dictionary = toml.get_data()
	print(data["mod"]["name"])
else:
	push_error("mod.toml:%d:%d: %s" % [toml.get_error_line(), toml.get_error_column(), toml.get_error_message()])
```

**C#**
```csharp
var toml = new Toml();
if (toml.Parse(FileAccess.GetFileAsString("res://mod/mod.toml")) == Error.Ok)
{
    var data = toml.GetData();
    GD.Print(data["mod"].AsGodotDictionary()["name"]);
}
else
{
    GD.PushError($"mod.toml:{toml.GetErrorLine()}:{toml.GetErrorColumn()}: {toml.GetErrorMessage()}");
}
```

**C++ (GDExtension)**
```cpp
Ref<TOML> toml;
toml.instantiate();
if (toml->parse(FileAccess::get_file_as_string("res://mod/mod.toml")) == OK) {
	Dictionary data = toml->get_data();
	Dictionary mod = data["mod"];
	UtilityFunctions::print(mod["name"]);
} else {
	UtilityFunctions::push_error(vformat("mod.toml:%d:%d: %s", toml->get_error_line(), toml->get_error_column(), toml->get_error_message()));
}
```

## Writing a Dictionary as TOML

`stringify()` writes a `Dictionary` of `bool`, `int`, `float`, `String`, `StringName`, `NodePath`, `Array`, packed arrays and `Dictionary`. Other types (`Vector2`, objects) give an error and an empty string; use `resource_to_toml()` for resources.

**GDScript**
```gdscript
var text := TOML.stringify({ "name": "Game", "window": { "width": 1280, "height": 720 } })
# name = "Game"
#
# [window]
# width = 1280
# height = 720
```

**C#**
```csharp
string text = Toml.Stringify(new Godot.Collections.Dictionary
{
    { "name", "Game" },
    { "window", new Godot.Collections.Dictionary { { "width", 1280 }, { "height", 720 } } },
});
```

**C++ (GDExtension)**
```cpp
Dictionary window;
window["width"] = 1280;
window["height"] = 720;
Dictionary data;
data["name"] = "Game";
data["window"] = window;
String text = TOML::stringify(data);
```

## Building without the module

The module is on by default. Build without it with `module_toml_enabled=no`; then the class `TOML` and the `.toml` loader and saver are missing, everything else works.

```
./truely/build.ps1 module_toml_enabled=no
```

## Limitations

| Platform | Works | Notes |
|---|---|---|
| Windows | ✔ | |
| Linux | ✔ | |
| macOS | ✔ | |
| Android | ✔ | Save to `user://`. |
| iOS | ✔ | Save to `user://`. |
| Web | ✔ | Single-threaded export works (no threads used). `user://` is stored in IndexedDB; `res://` files come from the PCK. |

- The whole file is read into memory and parsed in one pass; very large files (many MB) need about the same amount of memory again for the `Dictionary` tree.
- Comments of a hand-edited file are lost when the resource is saved again.
- Dates and times are strings; integers are 64-bit (`int`), floats are `float` (64-bit).
- In `res://`, a `.toml` file with a `"$type"` key is shown as a resource of that type. Plain TOML files without it (for example mod or tool configs) may need `*.toml` in the export filter "Filters to export non-resource files" to end up in the PCK.
