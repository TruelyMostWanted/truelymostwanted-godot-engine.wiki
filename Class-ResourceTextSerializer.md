# ResourceTextSerializer

**Inherits:** `Object`

Converts any `Resource` to JSON, INI, CSV, XML or TOML text and back, based on its stored properties.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Methods](#methods)<br>
4\. [Enumerations and Constants](#enumerations-and-constants)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [can_save_as_csv](#can_save_as_csv)<br>
&emsp;5.2\. [deserialize](#deserialize)<br>
&emsp;5.3\. [dictionary_to_resource](#dictionary_to_resource)<br>
&emsp;5.4\. [get_formats](#get_formats)<br>
&emsp;5.5\. [has_format](#has_format)<br>
&emsp;5.6\. [resource_to_dictionary](#resource_to_dictionary)<br>
&emsp;5.7\. [serialize](#serialize)
<!-- /toc -->

## Description

`ResourceTextSerializer` maps the properties of a `Resource` that have `@GlobalScope.PROPERTY_USAGE_STORAGE` to text that players and other tools can read and edit. The same mapping is used by `ResourceSaver` and `ResourceLoader` for the file extensions `.json`, `.ini`, `.csv` and `.xml` (and `.toml` with the TOML module), so in most cases a call to `ResourceSaver.save` and `ResourceLoader.load` is all that is needed. `serialize()` and `deserialize()` do the same with strings, for example to send a resource over the network or to store it in a database. The format is given by name; `get_formats()` lists the available ones.

**GDScript**
```gdscript
var settings = AudioBusSettings.new() # A Resource with class_name AudioBusSettings.
settings.master_volume = 0.8
ResourceSaver.save(settings, "user://audio.json")
ResourceSaver.save(settings, "user://audio.xml")

var loaded = ResourceLoader.load("user://audio.json") as AudioBusSettings
print(loaded.master_volume) # Prints 0.8

# The same as text, without a file:
var text = ResourceTextSerializer.serialize(settings, &"xml")
var copy = ResourceTextSerializer.deserialize(text, &"xml") as AudioBusSettings
print(ResourceTextSerializer.get_formats()) # Prints ["json", "ini", "csv", "xml", "toml"]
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
string text = ResourceTextSerializer.Serialize(settings, "xml");
var copy = (AudioBusSettings)ResourceTextSerializer.Deserialize(text, "xml");
GD.Print(string.Join(", ", ResourceTextSerializer.GetFormats())); // Prints json, ini, csv, xml, toml
```

**C++ (GDExtension)**
```cpp
ResourceTextSerializer *serializer = ResourceTextSerializer::get_singleton();
String text = serializer->serialize(settings, "xml");
Ref<Resource> copy = serializer->deserialize(text, "xml");
```

**JSON** (`"json"`): one object per resource. The root object has the keys `"$type"` (the class name, for example `"AudioBusSettings"`) and `"$format_version"` (see `FORMAT_VERSION`), followed by one key per property in property order. Nested resources are nested objects, arrays of resources are arrays of objects. A nested object only has a `"$type"` key if its class differs from the declared type of the property. A `.json` file without a `"$type"` key that names a `Resource` class is still loaded as `JSON`, as before; `ResourceLoader.load` with a type hint (for example `load(path, "AudioBusSettings")`) also reads such files as that type.

**INI** (`"ini"`): one section per resource. The root resource is in `[root]` with the key `$type`; a nested resource is in its own section named after its path, for example `[root/entries/0]`. By default the values use the Variant syntax of `ConfigFile` (`name="Ann"`, `size=Vector2(1, 2)`). With `ProjectSettings.filesystem/resources/text_formats/ini_plain_values` or the option `"plain"`, values are written without type syntax (`name=Ann`, `size=1, 2`, `color=#ff0000ff`), so other tools can read them. Both styles are read.

**CSV** (`"csv"`): only for list resources: a resource with exactly one typed array of resources (for example `Array[Entry]`) whose elements have only simple properties (no resources, arrays or dictionaries). The file has a header row with the property names and one row per element. A CSV file contains no type, so it must be loaded with a type hint: `ResourceLoader.load("user://voices.csv", "VoiceList")` or `deserialize(text, &"csv", "VoiceList")`. A resource that does not fit gives an error and no file is written; check it first with `can_save_as_csv`.

**XML** (`"xml"`): the root element `<resource type="AudioBusSettings" format_version="1">` has one child element per property, in property order: `<master_volume>0.8</master_volume>`. Integers, floats, booleans and strings are text; a float always has a `.` (`1.0`). Nested resources and dictionaries are elements with one child element per key; a key that is not a valid XML name is written as `<entry key="my key">`. Arrays have `kind="array"`: arrays of numbers (vectors, packed arrays) as one text (`<offset kind="array">0.5, -2.0</offset>`), other arrays with one `<item>` per element. `kind="string"` marks a string that would otherwise be read as a number or boolean (`<code kind="string">007</code>`), `kind="null"` marks `null`, `kind="dictionary"` an empty dictionary. A nested resource has a `type` attribute only if its class differs from the declared type. Comments and CDATA sections are allowed when editing by hand. A `.xml` file is only loaded as a resource if its root element is `<resource>` with a `type` attribute that names a `Resource` class; other XML files are left to other loaders.

**Values:** `Color` is written as `"#rrggbbaa"` when that is exact, otherwise as an array of floats; vectors, rectangles and matrices as arrays of numbers; enums as their names (see `ProjectSettings.filesystem/resources/text_formats/enums_as_names`); `StringName` and `NodePath` as strings. A resource that is saved in its own file is written as its path and loaded from that path. When loading, a key that is missing keeps the default value of the class, and an unknown key is skipped with a warning. Values are converted to the type of the property, so a hand-edited `"0.5"` or `"yes"` is accepted for a `float` or `bool` property.

**Options** of `serialize()` (options that are not given come from the project settings under `filesystem/resources/text_formats/`):

- `"indent"` (`String`): indentation of JSON and XML; an empty string writes one line.
- `"enums_as_names"` (`bool`): enum properties as names or as numbers (all formats).
- `"plain"` (`bool`): INI values without type syntax.
- `"delimiter"` (`String`, one character): CSV delimiter; also read by `deserialize()`.
- `"defaults"` (`Resource`): JSON and INI: values of the root resource that are equal to the same property of `"defaults"` are not written (metadata is always written). Nested resources are written completely.

**Note:** JSON has only one number type. Integers above 2^53 lose precision, and properties of type `Variant` get `float` values back where `int` values were saved. In plain INI and in CSV, properties of type `Variant` come back as `String`. XML and TOML keep `int`, `float`, `bool` and `String` apart.

**Note:** `.csv` files in `res://` are imported as translations by the editor. Keep CSV resources in `user://`, or set their importer to "Keep File" in the Import dock.

**Note:** The methods of this class can be called from any thread.

## Tutorials

- [Guide: 05-feature-resource-text-formats](05-feature-resource-text-formats)
- [Guide: 68-feature-xml-and-unified-serializer](68-feature-xml-and-unified-serializer)

## Methods

| Return | Signature |
|---|---|
| `bool` | [can_save_as_csv](#can_save_as_csv)(resource: `Resource`) const |
| `Resource` | [deserialize](#deserialize)(text: `String`, format: `StringName`, type_hint: `String` = `""`, options: `Dictionary` = `{}`) const |
| `Resource` | [dictionary_to_resource](#dictionary_to_resource)(data: `Dictionary`, type_hint: `String` = `""`) const |
| `PackedStringArray` | [get_formats](#get_formats)() const |
| `bool` | [has_format](#has_format)(format: `StringName`) const |
| `Dictionary` | [resource_to_dictionary](#resource_to_dictionary)(resource: `Resource`, options: `Dictionary` = `{}`) const |
| `String` | [serialize](#serialize)(resource: `Resource`, format: `StringName`, options: `Dictionary` = `{}`) const |

## Enumerations and Constants

- `FORMAT_VERSION` = `1`: Version of the text layout. It is written as `"$format_version"` into JSON and TOML files, into the INI section `[root]` and as the attribute `format_version` of the XML root element. A file with a higher version is read with a warning.

## Method Descriptions

### can_save_as_csv

`bool` **can_save_as_csv**(resource: `Resource`) const

Returns `true` if `resource` fits the CSV format: exactly one typed array of resources, elements of that type with only simple properties, and no other property that differs from its default value.

### deserialize

`Resource` **deserialize**(text: `String`, format: `StringName`, type_hint: `String` = `""`, options: `Dictionary` = `{}`) const

Creates a resource from `text` in the text format `format` (see `get_formats`). The class comes from the type stored in the text (`"$type"` in JSON and TOML, `$type` in the INI section `[root]`, the `type` attribute of the XML root element), or from `type_hint`. CSV text has no type, so `type_hint` is required there. Option: `"delimiter"` for CSV. Returns `null` and prints an error if the text can't be read or the format is unknown.

**GDScript**
```gdscript
var list = ResourceTextSerializer.deserialize(csv_text, &"csv", "VoiceList", { "delimiter": ";" })
```

**C#**
```csharp
var list = ResourceTextSerializer.Deserialize(csvText, "csv", "VoiceList", new Godot.Collections.Dictionary { { "delimiter", ";" } });
```

### dictionary_to_resource

`Resource` **dictionary_to_resource**(data: `Dictionary`, type_hint: `String` = `""`) const

Creates a resource from `data`, a `Dictionary` in the layout of `resource_to_dictionary`. If `data` has no `"$type"` key, `type_hint` gives the class. Returns `null` and prints an error if no resource can be created.

### get_formats

`PackedStringArray` **get_formats**() const

Returns the names of the text formats that `serialize` and `deserialize` accept, in the order they were registered: `"json"`, `"ini"`, `"csv"` and `"xml"` from the engine core, followed by formats of modules (`"toml"` if the TOML module is part of the build).

### has_format

`bool` **has_format**(format: `StringName`) const

Returns `true` if `format` is a registered text format (see `get_formats`). Case and a leading dot are ignored, so `".JSON"` is the same as `"json"`.

### resource_to_dictionary

`Dictionary` **resource_to_dictionary**(resource: `Resource`, options: `Dictionary` = `{}`) const

Returns `resource` as a `Dictionary` that contains only JSON types (`Dictionary`, `Array`, `String`, numbers, booleans and `null`): the same layout as the JSON format. Options: `"enums_as_names"` (`bool`) and `"defaults"` (`Resource`): values of the root resource that are equal to the same property of `"defaults"` are not written (metadata is always written).

### serialize

`String` **serialize**(resource: `Resource`, format: `StringName`, options: `Dictionary` = `{}`) const

Returns `resource` as text in the format `format`: `&"json"`, `&"ini"`, `&"csv"`, `&"xml"`, or a format of a module such as `&"toml"` (see `get_formats`). The text is the same that `ResourceSaver` writes into a file with that extension. See the class description for the `options`. Returns an empty string and prints an error if the format is unknown or the resource can't be written (for example if it contains itself, or does not fit CSV).

**GDScript**
```gdscript
var compact = ResourceTextSerializer.serialize(settings, &"json", { "indent": "", "enums_as_names": false })
var xml = ResourceTextSerializer.serialize(settings, &"xml")
```

**C#**
```csharp
string compact = ResourceTextSerializer.Serialize(settings, "json", new Godot.Collections.Dictionary { { "indent", "" }, { "enums_as_names", false } });
string xml = ResourceTextSerializer.Serialize(settings, "xml");
```
