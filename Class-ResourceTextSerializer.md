# ResourceTextSerializer

**Inherits:** `Object`

Converts any `Resource` to JSON, INI or CSV text and back, based on its stored properties.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Methods](#methods)<br>
4\. [Enumerations and Constants](#enumerations-and-constants)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [can_save_as_csv](#can_save_as_csv)<br>
&emsp;5.2\. [csv_to_resource](#csv_to_resource)<br>
&emsp;5.3\. [dictionary_to_resource](#dictionary_to_resource)<br>
&emsp;5.4\. [ini_to_resource](#ini_to_resource)<br>
&emsp;5.5\. [json_to_resource](#json_to_resource)<br>
&emsp;5.6\. [resource_to_csv](#resource_to_csv)<br>
&emsp;5.7\. [resource_to_dictionary](#resource_to_dictionary)<br>
&emsp;5.8\. [resource_to_ini](#resource_to_ini)<br>
&emsp;5.9\. [resource_to_json](#resource_to_json)
<!-- /toc -->

## Description

`ResourceTextSerializer` maps the properties of a `Resource` that have `@GlobalScope.PROPERTY_USAGE_STORAGE` to text that players and other tools can read and edit. The same mapping is used by `ResourceSaver` and `ResourceLoader` for the file extensions `.json`, `.ini` and `.csv`, so in most cases a call to `ResourceSaver.save` and `ResourceLoader.load` is all that is needed. The methods of this class do the same with strings, for example to send a resource over the network or to store it in a database.
**GDScript**
```gdscript

var settings = AudioBusSettings.new() # A Resource with class_name AudioBusSettings.

settings.master_volume = 0.8

ResourceSaver.save(settings, "user://audio.json")

ResourceSaver.save(settings, "user://audio.ini")

var loaded = ResourceLoader.load("user://audio.json") as AudioBusSettings

print(loaded.master_volume) # Prints 0.8

# The same as text, without a file:

var text = ResourceTextSerializer.resource_to_json(settings)

var copy = ResourceTextSerializer.json_to_resource(text)
```

**C#**
```csharp

var settings = new AudioBusSettings(); // A `GlobalClass` Resource.

settings.MasterVolume = 0.8f;

ResourceSaver.Save(settings, "user://audio.json");

ResourceSaver.Save(settings, "user://audio.ini");

var loaded = ResourceLoader.Load<AudioBusSettings>("user://audio.json");

GD.Print(loaded.MasterVolume); // Prints 0.8

// The same as text, without a file:

string text = ResourceTextSerializer.ResourceToJson(settings);

var copy = (AudioBusSettings)ResourceTextSerializer.JsonToResource(text);
```
**JSON:** one object per resource. The root object has the keys `"$type"` (the class name, for example `"AudioBusSettings"`) and `"$format_version"` (see `FORMAT_VERSION`), followed by one key per property in property order. Nested resources are nested objects, arrays of resources are arrays of objects. A nested object only has a `"$type"` key if its class differs from the declared type of the property. A `.json` file without a `"$type"` key that names a `Resource` class is still loaded as `JSON`, as before; `ResourceLoader.load` with a type hint (for example `load(path, "AudioBusSettings")`) also reads such files as that type.
**INI:** one section per resource. The root resource is in `[root]` with the key `$type`; a nested resource is in its own section named after its path, for example `[root/entries/0]`. By default the values use the Variant syntax of `ConfigFile` (`name="Ann"`, `size=Vector2(1, 2)`). With `ProjectSettings.filesystem/resources/text_formats/ini_plain_values` or the option `"plain"`, values are written without type syntax (`name=Ann`, `size=1, 2`, `color=#ff0000ff`), so other tools can read them. Both styles are read.
**CSV:** only for list resources: a resource with exactly one typed array of resources (for example `Array`Entry``) whose elements have only simple properties (no resources, arrays or dictionaries). The file has a header row with the property names and one row per element. A CSV file contains no type, so it must be loaded with a type hint: `ResourceLoader.load("user://voices.csv", "VoiceList")`. A resource that does not fit gives an error and no file is written; check it first with `can_save_as_csv`.
**Values:** `Color` is written as `"#rrggbbaa"` when that is exact, otherwise as an array of floats; vectors, rectangles and matrices as arrays of numbers; enums as their names (see `ProjectSettings.filesystem/resources/text_formats/enums_as_names`); `StringName` and `NodePath` as strings. A resource that is saved in its own file is written as its path and loaded from that path. When loading, a key that is missing keeps the default value of the class, and an unknown key is skipped with a warning. Values are converted to the type of the property, so a hand-edited `"0.5"` or `"yes"` is accepted for a [float] or [bool] property.
**Note:** JSON has only one number type. Integers above 2^53 lose precision, and properties of type `Variant` get [float] values back where [int] values were saved. In plain INI and in CSV, properties of type `Variant` come back as `String`.
**Note:** `.csv` files in `res://` are imported as translations by the editor. Keep CSV resources in `user://`, or set their importer to "Keep File" in the Import dock.
**Note:** The methods of this class can be called from any thread.

## Tutorials

- [Guide: 05-feature-resource-text-formats](05-feature-resource-text-formats)

## Methods

| Return | Signature |
|---|---|
| `bool` | [can_save_as_csv](#can_save_as_csv)(resource: `Resource`) |
| `Resource` | [csv_to_resource](#csv_to_resource)(text: `String`, type_hint: `String`, options: `Dictionary` = {}) |
| `Resource` | [dictionary_to_resource](#dictionary_to_resource)(data: `Dictionary`, type_hint: `String` = "") |
| `Resource` | [ini_to_resource](#ini_to_resource)(text: `String`, type_hint: `String` = "") |
| `Resource` | [json_to_resource](#json_to_resource)(text: `String`, type_hint: `String` = "") |
| `String` | [resource_to_csv](#resource_to_csv)(resource: `Resource`, options: `Dictionary` = {}) |
| `Dictionary` | [resource_to_dictionary](#resource_to_dictionary)(resource: `Resource`, options: `Dictionary` = {}) |
| `String` | [resource_to_ini](#resource_to_ini)(resource: `Resource`, options: `Dictionary` = {}) |
| `String` | [resource_to_json](#resource_to_json)(resource: `Resource`, options: `Dictionary` = {}) |

## Enumerations and Constants

- `FORMAT_VERSION` = `1`: Version of the text layout. It is written as `"$format_version"` into JSON files and into the INI section `[root]`. A file with a higher version is read with a warning.

## Method Descriptions

### can_save_as_csv

`bool` **can_save_as_csv**(resource: `Resource`)

Returns `true` if `resource` fits the CSV format: exactly one typed array of resources, elements of that type with only simple properties, and no other property that differs from its default value.

### csv_to_resource

`Resource` **csv_to_resource**(text: `String`, type_hint: `String`, options: `Dictionary` = {})

Creates a resource of the class `type_hint` from CSV `text`. The first row is the header with the property names of the list elements. The option `"delimiter"` sets the delimiter (one character), the default comes from `ProjectSettings.filesystem/resources/text_formats/csv_delimiter`. Returns `null` and prints an error if the text can't be read.

### dictionary_to_resource

`Resource` **dictionary_to_resource**(data: `Dictionary`, type_hint: `String` = "")

Creates a resource from `data`, a `Dictionary` in the layout of `resource_to_dictionary`. If `data` has no `"$type"` key, `type_hint` gives the class. Returns `null` and prints an error if no resource can be created.

### ini_to_resource

`Resource` **ini_to_resource**(text: `String`, type_hint: `String` = "")

Creates a resource from INI `text`. The class comes from the key `$type` in the section `[root]`, or from `type_hint`. Returns `null` and prints an error if the text can't be read.

### json_to_resource

`Resource` **json_to_resource**(text: `String`, type_hint: `String` = "")

Creates a resource from JSON `text`. The class comes from the key `"$type"` of the root object, or from `type_hint`. Returns `null` and prints an error if the text can't be read.

### resource_to_csv

`String` **resource_to_csv**(resource: `Resource`, options: `Dictionary` = {})

Returns `resource` as CSV text. Options: `"delimiter"` (one character) and `"enums_as_names"` ([bool]). Returns an empty string and prints an error if the resource does not fit CSV (see `can_save_as_csv`).

### resource_to_dictionary

`Dictionary` **resource_to_dictionary**(resource: `Resource`, options: `Dictionary` = {})

Returns `resource` as a `Dictionary` that contains only JSON types (`Dictionary`, `Array`, `String`, numbers, booleans and `null`): the same layout as the JSON format. Option: `"enums_as_names"` ([bool]).

### resource_to_ini

`String` **resource_to_ini**(resource: `Resource`, options: `Dictionary` = {})

Returns `resource` as INI text. Options: `"plain"` ([bool], values without type syntax) and `"enums_as_names"` ([bool]).

### resource_to_json

`String` **resource_to_json**(resource: `Resource`, options: `Dictionary` = {})

Returns `resource` as JSON text. Options: `"indent"` (`String`, an empty string writes one line) and `"enums_as_names"` ([bool]). Options that are not given come from the project settings under `filesystem/resources/text_formats/`.
**GDScript**
```gdscript

var compact = ResourceTextSerializer.resource_to_json(settings, { "indent": "", "enums_as_names": false })
```

**C#**
```csharp

string compact = ResourceTextSerializer.ResourceToJson(settings, new Godot.Collections.Dictionary { { "indent", "" }, { "enums_as_names", false } });
```
