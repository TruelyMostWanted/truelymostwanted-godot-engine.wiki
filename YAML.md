# YAML

[YAML 1.2](https://yaml.org/spec/1.2.2/) is a data format for hand-written, deeply nested configuration, common in tools outside Godot. The module `modules/yaml` saves any `Resource` as a `.yaml` or `.yml` file and reads and writes any YAML document as `Dictionary`, `Array` and plain values.

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Save a resource as YAML](#save-a-resource-as-yaml)<br>
3\. [Load a hand-written YAML file](#load-a-hand-written-yaml-file)<br>
4\. [Read a YAML document](#read-a-yaml-document)<br>
5\. [Write data as YAML](#write-data-as-yaml)<br>
6\. [Reference](#reference)<br>
7\. [Platforms](#platforms)<br>
8\. [Limitations](#limitations)
<!-- /toc -->

## How it works

A resource becomes a mapping with the class name under `$type`; nested resources and dictionaries become nested mappings, arrays of resources become sequences. Strings that would read as something else (`"007"`, `"true"`) are quoted. The module has its own reader for the part of YAML 1.2 that maps to Godot data: block and flow style, all scalar styles, comments and the core schema. In C#, the class is called `Yaml`.

Full API: [YAML](Class-YAML), [SerializerOptions](Class-SerializerOptions), [ResourceTextSerializer](Class-ResourceTextSerializer). All formats: [Text Serialization](Text-Serialization).

## Save a resource as YAML

**GDScript**
```gdscript
var settings := GameSettings.new()
settings.title = "Space Trader"
ResourceSaver.save(settings, "user://settings.yaml")
var loaded := load("user://settings.yaml") as GameSettings

var text := YAML.serialize(settings)
var copy := YAML.deserialize(text) as GameSettings
```

**C#**
```csharp
var settings = new GameSettings { Title = "Space Trader" };
ResourceSaver.Save(settings, "user://settings.yaml");
var loaded = GD.Load<GameSettings>("user://settings.yaml");

string text = Yaml.Serialize(settings);
var copy = (GameSettings)Yaml.Deserialize(text);
```

**C++ (GDExtension)**
```cpp
Ref<GameSettings> settings;
settings.instantiate();
settings->set_title("Space Trader");
ResourceSaver::get_singleton()->save(settings, "user://settings.yaml");
Ref<GameSettings> loaded = ResourceLoader::get_singleton()->load("user://settings.yaml");

String text = YAML::serialize(settings);
Ref<GameSettings> copy = YAML::deserialize(text);
```

`user://settings.yaml` for a `GameSettings` with an enum `quality`, a `Vector2i` `resolution`, a `Color` `tint`, a nested `audio` resource, a `key_bindings` dictionary and an `Array[PlayerProfile]` named `profiles`:

```yaml
$type: GameSettings
$format_version: 1
title: Space Trader
quality: High
resolution: [1920, 1080]
fullscreen: true
tint: [1.0, 0.9, 0.8, 1.0]
audio:
  master_volume: 1.0
  music_volume: 0.5
  muted: false
key_bindings:
  jump: Space
  fire: Ctrl
profiles:
  - name: Ann
    level: 12
  - name: Bob
    level: 3
```

## Load a hand-written YAML file

Missing keys keep their defaults, so a file may contain only what differs. Without `$type`, name the class when loading.

```yaml
quality: Low
audio:
  muted: true
```

**GDScript**
```gdscript
var settings := ResourceLoader.load("res://config/low.yaml", "GameSettings") as GameSettings
```

**C#**
```csharp
var settings = ResourceLoader.Load<GameSettings>("res://config/low.yaml", "GameSettings");
```

**C++ (GDExtension)**
```cpp
Ref<GameSettings> settings = ResourceLoader::get_singleton()->load("res://config/low.yaml", "GameSettings");
```

In an export, add `*.yaml` to **Filters to export non-resource files** if a file without `$type` is missing from the PCK.

## Read a YAML document

`parse()` reports errors with line and column. The result can be any value: a mapping is a `Dictionary`, a sequence an `Array`.

**GDScript**
```gdscript
var yaml := YAML.new()
if yaml.parse(FileAccess.get_file_as_string("res://mod/mod.yaml")) == OK:
	print(yaml.get_data()["mod"]["name"])
else:
	push_error("mod.yaml:%d:%d: %s" % [yaml.get_error_line(), yaml.get_error_column(), yaml.get_error_message()])
```

**C#**
```csharp
var yaml = new Yaml();
if (yaml.Parse(FileAccess.GetFileAsString("res://mod/mod.yaml")) == Error.Ok)
{
    var data = yaml.GetData().AsGodotDictionary();
    GD.Print(data["mod"].AsGodotDictionary()["name"]);
}
else
{
    GD.PushError($"mod.yaml:{yaml.GetErrorLine()}:{yaml.GetErrorColumn()}: {yaml.GetErrorMessage()}");
}
```

**C++ (GDExtension)**
```cpp
Ref<YAML> yaml;
yaml.instantiate();
if (yaml->parse(FileAccess::get_file_as_string("res://mod/mod.yaml")) == OK) {
	Dictionary data = yaml->get_data();
	Dictionary mod = data["mod"];
	UtilityFunctions::print(mod["name"]);
} else {
	UtilityFunctions::push_error(vformat("mod.yaml:%d:%d: %s", yaml->get_error_line(), yaml->get_error_column(), yaml->get_error_message()));
}
```

Two typical messages: `a: &x 1` gives `Anchors ('&') are not supported.`, and `list: [1, 2` followed by the line `next: 3` gives `The flow sequence is not closed: expected ',' or ']' before line 2.`

## Write data as YAML

`stringify()` writes any `Variant`. Godot types without YAML syntax, such as `Vector2`, are written as strings; use `serialize()` for resources.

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
print(YAML.stringify(data))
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
GD.Print(Yaml.Stringify(data));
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
UtilityFunctions::print(YAML::stringify(data));
```

Output:

```yaml
title: Space Trader
window:
  width: 1920
  height: 1080
  fullscreen: true
players:
  - name: Ann
    level: 12
  - name: Bob
    level: 3
```

With `SerializerOptions.indent = ""`, the same data is written on one line in flow style:

```yaml
{title: Space Trader, window: {width: 1920, height: 1080, fullscreen: true}, players: [{name: Ann, level: 12}, {name: Bob, level: 3}]}
```

In the editor, `.yaml` files open in the script editor with syntax highlighting.

![A YAML file in the script editor](images/YAML/data-file-yaml.png)

## Reference

| Call | Does |
|---|---|
| `serialize(resource, options)` | Resource to text. |
| `deserialize(text, type_hint, options)` | Text to resource; `type_hint` names the class if there is no `$type`. |
| `parse_string(text)` | Static: text to `Variant`. |
| `stringify(data, options)` | Static: `Variant` to text. |
| `parse(text)` | Instance: returns `OK` or an error; then `get_data()`, `get_error_line()`, `get_error_column()`, `get_error_message()`. |

`options` is a [SerializerOptions](Class-SerializerOptions); `null` uses the project settings under `filesystem/resources/text_formats/`.

## Platforms

All platforms, no threads. On the Web, files can be written only to `user://` (IndexedDB); `res://` files come from the PCK. Nesting is limited to 256 levels. A build with `module_yaml_enabled=no` has no `YAML` class and no `.yaml` loader.

## Limitations

- Not supported (error when reading): anchors and aliases, merge keys `<<`, custom tags such as `!foo`, complex keys `?`, several documents in one file, tabs in indentation.
- `yes` and `on` are strings, as in YAML 1.2.
- Comments of a hand-edited file are lost when it is saved again.

Issue: #155
