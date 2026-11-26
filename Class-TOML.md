# TOML

**Inherits:** [TextDataFormat](Class-TextDataFormat) < [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Reads and writes TOML, and any [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) as a TOML file.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Methods](#methods)<br>
4\. [Method Descriptions](#method-descriptions)<br>
&emsp;4.1\. [deserialize](#deserialize)<br>
&emsp;4.2\. [erase_table](#erase_table)<br>
&emsp;4.3\. [erase_table_key](#erase_table_key)<br>
&emsp;4.4\. [get_table_keys](#get_table_keys)<br>
&emsp;4.5\. [get_tables](#get_tables)<br>
&emsp;4.6\. [get_value](#get_value)<br>
&emsp;4.7\. [has_table](#has_table)<br>
&emsp;4.8\. [has_table_key](#has_table_key)<br>
&emsp;4.9\. [parse_string](#parse_string)<br>
&emsp;4.10\. [serialize](#serialize)<br>
&emsp;4.11\. [set_value](#set_value)<br>
&emsp;4.12\. [stringify](#stringify)
<!-- /toc -->

## Description

`TOML` reads and writes [TOML 1.0](https://toml.io/en/v1.0.0) documents, a configuration format that is easy for people to read and edit. A document is read into a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) whose keys keep the order of the file; tables become nested [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html)s, arrays and arrays of tables become [Array](https://docs.godotengine.org/en/stable/classes/class_array.html)s.

The module also registers a loader and a saver for the file extension `.toml`, so any [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) can be saved and loaded as TOML with [`ResourceSaver.save()`](Class-ResourceSaver#save) and [`ResourceLoader.load()`](Class-ResourceLoader#load). It uses the same property mapping as the JSON format of [ResourceTextSerializer](Class-ResourceTextSerializer): the root table has the keys `"$type"` and `"$format_version"`, followed by one key per stored property. Nested resources are sub-tables (`[main]`), arrays of resources are arrays of tables (`[[entries]]`). The module also implements `ResourceTextSerializer.FORMAT_TOML`, so `ResourceTextSerializer.serialize(resource, ResourceTextSerializer.FORMAT_TOML)` and [`ResourceTextSerializer.deserialize()`](Class-ResourceTextSerializer#deserialize) work with TOML like with the built-in formats.

**GDScript**
```gdscript
var settings = AudioBusSettings.new() # A Resource with class_name AudioBusSettings.
settings.master_volume = 0.8
ResourceSaver.save(settings, "user://audio.toml")
var loaded = ResourceLoader.load("user://audio.toml") as AudioBusSettings
print(loaded.master_volume) # Prints 0.8

# Any TOML document as a Dictionary:
var toml = TOML.new()
if toml.parse("[window]\nwidth = 1280\n") == OK:
	print(toml.get_data()["window"]["width"]) # Prints 1280
else:
	print("Line %d: %s" % [toml.get_error_line(), toml.get_error_message()])
```

**C#**
```csharp
var settings = new AudioBusSettings(); // A [GlobalClass] Resource.
settings.MasterVolume = 0.8f;
ResourceSaver.Save(settings, "user://audio.toml");
var loaded = ResourceLoader.Load<AudioBusSettings>("user://audio.toml");
GD.Print(loaded.MasterVolume); // Prints 0.8

// Any TOML document as a Dictionary:
var toml = new Toml();
if (toml.Parse("[window]\nwidth = 1280\n") == Error.Ok)
{
	GD.Print(toml.GetData()["window"].AsGodotDictionary()["width"]); // Prints 1280
}
else
{
	GD.Print($"Line {toml.GetErrorLine()}: {toml.GetErrorMessage()}");
}
```

A resource file looks like this:

```text
"$type" = "AudioBusSettings"
"$format_version" = 1
master_volume = 0.8
mode = "Stereo"

[[buses]]
name = "Music"
volume = 0.5
```

**Reading:** all of TOML 1.0 is supported: tables, dotted keys, arrays of tables, inline tables, basic, literal and multi-line strings, integers in decimal, hexadecimal (`0x`), octal (`0o`) and binary (`0b`), floats including `inf` and `nan`, booleans and comments. Dates and times have no [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html) type and are returned as [String](https://docs.godotengine.org/en/stable/classes/class_string.html)s, as written in the file. Errors stop the parsing and are reported with line and column.

**Writing:** keys keep their order. In each table the plain keys come first, then its sub-tables and arrays of tables, because TOML does not allow a key of a table after the header of one of its sub-tables. Strings with line breaks are written as multi-line strings. Arrays that contain tables together with other values are written with inline tables.

**Note:** TOML has no `null`. `null` is written as an empty string `""`; when a resource is loaded, an empty string sets an object property to `null` and keeps the default value of a number or `bool` property.

**Resource and files:** `TOML` is a [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) (see [TextDataFormat](Class-TextDataFormat)). `load("res://x.toml")` of a plain file returns an instance, while files with a `$type` marker load as the serialized resource. Plain files load with the project default options. The instance methods [`TextDataFormat.load()`](Class-TextDataFormat#load) and [`TextDataFormat.save()`](Class-TextDataFormat#save) work like `ConfigFile.load()` and `ConfigFile.save()`: they do not use the resource cache and do not set `Resource.resource_path`. In exported games `res://` is read-only, so save to `user://`.

**Changes:** changing the data ([`TextDataFormat.data`](Class-TextDataFormat#data) in the inspector, [`TextDataFormat.data`](Class-TextDataFormat#data), `set_value()`, `erase_table()` ...) drops the kept parsed text, so comments and formatting of the file are lost on the next save. [`TextDataFormat.options`](Class-TextDataFormat#options) set to `null` uses the project settings.

**Paths:** a table path is dotted (`"window.size"`); the empty path `""` is the root table. A table name that contains `.` or `\` is escaped with `\` in the path (`"a\.b"` is the one table `a.b`).

**GDScript**
```gdscript
var toml = TOML.new()
toml.set_value("window", "width", 1280)
toml.set_value("window.mode", "fullscreen", false)
toml.save("user://settings.toml")
print(toml.get_value("window", "width")) # Prints 1280
```

**C#**
```csharp
var toml = new Toml();
toml.SetValue("window", "width", 1280);
toml.SetValue("window.mode", "fullscreen", false);
toml.Save("user://settings.toml");
GD.Print(toml.GetValue("window", "width")); // Prints 1280
```

**Note:** The static methods can be called from any thread. A `TOML` instance should be used by one thread at a time.

**GDScript**
```gdscript
ResourceSaver.save(settings, "user://audio.toml")
var loaded = ResourceLoader.load("user://audio.toml") as AudioBusSettings

var toml = TOML.new()
if toml.parse("[window]\nwidth = 1280\n") == OK:
	print(toml.get_data()["window"]["width"]) # Prints 1280
```

**C#**
```csharp
ResourceSaver.Save(settings, "user://audio.toml");
var loaded = ResourceLoader.Load<AudioBusSettings>("user://audio.toml");

var toml = new Toml();
if (toml.Parse("[window]\nwidth = 1280\n") == Error.Ok)
    GD.Print(toml.GetData()["window"].AsGodotDictionary()["width"]); // Prints 1280
```

**C++ (GDExtension)**
```cpp
ResourceSaver::get_singleton()->save(settings, "user://audio.toml");
Ref<AudioBusSettings> loaded = ResourceLoader::get_singleton()->load("user://audio.toml");

Ref<TOML> toml;
toml.instantiate();
if (toml->parse("[window]\nwidth = 1280\n") == OK) {
	Dictionary window = toml->get_data()["window"];
	UtilityFunctions::print(window["width"]); // Prints 1280
}
```

## Tutorials

- [Guide: TOML](TOML)
- [TOML 1.0 specification](https://toml.io/en/v1.0.0)

## Methods

| Return | Signature |
|---|---|
| `Resource` | [deserialize](#deserialize)(text: `String`, type_hint: `StringName` = `&""`, options: `SerializerOptions` = `null`) static |
| `void` | [erase_table](#erase_table)(table_path: `String`) |
| `void` | [erase_table_key](#erase_table_key)(table_path: `String`, key: `String`) |
| `PackedStringArray` | [get_table_keys](#get_table_keys)(table_path: `String`) const |
| `PackedStringArray` | [get_tables](#get_tables)() const |
| `Variant` | [get_value](#get_value)(table_path: `String`, key: `String`, default: `Variant` = `null`) const |
| `bool` | [has_table](#has_table)(table_path: `String`) const |
| `bool` | [has_table_key](#has_table_key)(table_path: `String`, key: `String`) const |
| `Dictionary` | [parse_string](#parse_string)(text: `String`) static |
| `String` | [serialize](#serialize)(resource: `Resource`, options: `SerializerOptions` = `null`) static |
| `void` | [set_value](#set_value)(table_path: `String`, key: `String`, value: `Variant`) |
| `String` | [stringify](#stringify)(data: `Dictionary`) static |

## Method Descriptions

### deserialize
`Resource` **deserialize**(text: `String`, type_hint: `StringName` = `&""`, options: `SerializerOptions` = `null`) static

Creates a resource from TOML `text`. The class comes from the key `"$type"` of the root table, or from `type_hint`. Missing keys keep the default value of the class; unknown keys are skipped with a warning. Returns `null` and prints an error if the text can't be read. `options` is accepted for symmetry with [`ResourceTextSerializer.deserialize()`](Class-ResourceTextSerializer#deserialize); reading TOML has no options yet. The same as `ResourceTextSerializer.deserialize(text, ResourceTextSerializer.FORMAT_TOML, type_hint, options)`.

### erase_table
`void` **erase_table**(table_path: `String`)

Erases the table at `table_path` with all its keys and sub-tables. Prints an error if it does not exist; the root table can't be erased (use [`TextDataFormat.clear()`](Class-TextDataFormat#clear)). Drops the kept parsed text.

### erase_table_key
`void` **erase_table_key**(table_path: `String`, key: `String`)

Erases the key `key` of the table at `table_path`. Prints an error if it does not exist. Drops the kept parsed text.

### get_table_keys
`PackedStringArray` **get_table_keys**(table_path: `String`) const

Returns the keys of the table at `table_path` in file order, or an empty array if the table does not exist.

### get_tables
`PackedStringArray` **get_tables**() const

Returns the dotted paths of all tables, including nested ones, in file order. The root table is not included. Names with `.` or `\` are escaped as described in the class description.

### get_value
`Variant` **get_value**(table_path: `String`, key: `String`, default: `Variant` = `null`) const

Returns the value of `key` in the table at `table_path`, or `default` if the table or key does not exist. Use `""` as `table_path` for the root table.

### has_table
`bool` **has_table**(table_path: `String`) const

Returns `true` if the table at `table_path` exists.

### has_table_key
`bool` **has_table_key**(table_path: `String`, key: `String`) const

Returns `true` if the table at `table_path` has the key `key`.

### parse_string
`Dictionary` **parse_string**(text: `String`) static

Reads the TOML document `text` and returns it as a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html). Returns an empty [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) and prints an error with line and column if the text is not valid TOML.

### serialize
`String` **serialize**(resource: `Resource`, options: `SerializerOptions` = `null`) static

Returns `resource` as TOML text, with the same property mapping as the JSON format of [ResourceTextSerializer](Class-ResourceTextSerializer). Of `options`, [`SerializerOptions.enums_as_names`](Class-SerializerOptions#enums_as_names), [`SerializerOptions.defaults`](Class-SerializerOptions#defaults), [`SerializerOptions.include_type_marker`](Class-SerializerOptions#include_type_marker), [`SerializerOptions.sort_keys`](Class-SerializerOptions#sort_keys) and [`SerializerOptions.full_precision_floats`](Class-SerializerOptions#full_precision_floats) apply; TOML ignores [`SerializerOptions.indent`](Class-SerializerOptions#indent). `null` uses the project settings under `filesystem/resources/text_formats/`. Returns an empty string and prints an error if the resource can't be written, for example if it contains itself. The same as `ResourceTextSerializer.serialize(resource, ResourceTextSerializer.FORMAT_TOML, options)`.

### set_value
`void` **set_value**(table_path: `String`, key: `String`, value: `Variant`)

Sets the value of `key` in the table at `table_path`; missing tables are created. TOML has no `null`, so a `null` `value` erases the key. Use `""` as `table_path` for the root table. Drops the kept parsed text.

### stringify
`String` **stringify**(data: `Dictionary`) static

Returns `data` as a TOML document. Values can be `bool`, `int`, `float`, [String](https://docs.godotengine.org/en/stable/classes/class_string.html), [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html), [NodePath](https://docs.godotengine.org/en/stable/classes/class_nodepath.html), [Array](https://docs.godotengine.org/en/stable/classes/class_array.html), packed arrays and [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html); `null` is written as `""`. Returns an empty string and prints an error for other types (for example [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) or [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)) and for containers that contain themselves.

**GDScript**
```gdscript
var text = TOML.stringify({ "name": "Game", "window": { "width": 1280 } })
# name = "Game"
#
# [window]
# width = 1280
```

**C#**
```csharp
string text = Toml.Stringify(new Godot.Collections.Dictionary { { "name", "Game" }, { "window", new Godot.Collections.Dictionary { { "width", 1280 } } } });
```
