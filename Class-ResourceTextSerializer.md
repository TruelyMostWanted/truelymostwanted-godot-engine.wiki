# ResourceTextSerializer

**Inherits:** `Object`

Converts any `Resource` to JSON, INI, CSV, XML or TOML text and back, based on its stored properties.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Methods](#methods)<br>
4\. [Enumerations and Constants](#enumerations-and-constants)<br>
&emsp;4.1\. [enum Format](#enum-format)<br>
&emsp;4.2\. [Constants](#constants)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [can_serialize](#can_serialize)<br>
&emsp;5.2\. [deserialize](#deserialize)<br>
&emsp;5.3\. [dictionary_to_resource](#dictionary_to_resource)<br>
&emsp;5.4\. [get_available_formats](#get_available_formats)<br>
&emsp;5.5\. [get_format_extension](#get_format_extension)<br>
&emsp;5.6\. [get_format_from_extension](#get_format_from_extension)<br>
&emsp;5.7\. [is_format_available](#is_format_available)<br>
&emsp;5.8\. [resource_to_dictionary](#resource_to_dictionary)<br>
&emsp;5.9\. [serialize](#serialize)
<!-- /toc -->

## Description

`ResourceTextSerializer` maps the properties of a `Resource` that have `@GlobalScope.PROPERTY_USAGE_STORAGE` to text that players and other tools can read and edit. The same mapping is used by `ResourceSaver` and `ResourceLoader` for the file extensions `.json`, `.ini`, `.csv` and `.xml` (and `.toml` with the TOML module), so in most cases a call to `ResourceSaver.save` and `ResourceLoader.load` is all that is needed. `serialize()` and `deserialize()` do the same with strings, for example to send a resource over the network or to store it in a database. The format is a value of the enum `Format`; `get_available_formats()` lists the formats of the current build.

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
print(ResourceTextSerializer.get_available_formats()) # Prints [0, 1, 2, 3, 4] with the TOML module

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
GD.Print(string.Join(", ", ResourceTextSerializer.GetAvailableFormats())); // Prints 0, 1, 2, 3, 4 with the TOML module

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

**JSON** (`FORMAT_JSON`): one object per resource. The root object has the keys `"$type"` (the class name, for example `"AudioBusSettings"`) and `"$format_version"` (see `TEXT_LAYOUT_VERSION`), followed by one key per property in property order. Nested resources are nested objects, arrays of resources are arrays of objects. A nested object only has a `"$type"` key if its class differs from the declared type of the property. A `.json` file without a `"$type"` key that names a `Resource` class is still loaded as `JSON`, as before; `ResourceLoader.load` with a type hint (for example `load(path, "AudioBusSettings")`) also reads such files as that type.

**INI** (`FORMAT_INI`): one section per resource. The root resource is in `[root]` with the key `$type`; a nested resource is in its own section named after its path, for example `[root/entries/0]`. By default the values use the Variant syntax of `ConfigFile` (`name="Ann"`, `size=Vector2(1, 2)`). With `SerializerOptions.ini_plain_values` (or the project setting `ProjectSettings.filesystem/resources/text_formats/ini_plain_values`), values are written without type syntax (`name=Ann`, `size=1, 2`, `color=#ff0000ff`), so other tools can read them. Both styles are read.

**CSV** (`FORMAT_CSV`): only for list resources: a resource with exactly one typed array of resources (for example `Array[Entry]`) whose elements have only simple properties (no resources, arrays or dictionaries). The file has a header row with the property names and one row per element (see `SerializerOptions.csv_headers` and `SerializerOptions.csv_delimiter`). A CSV file contains no type, so it must be loaded with a type hint: `ResourceLoader.load("user://voices.csv", "VoiceList")` or `deserialize(text, FORMAT_CSV, &"VoiceList")`. A resource that does not fit gives an error and no file is written; check it first with `can_serialize`.

**XML** (`FORMAT_XML`): the root element `<resource type="AudioBusSettings" format_version="1">` has one child element per property, in property order: `<master_volume>0.8</master_volume>`. Integers, floats, booleans and strings are text; a float always has a `.` (`1.0`). Nested resources and dictionaries are elements with one child element per key; a key that is not a valid XML name is written as `<entry key="my key">`. Arrays have `kind="array"`: arrays of numbers (vectors, packed arrays) as one text (`<offset kind="array">0.5, -2.0</offset>`), other arrays with one `<item>` per element. `kind="string"` marks a string that would otherwise be read as a number or boolean (`<code kind="string">007</code>`), `kind="null"` marks `null`, `kind="dictionary"` an empty dictionary. A nested resource has a `type` attribute only if its class differs from the declared type. Comments and CDATA sections are allowed when editing by hand. A `.xml` file is only loaded as a resource if its root element is `<resource>` with a `type` attribute that names a `Resource` class; other XML files are left to other loaders.

**TOML** (`FORMAT_TOML`): implemented by the TOML module (see [TOML](Class-TOML)). **YAML** (`FORMAT_YAML`): implemented by the YAML module (see [YAML](Class-YAML)).

**Values:** `Color` is written as `"#rrggbbaa"` when that is exact, otherwise as an array of floats; vectors, rectangles and matrices as arrays of numbers; enums as their names (see `SerializerOptions.enums_as_names`); `StringName` and `NodePath` as strings. A resource that is saved in its own file is written as its path and loaded from that path. When loading, a key that is missing keeps the default value of the class, and an unknown key is skipped with a warning. Values are converted to the type of the property, so a hand-edited `"0.5"` or `"yes"` is accepted for a `float` or `bool` property.

**Options:** `serialize()`, `deserialize()` and `resource_to_dictionary()` take a [SerializerOptions](Class-SerializerOptions). `null` uses the project settings under `filesystem/resources/text_formats/`, which `ResourceSaver` and `ResourceLoader` use as well.

**Note:** JSON has only one number type. Integers above 2^53 lose precision, and properties of type `Variant` get `float` values back where `int` values were saved. In plain INI and in CSV, properties of type `Variant` come back as `String`. XML and TOML keep `int`, `float`, `bool` and `String` apart.

**Note:** `.csv` files in `res://` are imported as translations by the editor. Keep CSV resources in `user://`, or set their importer to "Keep File" in the Import dock.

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

## Method Descriptions

### can_serialize

`bool` **can_serialize**(resource: `Resource`, format: `Format`) const

Returns `true` if `resource` can be written in `format`: the format is available (see [is_format_available](#is_format_available)) and, for `FORMAT_CSV`, the resource fits CSV: exactly one typed array of resources, elements of that type with only simple properties, and no other property that differs from its default value.

**GDScript**
```gdscript
if ResourceTextSerializer.can_serialize(list, ResourceTextSerializer.FORMAT_CSV):
	ResourceSaver.save(list, "user://voices.csv")
```

**C#**
```csharp
if (ResourceTextSerializer.CanSerialize(list, ResourceTextSerializer.Format.Csv))
    ResourceSaver.Save(list, "user://voices.csv");
```

**C++ (GDExtension)**
```cpp
if (ResourceTextSerializer::get_singleton()->can_serialize(list, ResourceTextSerializer::FORMAT_CSV)) {
	ResourceSaver::get_singleton()->save(list, "user://voices.csv");
}
```

### deserialize

`Resource` **deserialize**(text: `String`, format: `Format`, type_hint: `StringName` = `&""`, options: `SerializerOptions` = `null`) const

Creates a resource from `text` in the text format `format`. The class comes from the type stored in the text (`"$type"` in JSON and TOML, `$type` in the INI section `[root]`, the `type` attribute of the XML root element), or from `type_hint`. CSV text and text written with `SerializerOptions.include_type_marker` set to `false` have no type, so `type_hint` is required there. Of `options`, CSV reads `SerializerOptions.csv_delimiter` and `SerializerOptions.csv_headers`; `null` uses the project settings. Returns `null` and prints an error if the text can't be read or the format is not available.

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

**C++ (GDExtension)**
```cpp
Ref<SerializerOptions> options;
options.instantiate();
options->set_csv_delimiter(";");
Ref<Resource> list = ResourceTextSerializer::get_singleton()->deserialize(csv_text, ResourceTextSerializer::FORMAT_CSV, "VoiceList", options);
```

### dictionary_to_resource

`Resource` **dictionary_to_resource**(data: `Dictionary`, type_hint: `StringName` = `&""`) const

Creates a resource from `data`, a `Dictionary` in the layout of [resource_to_dictionary](#resource_to_dictionary). If `data` has no `"$type"` key, `type_hint` gives the class. Returns `null` and prints an error if no resource can be created.

**GDScript**
```gdscript
var data = ResourceTextSerializer.resource_to_dictionary(settings)
var copy = ResourceTextSerializer.dictionary_to_resource(data, &"AudioBusSettings") as AudioBusSettings
```

**C#**
```csharp
var data = ResourceTextSerializer.ResourceToDictionary(settings);
var copy = (AudioBusSettings)ResourceTextSerializer.DictionaryToResource(data, "AudioBusSettings");
```

**C++ (GDExtension)**
```cpp
Dictionary data = ResourceTextSerializer::get_singleton()->resource_to_dictionary(settings);
Ref<Resource> copy = ResourceTextSerializer::get_singleton()->dictionary_to_resource(data, "AudioBusSettings");
```

### get_available_formats

`PackedInt32Array` **get_available_formats**() const

Returns the `Format` values that `serialize` and `deserialize` can use in this build, in ascending order: `FORMAT_JSON`, `FORMAT_INI`, `FORMAT_CSV` and `FORMAT_XML` from the engine core, and `FORMAT_TOML` if the TOML module is part of the build.

**GDScript**
```gdscript
for format in ResourceTextSerializer.get_available_formats():
	print(ResourceTextSerializer.get_format_extension(format)) # json, ini, csv, xml, toml
```

**C#**
```csharp
foreach (int format in ResourceTextSerializer.GetAvailableFormats())
    GD.Print(ResourceTextSerializer.GetFormatExtension((ResourceTextSerializer.Format)format));
```

**C++ (GDExtension)**
```cpp
ResourceTextSerializer *serializer = ResourceTextSerializer::get_singleton();
PackedInt32Array formats = serializer->get_available_formats();
for (int i = 0; i < formats.size(); i++) {
	UtilityFunctions::print(serializer->get_format_extension((ResourceTextSerializer::Format)formats[i]));
}
```

### get_format_extension

`String` **get_format_extension**(format: `Format`) const

Returns the file extension of `format` without a dot (`"json"`, `"ini"`, `"csv"`, `"xml"`, `"toml"`, `"yaml"`), or an empty string for `FORMAT_MAX`.

**GDScript**
```gdscript
var path = "user://audio." + ResourceTextSerializer.get_format_extension(ResourceTextSerializer.FORMAT_XML) # user://audio.xml
```

**C#**
```csharp
string path = "user://audio." + ResourceTextSerializer.GetFormatExtension(ResourceTextSerializer.Format.Xml); // user://audio.xml
```

**C++ (GDExtension)**
```cpp
String path = "user://audio." + ResourceTextSerializer::get_singleton()->get_format_extension(ResourceTextSerializer::FORMAT_XML); // user://audio.xml
```

### get_format_from_extension

`Format` **get_format_from_extension**(extension: `String`) const

Returns the format of the file extension `extension`, or `FORMAT_MAX` if no format has it. Case and a leading dot are ignored, so `".JSON"` gives `FORMAT_JSON`; `"yml"` gives `FORMAT_YAML`. Use it with `String.get_extension` to pick the format of a file path.

**GDScript**
```gdscript
var format = ResourceTextSerializer.get_format_from_extension("user://audio.ini".get_extension()) # FORMAT_INI
```

**C#**
```csharp
var format = ResourceTextSerializer.GetFormatFromExtension("user://audio.ini".GetExtension()); // Format.Ini
```

**C++ (GDExtension)**
```cpp
ResourceTextSerializer::Format format = ResourceTextSerializer::get_singleton()->get_format_from_extension(String("user://audio.ini").get_extension()); // FORMAT_INI
```

### is_format_available

`bool` **is_format_available**(format: `Format`) const

Returns `true` if `format` has an implementation in this build. `FORMAT_TOML` needs the TOML module, `FORMAT_YAML` the YAML module.

**GDScript**
```gdscript
if not ResourceTextSerializer.is_format_available(ResourceTextSerializer.FORMAT_TOML):
	print("Build without the TOML module")
```

**C#**
```csharp
if (!ResourceTextSerializer.IsFormatAvailable(ResourceTextSerializer.Format.Toml))
    GD.Print("Build without the TOML module");
```

**C++ (GDExtension)**
```cpp
if (!ResourceTextSerializer::get_singleton()->is_format_available(ResourceTextSerializer::FORMAT_TOML)) {
	UtilityFunctions::print("Build without the TOML module");
}
```

### resource_to_dictionary

`Dictionary` **resource_to_dictionary**(resource: `Resource`, options: `SerializerOptions` = `null`) const

Returns `resource` as a `Dictionary` that contains only JSON types (`Dictionary`, `Array`, `String`, numbers, booleans and `null`): the same layout as the JSON format. Of `options`, `SerializerOptions.enums_as_names`, `SerializerOptions.defaults`, `SerializerOptions.include_type_marker`, `SerializerOptions.sort_keys` and `SerializerOptions.full_precision_floats` apply; `null` uses the project settings. This is the tree that custom text formats build on.

**GDScript**
```gdscript
var options = SerializerOptions.new()
options.enums_as_names = false
var data = ResourceTextSerializer.resource_to_dictionary(settings, options)
```

**C#**
```csharp
var options = new SerializerOptions { EnumsAsNames = false };
var data = ResourceTextSerializer.ResourceToDictionary(settings, options);
```

**C++ (GDExtension)**
```cpp
Ref<SerializerOptions> options;
options.instantiate();
options->set_enums_as_names(false);
Dictionary data = ResourceTextSerializer::get_singleton()->resource_to_dictionary(settings, options);
```

### serialize

`String` **serialize**(resource: `Resource`, format: `Format`, options: `SerializerOptions` = `null`) const

Returns `resource` as text in the format `format`. The text is the same that `ResourceSaver` writes into a file with that extension when `options` is `null` (the project settings). See [SerializerOptions](Class-SerializerOptions) for the options. Returns an empty string and prints an error if the format is not available (for example `FORMAT_TOML` without the TOML module) or the resource can't be written (for example if it contains itself, or does not fit CSV).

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

**C++ (GDExtension)**
```cpp
Ref<SerializerOptions> options;
options.instantiate();
options->set_indent("");
options->set_enums_as_names(false);
String compact = ResourceTextSerializer::get_singleton()->serialize(settings, ResourceTextSerializer::FORMAT_JSON, options);
String xml = ResourceTextSerializer::get_singleton()->serialize(settings, ResourceTextSerializer::FORMAT_XML);
```
