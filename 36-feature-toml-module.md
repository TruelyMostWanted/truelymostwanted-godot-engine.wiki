# TOML module: read and write any Resource as TOML

<!-- toc -->
**Contents**

1\. [Introduction](#introduction)<br>
2\. [References](#references)<br>
3\. [What is not covered](#what-is-not-covered)<br>
4\. [Example: a settings resource as TOML](#example-a-settings-resource-as-toml)<br>
&emsp;4.1\. [Filling, saving and loading](#filling-saving-and-loading)<br>
&emsp;4.2\. [The file that is written](#the-file-that-is-written)<br>
&emsp;4.3\. [Rules of the layout](#rules-of-the-layout)<br>
5\. [Converting strings](#converting-strings)<br>
6\. [Reading any TOML document](#reading-any-toml-document)<br>
7\. [Writing a Dictionary as TOML](#writing-a-dictionary-as-toml)<br>
8\. [Building without the module](#building-without-the-module)<br>
9\. [Limitations](#limitations)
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

## Example: a settings resource as TOML

The examples on this page use a small settings resource with a nested resource, a dictionary and an array of resources. These are the classes:

**GDScript**
```gdscript
# game_settings.gd
class_name GameSettings
extends Resource

enum Quality { LOW, MEDIUM, HIGH }

@export var title: String = "My Game"
@export var quality: Quality = Quality.MEDIUM
@export var resolution: Vector2i = Vector2i(1280, 720)
@export var fullscreen: bool = false
@export var tint: Color = Color.WHITE
@export var audio: AudioSettings
@export var key_bindings: Dictionary[String, String] = {}
@export var profiles: Array[PlayerProfile] = []
```
```gdscript
# audio_settings.gd
class_name AudioSettings
extends Resource

@export var master_volume: float = 1.0
@export var music_volume: float = 0.8
@export var muted: bool = false
```
```gdscript
# player_profile.gd
class_name PlayerProfile
extends Resource

@export var name: String = ""
@export var level: int = 1
```

**C#**
```csharp
[GlobalClass]
public partial class GameSettings : Resource
{
    public enum QualityEnum { Low, Medium, High }

    [Export] public string Title { get; set; } = "My Game";
    [Export] public QualityEnum Quality { get; set; } = QualityEnum.Medium;
    [Export] public Vector2I Resolution { get; set; } = new(1280, 720);
    [Export] public bool Fullscreen { get; set; }
    [Export] public Color Tint { get; set; } = Colors.White;
    [Export] public AudioSettings Audio { get; set; }
    [Export] public Godot.Collections.Dictionary<string, string> KeyBindings { get; set; } = new();
    [Export] public Godot.Collections.Array<PlayerProfile> Profiles { get; set; } = new();
}

[GlobalClass]
public partial class AudioSettings : Resource
{
    [Export] public float MasterVolume { get; set; } = 1.0f;
    [Export] public float MusicVolume { get; set; } = 0.8f;
    [Export] public bool Muted { get; set; }
}

[GlobalClass]
public partial class PlayerProfile : Resource
{
    [Export] public string Name { get; set; } = "";
    [Export] public int Level { get; set; } = 1;
}
```

In C#, exported properties keep their C# names, so the keys in the file are `Title`, `MusicVolume`, … instead of `title`, `music_volume`. A file is therefore read by the same language that wrote it, or the property names must match.

### Filling, saving and loading

**GDScript**
```gdscript
var settings := GameSettings.new()
settings.title = "Space Trader"
settings.quality = GameSettings.Quality.HIGH
settings.resolution = Vector2i(1920, 1080)
settings.fullscreen = true
settings.tint = Color(1.0, 0.9, 0.8)
settings.audio = AudioSettings.new()
settings.audio.music_volume = 0.5
settings.key_bindings = { "jump": "Space", "fire": "Ctrl" }
var ann := PlayerProfile.new()
ann.name = "Ann"
ann.level = 12
var bob := PlayerProfile.new()
bob.name = "Bob"
bob.level = 3
settings.profiles = [ann, bob]

ResourceSaver.save(settings, "user://settings.toml")
var loaded := ResourceLoader.load("user://settings.toml") as GameSettings
print(loaded.profiles[1].name) # Bob
```

**C#**
```csharp
var settings = new GameSettings
{
    Title = "Space Trader",
    Quality = GameSettings.QualityEnum.High,
    Resolution = new Vector2I(1920, 1080),
    Fullscreen = true,
    Tint = new Color(1.0f, 0.9f, 0.8f),
    Audio = new AudioSettings { MusicVolume = 0.5f },
    KeyBindings = new() { { "jump", "Space" }, { "fire", "Ctrl" } },
    Profiles = new()
    {
        new PlayerProfile { Name = "Ann", Level = 12 },
        new PlayerProfile { Name = "Bob", Level = 3 },
    },
};

ResourceSaver.Save(settings, "user://settings.toml");
var loaded = ResourceLoader.Load<GameSettings>("user://settings.toml");
GD.Print(loaded.Profiles[1].Name); // Bob
```

**C++ (GDExtension)**
```cpp
// GameSettings, AudioSettings and PlayerProfile as GDExtension classes with the same properties.
Ref<GameSettings> settings;
settings.instantiate();
settings->set_title("Space Trader");
settings->set_resolution(Vector2i(1920, 1080));
// ...
ResourceSaver::get_singleton()->save(settings, "user://settings.toml");
Ref<GameSettings> loaded = ResourceLoader::get_singleton()->load("user://settings.toml");
```

### The file that is written

This is the exact content of `user://settings.toml` (written by the engine from the example above):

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

How each property became TOML:

| Property | Godot type | TOML |
|---|---|---|
| (class) | `GameSettings` | `"$type" = "GameSettings"`, plus `"$format_version"` |
| `title` | `String` | string |
| `quality` | enum | the name of the value as a string (`"High"`); a number is also accepted when loading |
| `resolution` | `Vector2i` | array of 2 integers |
| `fullscreen` | `bool` | boolean |
| `tint` | `Color` | array `[r, g, b, a]` of floats |
| `audio` | sub-resource | table `[audio]`; no `"$type"`, because its class is the declared type of the property |
| `key_bindings` | `Dictionary` | table `[key_bindings]` |
| `profiles` | `Array[PlayerProfile]` | array of tables, one `[[profiles]]` per element |

A file with the key `"$type"` loads without a type hint. A hand-written file without it loads with a type hint: `ResourceLoader.load("user://settings.toml", "GameSettings")`. Properties missing in the file keep their default values, so a hand-written file may contain only the values that differ:

```toml
quality = "Low"

[audio]
muted = true
```

### Rules of the layout

- Keys keep the property order. In each table the plain keys come first, then the sub-tables and arrays of tables, because TOML does not allow a key of a table after the header of one of its sub-tables.
- A sub-resource has a `"$type"` key only if its class differs from the declared type of the property.
- `null` is written as `""`. When loading, `""` sets an object property to `null`, and keeps the default of a number or `bool` property.
- Strings with line breaks are written as multi-line strings (`"""…"""`).
- Vectors are written as arrays of numbers (`Vector2i(1920, 1080)` → `[1920, 1080]`), colors as `[r, g, b, a]`.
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
Dictionary bob;
bob["name"] = "Bob";
bob["level"] = 3;
Array players;
players.push_back(ann);
players.push_back(bob);
Dictionary data;
data["title"] = "Space Trader";
data["window"] = window;
data["players"] = players;
String text = TOML::stringify(data);
```

Result (exact output): a nested `Dictionary` becomes a table, an `Array` of `Dictionary` an array of tables.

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

`TOML.parse_string(text)` reads this text back into the same `Dictionary`.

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
