# JSON

**Inherits:** [TextDataFile](Class-TextDataFile) < [TextFile](Class-TextFile) < `Resource`

Godot's `JSON` class, extended in this engine with [serialize](#serialize) and [deserialize](#deserialize) for resources, and with the text options `indent`, `root_key` and `spacing`. The methods of Godot (`parse()`, `parse_string()`, `stringify()`, `from_native()`, `to_native()`) are listed too, because the class reference of this engine has them; the [Godot class reference](https://docs.godotengine.org/en/stable/classes/class_json.html) describes them in more detail.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Enumerations](#enumerations)<br>
&emsp;4.1\. [enum Whitespace](#enum-whitespace)<br>
5\. [Methods](#methods)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [data](#data)<br>
&emsp;6.2\. [indent](#indent)<br>
&emsp;6.3\. [root_key](#root_key)<br>
&emsp;6.4\. [spacing](#spacing)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [deserialize](#deserialize)<br>
&emsp;7.2\. [from_native](#from_native)<br>
&emsp;7.3\. [get_error_line](#get_error_line)<br>
&emsp;7.4\. [get_error_message](#get_error_message)<br>
&emsp;7.5\. [get_parsed_text](#get_parsed_text)<br>
&emsp;7.6\. [parse](#parse)<br>
&emsp;7.7\. [parse_string](#parse_string)<br>
&emsp;7.8\. [serialize](#serialize)<br>
&emsp;7.9\. [stringify](#stringify)<br>
&emsp;7.10\. [to_native](#to_native)
<!-- /toc -->

## Description

`JSON.stringify()` writes plain data and keeps an `Object` as it is; `JSON.parse_string()` returns plain data. To write a `Resource` with its stored properties, sub-resources and type marker, use [serialize](#serialize); [deserialize](#deserialize) creates the resource again. Both are shortcuts for `ResourceTextSerializer` with `FORMAT_JSON`. The other format classes [XML](Class-XML), [INI](Class-INI) and [CSV](Class-CSV) have the same two methods.

The text options (`indent`, `root_key`, `spacing`) are properties of the `JSON` instance. Pass an instance as the last argument (`format`) of `serialize()` and `deserialize()`; `null` uses the project settings. [SerializerOptions](Class-SerializerOptions) chooses the mapping of the objects only.

`JSON` is a [TextDataFile](Class-TextDataFile): it inherits `load()`, `save()`, `set_text()`, `get_text()`, `get_error_message()`, `get_error_line()`, `get_error_column()`, `get_save_text()`, `get_recognized_extensions()`, `is_recognized_path()`, `validate()` and `clear()`. The only extension is `.json`. The `.tres` and `.res` savers do not write it any more: save a `JSON` with `save()`. `set_text()` parses the text and keeps it; `get_text()` returns the kept text, or the encoded `data` after a change. The static methods of Godot (`stringify()`, `parse_string()`, `from_native()`, `to_native()`) are unchanged. See [Text files](Text-Files).

In C# the class is called `Json`.

**GDScript**
```gdscript
var text := JSON.serialize(settings)
var copy := JSON.deserialize(text) as AudioSettings
```

**C#**
```csharp
string text = Json.Serialize(settings);
var copy = (AudioSettings)Json.Deserialize(text);
```

**C++ (GDExtension)**
```cpp
String text = JSON::serialize(settings);
Ref<AudioSettings> copy = JSON::deserialize(text);
```

## Tutorials

- [Guide: Text serialization](Text-Serialization)

## Properties

| Type | Name | Default |
|---|---|---|
| `Variant` | [data](#data) | `null` |
| `String` | [indent](#indent) | `"  "` |
| `bool` | [root_key](#root_key) | `false` |
| `Whitespace` | [spacing](#spacing) | `0` |

## Enumerations

### enum Whitespace

| Constant | Value | Description |
|---|---|---|
| `SPACE_AFTER_COLON` | 1 | A space after the colon of each key, as `json.dumps` of the Python standard library writes it. |
| `SPACE_AFTER_COMMA` | 2 | A space after each comma. |

## Methods

| Return | Signature |
|---|---|
| `Resource` | [deserialize](#deserialize)(text: `String`, type_hint: `StringName` = `&""`, options: `SerializerOptions` = `null`, format: `JSON` = `null`) static |
| `Variant` | [from_native](#from_native)(variant: `Variant`, full_objects: `bool` = `false`) static |
| `int` | [get_error_line](#get_error_line)() const |
| `String` | [get_error_message](#get_error_message)() const |
| `String` | [get_parsed_text](#get_parsed_text)() const |
| `int` | [parse](#parse)(text: `String`, keep_text: `bool` = `false`) |
| `Variant` | [parse_string](#parse_string)(json_string: `String`) static |
| `String` | [serialize](#serialize)(resource: `Resource`, options: `SerializerOptions` = `null`, format: `JSON` = `null`) static |
| `String` | [stringify](#stringify)(data: `Variant`, indent: `String` = `""`, sort_keys: `bool` = `true`, full_precision: `bool` = `false`) static |
| `Variant` | [to_native](#to_native)(json: `Variant`, allow_objects: `bool` = `false`) static |

## Property Descriptions

### data
`Variant` **data** = `null`
- `void set_data(value: Variant)`
- `Variant get_data()`

The parsed JSON data in `Variant` form. Setting it clears the parsed text ([get_parsed_text](#get_parsed_text)) and the error of the last [parse](#parse).

### indent
`String` **indent** = `"  "`
- `void set_indent(value: String)`
- `String get_indent()`

The indentation of one level (two spaces; older versions of this engine wrote a tab). An empty string writes the JSON on one line.

### root_key
`bool` **root_key** = `false`
- `void set_root_key(value: bool)`
- `bool is_root_key()`

If `true`, the records of a table are written under the table name (`{"Items": [...]}`) instead of as a list at the root. Used by `DataTable.to_text()` and the writers.

### spacing
`Whitespace` **spacing** = `0`
- `void set_spacing(value: Whitespace)`
- `Whitespace get_spacing()`

Separators of a compact JSON text (an empty `indent`): `SPACE_AFTER_COLON` writes a space after each `:`, `SPACE_AFTER_COMMA` a space after each `,`.

## Method Descriptions

### deserialize

`Resource` **deserialize**(text: `String`, type_hint: `StringName` = `&""`, options: `SerializerOptions` = `null`, format: `JSON` = `null`) static

Creates a `Resource` from JSON `text` written by [serialize](#serialize). The class comes from the key `"$type"` of the root object, or from `type_hint`. Returns `null` and prints an error if the text can't be read. The same as `ResourceTextSerializer.deserialize(text, ResourceTextSerializer.FORMAT_JSON, type_hint, options, format)`.

`format`: A [JSON](Class-JSON) whose properties set the text, for example `JSON.indent`; `null` uses the project settings.

**Note:** Use `parse()` or `parse_string()` for plain data; [deserialize](#deserialize) is for resources only.

**GDScript**
```gdscript
var options := SerializerOptions.new()
options.include_metadata = false
var text := JSON.serialize(settings, options)
var copy := JSON.deserialize(text, &"AudioSettings") as AudioSettings # Without the metadata, the hint is needed.
```

**C#**
```csharp
string text = Json.Serialize(settings, new SerializerOptions { IncludeMetadata = false });
var copy = (AudioSettings)Json.Deserialize(text, "AudioSettings");
```

**C++ (GDExtension)**
```cpp
Ref<SerializerOptions> options;
options.instantiate();
options->set_include_metadata(false);
String text = JSON::serialize(settings, options);
Ref<AudioSettings> copy = JSON::deserialize(text, "AudioSettings");
```

### from_native

`Variant` **from_native**(variant: `Variant`, full_objects: `bool` = `false`) static

Converts a native engine type to a JSON-compliant value. By default, objects are ignored for security reasons, unless `full_objects` is `true`. Convert a native value to a JSON string with `JSON.stringify(JSON.from_native(value, full_objects))`.

### get_error_line

`int` **get_error_line**() const

Returns `0` if the last call to [parse](#parse) was successful, or the line number where the parse failed. The line is 0-based, as in Godot (compatibility); the messages of [JSONReader](Class-JSONReader) and `parse_document()` count lines from 1.

### get_error_message

`String` **get_error_message**() const

Returns an empty string if the last call to [parse](#parse) was successful, or the error message if it failed.

### get_parsed_text

`String` **get_parsed_text**() const

Returns the text parsed by [parse](#parse). Requires `keep_text` to be `true` in [parse](#parse).

### parse

`int` **parse**(text: `String`, keep_text: `bool` = `false`)

Parses `text` and returns an `Error`. If the parse was successful, it returns `OK` and the result is in [data](#data). If not, use [get_error_line](#get_error_line) and [get_error_message](#get_error_message). The optional `keep_text` argument keeps a copy of the original text, which [get_parsed_text](#get_parsed_text) returns and which is used when saving the resource.

### parse_string

`Variant` **parse_string**(json_string: `String`) static

Parses `json_string` and returns the parsed data. Returns `null` if the parse failed.

### serialize

`String` **serialize**(resource: `Resource`, options: `SerializerOptions` = `null`, format: `JSON` = `null`) static

Returns `resource` as JSON text, with its stored properties and sub-resources. The root `"$type"` and `"$format_version"` are written only if [SerializerOptions](Class-SerializerOptions) `include_metadata` is `true` (default `false`); a nested value keeps `$type` where its real type differs from the declared one. A file without `$format_version` is read as the current layout. `options` chooses the properties and the mapping (see [SerializerOptions](Class-SerializerOptions)); `null` uses the project settings `filesystem/resources/text_formats/*`. Returns an empty `String` and prints an error if the resource can't be written. The same as `ResourceTextSerializer.serialize(resource, ResourceTextSerializer.FORMAT_JSON, options, format)`.

`format`: A [JSON](Class-JSON) whose properties set the text, for example `JSON.indent`; `null` uses the project settings.

**Note:** [stringify](#stringify) writes plain data and keeps an `Object` as it is; use [serialize](#serialize) for resources.

**GDScript**
```gdscript
var options := SerializerOptions.new()
options.sort_keys = true
var format := JSON.new()
format.indent = ""
var line := JSON.serialize(settings, options, format) # One line, keys sorted.
```

**C#**
```csharp
string line = Json.Serialize(settings, new SerializerOptions { SortKeys = true }, new Json { Indent = "" });
```

**C++ (GDExtension)**
```cpp
Ref<SerializerOptions> options;
options.instantiate();
options->set_sort_keys(true);
Ref<JSON> format;
format.instantiate();
format->set_indent("");
String line = JSON::serialize(settings, options, format);
```

### stringify

`String` **stringify**(data: `Variant`, indent: `String` = `""`, sort_keys: `bool` = `true`, full_precision: `bool` = `false`) static

Converts a `Variant` to JSON text and returns it. If `sort_keys` is `true`, the keys of any `Dictionary` are sorted alphabetically. If `full_precision` is `true`, the floats are written with all digits that guarantee an exact decoding. The JSON specification has no integer type, so all numbers are written as numbers without a type.

### to_native

`Variant` **to_native**(json: `Variant`, allow_objects: `bool` = `false`) static

Converts a JSON-compliant value that was created with [from_native](#from_native) back to native engine types. By default, objects are ignored for security reasons, unless `allow_objects` is `true`. Convert a JSON string back with `JSON.to_native(JSON.parse_string(string), allow_objects)`.
