# TOML

The module `modules/toml` adds [TOML 1.0](https://toml.io/en/v1.0.0), a configuration format that is easy for people to read and edit. Any `Resource` can be saved and loaded as a `.toml` file, and the class `TOML` reads and writes any TOML document as a `Dictionary`. The property mapping is the same as for JSON ([Text-Serialization](Text-Serialization)); options are a [`SerializerOptions`](Class-SerializerOptions) resource. The module also implements `ResourceTextSerializer.FORMAT_TOML`.

<!-- toc -->
**Contents**

1\. [Quick start](#quick-start)<br>
2\. [The file that is written](#the-file-that-is-written)<br>
3\. [Reading any TOML document](#reading-any-toml-document)<br>
4\. [Writing a Dictionary as TOML](#writing-a-dictionary-as-toml)<br>
5\. [Options](#options)<br>
6\. [Reference](#reference)<br>
7\. [Platforms](#platforms)<br>
8\. [Limitations](#limitations)
<!-- /toc -->

## Quick start

**GDScript**
```gdscript
var settings := GameSettings.new()
settings.title = "Space Trader"
ResourceSaver.save(settings, "user://settings.toml")
var loaded := ResourceLoader.load("user://settings.toml") as GameSettings

var text := TOML.serialize(settings)
var copy := TOML.deserialize(text) as GameSettings
```

**C#**
```csharp
var settings = new GameSettings { Title = "Space Trader" };
ResourceSaver.Save(settings, "user://settings.toml");
var loaded = ResourceLoader.Load<GameSettings>("user://settings.toml");

string text = Toml.Serialize(settings);
var copy = (GameSettings)Toml.Deserialize(text);
```

**C++ (GDExtension)**
```cpp
Ref<GameSettings> settings;
settings.instantiate();
ResourceSaver::get_singleton()->save(settings, "user://settings.toml");
Ref<GameSettings> loaded = ResourceLoader::get_singleton()->load("user://settings.toml");

String text = TOML::serialize(settings);
Ref<GameSettings> copy = TOML::deserialize(text);
```

In C#, keys in the file use the C# property names (`Title`, `MusicVolume`).

## The file that is written

For a `GameSettings` resource (`title`, enum `quality`, `resolution`, `fullscreen`, `tint`, a nested `audio` resource, a `key_bindings` dictionary and an `Array[PlayerProfile]` named `profiles`), the exact content of `user://settings.toml`:

```toml
"$type" = "GameSettings"
"$format_version" = 1
title = "Space Trader"
quality = "High"
resolution = [1920, 1080]
fullscreen = true
tint = [1.0, 0.9, 0.8, 1.0]

[audio]
master_volume = 1.0
music_volume = 0.5
muted = false

[key_bindings]
jump = "Space"
fire = "Ctrl"

[[profiles]]
name = "Ann"
level = 12

[[profiles]]
name = "Bob"
level = 3
```

| Property | Godot type | TOML |
|---|---|---|
| (class) | `GameSettings` | `"$type" = "GameSettings"`, plus `"$format_version"` |
| `title` | `String` | string |
| `quality` | enum | the name as a string; a number is also accepted when loading |
| `resolution` | `Vector2i` | array of 2 integers |
| `tint` | `Color` | array `[r, g, b, a]` of floats |
| `audio` | sub-resource | table `[audio]`; no `"$type"` if its class is the declared type |
| `key_bindings` | `Dictionary` | table |
| `profiles` | `Array[PlayerProfile]` | array of tables, one `[[profiles]]` per element |

A file with `"$type"` loads without a type hint. A hand-written file without it loads with `ResourceLoader.load("user://settings.toml", "GameSettings")`. Missing properties keep their defaults, so a hand-written file may contain only what differs:

```toml
quality = "Low"

[audio]
muted = true
```

Layout rules: keys keep the property order, plain keys before sub-tables; `null` is written as `""` (loading sets an object property to `null` and keeps the default of a number or `bool`); multi-line strings use `"""…"""`; floats use the shortest exact form, `inf`, `-inf` and `nan` as such.

## Reading any TOML document

`parse()` reports errors with line and column; `parse_string()` returns an empty `Dictionary` and prints the error. Dates and times are `String`s.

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

`stringify()` writes `bool`, `int`, `float`, `String`, `StringName`, `NodePath`, `Array`, packed arrays and `Dictionary`. Other types (`Vector2`, objects) give an error and an empty string; use `serialize()` for resources.

**GDScript**
```gdscript
var data := {
	"title": "Space Trader",
	"window": { "width": 1920, "height": 1080, "fullscreen": true },
	"players": [
		{ "name": "Ann", "level": 12 },
		{ "name": "Bob", "level": 3 },
	],
}
var text := TOML.stringify(data)
```

**C#**
```csharp
var data = new Godot.Collections.Dictionary
{
    { "title", "Space Trader" },
    { "window", new Godot.Collections.Dictionary { { "width", 1920 }, { "height", 1080 }, { "fullscreen", true } } },
    { "players", new Godot.Collections.Array
        {
            new Godot.Collections.Dictionary { { "name", "Ann" }, { "level", 12 } },
            new Godot.Collections.Dictionary { { "name", "Bob" }, { "level", 3 } },
        }
    },
};
string text = Toml.Stringify(data);
```

**C++ (GDExtension)**
```cpp
Dictionary window;
window["width"] = 1920;
window["height"] = 1080;
window["fullscreen"] = true;
Dictionary ann;
ann["name"] = "Ann";
ann["level"] = 12;
Array players;
players.push_back(ann);
Dictionary data;
data["title"] = "Space Trader";
data["window"] = window;
data["players"] = players;
String text = TOML::stringify(data);
```

Result (exact output):

```toml
title = "Space Trader"

[window]
width = 1920
height = 1080
fullscreen = true

[[players]]
name = "Ann"
level = 12

[[players]]
name = "Bob"
level = 3
```

## Options

`TOML.serialize(resource, options)` takes a [`SerializerOptions`](Class-SerializerOptions); `null` (the default) uses the project settings `filesystem/resources/text_formats/`. TOML uses `enums_as_names`, `defaults`, `include_type_marker`, `sort_keys` and `full_precision_floats`; it ignores `indent` and the CSV, INI and XML options. Reading has no options yet; `TOML.deserialize()` accepts them for symmetry with `ResourceTextSerializer.deserialize()`. The same call through the central class: `ResourceTextSerializer.serialize(resource, ResourceTextSerializer.FORMAT_TOML, options)`.

**GDScript**
```gdscript
var options := SerializerOptions.new()
options.enums_as_names = false
options.sort_keys = true
var text := TOML.serialize(settings, options)
var same := ResourceTextSerializer.serialize(settings, ResourceTextSerializer.FORMAT_TOML, options)

# Without the "$type" key; reading needs the type hint:
options.include_type_marker = false
var bare := TOML.serialize(settings, options)
var copy := TOML.deserialize(bare, &"GameSettings") as GameSettings
```

**C#**
```csharp
var options = new SerializerOptions { EnumsAsNames = false, SortKeys = true };
string text = Toml.Serialize(settings, options);
string same = ResourceTextSerializer.Serialize(settings, ResourceTextSerializer.Format.Toml, options);

// Without the "$type" key; reading needs the type hint:
options.IncludeTypeMarker = false;
string bare = Toml.Serialize(settings, options);
var copy = (GameSettings)Toml.Deserialize(bare, "GameSettings");
```

**C++ (GDExtension)**
```cpp
Ref<SerializerOptions> options;
options.instantiate();
options->set_enums_as_names(false);
options->set_sort_keys(true);
String text = TOML::serialize(settings, options);
String same = ResourceTextSerializer::get_singleton()->serialize(settings, ResourceTextSerializer::FORMAT_TOML, options);

// Without the "$type" key; reading needs the type hint:
options->set_include_type_marker(false);
String bare = TOML::serialize(settings, options);
Ref<GameSettings> copy = TOML::deserialize(bare, "GameSettings");
```

## Reference

| Method | Purpose |
|---|---|
| `TOML.serialize(resource, options = null)` / `TOML.deserialize(text, type_hint = "", options = null)` | Resource <-> TOML string. `options` is a [`SerializerOptions`](Class-SerializerOptions); `null` uses the project settings. |
| `parse(text)` / `get_data()` | Read a document; `get_error_line()`, `get_error_column()`, `get_error_message()`. |
| `TOML.parse_string(text)` / `TOML.stringify(data)` | Static data <-> text. |

Build without the module with `module_toml_enabled=no`: the class `TOML` and the `.toml` loader and saver are missing, everything else works.

## Platforms

| Platform | Works | Notes |
|---|---|---|
| Windows, Linux, macOS | ✔ | |
| Android, iOS | ✔ | Save to `user://`. |
| Web | ✔ | No threads used. `user://` is stored in IndexedDB; `res://` files come from the PCK. |

## Limitations

- The whole file is read into memory and parsed in one pass; very large files need about the same memory again for the tree.
- Comments of a hand-edited file are skipped and lost when saved again. Dates and times are strings.
- For YAML see the YAML module: [YAML](YAML).
- In `res://`, a plain `.toml` file without `"$type"` may need `*.toml` in the export filter "Filters to export non-resource files" to end up in the PCK.

Classes: [TOML](Class-TOML), [ResourceTextSerializer](Class-ResourceTextSerializer), [SerializerOptions](Class-SerializerOptions).
Issue: #36 (also #93)
