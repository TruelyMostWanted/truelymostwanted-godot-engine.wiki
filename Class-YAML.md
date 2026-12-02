# YAML

**Inherits:** [TextDataFormat](Class-TextDataFormat) < [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Reads and writes YAML, and any [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) as a YAML file.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [data](#data)<br>
&emsp;5.2\. [indent](#indent)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [add_document](#add_document)<br>
&emsp;6.2\. [deserialize](#deserialize)<br>
&emsp;6.3\. [erase_value](#erase_value)<br>
&emsp;6.4\. [get_document](#get_document)<br>
&emsp;6.5\. [get_document_count](#get_document_count)<br>
&emsp;6.6\. [get_value](#get_value)<br>
&emsp;6.7\. [has_value](#has_value)<br>
&emsp;6.8\. [parse_string](#parse_string)<br>
&emsp;6.9\. [remove_document](#remove_document)<br>
&emsp;6.10\. [serialize](#serialize)<br>
&emsp;6.11\. [set_value](#set_value)<br>
&emsp;6.12\. [stringify](#stringify)
<!-- /toc -->

## Description

`YAML` reads and writes [YAML 1.2](https://yaml.org/spec/1.2.2/) documents, a configuration and data format that is easy for people to read and edit. A document is read into a tree of [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) (mappings, keys in the order of the file), [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) (sequences), [String](https://docs.godotengine.org/en/stable/classes/class_string.html), `int`, `float`, `bool` and `null`.

The module also registers a loader and a saver for the file extensions `.yaml` and `.yml`, so any [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) can be saved and loaded as YAML with [`ResourceSaver.save()`](Class-ResourceSaver#save) and [`ResourceLoader.load()`](Class-ResourceLoader#load). It uses the same property mapping as the JSON and TOML formats of [ResourceTextSerializer](Class-ResourceTextSerializer): the root mapping has the keys `$type` and `$format_version`, followed by one key per stored property; nested resources are nested mappings, arrays of resources are sequences of mappings. YAML files without a `$type` key are left to other loaders unless a type hint is given. The module also implements `ResourceTextSerializer.FORMAT_YAML`, so `ResourceTextSerializer.serialize(resource, ResourceTextSerializer.FORMAT_YAML)` and [`ResourceTextSerializer.deserialize()`](Class-ResourceTextSerializer#deserialize) work with YAML like with the built-in formats.

**GDScript**
```gdscript
var settings = AudioBusSettings.new() # A Resource with class_name AudioBusSettings.
settings.master_volume = 0.8
ResourceSaver.save(settings, "user://audio.yaml")
var loaded = ResourceLoader.load("user://audio.yaml") as AudioBusSettings
print(loaded.master_volume) # Prints 0.8

# Any YAML document:
var yaml = YAML.new()
if yaml.parse("window:\n  width: 1280\n") == OK:
	print(yaml.get_data()["window"]["width"]) # Prints 1280
else:
	print("Line %d: %s" % [yaml.get_error_line(), yaml.get_error_message()])
```

**C#**
```csharp
var settings = new AudioBusSettings(); // A [GlobalClass] Resource.
settings.MasterVolume = 0.8f;
ResourceSaver.Save(settings, "user://audio.yaml");
var loaded = ResourceLoader.Load<AudioBusSettings>("user://audio.yaml");
GD.Print(loaded.MasterVolume); // Prints 0.8

// Any YAML document:
var yaml = new Yaml();
if (yaml.Parse("window:\n  width: 1280\n") == Error.Ok)
{
	GD.Print(yaml.GetData().AsGodotDictionary()["window"].AsGodotDictionary()["width"]); // Prints 1280
}
else
{
	GD.Print($"Line {yaml.GetErrorLine()}: {yaml.GetErrorMessage()}");
}
```

A resource file looks like this:

```text
$type: AudioBusSettings
$format_version: 1
master_volume: 0.8
mode: Stereo
buses:
  - name: Music
    volume: 0.5
    offset: [0.0, 1.5]
```

**Reading:** block mappings and sequences (also `- key: value` entries and sequences at the indentation of their key), flow mappings and sequences (`{a: 1}`, `[1, 2]`) over one or more lines, plain, single-quoted and double-quoted scalars with all YAML escapes and line folding, literal (`|`) and folded (`>`) block scalars with chomping (`-`, `+`) and indentation indicators, comments, the `%YAML` directive at the start, and several documents, each started by `---` and optionally ended by `...`. Plain scalars are typed by the YAML 1.2 core schema: `null`, `~` and empty values are `null`; `true` and `false` are `bool`s (YAML 1.2 does not treat `yes` or `on` as booleans); integers in decimal, octal (`0o17`) and hexadecimal (`0x1F`) are `int`s; numbers with a point or exponent, `.inf`, `-.inf` and `.nan` are `float`s; everything else is a [String](https://docs.godotengine.org/en/stable/classes/class_string.html). Quoted and block scalars are always strings, and so are mapping keys. The tags `!!str`, `!!int`, `!!float`, `!!bool` and `!!null` set the type of a scalar.

**Not supported:** anchors (`&a`) and aliases (`*a`), merge keys (`<<`), other tags and the `%TAG` directive, complex keys (`?`), collections as keys, content on the line of `---`, tabs in indentation, plain scalars over several lines inside flow collections, integers outside 64 bits and nesting deeper than 256 levels. They stop the parsing with an error that has the line and column. Comments are not kept when a document is written again.

**Writing:** keys keep their order (or are sorted with [`SerializerOptions.sort_keys`](Class-SerializerOptions#sort_keys)). Mappings and sequences are written in block style, indented by the number of spaces in [`YAML.indent`](#indent) (a tab counts as four spaces); an empty [`YAML.indent`](#indent) writes the whole document in flow style on one line. Arrays of only numbers, booleans and `null` (for example vectors and colors of a resource) stay on one line: `[1.5, 2.0]`. Strings are written without quotes where they read back as the same string, otherwise in double quotes; strings with line breaks become literal block scalars (`|`).

**Resource and files:** `YAML` is a [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) (see [TextDataFormat](Class-TextDataFormat)). `load("res://x.yaml")` of a plain file returns an instance, while files with a `$type` marker load as the serialized resource. Plain files load with the project default options. The instance methods [`TextDataFormat.load()`](Class-TextDataFormat#load) and [`TextDataFormat.save()`](Class-TextDataFormat#save) work like `ConfigFile.load()` and `ConfigFile.save()`: they do not use the resource cache and do not set `Resource.resource_path`. In exported games `res://` is read-only, so save to `user://`.

**Changes:** changing the data ([`TextDataFormat.data`](Class-TextDataFormat#data) in the inspector, [`TextDataFormat.data`](Class-TextDataFormat#data), `set_value()`, `erase_value()` ...) drops the kept parsed text, so comments and formatting of the file are lost on the next save. The format properties set to `null` use the project settings. The extensions `.yaml` and `.yml` are recognized.

**Paths:** a path is made of mapping keys and sequence indices separated by `/` (`"enemies/0/name"`); the empty path is the whole document. Inside a key, `~` is written `~0` and `/` is written `~1`, as in JSON Pointer ([RFC 6901](https://www.rfc-editor.org/rfc/rfc6901)). `set_value()` with an index equal to the size of the sequence appends.

**Several documents:** a file can hold several documents separated by `---` lines. [`TextDataFormat.data`](Class-TextDataFormat#data) is the first document, so files with one document and all path methods work on it; `get_document_count()`, `get_document()`, `add_document()` and `remove_document()` reach all documents. Writing puts `---` before every document after the first. `parse_string()`, `stringify()`, `serialize()` and `deserialize()` use the first document only. `Resource.duplicate()` copies only the first document.

**GDScript**
```gdscript
var yaml = YAML.new()
yaml.parse("enemies:\n  - name: Slime\n")
yaml.set_value("enemies/0/hp", 12)
yaml.set_value("enemies/1", { "name": "Bat" }) # Index 1 == size, so this appends.
print(yaml.get_value("enemies/1/name")) # Prints Bat
```

**C#**
```csharp
var yaml = new Yaml();
yaml.Parse("enemies:\n  - name: Slime\n");
yaml.SetValue("enemies/0/hp", 12);
yaml.SetValue("enemies/1", new Godot.Collections.Dictionary { { "name", "Bat" } }); // Index 1 == size, so this appends.
GD.Print(yaml.GetValue("enemies/1/name")); // Prints Bat
```

**Note:** The static methods can be called from any thread. A `YAML` instance should be used by one thread at a time.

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

## Tutorials

- [Guide: YAML](YAML)
- [YAML 1.2.2 specification](https://yaml.org/spec/1.2.2/)

## Properties

| Type | Name | Default |
|---|---|---|
| `Variant` | [data](#data) | `{}` |
| `String` | [indent](#indent) | `"  "` |

## Methods

| Return | Signature |
|---|---|
| `void` | [add_document](#add_document)(data: `Variant`) |
| `Resource` | [deserialize](#deserialize)(text: `String`, type_hint: `StringName` = `&""`, options: `SerializerOptions` = `null`, format: `YAML` = `null`) static |
| `void` | [erase_value](#erase_value)(path: `String`) |
| `Variant` | [get_document](#get_document)(index: `int`) const |
| `int` | [get_document_count](#get_document_count)() const |
| `Variant` | [get_value](#get_value)(path: `String`, default: `Variant` = `null`) const |
| `bool` | [has_value](#has_value)(path: `String`) const |
| `Variant` | [parse_string](#parse_string)(text: `String`) static |
| `void` | [remove_document](#remove_document)(index: `int`) |
| `String` | [serialize](#serialize)(resource: `Resource`, options: `SerializerOptions` = `null`, format: `YAML` = `null`) static |
| `void` | [set_value](#set_value)(path: `String`, value: `Variant`) |
| `String` | [stringify](#stringify)(data: `Variant`, options: `SerializerOptions` = `null`, format: `YAML` = `null`) static |

## Property Descriptions

### data
`Variant` **data** = `{}`
- `void set_data(value: Variant)`
- `Variant get_data()`

### indent
`String` **indent** = `"  "`
- `void set_indent(value: String)`
- `String get_indent()`

The indentation of one level of the YAML text.

## Method Descriptions

### add_document
`void` **add_document**(data: `Variant`)

Appends `data` as a new document after the last one. Drops the kept parsed text.

### deserialize
`Resource` **deserialize**(text: `String`, type_hint: `StringName` = `&""`, options: `SerializerOptions` = `null`, format: `YAML` = `null`) static

Creates a resource from YAML `text`. The class comes from the key `$type` of the root mapping, or from `type_hint`. Missing keys keep the default value of the class; unknown keys are skipped with a warning. Returns `null` and prints an error if the text can't be read. `options` is accepted for symmetry with [`ResourceTextSerializer.deserialize()`](Class-ResourceTextSerializer#deserialize); reading YAML has no options yet. The same as `ResourceTextSerializer.deserialize(text, ResourceTextSerializer.FORMAT_YAML, type_hint, options)`.

`format`: A [YAML](Class-YAML) whose properties set the text, for example `YAML.indent`; `null` uses the project settings.

**GDScript**
```gdscript
var entry = YAML.deserialize("name: Ann\nlevel: 3\n", &"PlayerEntry") as PlayerEntry
```

**C#**
```csharp
var entry = Yaml.Deserialize("name: Ann\nlevel: 3\n", "PlayerEntry") as PlayerEntry;
```

### erase_value
`void` **erase_value**(path: `String`)

Erases the mapping key or removes the sequence element at `path`. Prints an error if it does not exist. An empty `path` clears all documents (see [`TextDataFormat.clear()`](Class-TextDataFormat#clear)). Drops the kept parsed text.

### get_document
`Variant` **get_document**(index: `int`) const

Returns the document at `index`; `0` is [`TextDataFormat.data`](Class-TextDataFormat#data). Dictionaries and arrays are returned by reference, so changing them changes the document (call `add_document()` or `remove_document()`, or set [`TextDataFormat.data`](Class-TextDataFormat#data), to drop the kept parsed text). Prints an error and returns `null` if `index` is out of range.

### get_document_count
`int` **get_document_count**() const

Returns the number of documents. It is at least `1`: an empty file is one `null` document.

### get_value
`Variant` **get_value**(path: `String`, default: `Variant` = `null`) const

Returns the value at `path`, or `default` if the path does not exist.

### has_value
`bool` **has_value**(path: `String`) const

Returns `true` if a value exists at `path`.

### parse_string
`Variant` **parse_string**(text: `String`) static

Reads the YAML document `text` and returns it as a tree of [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html), [Array](https://docs.godotengine.org/en/stable/classes/class_array.html), [String](https://docs.godotengine.org/en/stable/classes/class_string.html), `int`, `float`, `bool` and `null`. Returns `null` and prints an error with line and column if the text is not valid YAML. Use [`TextDataFormat.parse()`](Class-TextDataFormat#parse) to tell an empty document from an error. If `text` has several documents, returns the first one.

### remove_document
`void` **remove_document**(index: `int`)

Removes the document at `index`. Removing document `0` makes the next document [`TextDataFormat.data`](Class-TextDataFormat#data); removing the only document clears it. Prints an error if `index` is out of range. Drops the kept parsed text.

### serialize
`String` **serialize**(resource: `Resource`, options: `SerializerOptions` = `null`, format: `YAML` = `null`) static

Returns `resource` as YAML text, with the same property mapping as the JSON format of [ResourceTextSerializer](Class-ResourceTextSerializer). Of `options`, [`SerializerOptions.enums_as_names`](Class-SerializerOptions#enums_as_names), [`SerializerOptions.defaults`](Class-SerializerOptions#defaults), [`SerializerOptions.include_type_marker`](Class-SerializerOptions#include_type_marker), [`SerializerOptions.sort_keys`](Class-SerializerOptions#sort_keys) and [`SerializerOptions.full_precision_floats`](Class-SerializerOptions#full_precision_floats) apply. [`YAML.indent`](#indent) comes from `format`. `null` uses the project settings under `filesystem/resources/text_formats/`. Returns an empty string and prints an error if the resource can't be written, for example if it contains itself. The same as `ResourceTextSerializer.serialize(resource, ResourceTextSerializer.FORMAT_YAML, options, format)`.

`format`: A [YAML](Class-YAML) whose properties set the text, for example `YAML.indent`; `null` uses the project settings.

### set_value
`void` **set_value**(path: `String`, value: `Variant`)

Sets the value at `path`. An empty `path` replaces the whole document. Missing mappings on the way are created. An index equal to the size of a sequence appends to it. Drops the kept parsed text.

### stringify
`String` **stringify**(data: `Variant`, options: `SerializerOptions` = `null`, format: `YAML` = `null`) static

Returns `data` as a YAML document. `data` can be any value: [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html), [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) and packed arrays become mappings and sequences; `bool`, `int`, `float`, [String](https://docs.godotengine.org/en/stable/classes/class_string.html), [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html), [NodePath](https://docs.godotengine.org/en/stable/classes/class_nodepath.html) and `null` become scalars. Godot types without YAML syntax ([Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html), [Color](https://docs.godotengine.org/en/stable/classes/class_color.html), ...) are written as strings, like [`JSON.stringify()`](Class-JSON#stringify) does. Of `options`, [`YAML.indent`](#indent) and [`SerializerOptions.sort_keys`](Class-SerializerOptions#sort_keys) apply; `null` uses the project settings. Returns an empty string and prints an error for [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)s, [RID](https://docs.godotengine.org/en/stable/classes/class_rid.html)s, [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html)s and [Signal](https://docs.godotengine.org/en/stable/classes/class_signal.html)s and for containers that contain themselves.

`format`: A [YAML](Class-YAML) whose properties set the text, for example `YAML.indent`; `null` uses the project settings.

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
