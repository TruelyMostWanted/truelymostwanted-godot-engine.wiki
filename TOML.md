# TOML

[TOML 1.0](https://toml.io/en/v1.0.0) is a configuration format that is easy to read and edit: mod descriptions, game settings, tool configuration. The module `modules/toml` saves any `Resource` as a `.toml` file and reads and writes any TOML document as a `Dictionary`.

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Save a resource as TOML](#save-a-resource-as-toml)<br>
3\. [Load a hand-written TOML file](#load-a-hand-written-toml-file)<br>
4\. [Read a mod description](#read-a-mod-description)<br>
5\. [Write a Dictionary as TOML](#write-a-dictionary-as-toml)<br>
6\. [Reference](#reference)<br>
7\. [Platforms](#platforms)<br>
8\. [Limitations](#limitations)
<!-- /toc -->

## How it works

A resource becomes a TOML document with the class name under `"$type"`. Simple properties become keys, a nested resource or `Dictionary` a table (`[audio]`), and an array of resources an array of tables (`[[profiles]]`). Vectors and colors are arrays of numbers. Dates and times in a document are read as `String`s. In C#, the class is called `Toml`.

Full API: [TOML](Class-TOML), [SerializerOptions](Class-SerializerOptions), [ResourceTextSerializer](Class-ResourceTextSerializer). All formats: [Text Serialization](Text-Serialization).

## Save a resource as TOML

**GDScript**
```gdscript
var settings := GameSettings.new()
settings.title = "Space Trader"
ResourceSaver.save(settings, "user://settings.toml")
var loaded := load("user://settings.toml") as GameSettings

var text := TOML.serialize(settings)
var copy := TOML.deserialize(text) as GameSettings
```

**C#**
```csharp
var settings = new GameSettings { Title = "Space Trader" };
ResourceSaver.Save(settings, "user://settings.toml");
var loaded = GD.Load<GameSettings>("user://settings.toml");

string text = Toml.Serialize(settings);
var copy = (GameSettings)Toml.Deserialize(text);
```

**C++ (GDExtension)**
```cpp
Ref<GameSettings> settings;
settings.instantiate();
settings->set_title("Space Trader");
ResourceSaver::get_singleton()->save(settings, "user://settings.toml");
Ref<GameSettings> loaded = ResourceLoader::get_singleton()->load("user://settings.toml");

String text = TOML::serialize(settings);
Ref<GameSettings> copy = TOML::deserialize(text);
```

`user://settings.toml` for a `GameSettings` with an enum `quality`, a `Vector2i` `resolution`, a `Color` `tint`, a nested `audio` resource, a `key_bindings` dictionary and an `Array[PlayerProfile]` named `profiles`:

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

## Load a hand-written TOML file

Missing keys keep their defaults, so a file may contain only what differs. Without `"$type"`, name the class when loading.

```toml
quality = "Low"

[audio]
muted = true
```

**GDScript**
```gdscript
var settings := ResourceLoader.load("res://config/low.toml", "GameSettings") as GameSettings
```

**C#**
```csharp
var settings = ResourceLoader.Load<GameSettings>("res://config/low.toml", "GameSettings");
```

**C++ (GDExtension)**
```cpp
Ref<GameSettings> settings = ResourceLoader::get_singleton()->load("res://config/low.toml", "GameSettings");
```

In an export, add `*.toml` to **Filters to export non-resource files** if a file without `"$type"` is missing from the PCK.

## Read a mod description

`parse()` reports errors with line and column.

**GDScript**
```gdscript
var toml := TOML.new()
if toml.parse(FileAccess.get_file_as_string("res://mod/mod.toml")) == OK:
	print(toml.get_data()["mod"]["name"])
else:
	push_error("mod.toml:%d:%d: %s" % [toml.get_error_line(), toml.get_error_column(), toml.get_error_message()])
```

**C#**
```csharp
var toml = new Toml();
if (toml.Parse(FileAccess.GetFileAsString("res://mod/mod.toml")) == Error.Ok)
{
    GD.Print(toml.GetData()["mod"].AsGodotDictionary()["name"]);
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
	Dictionary mod = toml->get_data()["mod"];
	UtilityFunctions::print(mod["name"]);
} else {
	UtilityFunctions::push_error(vformat("mod.toml:%d:%d: %s", toml->get_error_line(), toml->get_error_column(), toml->get_error_message()));
}
```

`TOML.parse_string(text)` returns the `Dictionary` directly and prints the error (an empty `Dictionary` on failure).

## Write a Dictionary as TOML

`stringify()` writes `bool`, numbers, strings, arrays, packed arrays and dictionaries. Other types such as `Vector2` give an error; use `serialize()` for resources.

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
print(TOML.stringify(data))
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
GD.Print(Toml.Stringify(data));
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
UtilityFunctions::print(TOML::stringify(data));
```

Output:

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

## Reference

| Call | Does |
|---|---|
| `serialize(resource, options)` | Resource to text. |
| `deserialize(text, type_hint, options)` | Text to resource; `type_hint` names the class if there is no `$type`. |
| `parse_string(text)` | Static: text to `Dictionary` (empty on error, which is printed). |
| `stringify(data)` | Static: `Dictionary` to text. |
| `parse(text)` | Instance: returns `OK` or an error; then `get_data()`, `get_error_line()`, `get_error_column()`, `get_error_message()`. |

`options` is a [SerializerOptions](Class-SerializerOptions); `null` uses the project settings under `filesystem/resources/text_formats/`.

## Platforms

All platforms, no threads. On the Web, files can be written only to `user://` (IndexedDB); `res://` files come from the PCK. A build with `module_toml_enabled=no` has no `TOML` class and no `.toml` loader.

## Limitations

- Comments of a hand-edited file are lost when it is saved again.
- Dates and times are read as strings.
- The whole file is held in memory while it is parsed.

Issues: #36, #93
