# INI

**Inherits:** `RefCounted`

Reads and writes INI text as dictionaries, and any `Resource` as INI.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Methods](#methods)<br>
4\. [Method Descriptions](#method-descriptions)<br>
&emsp;4.1\. [deserialize](#deserialize)<br>
&emsp;4.2\. [get_data](#get_data)<br>
&emsp;4.3\. [get_error_line](#get_error_line)<br>
&emsp;4.4\. [get_error_message](#get_error_message)<br>
&emsp;4.5\. [parse](#parse)<br>
&emsp;4.6\. [parse_string](#parse_string)<br>
&emsp;4.7\. [serialize](#serialize)<br>
&emsp;4.8\. [stringify](#stringify)
<!-- /toc -->

## Description

`INI` converts INI text to a `Dictionary` and back, with the same API as `JSON` and [TOML](Class-TOML): [parse](#parse) (with error details), [parse_string](#parse_string) and [stringify](#stringify) for data, [serialize](#serialize) and [deserialize](#deserialize) for resources. It is part of core; no module is needed.

The data is a `Dictionary` of sections: each section name maps to a `Dictionary` of keys and values. Keys before the first `[section]` header belong to the section `""` and are written first, without a header. Lines starting with `;` or `#` are comments. A section that appears twice is merged.

Values are written in Godot's `Variant` syntax, like `ConfigFile`: strings are quoted, numbers, `true`/`false` and `null` are plain, other types use their constructor (`Vector2(1, 2)`). With `SerializerOptions.ini_plain_values`, values are plain text that other tools can read. Reading understands both forms; text that is neither a number, a boolean, `null` nor Godot syntax is a `String`.

| Value | Typed (default) | Plain (`ini_plain_values`) |
|---|---|---|
| `"Speakers (USB)"` | `device="Speakers (USB)"` | `device=Speakers (USB)` |
| `"007"` | `code="007"` | `code="007"` (quoted, because it reads as a number) |
| `0.5`, `false` | `volume=0.5`, `mute=false` | the same |
| `Vector2i(1280, 720)` | `size=Vector2i(1280, 720)` | the same |
| `[1, 2]` | `flags=[1, 2]` | `flags=1, 2` (reads back as the `String` `"1, 2"`; [deserialize](#deserialize) converts it by the property type) |

In C# the class is called `Ini`.

**GDScript**
```gdscript
var ini := INI.new()
if ini.parse("version=2\n[video]\nsize=Vector2i(1280, 720)\nvsync=true\n") == OK:
	var data := ini.get_data()
	print(data[""]["version"]) # Prints 2
	print(data["video"]["size"]) # Prints (1280, 720)
else:
	print(ini.get_error_message()) # For example "Line 2: ']' expected."

print(INI.stringify({ "audio": { "volume": 0.5, "device": "Speakers" } }))
# [audio]
# volume=0.5
# device="Speakers"
```

**C#**
```csharp
var ini = new Ini();
if (ini.Parse("version=2\n[video]\nsize=Vector2i(1280, 720)\nvsync=true\n") == Error.Ok)
{
    var data = ini.GetData();
    GD.Print(data[""].AsGodotDictionary()["version"]); // Prints 2
    GD.Print(data["video"].AsGodotDictionary()["size"]); // Prints (1280, 720)
}
else
{
    GD.Print(ini.GetErrorMessage());
}

var audio = new Godot.Collections.Dictionary { { "volume", 0.5 }, { "device", "Speakers" } };
GD.Print(Ini.Stringify(new Godot.Collections.Dictionary { { "audio", audio } }));
```

**C++ (GDExtension)**
```cpp
Ref<INI> ini;
ini.instantiate();
if (ini->parse("version=2\n[video]\nsize=Vector2i(1280, 720)\n") == OK) {
	Dictionary video = ini->get_data()["video"];
	UtilityFunctions::print(video["size"]); // Prints (1280, 720)
}

Dictionary audio;
audio["volume"] = 0.5;
Dictionary data;
data["audio"] = audio;
UtilityFunctions::print(INI::stringify(data));
```

**Note:** The static methods can be called from any thread. An `INI` instance should be used by one thread at a time.

## Tutorials

- [Guide: Text serialization, format classes](Text-Serialization#read-plain-data-with-the-format-classes)

## Methods

| Return | Signature |
|---|---|
| `Resource` | [deserialize](#deserialize)(text: `String`, type_hint: `StringName` = `&""`, options: `SerializerOptions` = `null`) static |
| `Dictionary` | [get_data](#get_data)() const |
| `int` | [get_error_line](#get_error_line)() const |
| `String` | [get_error_message](#get_error_message)() const |
| `Error` | [parse](#parse)(text: `String`) |
| `Dictionary` | [parse_string](#parse_string)(text: `String`) static |
| `String` | [serialize](#serialize)(resource: `Resource`, options: `SerializerOptions` = `null`) static |
| `String` | [stringify](#stringify)(data: `Dictionary`, options: `SerializerOptions` = `null`) static |

## Method Descriptions

### deserialize

`Resource` **deserialize**(text: `String`, type_hint: `StringName` = `&""`, options: `SerializerOptions` = `null`) static

Creates a `Resource` from INI `text` written by [serialize](#serialize). The class comes from the key `$type` of the section `[root]`, or from `type_hint`. Returns `null` and prints an error if the text can't be read. The same as `ResourceTextSerializer.deserialize(text, ResourceTextSerializer.FORMAT_INI, type_hint, options)`.

**GDScript**
```gdscript
var settings := INI.deserialize(text) as AudioSettings
```

**C#**
```csharp
var settings = (AudioSettings)Ini.Deserialize(text);
```

**C++ (GDExtension)**
```cpp
Ref<AudioSettings> settings = INI::deserialize(text);
```

### get_data

`Dictionary` **get_data**() const

Returns the sections read by the last successful call to [parse](#parse), or an empty `Dictionary`.

### get_error_line

`int` **get_error_line**() const

Returns the line (starting at 1) of the error of the last call to [parse](#parse), or `0` if it succeeded.

### get_error_message

`String` **get_error_message**() const

Returns the error message of the last call to [parse](#parse), or an empty `String` if it succeeded. The message starts with the position, for example `Line 2: 'key=value' expected.`

### parse

`Error` **parse**(text: `String`)

Parses the INI `text`. Returns `OK` and stores the sections for [get_data](#get_data), or `ERR_PARSE_ERROR` and stores the error for [get_error_line](#get_error_line) and [get_error_message](#get_error_message). Errors are a section header without `]` and a line that is neither a comment, a header nor `key=value`.

### parse_string

`Dictionary` **parse_string**(text: `String`) static

Parses the INI `text` and returns its sections. Returns an empty `Dictionary` and prints the error if the text can't be read. Use [parse](#parse) for the error details.

### serialize

`String` **serialize**(resource: `Resource`, options: `SerializerOptions` = `null`) static

Returns `resource` as INI text: one section per resource (`[root]`, `[root/main]`, `[root/entries/0]`) with one key per stored property, and the type marker `$type`. `null` options use the project settings `filesystem/resources/text_formats/*`. Returns an empty `String` and prints an error if the resource can't be written. The same as `ResourceTextSerializer.serialize(resource, ResourceTextSerializer.FORMAT_INI, options)`.

**Note:** [stringify](#stringify) writes a `Dictionary` of sections; use [serialize](#serialize) for resources.

**GDScript**
```gdscript
var text := INI.serialize(settings)
```

**C#**
```csharp
string text = Ini.Serialize(settings);
```

**C++ (GDExtension)**
```cpp
String text = INI::serialize(settings);
```

### stringify

`String` **stringify**(data: `Dictionary`, options: `SerializerOptions` = `null`) static

Writes the sections in `data` as INI text. Every value of `data` must be a `Dictionary` of keys; the section `""` is written first, without a header. `options` sets the value syntax (`SerializerOptions.ini_plain_values`) and the order of sections and keys (`SerializerOptions.sort_keys`); `null` uses the project settings. Returns an empty `String` and prints an error if a section is not a `Dictionary`, a section name contains `]` or a line break, or a key is empty.

**GDScript**
```gdscript
var plain := SerializerOptions.new()
plain.ini_plain_values = true
var text := INI.stringify({ "": { "version": 2 }, "audio": { "device": "Speakers (USB)", "mute": false } }, plain)
# version=2
#
# [audio]
# device=Speakers (USB)
# mute=false
```

**C#**
```csharp
var data = new Godot.Collections.Dictionary
{
    { "", new Godot.Collections.Dictionary { { "version", 2 } } },
    { "audio", new Godot.Collections.Dictionary { { "device", "Speakers (USB)" }, { "mute", false } } },
};
string text = Ini.Stringify(data, new SerializerOptions { IniPlainValues = true });
```

**C++ (GDExtension)**
```cpp
Dictionary audio;
audio["device"] = "Speakers (USB)";
audio["mute"] = false;
Dictionary data;
data["audio"] = audio;
Ref<SerializerOptions> plain;
plain.instantiate();
plain->set_ini_plain_values(true);
String text = INI::stringify(data, plain);
```
