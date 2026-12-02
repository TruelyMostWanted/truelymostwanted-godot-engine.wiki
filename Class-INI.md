# INI

**Inherits:** [TextDataFormat](Class-TextDataFormat) < [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Reads and writes INI text as dictionaries, and any [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) as INI.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Enumerations](#enumerations)<br>
&emsp;5.1\. [enum ValueSyntax](#enum-valuesyntax)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [data](#data)<br>
&emsp;6.2\. [list_separator](#list_separator)<br>
&emsp;6.3\. [value_style](#value_style)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [deserialize](#deserialize)<br>
&emsp;7.2\. [erase_section](#erase_section)<br>
&emsp;7.3\. [erase_section_key](#erase_section_key)<br>
&emsp;7.4\. [from_config_file](#from_config_file)<br>
&emsp;7.5\. [get_section_keys](#get_section_keys)<br>
&emsp;7.6\. [get_sections](#get_sections)<br>
&emsp;7.7\. [get_value](#get_value)<br>
&emsp;7.8\. [has_section](#has_section)<br>
&emsp;7.9\. [has_section_key](#has_section_key)<br>
&emsp;7.10\. [load_encrypted](#load_encrypted)<br>
&emsp;7.11\. [load_encrypted_pass](#load_encrypted_pass)<br>
&emsp;7.12\. [parse_string](#parse_string)<br>
&emsp;7.13\. [save_encrypted](#save_encrypted)<br>
&emsp;7.14\. [save_encrypted_pass](#save_encrypted_pass)<br>
&emsp;7.15\. [serialize](#serialize)<br>
&emsp;7.16\. [set_value](#set_value)<br>
&emsp;7.17\. [stringify](#stringify)<br>
&emsp;7.18\. [to_config_file](#to_config_file)
<!-- /toc -->

## Description

`INI` converts INI text to a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) and back, and offers the [ConfigFile](https://docs.godotengine.org/en/stable/classes/class_configfile.html) API (`set_value()`, `get_value()`, `get_sections()`, ...) on the same data. Parsing, errors, [`TextDataFormat.load()`](Class-TextDataFormat#load) and [`TextDataFormat.save()`](Class-TextDataFormat#save) come from [TextDataFormat](Class-TextDataFormat); `parse_string()` and `stringify()` work on data without an instance, `serialize()` and `deserialize()` on resources.

The data is a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) of sections: each section name maps to a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) of keys and values. Keys before the first `[section]` header belong to the section `""` and are written first, without a header. Lines starting with `;` or `#` are comments. A section that appears twice is merged.

Values are written in Godot's [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html) syntax, like [ConfigFile](https://docs.godotengine.org/en/stable/classes/class_configfile.html): strings are quoted, numbers, `true`/`false` and `null` are plain, other types use their constructor (`Vector2(1, 2)`). With [`INI.value_style`](#value_style), values are plain text that other tools can read. Reading understands both forms; text that is neither a number, a boolean, `null` nor Godot syntax is a [String](https://docs.godotengine.org/en/stable/classes/class_string.html).

**GDScript**
```gdscript
var ini = INI.new()
if ini.parse("version=2\n[video]\nsize=Vector2i(1280, 720)\nvsync=true\n") == OK:
	var data = ini.get_data()
	print(data[""]["version"]) # Prints 2
	print(data["video"]["size"]) # Prints (1280, 720)
else:
	print(ini.get_error_message()) # For example "Line 2: ..."; the line alone is ini.get_error_line().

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
	GD.Print(ini.GetErrorMessage()); // For example "Line 2: ..."; the line alone is ini.GetErrorLine().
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

**Resource and files:** `INI` is a [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) (see [TextDataFormat](Class-TextDataFormat)). `load("res://x.ini")` of a plain file returns an instance, while files with a `$type` marker load as the serialized resource. Plain files load with the project default options. The instance methods [`TextDataFormat.load()`](Class-TextDataFormat#load) and [`TextDataFormat.save()`](Class-TextDataFormat#save) work like `ConfigFile.load()` and `ConfigFile.save()`: they do not use the resource cache and do not set `Resource.resource_path`. In exported games `res://` is read-only, so save to `user://`.

**Changes:** changing the data ([`TextDataFormat.data`](Class-TextDataFormat#data) in the inspector, [`TextDataFormat.data`](Class-TextDataFormat#data), `set_value()`, `erase_section()` ...) drops the kept parsed text, so comments and formatting of the file are lost on the next save. the format properties set to `null` uses the project settings.

**ConfigFile and INI:** files with the extension `.ini` or `.cfg` load as `INI`. Godot's own `export_presets.cfg` and `override.cfg` are not listed as `INI` resources in the editor, but `load()` still reads them; [ConfigFile](https://docs.godotengine.org/en/stable/classes/class_configfile.html) reads any `.cfg` file. `set_value()` with a `null` value erases the key, and an emptied section is erased with it, like [ConfigFile](https://docs.godotengine.org/en/stable/classes/class_configfile.html). Use `to_config_file()` and `from_config_file()` to convert between the two classes.

**GDScript**
```gdscript
var ini = INI.new()
ini.set_value("video", "vsync", true)
ini.set_value("video", "size", Vector2i(1280, 720))
ini.save("user://settings.ini")

var loaded = INI.new()
if loaded.load("user://settings.ini") == OK:
	print(loaded.get_value("video", "vsync", false)) # Prints true
```

**C#**
```csharp
var ini = new Ini();
ini.SetValue("video", "vsync", true);
ini.SetValue("video", "size", new Vector2I(1280, 720));
ini.Save("user://settings.ini");

var loaded = new Ini();
if (loaded.Load("user://settings.ini") == Error.Ok)
{
	GD.Print(loaded.GetValue("video", "vsync", false)); // Prints true
}
```

**Note:** The static methods can be called from any thread. An `INI` instance should be used by one thread at a time.

## Tutorials

- [Guide: INI](INI)

## Properties

| Type | Name | Default |
|---|---|---|
| `Variant` | [data](#data) | `{}` |
| `String` | [list_separator](#list_separator) | `"."` |
| `ValueSyntax` | [value_style](#value_style) | `1` |

## Methods

| Return | Signature |
|---|---|
| `Resource` | [deserialize](#deserialize)(text: `String`, type_hint: `StringName` = `&""`, options: `SerializerOptions` = `null`, format: `INI` = `null`) static |
| `void` | [erase_section](#erase_section)(section: `String`) |
| `void` | [erase_section_key](#erase_section_key)(section: `String`, key: `String`) |
| `Error` | [from_config_file](#from_config_file)(config: `ConfigFile`) |
| `PackedStringArray` | [get_section_keys](#get_section_keys)(section: `String`) const |
| `PackedStringArray` | [get_sections](#get_sections)() const |
| `Variant` | [get_value](#get_value)(section: `String`, key: `String`, default: `Variant` = `null`) const |
| `bool` | [has_section](#has_section)(section: `String`) const |
| `bool` | [has_section_key](#has_section_key)(section: `String`, key: `String`) const |
| `Error` | [load_encrypted](#load_encrypted)(path: `String`, key: `PackedByteArray`) |
| `Error` | [load_encrypted_pass](#load_encrypted_pass)(path: `String`, password: `String`) |
| `Dictionary` | [parse_string](#parse_string)(text: `String`) static |
| `Error` | [save_encrypted](#save_encrypted)(path: `String`, key: `PackedByteArray`) |
| `Error` | [save_encrypted_pass](#save_encrypted_pass)(path: `String`, password: `String`) |
| `String` | [serialize](#serialize)(resource: `Resource`, options: `SerializerOptions` = `null`, format: `INI` = `null`) static |
| `void` | [set_value](#set_value)(section: `String`, key: `String`, value: `Variant`) |
| `String` | [stringify](#stringify)(data: `Dictionary`, options: `SerializerOptions` = `null`, format: `INI` = `null`) static |
| `ConfigFile` | [to_config_file](#to_config_file)() const |

## Enumerations

### enum ValueSyntax

| Constant | Value | Description |
|---|---|---|
| `VALUE_SYNTAX_PLAIN` | 0 | Values are plain text without type syntax (`name=Ann`, `size=1, 2`, `color=#ff0000ff`), readable by other tools. |
| `VALUE_SYNTAX_GODOT_VARIANT` | 1 | Values use the Variant syntax of the Godot [ConfigFile](https://docs.godotengine.org/en/stable/classes/class_configfile.html) format: strings are quoted, other types use their constructor (`Vector2(1, 2)`). |
| `VALUE_SYNTAX_MAX` | 2 | Represents the size of the `ValueSyntax` enum. |

## Property Descriptions

### data
`Variant` **data** = `{}`
- `void set_data(value: Variant)`
- `Variant get_data()`

### list_separator
`String` **list_separator** = `"."`
- `void set_list_separator(value: String)`
- `String get_list_separator()`

The separator between the table name and the row in the sections of a [DataTable](Class-DataTable) (`[Items.0]`). Readers accept `.` and `/`.

### value_style
`ValueSyntax` **value_style** = `1`
- `void set_value_style(value: ValueSyntax)`
- `ValueSyntax get_value_style()`

The syntax of written values: `VALUE_SYNTAX_GODOT_VARIANT` uses the Variant syntax of [ConfigFile](https://docs.godotengine.org/en/stable/classes/class_configfile.html) (`name="Ann"`, `size=Vector2(1, 2)`); `VALUE_SYNTAX_PLAIN` writes values without type syntax (`name=Ann`, `size=1, 2`), so players and other tools can edit them. Both styles are read.

## Method Descriptions

### deserialize
`Resource` **deserialize**(text: `String`, type_hint: `StringName` = `&""`, options: `SerializerOptions` = `null`, format: `INI` = `null`) static

Creates a [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) from INI `text` written by `serialize()`. The class comes from the key `$type` of the section `[root]`, or from `type_hint`. Returns `null` and prints an error if the text can't be read. The same as `ResourceTextSerializer.deserialize(text, ResourceTextSerializer.FORMAT_INI, type_hint, options)`.

`format`: An `INI` whose properties set the text, for example [`INI.value_style`](#value_style); `null` uses the project settings.

### erase_section
`void` **erase_section**(section: `String`)

Erases the section `section` with all its keys. Does nothing if it does not exist. Drops the kept parsed text.

### erase_section_key
`void` **erase_section_key**(section: `String`, key: `String`)

Erases the key `key` of the section `section`. The section is erased too if it is empty afterwards. Does nothing if the key does not exist. Drops the kept parsed text.

### from_config_file
`Error` **from_config_file**(config: `ConfigFile`)

Replaces the data with the sections and keys of `config`. Returns `OK`, or an error code if `config` is `null`. Drops the kept parsed text. The [ConfigFile](https://docs.godotengine.org/en/stable/classes/class_configfile.html) is not changed.

### get_section_keys
`PackedStringArray` **get_section_keys**(section: `String`) const

Returns the keys of the section `section` in file order, or an empty array if the section does not exist.

### get_sections
`PackedStringArray` **get_sections**() const

Returns the names of all sections in file order. The section `""` for keys before the first header is included if it has keys.

### get_value
`Variant` **get_value**(section: `String`, key: `String`, default: `Variant` = `null`) const

Returns the value of `key` in `section`, or `default` if the section or key does not exist. Like `ConfigFile.get_value()`, it prints an error if it does not exist and `default` is `null`.

### has_section
`bool` **has_section**(section: `String`) const

Returns `true` if the section `section` exists.

### has_section_key
`bool` **has_section_key**(section: `String`, key: `String`) const

Returns `true` if the section `section` has the key `key`.

### load_encrypted
`Error` **load_encrypted**(path: `String`, key: `PackedByteArray`)

Loads the encrypted INI file at `path`, using the 256-bit AES `key` it was saved with by `save_encrypted()`. Works like `ConfigFile.load_encrypted()`. Returns `OK` or an error code.

### load_encrypted_pass
`Error` **load_encrypted_pass**(path: `String`, password: `String`)

Loads the encrypted INI file at `path`, using the `password` it was saved with by `save_encrypted_pass()`. Works like `ConfigFile.load_encrypted_pass()`. Returns `OK` or an error code.

### parse_string
`Dictionary` **parse_string**(text: `String`) static

Parses the INI `text` and returns its sections. Returns an empty [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) and prints the error if the text can't be read. Use [`TextDataFormat.parse()`](Class-TextDataFormat#parse) for the error details.

### save_encrypted
`Error` **save_encrypted**(path: `String`, key: `PackedByteArray`)

Saves the data as an encrypted file at `path`, using the 256-bit AES `key`. Works like `ConfigFile.save_encrypted()`. Returns `OK` or an error code. Save to `user://` in exported games.

### save_encrypted_pass
`Error` **save_encrypted_pass**(path: `String`, password: `String`)

Saves the data as an encrypted file at `path`, using the `password`. Works like `ConfigFile.save_encrypted_pass()`. Returns `OK` or an error code. Save to `user://` in exported games.

### serialize
`String` **serialize**(resource: `Resource`, options: `SerializerOptions` = `null`, format: `INI` = `null`) static

Returns `resource` as INI text: one section per resource (`[root]`, `[root/main]`, `[root/entries/0]`) with one key per stored property, and the type marker `$type`. `null` `options` uses the project settings `filesystem/resources/text_formats/*`. Returns an empty [String](https://docs.godotengine.org/en/stable/classes/class_string.html) and prints an error if the resource can't be written. The same as `ResourceTextSerializer.serialize(resource, ResourceTextSerializer.FORMAT_INI, options)`.

`format`: An `INI` whose properties set the text, for example [`INI.value_style`](#value_style); `null` uses the project settings.

### set_value
`void` **set_value**(section: `String`, key: `String`, value: `Variant`)

Sets the value of `key` in `section`; the section is created if needed. A `null` `value` erases the key, and the section if it is empty afterwards, like `ConfigFile.set_value()`. Drops the kept parsed text.

### stringify
`String` **stringify**(data: `Dictionary`, options: `SerializerOptions` = `null`, format: `INI` = `null`) static

Writes the sections in `data` as INI text. Every value of `data` must be a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) of keys; the section `""` is written first, without a header. `options` sets the value syntax ([`INI.value_style`](#value_style)) and the order of sections and keys ([`SerializerOptions.sort_keys`](Class-SerializerOptions#sort_keys)); `null` uses the project settings. Returns an empty [String](https://docs.godotengine.org/en/stable/classes/class_string.html) and prints an error if a section is not a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html), a section name contains `]` or a line break, or a key is empty.

`format`: An `INI` whose properties set the text, for example [`INI.value_style`](#value_style); `null` uses the project settings.

### to_config_file
`ConfigFile` **to_config_file**() const

Returns a new [ConfigFile](https://docs.godotengine.org/en/stable/classes/class_configfile.html) with the sections and keys of this `INI`. Changes to the [ConfigFile](https://docs.godotengine.org/en/stable/classes/class_configfile.html) do not change this instance.
