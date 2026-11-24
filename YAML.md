# YAML

The module `modules/yaml` adds [YAML 1.2](https://yaml.org/spec/1.2.2/), a configuration and data format that is easy for people to read and edit and common in tools outside Godot. Any `Resource` can be saved and loaded as a `.yaml` or `.yml` file, and the class `YAML` reads and writes any YAML document as `Dictionary`, `Array` and plain values. The property mapping is the same as for JSON and TOML ([Text-Serialization](Text-Serialization)); options are a [`SerializerOptions`](Class-SerializerOptions) resource. The module also implements `ResourceTextSerializer.FORMAT_YAML`.

<!-- toc -->
**Contents**

1\. [Quick start](#quick-start)<br>
2\. [The file that is written](#the-file-that-is-written)<br>
3\. [Reading any YAML document](#reading-any-yaml-document)<br>
4\. [Writing data as YAML](#writing-data-as-yaml)<br>
5\. [Options](#options)<br>
6\. [Supported YAML](#supported-yaml)<br>
7\. [Reference](#reference)<br>
8\. [Platforms](#platforms)<br>
9\. [Limitations](#limitations)
<!-- /toc -->

## Quick start

**GDScript**
```gdscript
var settings := GameSettings.new()
settings.title = "Space Trader"
ResourceSaver.save(settings, "user://settings.yaml")
var loaded := ResourceLoader.load("user://settings.yaml") as GameSettings

var text := YAML.serialize(settings)
var copy := YAML.deserialize(text) as GameSettings
```

**C#**
```csharp
var settings = new GameSettings { Title = "Space Trader" };
ResourceSaver.Save(settings, "user://settings.yaml");
var loaded = ResourceLoader.Load<GameSettings>("user://settings.yaml");

string text = Yaml.Serialize(settings);
var copy = (GameSettings)Yaml.Deserialize(text);
```

**C++ (GDExtension)**
```cpp
Ref<GameSettings> settings;
settings.instantiate();
ResourceSaver::get_singleton()->save(settings, "user://settings.yaml");
Ref<GameSettings> loaded = ResourceLoader::get_singleton()->load("user://settings.yaml");

String text = YAML::serialize(settings);
Ref<GameSettings> copy = YAML::deserialize(text);
```

`.yml` works the same way. In C#, the class is `Yaml` and keys in the file use the C# property names (`Title`, `MusicVolume`).

## The file that is written

For a `GameSettings` resource (`title`, enum `quality`, `resolution`, `fullscreen`, `tint`, a nested `audio` resource, a `key_bindings` dictionary and an `Array[PlayerProfile]` named `profiles`), the content of `user://settings.yaml` with the default options:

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

| Property | Godot type | YAML |
|---|---|---|
| (class) | `GameSettings` | `$type: GameSettings`, plus `$format_version` |
| `title` | `String` | plain scalar; quoted if it would read as something else (`"true"`, `"42"`, `"- item"`, `"a: b"`); a string with line breaks is a literal block `\|` |
| `quality` | enum | the name; a number is also accepted when loading |
| `resolution` | `Vector2i` | flow sequence of 2 integers |
| `tint` | `Color` | flow sequence `[r, g, b, a]` of floats |
| `audio` | sub-resource | nested mapping; no `$type` if its class is the declared type |
| `key_bindings` | `Dictionary` | nested mapping |
| `profiles` | `Array[PlayerProfile]` | block sequence of mappings |
| a `null` object | `null` | `null` |

Keys keep the property order. A file with `$type` loads without a type hint. A hand-written file without it loads with `ResourceLoader.load("user://settings.yaml", "GameSettings")`. Missing properties keep their defaults, so a hand-written file may contain only what differs:

```yaml
quality: Low
audio:
  muted: true
```

## Reading any YAML document

`parse()` reports errors with line and column; `parse_string()` returns `null` and prints the error. The result can be any value: a mapping is a `Dictionary`, a sequence an `Array`.

**GDScript**
```gdscript
var yaml := YAML.new()
if yaml.parse(FileAccess.get_file_as_string("res://mod/mod.yaml")) == OK:
	var data: Dictionary = yaml.get_data()
	print(data["mod"]["name"])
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

Typical errors:

| Text | Line | Message |
|---|---|---|
| `root:`<br>`  a: 1`<br>` b: 2` | 3 | Bad indentation: expected 0 spaces (the mapping above) or less, found 1. |
| `a: 1`<br>`  b: 2` | 2 | Bad indentation: this mapping entry is indented more than the keys before it, ... |
| `list: [1, 2`<br>`next: 3` | 1 | The flow sequence is not closed: expected ',' or ']' before line 2. |
| `a: &x 1` | 1 | Anchors ('&') are not supported. |
| `a: 1`<br>`---`<br>`b: 2` | 2 | More than one document is not supported (found a second '---'). |

## Writing data as YAML

`stringify()` writes any `Variant`: `Dictionary`, `Array` and packed arrays become mappings and sequences, `bool`, `int`, `float`, strings and `null` become scalars. Godot types without YAML syntax (`Vector2`, `Color`) are written as strings, like `JSON.stringify()`; use `serialize()` for resources. Objects and containers that contain themselves give an error and an empty string.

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
var text := YAML.stringify(data)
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
string text = Yaml.Stringify(data);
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
String text = YAML::stringify(data);
```

Result (exact output):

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

With `options.indent = ""` the same data is one line in flow style: `{title: Space Trader, window: {width: 1920, height: 1080, fullscreen: true}, players: [{name: Ann, level: 12}, {name: Bob, level: 3}]}`.

## Options

`YAML.serialize(resource, options)` and `YAML.stringify(data, options)` take a [`SerializerOptions`](Class-SerializerOptions); `null` (the default) uses the project settings `filesystem/resources/text_formats/`. YAML uses `indent` (number of spaces per level; a tab counts as four spaces; `""` writes flow style on one line) and `sort_keys`; `serialize()` also uses `enums_as_names`, `defaults`, `include_type_marker` and `full_precision_floats`. Reading has no options yet; `YAML.deserialize()` accepts them for symmetry with `ResourceTextSerializer.deserialize()`. The same call through the central class: `ResourceTextSerializer.serialize(resource, ResourceTextSerializer.FORMAT_YAML, options)`.

**GDScript**
```gdscript
var options := SerializerOptions.new()
options.indent = "    "
options.sort_keys = true
var text := YAML.serialize(settings, options)
var same := ResourceTextSerializer.serialize(settings, ResourceTextSerializer.FORMAT_YAML, options)

# Without the "$type" key; reading needs the type hint:
options.include_type_marker = false
var bare := YAML.serialize(settings, options)
var copy := YAML.deserialize(bare, &"GameSettings") as GameSettings
```

**C#**
```csharp
var options = new SerializerOptions { Indent = "    ", SortKeys = true };
string text = Yaml.Serialize(settings, options);
string same = ResourceTextSerializer.Serialize(settings, ResourceTextSerializer.Format.Yaml, options);

// Without the "$type" key; reading needs the type hint:
options.IncludeTypeMarker = false;
string bare = Yaml.Serialize(settings, options);
var copy = (GameSettings)Yaml.Deserialize(bare, "GameSettings");
```

**C++ (GDExtension)**
```cpp
Ref<SerializerOptions> options;
options.instantiate();
options->set_indent("    ");
options->set_sort_keys(true);
String text = YAML::serialize(settings, options);
String same = ResourceTextSerializer::get_singleton()->serialize(settings, ResourceTextSerializer::FORMAT_YAML, options);

// Without the "$type" key; reading needs the type hint:
options->set_include_type_marker(false);
String bare = YAML::serialize(settings, options);
Ref<GameSettings> copy = YAML::deserialize(bare, "GameSettings");
```

## Supported YAML

The module has its own reader for the part of YAML 1.2 that maps to `Variant`; no third-party library.

| Feature | Support |
|---|---|
| Block mappings and sequences, `- key: value`, sequences at the indentation of their key | ✔ |
| Flow mappings and sequences `{a: 1}`, `[1, 2]`, also over several lines | ✔ |
| Plain, `'single'` and `"double"` quoted scalars, all escapes (`\n`, `\t`, `\x41`, `é`, `\U0001F600`, ...), line folding | ✔ |
| Literal `\|` and folded `>` block scalars, chomping `-` / `+`, indentation indicator `\|2` | ✔ |
| Comments, `%YAML` directive, one `---` and `...` | ✔ |
| Core schema: `null` `~` (empty), `true` `false`, `12` `0o17` `0x1F`, `1.5` `1e3` `.inf` `-.inf` `.nan` | ✔ (`yes`, `on` are strings, as in YAML 1.2) |
| Tags `!!str`, `!!int`, `!!float`, `!!bool`, `!!null` | ✔ |
| Anchors `&a`, aliases `*a`, merge keys `<<` | ✘ error |
| Other tags (`!foo`, `!!map`), `%TAG` | ✘ error |
| Complex keys `?`, collections as keys | ✘ error (keys are always strings) |
| Several documents in one file | ✘ error at the second `---` |
| Tabs in indentation, nesting deeper than 256 levels, integers outside 64 bits | ✘ error |

## Reference

| Method | Purpose |
|---|---|
| `YAML.serialize(resource, options = null)` / `YAML.deserialize(text, type_hint = "", options = null)` | Resource <-> YAML string. The same as `ResourceTextSerializer` with `FORMAT_YAML`. |
| `parse(text)` / `get_data()` | Read a document; `get_error_line()`, `get_error_column()`, `get_error_message()`. |
| `YAML.parse_string(text)` / `YAML.stringify(data, options = null)` | Static data <-> text. |

Build without the module with `module_yaml_enabled=no`: the class `YAML` and the `.yaml`/`.yml` loader and saver are missing, `ResourceTextSerializer.is_format_available(FORMAT_YAML)` is `false`, everything else works.

Class: [YAML](Class-YAML). Overview of all formats: [Text-Serialization](Text-Serialization).

## Platforms

| Platform | Works | Notes |
|---|---|---|
| Windows, Linux, macOS | ✔ | |
| Android, iOS | ✔ | Save to `user://`. |
| Web | ✔ | No threads used. Nesting is limited to 256 levels for the small stack. `user://` is stored in IndexedDB; `res://` files come from the PCK. |

## Limitations

- The whole file is read into memory and parsed in one pass; the tree needs about the same memory again.
- Comments of a hand-edited file are skipped and lost when saved again.
- Not supported (see the table above): anchors, aliases, merge keys, custom tags, several documents.
- In `res://`, a plain `.yaml` file without `$type` may need `*.yaml` in the export filter "Filters to export non-resource files" to end up in the PCK.

Classes: [YAML](Class-YAML), [ResourceTextSerializer](Class-ResourceTextSerializer), [SerializerOptions](Class-SerializerOptions).
Issue: #155
