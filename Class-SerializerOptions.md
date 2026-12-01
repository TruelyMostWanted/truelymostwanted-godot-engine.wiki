# SerializerOptions

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

Typed options of the text formats of [ResourceTextSerializer](https://docs.godotengine.org/en/stable/classes/class_resourcetextserializer.html).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Enumerations](#enumerations)<br>
&emsp;4.1\. [enum IniValueSyntax](#enum-inivaluesyntax)<br>
&emsp;4.2\. [enum XmlCellMarkup](#enum-xmlcellmarkup)<br>
&emsp;4.3\. [enum SqliteWriteMode](#enum-sqlitewritemode)<br>
&emsp;4.4\. [enum TableLayout](#enum-tablelayout)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [binary_layout](#binary_layout)<br>
&emsp;5.2\. [csv_delimiter](#csv_delimiter)<br>
&emsp;5.3\. [csv_headers](#csv_headers)<br>
&emsp;5.4\. [defaults](#defaults)<br>
&emsp;5.5\. [enums_as_names](#enums_as_names)<br>
&emsp;5.6\. [full_precision_floats](#full_precision_floats)<br>
&emsp;5.7\. [include_type_marker](#include_type_marker)<br>
&emsp;5.8\. [indent](#indent)<br>
&emsp;5.9\. [infer_types](#infer_types)<br>
&emsp;5.10\. [ini_list_separator](#ini_list_separator)<br>
&emsp;5.11\. [ini_value_style](#ini_value_style)<br>
&emsp;5.12\. [json_root_key](#json_root_key)<br>
&emsp;5.13\. [max_record_size](#max_record_size)<br>
&emsp;5.14\. [sort_keys](#sort_keys)<br>
&emsp;5.15\. [sqlite_mode](#sqlite_mode)<br>
&emsp;5.16\. [xml_cell_style](#xml_cell_style)<br>
&emsp;5.17\. [xml_declaration](#xml_declaration)
<!-- /toc -->

## Description

`SerializerOptions` holds the options of `ResourceTextSerializer.serialize()`, `ResourceTextSerializer.deserialize()`, `ResourceTextSerializer.resource_to_dictionary()` and `TOML.serialize()`. It is a [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html), so a set of options can be edited in the Inspector and saved as a preset (`.tres`) that gives the same output when loaded again.

`SerializerOptions.new()` has the class defaults, which are the same as the defaults of the project settings under `filesystem/resources/text_formats/`. Passing `null` instead uses the current values of these project settings, like [ResourceSaver](https://docs.godotengine.org/en/stable/classes/class_resourcesaver.html) and [ResourceLoader](https://docs.godotengine.org/en/stable/classes/class_resourceloader.html) do. Options that a format does not use are ignored. The editor's save dialogs do not offer the text formats (see [ResourceTextSerializer](https://docs.godotengine.org/en/stable/classes/class_resourcetextserializer.html)); write them with `ResourceSaver.save()` and a path with the format's extension.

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

| Type | Name | Default |
|---|---|---|
| `String` | [csv_delimiter](#csv_delimiter) | `","` |
| `TableLayout` | [binary_layout](#binary_layout) | `0` |
| `bool` | [csv_headers](#csv_headers) | `true` |
| `Resource` | [defaults](#defaults) |  |
| `bool` | [enums_as_names](#enums_as_names) | `true` |
| `bool` | [full_precision_floats](#full_precision_floats) | `false` |
| `bool` | [include_type_marker](#include_type_marker) | `true` |
| `String` | [indent](#indent) | `"  "` |
| `bool` | [infer_types](#infer_types) | `true` |
| `String` | [ini_list_separator](#ini_list_separator) | `"."` |
| `IniValueSyntax` | [ini_value_style](#ini_value_style) | `1` |
| `bool` | [json_root_key](#json_root_key) | `false` |
| `int` | [max_record_size](#max_record_size) | `16777216` |
| `bool` | [sort_keys](#sort_keys) | `false` |
| `SqliteWriteMode` | [sqlite_mode](#sqlite_mode) | `0` |
| `XmlCellMarkup` | [xml_cell_style](#xml_cell_style) | `0` |
| `bool` | [xml_declaration](#xml_declaration) | `true` |

## Enumerations

### enum IniValueSyntax

| Constant | Value | Description |
|---|---|---|
| `INI_VALUE_SYNTAX_PLAIN` | 0 | INI values are plain text without type syntax (`name=Ann`, `size=1, 2`, `color=#ff0000ff`), readable by other tools. |
| `INI_VALUE_SYNTAX_GODOT_VARIANT` | 1 | INI values use Godot's Variant syntax like [ConfigFile](https://docs.godotengine.org/en/stable/classes/class_configfile.html): strings are quoted, other types use their constructor (`Vector2(1, 2)`). |
| `INI_VALUE_SYNTAX_MAX` | 2 | Represents the size of the `IniValueSyntax` enum. |

### enum XmlCellMarkup

| Constant | Value | Description |
|---|---|---|
| `XML_CELL_MARKUP_ELEMENTS` | 0 | One child element per cell: `<Item><Id>1</Id></Item>`. |
| `XML_CELL_MARKUP_ATTRIBUTES` | 1 | One attribute per cell: `<Item Id="1"/>`. |
| `XML_CELL_MARKUP_MAX` | 2 | The number of cell styles. |

### enum SqliteWriteMode

| Constant | Value | Description |
|---|---|---|
| `SQLITE_WRITE_MODE_REPLACE` | 0 | Drop the table and create it again. |
| `SQLITE_WRITE_MODE_APPEND` | 1 | Create the table if it is missing and insert the rows. |
| `SQLITE_WRITE_MODE_MAX` | 2 | The number of SQLite modes. |

### enum TableLayout

| Constant | Value | Description |
|---|---|---|
| `TABLE_LAYOUT_ROWS` | 0 | Binary `.gdtable`: one row after another. Default. Can be read row by row from a file stream. |
| `TABLE_LAYOUT_COLUMNS` | 1 | Binary `.gdtable`: one column after another. The reader needs the row count, so no streaming. |
| `TABLE_LAYOUT_RAW` | 2 | Binary, no header: only the values. The reader needs the schema (or the class) for the columns. |
| `TABLE_LAYOUT_MAX` | 3 | The number of table layouts. |

## Property Descriptions

### binary_layout
`TableLayout` **binary_layout** = `0`
- `void set_binary_layout(value: TableLayout)`
- `TableLayout get_binary_layout()`

Layout of a binary table (`DataTable.FORMAT_BINARY`, `.gdtable`) that `DataTable.save()` or `to_bytes()` writes: `TABLE_LAYOUT_ROWS`, `TABLE_LAYOUT_COLUMNS` or `TABLE_LAYOUT_RAW`. Readers take ROWS and COLUMNS from the file header; RAW needs this option set when reading. See [Binary table format](Binary-Table-Format#layouts).

### csv_delimiter
`String` **csv_delimiter** = `","`
- `void set_csv_delimiter(value: String)`
- `String get_csv_delimiter()`

CSV: the delimiter between cells, one character, for example `";"` for spreadsheets in many European languages or `"\t"` for tab-separated values. Used for writing and reading. Other values (empty, longer than one character, a quote or a line break) fall back to `","`.

### csv_headers
`bool` **csv_headers** = `true`
- `void set_csv_headers(value: bool)`
- `bool is_csv_headers()`

CSV: if `true`, the first row holds the property names and only the columns that are used are written; reading maps the cells by these names. If `false`, there is no header row: every stored property of the element class is written as a column, in property order, and reading maps the cells by position. Use the same value for writing and reading.

### defaults
`Resource` **defaults**
- `void set_defaults(value: Resource)`
- `Resource get_defaults()`

JSON, INI, XML and TOML: values of the root resource that are equal to the same property of `defaults` are not written (metadata is always written). Nested resources are written completely. Used by the settings servers to write only changed settings. Reading is not affected: missing keys keep the defaults of the class.

### enums_as_names
`bool` **enums_as_names** = `true`
- `void set_enums_as_names(value: bool)`
- `bool is_enums_as_names()`

All formats: if `true`, enum properties are written as their names (`"High"`); if `false`, as numbers (`2`). Both are read.

### full_precision_floats
`bool` **full_precision_floats** = `false`
- `void set_full_precision_floats(value: bool)`
- `bool is_full_precision_floats()`

All formats: vectors, rectangles, transforms and colors hold 32-bit floats. If `false`, each is written as the shortest decimal that reads back as the same 32-bit value (`0.1`). If `true`, the exact value is written (`0.10000000149011612`), for tools that compare the text with 64-bit values. The same applies to a `float` value that is exactly a 32-bit float, such as a property stored as a 32-bit float in C++ (`0.2` instead of `0.20000000298023224`); other `float` values are 64-bit and always written exactly (`0.30000000000000004`). Has no effect in builds with `precision=double` for vectors.

### include_type_marker
`bool` **include_type_marker** = `true`
- `void set_include_type_marker(value: bool)`
- `bool is_include_type_marker()`

JSON, INI, XML and TOML: if `true`, the class of the root resource is written (`"$type"`, the XML attribute `type`). If `false`, it is left out, for example for data sent to a server that knows the type; such text must be read with a type hint (the `type_hint` argument of `ResourceTextSerializer.deserialize()`), and [ResourceLoader](https://docs.godotengine.org/en/stable/classes/class_resourceloader.html) does not recognize it as a resource file. Nested resources whose class differs from the declared type always keep their type.

### indent
`String` **indent** = `"  "`
- `void set_indent(value: String)`
- `String get_indent()`

JSON and XML: the indentation of one level. An empty string writes JSON on one line and XML without line breaks. INI, CSV and TOML ignore it.

### infer_types
`bool` **infer_types** = `true`
- `void set_infer_types(value: bool)`
- `bool is_infer_types()`

If `true`, `DataTable.create_from_text()` gives the text cells of CSV, INI and XML columns without a schema the type of their literals: `int`, `float`, `bool`, else [String](https://docs.godotengine.org/en/stable/classes/class_string.html). Only a text that writes back unchanged counts as a number or `bool`; `01234`, `+5` and `TRUE` stay [String](https://docs.godotengine.org/en/stable/classes/class_string.html)s. If `false`, such columns are [String](https://docs.godotengine.org/en/stable/classes/class_string.html) columns.

### ini_list_separator
`String` **ini_list_separator** = `"."`
- `void set_ini_list_separator(value: String)`
- `String get_ini_list_separator()`

The separator between the table name and the row in the INI sections of a [DataTable](https://docs.godotengine.org/en/stable/classes/class_datatable.html) (`[Items.0]`). Readers accept `.` and `/`.

### ini_value_style
`IniValueSyntax` **ini_value_style** = `1`
- `void set_ini_value_style(value: IniValueStyle)`
- `IniValueSyntax get_ini_value_style()`

INI: the syntax of written values. `INI_VALUE_SYNTAX_GODOT_VARIANT` uses the Variant syntax of [ConfigFile](https://docs.godotengine.org/en/stable/classes/class_configfile.html) (`name="Ann"`, `size=Vector2(1, 2)`); `INI_VALUE_SYNTAX_PLAIN` writes values without type syntax (`name=Ann`, `size=1, 2`), so players and other tools can edit them. Both styles are read.

### json_root_key
`bool` **json_root_key** = `false`
- `void set_json_root_key(value: bool)`
- `bool is_json_root_key()`

If `true`, `DataTable.to_text()` writes the JSON records under the table name (`{"Items": [...]}`) instead of a list at the root.

### max_record_size
`int` **max_record_size** = `16777216`
- `void set_max_record_size(value: int)`
- `int get_max_record_size()`

The largest record, in bytes, that a [RecordReader](Class-RecordReader) reads (and the codecs of `DataTable.load()` for the text formats): the length of a CSV row, an INI section, a JSON, YAML or TOML record or an XML record element. A larger record stops the reader with `ERR_OUT_OF_MEMORY`, so a file without line breaks or with a missing closing bracket cannot fill the memory. Raise it for tables with very large cells.

### sort_keys
`bool` **sort_keys** = `false`
- `void set_sort_keys(value: bool)`
- `bool is_sort_keys()`

JSON, INI, XML and TOML: if `true`, the keys of every object, section and element are written in alphabetical order (also the keys of [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) properties), which keeps diffs in version control small. If `false`, properties are written in property order. CSV columns always keep the property order. The records of a `DataTable` are not reordered: a keyed JSON table and the INI sections keep the order of the rows.

### sqlite_mode
`SqliteWriteMode` **sqlite_mode** = `0`
- `void set_sqlite_mode(value: SqliteWriteMode)`
- `SqliteWriteMode get_sqlite_mode()`

What `DataTable.save()` does with an existing table of the same name in an SQLite database: replace it, or append the rows.

### xml_cell_style
`XmlCellMarkup` **xml_cell_style** = `0`
- `void set_xml_cell_style(value: XmlCellMarkup)`
- `XmlCellMarkup get_xml_cell_style()`

How `DataTable.to_text()` writes the cells of a row in XML: one child element per cell, or one attribute per cell. Readers accept both.

### xml_declaration
`bool` **xml_declaration** = `true`
- `void set_xml_declaration(value: bool)`
- `bool is_xml_declaration()`

XML: if `true`, the text starts with `<?xml version="1.0" encoding="UTF-8"?>`. Both are read.
