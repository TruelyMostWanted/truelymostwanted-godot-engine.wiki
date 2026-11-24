# TOML

**Inherits:** `RefCounted`

Reads and writes TOML, and any `Resource` as a TOML file. Part of the module `modules/toml` (build option `module_toml_enabled`, on by default).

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

`TOML` reads and writes [TOML 1.0](https://toml.io/en/v1.0.0) documents. A document is read into a `Dictionary` whose keys keep the order of the file; tables become nested `Dictionary`s, arrays and arrays of tables become `Array`s.

The module also registers a loader and a saver for the extension `.toml`, so any `Resource` can be saved and loaded as TOML with `ResourceSaver.save()` and `ResourceLoader.load()`. It uses the same property mapping as the JSON format of [ResourceTextSerializer](Class-ResourceTextSerializer): the root table has the keys `"$type"` and `"$format_version"`, followed by one key per stored property. Nested resources are sub-tables (`[main]`), arrays of resources are arrays of tables (`[[entries]]`). The module also implements `ResourceTextSerializer.FORMAT_TOML`, so `ResourceTextSerializer.serialize(resource, ResourceTextSerializer.FORMAT_TOML)` and `ResourceTextSerializer.deserialize` work with TOML like with the built-in formats.

In C# the class is called `Toml`.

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

**Reading:** all of TOML 1.0 is supported: tables, dotted keys, arrays of tables, inline tables, basic, literal and multi-line strings, integers in decimal, hexadecimal (`0x`), octal (`0o`) and binary (`0b`), floats including `inf` and `nan`, booleans and comments. Dates and times have no `Variant` type and are returned as `String`s, as written in the file. Errors stop the parsing and are reported with line and column.

**Writing:** keys keep their order. In each table the plain keys come first, then its sub-tables and arrays of tables, because TOML does not allow a key of a table after the header of one of its sub-tables. Strings with line breaks are written as multi-line strings. Arrays that contain tables together with other values are written with inline tables.

**Note:** TOML has no `null`. `null` is written as an empty string `""`; when a resource is loaded, an empty string sets an object property to `null` and keeps the default value of a number or `bool` property.

**Note:** The static methods can be called from any thread. A `TOML` instance should be used by one thread at a time.

## Tutorials

- [Guide: TOML](TOML)
- [TOML 1.0 specification](https://toml.io/en/v1.0.0)

## Methods

| Return | Signature |
|---|---|
| `Resource` | [deserialize](#deserialize)(text: `String`, type_hint: `StringName` = `&""`, options: `SerializerOptions` = `null`) static |
| `Dictionary` | [get_data](#get_data)() const |
| `int` | [get_error_column](#get_error_column)() const |
| `int` | [get_error_line](#get_error_line)() const |
| `String` | [get_error_message](#get_error_message)() const |
| `Error` | [parse](#parse)(text: `String`) |
| `Dictionary` | [parse_string](#parse_string)(text: `String`) static |
| `String` | [serialize](#serialize)(resource: `Resource`, options: `SerializerOptions` = `null`) static |
| `String` | [stringify](#stringify)(data: `Dictionary`) static |

## Method Descriptions

### deserialize

`Resource` **deserialize**(text: `String`, type_hint: `StringName` = `&""`, options: `SerializerOptions` = `null`) static

Creates a resource from TOML `text`. The class comes from the key `"$type"` of the root table, or from `type_hint`. Missing keys keep the default value of the class; unknown keys are skipped with a warning. Returns `null` and prints an error if the text can't be read. `options` is accepted for symmetry with `ResourceTextSerializer.deserialize`; reading TOML has no options yet. The same as `ResourceTextSerializer.deserialize(text, ResourceTextSerializer.FORMAT_TOML, type_hint, options)`.

**GDScript**
```gdscript
var settings = TOML.deserialize(text, &"AudioBusSettings") as AudioBusSettings
```

**C#**
```csharp
var settings = (AudioBusSettings)Toml.Deserialize(text, "AudioBusSettings");
```

**C++ (GDExtension)**
```cpp
Ref<AudioBusSettings> settings = TOML::deserialize(text, "AudioBusSettings");
```

### get_data

`Dictionary` **get_data**() const

Returns the document read by the last successful call to [parse](#parse), or an empty `Dictionary`.

### get_error_column

`int` **get_error_column**() const

Returns the column (starting at 1) of the error of the last call to [parse](#parse), or `0` if there was no error.

### get_error_line

`int` **get_error_line**() const

Returns the line (starting at 1) of the error of the last call to [parse](#parse), or `0` if there was no error.

### get_error_message

`String` **get_error_message**() const

Returns the error message of the last call to [parse](#parse), or an empty string if there was no error.

### parse

`Error` **parse**(text: `String`)

Reads the TOML document `text`. Returns `OK` on success; the result is then available with [get_data](#get_data). Returns `ERR_PARSE_ERROR` if the text is not valid TOML; [get_error_message](#get_error_message), [get_error_line](#get_error_line) and [get_error_column](#get_error_column) describe the problem.

### parse_string

`Dictionary` **parse_string**(text: `String`) static

Reads the TOML document `text` and returns it as a `Dictionary`. Returns an empty `Dictionary` and prints an error with line and column if the text is not valid TOML.

### serialize

`String` **serialize**(resource: `Resource`, options: `SerializerOptions` = `null`) static

Returns `resource` as TOML text, with the same property mapping as the JSON format of [ResourceTextSerializer](Class-ResourceTextSerializer). Of `options`, `SerializerOptions.enums_as_names`, `SerializerOptions.defaults`, `SerializerOptions.include_type_marker`, `SerializerOptions.sort_keys` and `SerializerOptions.full_precision_floats` apply; TOML ignores `SerializerOptions.indent`. `null` uses the project settings under `filesystem/resources/text_formats/`. Returns an empty string and prints an error if the resource can't be written, for example if it contains itself. The same as `ResourceTextSerializer.serialize(resource, ResourceTextSerializer.FORMAT_TOML, options)`. See [SerializerOptions](Class-SerializerOptions).

**GDScript**
```gdscript
var options = SerializerOptions.new()
options.enums_as_names = false
options.sort_keys = true
var text = TOML.serialize(settings, options)
```

**C#**
```csharp
var options = new SerializerOptions { EnumsAsNames = false, SortKeys = true };
string text = Toml.Serialize(settings, options);
```

**C++ (GDExtension)**
```cpp
Ref<SerializerOptions> options;
options.instantiate();
options->set_enums_as_names(false);
options->set_sort_keys(true);
String text = TOML::serialize(settings, options);
```

### stringify

`String` **stringify**(data: `Dictionary`) static

Returns `data` as a TOML document. Values can be `bool`, `int`, `float`, `String`, `StringName`, `NodePath`, `Array`, packed arrays and `Dictionary`; `null` is written as `""`. Returns an empty string and prints an error for other types (for example `Vector2` or `Object`) and for containers that contain themselves.

**GDScript**
```gdscript
var text = TOML.stringify({ "name": "Game", "window": { "width": 1280 } })
```

**C#**
```csharp
string text = Toml.Stringify(new Godot.Collections.Dictionary { { "name", "Game" }, { "window", new Godot.Collections.Dictionary { { "width", 1280 } } } });
```

**C++ (GDExtension)**
```cpp
Dictionary window;
window["width"] = 1280;
Dictionary data;
data["name"] = "Game";
data["window"] = window;
String text = TOML::stringify(data);
```
