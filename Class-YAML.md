# YAML

**Inherits:** `RefCounted`

Reads and writes YAML, and any `Resource` as a YAML file. Part of the module `modules/yaml` (build option `module_yaml_enabled`, on by default).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Methods](#methods)<br>
4\. [Method Descriptions](#method-descriptions)<br>
&emsp;4.1\. [deserialize](#deserialize)<br>
&emsp;4.2\. [get_data](#get_data)<br>
&emsp;4.3\. [get_error_column](#get_error_column)<br>
&emsp;4.4\. [get_error_line](#get_error_line)<br>
&emsp;4.5\. [get_error_message](#get_error_message)<br>
&emsp;4.6\. [parse](#parse)<br>
&emsp;4.7\. [parse_string](#parse_string)<br>
&emsp;4.8\. [serialize](#serialize)<br>
&emsp;4.9\. [stringify](#stringify)
<!-- /toc -->

## Description

`YAML` reads and writes [YAML 1.2](https://yaml.org/spec/1.2.2/) documents. A document is read into a tree of `Dictionary` (mappings, keys in the order of the file), `Array` (sequences), `String`, `int`, `float`, `bool` and `null`.

The module also registers a loader and a saver for the extensions `.yaml` and `.yml`, so any `Resource` can be saved and loaded as YAML with `ResourceSaver.save()` and `ResourceLoader.load()`. It uses the same property mapping as the JSON and TOML formats of [ResourceTextSerializer](Class-ResourceTextSerializer): the root mapping has the keys `$type` and `$format_version`, followed by one key per stored property; nested resources are nested mappings, arrays of resources are sequences of mappings. YAML files without `$type` are left to other loaders unless a type hint is given. The module also implements `ResourceTextSerializer.FORMAT_YAML`, so `ResourceTextSerializer.serialize(resource, ResourceTextSerializer.FORMAT_YAML)` and `ResourceTextSerializer.deserialize()` work with YAML like with the built-in formats.

In C# the class is called `Yaml`.

**GDScript**
```gdscript
ResourceSaver.save(settings, "user://audio.yaml")
var loaded = ResourceLoader.load("user://audio.yaml") as AudioBusSettings

var yaml = YAML.new()
if yaml.parse("window:\n  width: 1280\n") == OK:
	print(yaml.get_data()["window"]["width"]) # Prints 1280
```

**C#**
```csharp
ResourceSaver.Save(settings, "user://audio.yaml");
var loaded = ResourceLoader.Load<AudioBusSettings>("user://audio.yaml");

var yaml = new Yaml();
if (yaml.Parse("window:\n  width: 1280\n") == Error.Ok)
    GD.Print(yaml.GetData().AsGodotDictionary()["window"].AsGodotDictionary()["width"]); // Prints 1280
```

**C++ (GDExtension)**
```cpp
ResourceSaver::get_singleton()->save(settings, "user://audio.yaml");
Ref<AudioBusSettings> loaded = ResourceLoader::get_singleton()->load("user://audio.yaml");

Ref<YAML> yaml;
yaml.instantiate();
if (yaml->parse("window:\n  width: 1280\n") == OK) {
	Dictionary data = yaml->get_data();
	Dictionary window = data["window"];
	UtilityFunctions::print(window["width"]); // Prints 1280
}
```

A resource file looks like this:

```yaml
$type: AudioBusSettings
$format_version: 1
master_volume: 0.8
mode: Stereo
buses:
  - name: Music
    volume: 0.5
    offset: [0.0, 1.5]
```

**Reading:** block mappings and sequences (also `- key: value` entries and sequences at the indentation of their key), flow mappings and sequences (`{a: 1}`, `[1, 2]`) over one or more lines, plain, single-quoted and double-quoted scalars with all YAML escapes and line folding, literal (`|`) and folded (`>`) block scalars with chomping (`-`, `+`) and indentation indicators, comments, the `%YAML` directive, one `---` document start and the `...` document end. Plain scalars are typed by the YAML 1.2 core schema: `null`, `~` and empty values are `null`; `true` and `false` are `bool`s (YAML 1.2 does not treat `yes` or `on` as booleans); integers in decimal, octal (`0o17`) and hexadecimal (`0x1F`) are `int`s; numbers with a point or exponent, `.inf`, `-.inf` and `.nan` are `float`s; everything else is a `String`. Quoted and block scalars are always strings, and so are mapping keys. The tags `!!str`, `!!int`, `!!float`, `!!bool` and `!!null` set the type of a scalar.

**Not supported:** anchors (`&a`) and aliases (`*a`), merge keys (`<<`), other tags and the `%TAG` directive, complex keys (`?`), collections as keys, more than one document, tabs in indentation, plain scalars over several lines inside flow collections, integers outside 64 bits and nesting deeper than 256 levels. They stop the parsing with an error that has the line and column. Comments are not kept when a document is written again.

**Writing:** keys keep their order (or are sorted with `SerializerOptions.sort_keys`). Mappings and sequences are written in block style, indented by the number of spaces in `SerializerOptions.indent` (a tab counts as four spaces); an empty `indent` writes the whole document in flow style on one line. Arrays of only numbers, booleans and `null` (for example vectors and colors of a resource) stay on one line: `[1.5, 2.0]`. Strings are written without quotes where they read back as the same string, otherwise in double quotes; strings with line breaks become literal block scalars (`|`).

**Note:** The static methods can be called from any thread. A `YAML` instance should be used by one thread at a time.

## Tutorials

- [Guide: YAML](YAML)
- [YAML 1.2.2 specification](https://yaml.org/spec/1.2.2/)

## Methods

| Return | Signature |
|---|---|
| `Resource` | [deserialize](#deserialize)(text: `String`, type_hint: `StringName` = `&""`, options: `SerializerOptions` = `null`) static |
| `Variant` | [get_data](#get_data)() const |
| `int` | [get_error_column](#get_error_column)() const |
| `int` | [get_error_line](#get_error_line)() const |
| `String` | [get_error_message](#get_error_message)() const |
| `Error` | [parse](#parse)(text: `String`) |
| `Variant` | [parse_string](#parse_string)(text: `String`) static |
| `String` | [serialize](#serialize)(resource: `Resource`, options: `SerializerOptions` = `null`) static |
| `String` | [stringify](#stringify)(data: `Variant`, options: `SerializerOptions` = `null`) static |

## Method Descriptions

### deserialize

`Resource` **deserialize**(text: `String`, type_hint: `StringName` = `&""`, options: `SerializerOptions` = `null`) static

Creates a resource from YAML `text`. The class comes from the key `$type` of the root mapping, or from `type_hint`. Missing keys keep the default value of the class; unknown keys are skipped with a warning. Returns `null` and prints an error if the text can't be read. `options` is accepted for symmetry with `ResourceTextSerializer.deserialize()`; reading YAML has no options yet. The same as `ResourceTextSerializer.deserialize(text, ResourceTextSerializer.FORMAT_YAML, type_hint, options)`.

**GDScript**
```gdscript
var entry = YAML.deserialize("name: Ann\nlevel: 3\n", &"PlayerEntry") as PlayerEntry
```

**C#**
```csharp
var entry = Yaml.Deserialize("name: Ann\nlevel: 3\n", "PlayerEntry") as PlayerEntry;
```

**C++ (GDExtension)**
```cpp
Ref<PlayerEntry> entry = YAML::deserialize("name: Ann\nlevel: 3\n", "PlayerEntry");
```

### get_data

`Variant` **get_data**() const

Returns the document read by the last successful call to [parse](#parse): a `Dictionary`, `Array`, `String`, `int`, `float`, `bool`, or `null` for an empty document or after an error.

### get_error_column

`int` **get_error_column**() const

Returns the column (starting at 1) of the error of the last call to [parse](#parse), or `0` if there was no error.

### get_error_line

`int` **get_error_line**() const

Returns the line (starting at 1) of the error of the last call to [parse](#parse), or `0` if there was no error. For a flow collection or quoted string that is not closed, it is the line where the collection or string starts.

### get_error_message

`String` **get_error_message**() const

Returns the error message of the last call to [parse](#parse), or an empty string if there was no error.

### parse

`Error` **parse**(text: `String`)

Reads the YAML document `text`. Returns `OK` on success; the result is then available with [get_data](#get_data). Returns `ERR_PARSE_ERROR` if the text is not valid YAML or uses a feature that is not supported; [get_error_message](#get_error_message), [get_error_line](#get_error_line) and [get_error_column](#get_error_column) describe the problem.

**GDScript**
```gdscript
var yaml := YAML.new()
if yaml.parse("list: [1, 2\nnext: 3\n") != OK:
	print("%d:%d %s" % [yaml.get_error_line(), yaml.get_error_column(), yaml.get_error_message()])
	# 1:7 The flow sequence is not closed: expected ',' or ']' before line 2.
```

**C#**
```csharp
var yaml = new Yaml();
if (yaml.Parse("list: [1, 2\nnext: 3\n") != Error.Ok)
    GD.Print($"{yaml.GetErrorLine()}:{yaml.GetErrorColumn()} {yaml.GetErrorMessage()}");
```

**C++ (GDExtension)**
```cpp
Ref<YAML> yaml;
yaml.instantiate();
if (yaml->parse("list: [1, 2\nnext: 3\n") != OK) {
	UtilityFunctions::print(vformat("%d:%d %s", yaml->get_error_line(), yaml->get_error_column(), yaml->get_error_message()));
}
```

### parse_string

`Variant` **parse_string**(text: `String`) static

Reads the YAML document `text` and returns it as a tree of `Dictionary`, `Array`, `String`, `int`, `float`, `bool` and `null`. Returns `null` and prints an error with line and column if the text is not valid YAML. Use [parse](#parse) to tell an empty document from an error.

### serialize

`String` **serialize**(resource: `Resource`, options: `SerializerOptions` = `null`) static

Returns `resource` as YAML text, with the same property mapping as the JSON format of [ResourceTextSerializer](Class-ResourceTextSerializer). Of `options`, `indent`, `enums_as_names`, `defaults`, `include_type_marker`, `sort_keys` and `full_precision_floats` apply. `null` uses the project settings under `filesystem/resources/text_formats/`. Returns an empty string and prints an error if the resource can't be written, for example if it contains itself. The same as `ResourceTextSerializer.serialize(resource, ResourceTextSerializer.FORMAT_YAML, options)`.

**GDScript**
```gdscript
var options := SerializerOptions.new()
options.sort_keys = true
options.indent = "    "
var text := YAML.serialize(settings, options)
```

**C#**
```csharp
string text = Yaml.Serialize(settings, new SerializerOptions { SortKeys = true, Indent = "    " });
```

**C++ (GDExtension)**
```cpp
Ref<SerializerOptions> options;
options.instantiate();
options->set_sort_keys(true);
options->set_indent("    ");
String text = YAML::serialize(settings, options);
```

### stringify

`String` **stringify**(data: `Variant`, options: `SerializerOptions` = `null`) static

Returns `data` as a YAML document. `data` can be any value: `Dictionary`, `Array` and packed arrays become mappings and sequences; `bool`, `int`, `float`, `String`, `StringName`, `NodePath` and `null` become scalars. Godot types without YAML syntax (`Vector2`, `Color`, ...) are written as strings, like `JSON.stringify()` does. Of `options`, `indent` and `sort_keys` apply; `null` uses the project settings. Returns an empty string and prints an error for `Object`s, `RID`s, `Callable`s and `Signal`s and for containers that contain themselves.

**GDScript**
```gdscript
var text = YAML.stringify({ "name": "Game", "window": { "width": 1280 }, "tags": ["a", "b"] })
# name: Game
# window:
#   width: 1280
# tags:
#   - a
#   - b
```

**C#**
```csharp
string text = Yaml.Stringify(new Godot.Collections.Dictionary { { "name", "Game" }, { "window", new Godot.Collections.Dictionary { { "width", 1280 } } } });
```

**C++ (GDExtension)**
```cpp
Dictionary window;
window["width"] = 1280;
Dictionary data;
data["name"] = "Game";
data["window"] = window;
String text = YAML::stringify(data);
```
