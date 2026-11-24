# SerializerOptions

**Inherits:** `Resource`

Typed options of the text formats of `ResourceTextSerializer`.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [csv_delimiter](#csv_delimiter)<br>
&emsp;4.2\. [csv_headers](#csv_headers)<br>
&emsp;4.3\. [defaults](#defaults)<br>
&emsp;4.4\. [enums_as_names](#enums_as_names)<br>
&emsp;4.5\. [full_precision_floats](#full_precision_floats)<br>
&emsp;4.6\. [include_type_marker](#include_type_marker)<br>
&emsp;4.7\. [indent](#indent)<br>
&emsp;4.8\. [ini_plain_values](#ini_plain_values)<br>
&emsp;4.9\. [sort_keys](#sort_keys)<br>
&emsp;4.10\. [xml_declaration](#xml_declaration)
<!-- /toc -->

## Description

`SerializerOptions` holds the options of `ResourceTextSerializer.serialize`, `ResourceTextSerializer.deserialize`, `ResourceTextSerializer.resource_to_dictionary` and `TOML.serialize`. It is a `Resource`, so a set of options can be edited in the Inspector and saved as a preset (`.tres`) that gives the same output when loaded again.

`SerializerOptions.new()` has the class defaults, which are the same as the defaults of the project settings under `filesystem/resources/text_formats/`. Passing `null` instead uses the current values of these project settings, like `ResourceSaver` and `ResourceLoader` do. Options that a format does not use are ignored.

**GDScript**
```gdscript
var options = SerializerOptions.new()
options.indent = "\t"
options.sort_keys = true
var text = ResourceTextSerializer.serialize(settings, ResourceTextSerializer.FORMAT_JSON, options)

# A preset made in the Inspector:
var preset = load("res://export_options.tres") as SerializerOptions
var xml = ResourceTextSerializer.serialize(settings, ResourceTextSerializer.FORMAT_XML, preset)
```

**C#**
```csharp
var options = new SerializerOptions { Indent = "\t", SortKeys = true };
string text = ResourceTextSerializer.Serialize(settings, ResourceTextSerializer.Format.Json, options);

// A preset made in the Inspector:
var preset = GD.Load<SerializerOptions>("res://export_options.tres");
string xml = ResourceTextSerializer.Serialize(settings, ResourceTextSerializer.Format.Xml, preset);
```

**C++ (GDExtension)**
```cpp
Ref<SerializerOptions> options;
options.instantiate();
options->set_indent("\t");
options->set_sort_keys(true);
String text = ResourceTextSerializer::get_singleton()->serialize(settings, ResourceTextSerializer::FORMAT_JSON, options);

// A preset made in the Inspector:
Ref<SerializerOptions> preset = ResourceLoader::get_singleton()->load("res://export_options.tres");
String xml = ResourceTextSerializer::get_singleton()->serialize(settings, ResourceTextSerializer::FORMAT_XML, preset);
```

Formats with options of their own extend this class (for example `class_name MyFormatOptions extends SerializerOptions`, or a C++ subclass in a module) instead of passing untyped values.

## Tutorials

- [Guide: Text-Serialization](Text-Serialization)

## Properties

| Type | Property | Default |
|---|---|---|
| `String` | [csv_delimiter](#csv_delimiter) | `","` |
| `bool` | [csv_headers](#csv_headers) | `true` |
| `Resource` | [defaults](#defaults) | `null` |
| `bool` | [enums_as_names](#enums_as_names) | `true` |
| `bool` | [full_precision_floats](#full_precision_floats) | `false` |
| `bool` | [include_type_marker](#include_type_marker) | `true` |
| `String` | [indent](#indent) | `"  "` |
| `bool` | [ini_plain_values](#ini_plain_values) | `false` |
| `bool` | [sort_keys](#sort_keys) | `false` |
| `bool` | [xml_declaration](#xml_declaration) | `true` |

## Property Descriptions

### csv_delimiter

`String` **csv_delimiter** = `","` (set_csv_delimiter, get_csv_delimiter)

CSV: the delimiter between cells, one character, for example `";"` for spreadsheets in many European languages or `"\t"` for tab-separated values. Used for writing and reading. Other values (empty, longer than one character, a quote or a line break) fall back to `","`. Project setting: `filesystem/resources/text_formats/csv_delimiter`.

**GDScript**
```gdscript
var options = SerializerOptions.new()
options.csv_delimiter = ";"
var text = ResourceTextSerializer.serialize(list, ResourceTextSerializer.FORMAT_CSV, options)
```

**C#**
```csharp
var options = new SerializerOptions { CsvDelimiter = ";" };
string text = ResourceTextSerializer.Serialize(list, ResourceTextSerializer.Format.Csv, options);
```

**C++ (GDExtension)**
```cpp
Ref<SerializerOptions> options;
options.instantiate();
options->set_csv_delimiter(";");
String text = ResourceTextSerializer::get_singleton()->serialize(list, ResourceTextSerializer::FORMAT_CSV, options);
```

### csv_headers

`bool` **csv_headers** = `true` (set_csv_headers, is_csv_headers)

CSV: if `true`, the first row holds the property names and only the columns that are used are written; reading maps the cells by these names. If `false`, there is no header row: every stored property of the element class is written as a column, in property order, and reading maps the cells by position. Use the same value for writing and reading. Project setting: `filesystem/resources/text_formats/csv_headers`.

**GDScript**
```gdscript
var options = SerializerOptions.new()
options.csv_headers = false
var text = ResourceTextSerializer.serialize(list, ResourceTextSerializer.FORMAT_CSV, options)
var copy = ResourceTextSerializer.deserialize(text, ResourceTextSerializer.FORMAT_CSV, &"VoiceList", options)
```

**C#**
```csharp
var options = new SerializerOptions { CsvHeaders = false };
string text = ResourceTextSerializer.Serialize(list, ResourceTextSerializer.Format.Csv, options);
var copy = ResourceTextSerializer.Deserialize(text, ResourceTextSerializer.Format.Csv, "VoiceList", options);
```

**C++ (GDExtension)**
```cpp
Ref<SerializerOptions> options;
options.instantiate();
options->set_csv_headers(false);
String text = ResourceTextSerializer::get_singleton()->serialize(list, ResourceTextSerializer::FORMAT_CSV, options);
Ref<Resource> copy = ResourceTextSerializer::get_singleton()->deserialize(text, ResourceTextSerializer::FORMAT_CSV, "VoiceList", options);
```

### defaults

`Resource` **defaults** (set_defaults, get_defaults)

JSON, INI, XML and TOML: values of the root resource that are equal to the same property of `defaults` are not written (metadata is always written). Nested resources are written completely. Used by the settings servers to write only changed settings. Reading is not affected: missing keys keep the defaults of the class. No project setting.

**GDScript**
```gdscript
var options = SerializerOptions.new()
options.defaults = AudioBusSettings.new()
var text = ResourceTextSerializer.serialize(settings, ResourceTextSerializer.FORMAT_JSON, options) # Only values that differ.
```

**C#**
```csharp
var options = new SerializerOptions { Defaults = new AudioBusSettings() };
string text = ResourceTextSerializer.Serialize(settings, ResourceTextSerializer.Format.Json, options); // Only values that differ.
```

**C++ (GDExtension)**
```cpp
Ref<AudioBusSettings> defaults;
defaults.instantiate();
Ref<SerializerOptions> options;
options.instantiate();
options->set_defaults(defaults);
String text = ResourceTextSerializer::get_singleton()->serialize(settings, ResourceTextSerializer::FORMAT_JSON, options); // Only values that differ.
```

### enums_as_names

`bool` **enums_as_names** = `true` (set_enums_as_names, is_enums_as_names)

All formats: if `true`, enum properties are written as their names (`"High"`); if `false`, as numbers (`2`). Both are read. Project setting: `filesystem/resources/text_formats/enums_as_names`.

**GDScript**
```gdscript
var options = SerializerOptions.new()
options.enums_as_names = false
var text = ResourceTextSerializer.serialize(settings, ResourceTextSerializer.FORMAT_JSON, options)
```

**C#**
```csharp
var options = new SerializerOptions { EnumsAsNames = false };
string text = ResourceTextSerializer.Serialize(settings, ResourceTextSerializer.Format.Json, options);
```

**C++ (GDExtension)**
```cpp
Ref<SerializerOptions> options;
options.instantiate();
options->set_enums_as_names(false);
String text = ResourceTextSerializer::get_singleton()->serialize(settings, ResourceTextSerializer::FORMAT_JSON, options);
```

### full_precision_floats

`bool` **full_precision_floats** = `false` (set_full_precision_floats, is_full_precision_floats)

All formats: vectors, rectangles, transforms and colors hold 32-bit floats. If `false`, each is written as the shortest decimal that reads back as the same 32-bit value (`0.1`). If `true`, the exact value is written (`0.10000000149011612`), for tools that compare the text with 64-bit values. `float` properties are 64-bit and always written exactly. Has no effect in builds with `precision=double` for vectors. Project setting: `filesystem/resources/text_formats/full_precision_floats`.

**GDScript**
```gdscript
var options = SerializerOptions.new()
options.full_precision_floats = true
var text = ResourceTextSerializer.serialize(settings, ResourceTextSerializer.FORMAT_JSON, options)
```

**C#**
```csharp
var options = new SerializerOptions { FullPrecisionFloats = true };
string text = ResourceTextSerializer.Serialize(settings, ResourceTextSerializer.Format.Json, options);
```

**C++ (GDExtension)**
```cpp
Ref<SerializerOptions> options;
options.instantiate();
options->set_full_precision_floats(true);
String text = ResourceTextSerializer::get_singleton()->serialize(settings, ResourceTextSerializer::FORMAT_JSON, options);
```

### include_type_marker

`bool` **include_type_marker** = `true` (set_include_type_marker, is_include_type_marker)

JSON, INI, XML and TOML: if `true`, the class of the root resource is written (`"$type"`, the XML attribute `type`). If `false`, it is left out, for example for data sent to a server that knows the type; such text must be read with a type hint (the `type_hint` argument of `ResourceTextSerializer.deserialize`), and `ResourceLoader` does not recognize it as a resource file. Nested resources whose class differs from the declared type always keep their type. No project setting, because a project-wide `false` would make saved resource files unrecognizable.

**GDScript**
```gdscript
var options = SerializerOptions.new()
options.include_type_marker = false
var text = ResourceTextSerializer.serialize(settings, ResourceTextSerializer.FORMAT_JSON, options)
var copy = ResourceTextSerializer.deserialize(text, ResourceTextSerializer.FORMAT_JSON, &"AudioBusSettings") as AudioBusSettings
```

**C#**
```csharp
var options = new SerializerOptions { IncludeTypeMarker = false };
string text = ResourceTextSerializer.Serialize(settings, ResourceTextSerializer.Format.Json, options);
var copy = (AudioBusSettings)ResourceTextSerializer.Deserialize(text, ResourceTextSerializer.Format.Json, "AudioBusSettings");
```

**C++ (GDExtension)**
```cpp
Ref<SerializerOptions> options;
options.instantiate();
options->set_include_type_marker(false);
String text = ResourceTextSerializer::get_singleton()->serialize(settings, ResourceTextSerializer::FORMAT_JSON, options);
Ref<Resource> copy = ResourceTextSerializer::get_singleton()->deserialize(text, ResourceTextSerializer::FORMAT_JSON, "AudioBusSettings");
```

### indent

`String` **indent** = `"  "` (set_indent, get_indent)

JSON and XML: the indentation of one level. An empty string writes JSON on one line and XML without line breaks. INI, CSV and TOML ignore it. Project setting: `filesystem/resources/text_formats/indent` (renamed from `json_indent`).

**GDScript**
```gdscript
var options = SerializerOptions.new()
options.indent = ""
var one_line = ResourceTextSerializer.serialize(settings, ResourceTextSerializer.FORMAT_JSON, options)
```

**C#**
```csharp
var options = new SerializerOptions { Indent = "" };
string oneLine = ResourceTextSerializer.Serialize(settings, ResourceTextSerializer.Format.Json, options);
```

**C++ (GDExtension)**
```cpp
Ref<SerializerOptions> options;
options.instantiate();
options->set_indent("");
String one_line = ResourceTextSerializer::get_singleton()->serialize(settings, ResourceTextSerializer::FORMAT_JSON, options);
```

### ini_plain_values

`bool` **ini_plain_values** = `false` (set_ini_plain_values, is_ini_plain_values)

INI: if `true`, values are written without type syntax (`name=Ann`, `size=1, 2`), so players and other tools can edit them. If `false`, values use the Variant syntax of `ConfigFile` (`name="Ann"`, `size=Vector2(1, 2)`). Both are read. Project setting: `filesystem/resources/text_formats/ini_plain_values`.

**GDScript**
```gdscript
var options = SerializerOptions.new()
options.ini_plain_values = true
var text = ResourceTextSerializer.serialize(settings, ResourceTextSerializer.FORMAT_INI, options)
```

**C#**
```csharp
var options = new SerializerOptions { IniPlainValues = true };
string text = ResourceTextSerializer.Serialize(settings, ResourceTextSerializer.Format.Ini, options);
```

**C++ (GDExtension)**
```cpp
Ref<SerializerOptions> options;
options.instantiate();
options->set_ini_plain_values(true);
String text = ResourceTextSerializer::get_singleton()->serialize(settings, ResourceTextSerializer::FORMAT_INI, options);
```

### sort_keys

`bool` **sort_keys** = `false` (set_sort_keys, is_sort_keys)

JSON, INI, XML and TOML: if `true`, the keys of every object, section and element are written in alphabetical order (also the keys of `Dictionary` properties), which keeps diffs in version control small. If `false`, properties are written in property order. CSV columns always keep the property order. Project setting: `filesystem/resources/text_formats/sort_keys`.

**GDScript**
```gdscript
var options = SerializerOptions.new()
options.sort_keys = true
var text = ResourceTextSerializer.serialize(settings, ResourceTextSerializer.FORMAT_TOML, options)
```

**C#**
```csharp
var options = new SerializerOptions { SortKeys = true };
string text = ResourceTextSerializer.Serialize(settings, ResourceTextSerializer.Format.Toml, options);
```

**C++ (GDExtension)**
```cpp
Ref<SerializerOptions> options;
options.instantiate();
options->set_sort_keys(true);
String text = ResourceTextSerializer::get_singleton()->serialize(settings, ResourceTextSerializer::FORMAT_TOML, options);
```

### xml_declaration

`bool` **xml_declaration** = `true` (set_xml_declaration, is_xml_declaration)

XML: if `true`, the text starts with `<?xml version="1.0" encoding="UTF-8"?>`. Both are read. Project setting: `filesystem/resources/text_formats/xml_declaration`.

**GDScript**
```gdscript
var options = SerializerOptions.new()
options.xml_declaration = false
var text = ResourceTextSerializer.serialize(settings, ResourceTextSerializer.FORMAT_XML, options)
```

**C#**
```csharp
var options = new SerializerOptions { XmlDeclaration = false };
string text = ResourceTextSerializer.Serialize(settings, ResourceTextSerializer.Format.Xml, options);
```

**C++ (GDExtension)**
```cpp
Ref<SerializerOptions> options;
options.instantiate();
options->set_xml_declaration(false);
String text = ResourceTextSerializer::get_singleton()->serialize(settings, ResourceTextSerializer::FORMAT_XML, options);
```
