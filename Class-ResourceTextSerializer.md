# ResourceTextSerializer

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Converts any [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) to JSON, INI, CSV, XML or TOML text and back, based on its stored properties.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Methods](#methods)<br>
4\. [Enumerations](#enumerations)<br>
&emsp;4.1\. [enum Format](#enum-format)<br>
5\. [Constants](#constants)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [can_serialize](#can_serialize)<br>
&emsp;6.2\. [deserialize](#deserialize)<br>
&emsp;6.3\. [dictionary_to_resource](#dictionary_to_resource)<br>
&emsp;6.4\. [get_available_formats](#get_available_formats)<br>
&emsp;6.5\. [get_format_extension](#get_format_extension)<br>
&emsp;6.6\. [get_format_from_extension](#get_format_from_extension)<br>
&emsp;6.7\. [is_format_available](#is_format_available)<br>
&emsp;6.8\. [resource_to_dictionary](#resource_to_dictionary)<br>
&emsp;6.9\. [serialize](#serialize)<br>
7\. [Enumerations and Constants](#enumerations-and-constants)<br>
&emsp;7.1\. [enum Format](#enum-format-1)<br>
&emsp;7.2\. [Constants](#constants-1)
<!-- /toc -->

## Description

`ResourceTextSerializer` maps the properties of a [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) that have `PROPERTY_USAGE_STORAGE` to text that players and other tools can read and edit. The same mapping is used by [ResourceSaver](Class-ResourceSaver) and [ResourceLoader](Class-ResourceLoader) for the file extensions `.json`, `.ini`, `.csv` and `.xml` (and `.toml` with the TOML module), so in most cases a call to [`ResourceSaver.save()`](Class-ResourceSaver#save) and [`ResourceLoader.load()`](Class-ResourceLoader#load) is all that is needed. `serialize()` and `deserialize()` do the same with strings, for example to send a resource over the network or to store it in a database. The format is a value of `Format`; `get_available_formats()` lists the formats of the current build.

**Save dialogs:** the editor's save dialogs (New Resource, Save As) offer a class only its native formats: the extensions of its own savers (for example `.json` for [JSON](Class-JSON), `.csv` and `.tsv` for [CSV](Class-CSV), `.srt` for subtitles, `.mmd` for flow graphs), plus `.tres` and `.res`. The text formats of `ResourceTextSerializer` are not listed there for any class; they stay available from code: `ResourceSaver.save(resource, "res://item.json")` writes the property mapping, and [`ResourceLoader.load()`](Class-ResourceLoader#load) reads it back.

**GDScript**
```gdscript
var settings = AudioBusSettings.new() # A Resource with class_name AudioBusSettings.
settings.master_volume = 0.8
ResourceSaver.save(settings, "user://audio.json")
ResourceSaver.save(settings, "user://audio.xml")

var loaded = ResourceLoader.load("user://audio.json") as AudioBusSettings
print(loaded.master_volume) # Prints 0.8

# The same as text, without a file:
var text = ResourceTextSerializer.serialize(settings, ResourceTextSerializer.FORMAT_XML)
var copy = ResourceTextSerializer.deserialize(text, ResourceTextSerializer.FORMAT_XML) as AudioBusSettings

# Options are a SerializerOptions resource (null = the project settings).
var options = SerializerOptions.new()
options.indent = ""
options.enums_as_names = false
var compact = ResourceTextSerializer.serialize(settings, ResourceTextSerializer.FORMAT_JSON, options)
```

**C#**
```csharp
var settings = new AudioBusSettings(); // A [GlobalClass] Resource.
settings.MasterVolume = 0.8f;
ResourceSaver.Save(settings, "user://audio.json");
ResourceSaver.Save(settings, "user://audio.xml");

var loaded = ResourceLoader.Load<AudioBusSettings>("user://audio.json");
GD.Print(loaded.MasterVolume); // Prints 0.8

// The same as text, without a file:
string text = ResourceTextSerializer.Serialize(settings, ResourceTextSerializer.Format.Xml);
var copy = (AudioBusSettings)ResourceTextSerializer.Deserialize(text, ResourceTextSerializer.Format.Xml);

// Options are a SerializerOptions resource (null = the project settings).
var options = new SerializerOptions { Indent = "", EnumsAsNames = false };
string compact = ResourceTextSerializer.Serialize(settings, ResourceTextSerializer.Format.Json, options);
```

**C++ (GDExtension)**
```cpp
ResourceTextSerializer *serializer = ResourceTextSerializer::get_singleton();
String text = serializer->serialize(settings, ResourceTextSerializer::FORMAT_XML);
Ref<Resource> copy = serializer->deserialize(text, ResourceTextSerializer::FORMAT_XML);

// Options are a SerializerOptions resource (null = the project settings).
Ref<SerializerOptions> options;
options.instantiate();
options->set_indent("");
options->set_enums_as_names(false);
String compact = serializer->serialize(settings, ResourceTextSerializer::FORMAT_JSON, options);
```

**JSON** (`FORMAT_JSON`): one object per resource. The root object has the keys `"$type"` (the class name, for example `"AudioBusSettings"`) and `"$format_version"` (see `TEXT_LAYOUT_VERSION`), followed by one key per property in property order. Nested resources are nested objects, arrays of resources are arrays of objects. A nested object only has a `"$type"` key if its class differs from the declared type of the property. The type is looked up in the first 4 KB of a file only (savers write it first). A `.json` file without a `"$type"` key that names a [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) class is still loaded as [JSON](Class-JSON), as before (and `.ini`, `.xml`, `.toml` and `.yaml` files without one load as [INI](Class-INI), [XML](Class-XML), [TOML](Class-TOML) and [YAML](Class-YAML)); [`ResourceLoader.load()`](Class-ResourceLoader#load) with a type hint (for example `load(path, "AudioBusSettings")`) also reads such files as that type.

**INI** (`FORMAT_INI`): one section per resource. The root resource is in `[root]` with the key `$type`; a nested resource is in its own section named after its path, for example `[root/entries/0]`. By default the values use the Variant syntax of [ConfigFile](https://docs.godotengine.org/en/stable/classes/class_configfile.html) (`name="Ann"`, `size=Vector2(1, 2)`). With [`SerializerOptions.ini_value_style`](Class-SerializerOptions#ini_value_style) (or the project setting `ProjectSettings.filesystem/resources/text_formats/ini_value_style`), values are written without type syntax (`name=Ann`, `size=1, 2`, `color=#ff0000ff`), so other tools can read them. Both styles are read.

**CSV** (`FORMAT_CSV`): only for list resources: a resource with exactly one typed array of resources (for example `Array[Entry]`) whose elements have only simple properties (no resources, arrays or dictionaries). The file has a header row with the property names and one row per element (see [`SerializerOptions.csv_headers`](Class-SerializerOptions#csv_headers) and [`SerializerOptions.csv_delimiter`](Class-SerializerOptions#csv_delimiter)). A CSV file contains no type, so it must be loaded with a type hint: `ResourceLoader.load("user://voices.csv", "VoiceList")` or `deserialize(text, FORMAT_CSV, &"VoiceList")`; without a hint, it loads as a [CSV](Class-CSV) resource. A resource that does not fit gives an error and no file is written; check it first with `can_serialize()`.

**XML** (`FORMAT_XML`): the root element `<resource type="AudioBusSettings" format_version="1">` has one child element per property, in property order: `<master_volume>0.8</master_volume>`. Integers, floats, booleans and strings are text; a float always has a `.` (`1.0`). Nested resources and dictionaries are elements with one child element per key; a key that is not a valid XML name is written as `<entry key="my key">`. Arrays have `kind="array"`: arrays of numbers (vectors, packed arrays) as one text (`<offset kind="array">0.5, -2.0</offset>`), other arrays with one `<item>` per element. `kind="string"` marks a string that would otherwise be read as a number or boolean (`<code kind="string">007</code>`), `kind="null"` marks `null`, `kind="dictionary"` an empty dictionary. A nested resource has a `type` attribute only if its class differs from the declared type. Comments and CDATA sections are allowed when editing by hand. A `.xml` file is only loaded as a resource if its root element is `<resource>` with a `type` attribute that names a [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) class; other XML files are left to other loaders.

**TOML** (`FORMAT_TOML`): implemented by the TOML module (see [TOML](Class-TOML)). **YAML** (`FORMAT_YAML`): implemented by the YAML module (see [YAML](Class-YAML)).

**Values:** [Color](https://docs.godotengine.org/en/stable/classes/class_color.html) is written as `"#rrggbbaa"` when that is exact, otherwise as an array of floats; vectors, rectangles and matrices as arrays of numbers; enums as their names (see [`SerializerOptions.enums_as_names`](Class-SerializerOptions#enums_as_names)); [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html) and [NodePath](https://docs.godotengine.org/en/stable/classes/class_nodepath.html) as strings. A resource that is saved in its own file is written as its path and loaded from that path. When loading, a key that is missing keeps the default value of the class, and an unknown key is skipped with a warning. Values are converted to the type of the property, so a hand-edited `"0.5"` or `"yes"` is accepted for a `float` or `bool` property.

**Options:** `serialize()`, `deserialize()` and `resource_to_dictionary()` take a [SerializerOptions](Class-SerializerOptions). `null` uses the project settings under `filesystem/resources/text_formats/`, which [ResourceSaver](Class-ResourceSaver) and [ResourceLoader](Class-ResourceLoader) use as well.

**Note:** JSON has only one number type. Integers above 2^53 lose precision, and properties of type [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html) get `float` values back where `int` values were saved. In plain INI and in CSV, properties of type [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html) come back as [String](https://docs.godotengine.org/en/stable/classes/class_string.html). XML and TOML keep `int`, `float`, `bool` and [String](https://docs.godotengine.org/en/stable/classes/class_string.html) apart.

**Note:** the editor imports a `.csv` file in `res://` with **CSV Dataset** (loads like a file in `user://`) unless its header has a language column; then it is imported as a translation. Change the importer in the Import dock if the guess is wrong.

**Note:** The methods of this class can be called from any thread.

## Tutorials

- [Guide: Text-Serialization](Text-Serialization)

## Methods

| Return | Signature |
|---|---|
| `bool` | [can_serialize](#can_serialize)(resource: `Resource`, format: `Format`) const |
| `Resource` | [deserialize](#deserialize)(text: `String`, format: `Format`, type_hint: `StringName` = `&""`, options: `SerializerOptions` = `null`) const |
| `Resource` | [dictionary_to_resource](#dictionary_to_resource)(data: `Dictionary`, type_hint: `StringName` = `&""`) const |
| `PackedInt32Array` | [get_available_formats](#get_available_formats)() const |
| `String` | [get_format_extension](#get_format_extension)(format: `Format`) const |
| `Format` | [get_format_from_extension](#get_format_from_extension)(extension: `String`) const |
| `bool` | [is_format_available](#is_format_available)(format: `Format`) const |
| `Dictionary` | [resource_to_dictionary](#resource_to_dictionary)(resource: `Resource`, options: `SerializerOptions` = `null`) const |
| `String` | [serialize](#serialize)(resource: `Resource`, format: `Format`, options: `SerializerOptions` = `null`) const |

## Enumerations

### enum Format

| Constant | Value | Description |
|---|---|---|
| `FORMAT_JSON` | 0 | JSON: one object per resource. |
| `FORMAT_INI` | 1 | INI: one section per resource. |
| `FORMAT_CSV` | 2 | CSV: one row per element of a list resource. |
| `FORMAT_XML` | 3 | XML: one element per resource and per property. |
| `FORMAT_TOML` | 4 | TOML: implemented by the TOML module. Not available if the module is disabled (see `is_format_available()`). |
| `FORMAT_YAML` | 5 | YAML: implemented by the YAML module. Not available if the module is disabled (see `is_format_available()`). |
| `FORMAT_MAX` | 6 | Represents the size of the `Format` enum. Also returned by `get_format_from_extension()` for an unknown extension. |

## Constants

| Constant | Value | Description |
|---|---|---|
| `TEXT_LAYOUT_VERSION` | 1 | Version of the text layout. It is written as `"$format_version"` into JSON and TOML files, into the INI section `[root]` and as the attribute `format_version` of the XML root element. A file with a higher version is read with a warning. |

## Method Descriptions

### can_serialize
`bool` **can_serialize**(resource: `Resource`, format: `Format`) const

Returns `true` if `resource` can be written in `format`: the format is available (see `is_format_available()`) and, for `FORMAT_CSV`, the resource fits CSV: exactly one typed array of resources, elements of that type with only simple properties, and no other property that differs from its default value.

### deserialize
`Resource` **deserialize**(text: `String`, format: `Format`, type_hint: `StringName` = `&""`, options: `SerializerOptions` = `null`) const

Creates a resource from `text` in the text format `format`. The class comes from the type stored in the text (`"$type"` in JSON and TOML, `$type` in the INI section `[root]`, the `type` attribute of the XML root element), or from `type_hint`. CSV text and text written with [`SerializerOptions.include_type_marker`](Class-SerializerOptions#include_type_marker) set to `false` have no type, so `type_hint` is required there. Of `options`, CSV reads [`SerializerOptions.csv_delimiter`](Class-SerializerOptions#csv_delimiter) and [`SerializerOptions.csv_headers`](Class-SerializerOptions#csv_headers); `null` uses the project settings. Returns `null` and prints an error if the text can't be read or the format is not available.

**GDScript**
```gdscript
var options = SerializerOptions.new()
options.csv_delimiter = ";"
var list = ResourceTextSerializer.deserialize(csv_text, ResourceTextSerializer.FORMAT_CSV, &"VoiceList", options)
```

**C#**
```csharp
var options = new SerializerOptions { CsvDelimiter = ";" };
var list = ResourceTextSerializer.Deserialize(csvText, ResourceTextSerializer.Format.Csv, "VoiceList", options);
```

### dictionary_to_resource
`Resource` **dictionary_to_resource**(data: `Dictionary`, type_hint: `StringName` = `&""`) const

Creates a resource from `data`, a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) in the layout of `resource_to_dictionary()`. If `data` has no `"$type"` key, `type_hint` gives the class. Returns `null` and prints an error if no resource can be created.

### get_available_formats
`PackedInt32Array` **get_available_formats**() const

Returns the `Format` values that `serialize()` and `deserialize()` can use in this build, in ascending order: `FORMAT_JSON`, `FORMAT_INI`, `FORMAT_CSV` and `FORMAT_XML` from the engine core, and `FORMAT_TOML` if the TOML module is part of the build.

### get_format_extension
`String` **get_format_extension**(format: `Format`) const

Returns the file extension of `format` without a dot (`"json"`, `"ini"`, `"csv"`, `"xml"`, `"toml"`, `"yaml"`), or an empty string for `FORMAT_MAX`.

### get_format_from_extension
`Format` **get_format_from_extension**(extension: `String`) const

Returns the format of the file extension `extension`, or `FORMAT_MAX` if no format has it. Case and a leading dot are ignored, so `".JSON"` gives `FORMAT_JSON`; `"yml"` gives `FORMAT_YAML`. Use it with `String.get_extension()` to pick the format of a file path.

### is_format_available
`bool` **is_format_available**(format: `Format`) const

Returns `true` if `format` has an implementation in this build. `FORMAT_TOML` needs the TOML module, `FORMAT_YAML` the YAML module.

### resource_to_dictionary
`Dictionary` **resource_to_dictionary**(resource: `Resource`, options: `SerializerOptions` = `null`) const

Returns `resource` as a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) that contains only JSON types ([Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html), [Array](https://docs.godotengine.org/en/stable/classes/class_array.html), [String](https://docs.godotengine.org/en/stable/classes/class_string.html), numbers, booleans and `null`): the same layout as the JSON format. Of `options`, [`SerializerOptions.enums_as_names`](Class-SerializerOptions#enums_as_names), [`SerializerOptions.defaults`](Class-SerializerOptions#defaults), [`SerializerOptions.include_type_marker`](Class-SerializerOptions#include_type_marker), [`SerializerOptions.sort_keys`](Class-SerializerOptions#sort_keys) and [`SerializerOptions.full_precision_floats`](Class-SerializerOptions#full_precision_floats) apply; `null` uses the project settings. This is the tree that custom text formats build on.

### serialize
`String` **serialize**(resource: `Resource`, format: `Format`, options: `SerializerOptions` = `null`) const

Returns `resource` as text in the format `format`. The text is the same that [ResourceSaver](Class-ResourceSaver) writes into a file with that extension when `options` is `null` (the project settings). See [SerializerOptions](Class-SerializerOptions) for the options. Returns an empty string and prints an error if the format is not available (for example `FORMAT_TOML` without the TOML module) or the resource can't be written (for example if it contains itself, or does not fit CSV).

**GDScript**
```gdscript
var options = SerializerOptions.new()
options.indent = ""
options.enums_as_names = false
var compact = ResourceTextSerializer.serialize(settings, ResourceTextSerializer.FORMAT_JSON, options)
var xml = ResourceTextSerializer.serialize(settings, ResourceTextSerializer.FORMAT_XML)
```

**C#**
```csharp
var options = new SerializerOptions { Indent = "", EnumsAsNames = false };
string compact = ResourceTextSerializer.Serialize(settings, ResourceTextSerializer.Format.Json, options);
string xml = ResourceTextSerializer.Serialize(settings, ResourceTextSerializer.Format.Xml);
```

## Enumerations and Constants

### enum Format

In C# the values are `ResourceTextSerializer.Format.Json`, `Ini`, `Csv`, `Xml`, `Toml`, `Yaml` and `Max`.

- `FORMAT_JSON` = `0`: JSON: one object per resource.
- `FORMAT_INI` = `1`: INI: one section per resource.
- `FORMAT_CSV` = `2`: CSV: one row per element of a list resource.
- `FORMAT_XML` = `3`: XML: one element per resource and per property.
- `FORMAT_TOML` = `4`: TOML: implemented by the TOML module. Not available if the module is disabled (see [is_format_available](#is_format_available)).
- `FORMAT_YAML` = `5`: YAML: implemented by the YAML module. Not available if the module is disabled (see `is_format_available()`).
- `FORMAT_MAX` = `6`: Represents the size of the `Format` enum. Also returned by [get_format_from_extension](#get_format_from_extension) for an unknown extension.

### Constants

- `TEXT_LAYOUT_VERSION` = `1`: Version of the text layout. It is written as `"$format_version"` into JSON and TOML files, into the INI section `[root]` and as the attribute `format_version` of the XML root element. A file with a higher version is read with a warning. (Renamed from `FORMAT_VERSION`.)
