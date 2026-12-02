# SerializerOptions

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

Typed options of the text formats of [ResourceTextSerializer](https://docs.godotengine.org/en/stable/classes/class_resourcetextserializer.html) and [DataTable](https://docs.godotengine.org/en/stable/classes/class_datatable.html).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Enumerations](#enumerations)<br>
&emsp;4.1\. [enum SqliteWriteMode](#enum-sqlitewritemode)<br>
&emsp;4.2\. [enum TableLayout](#enum-tablelayout)<br>
&emsp;4.3\. [enum FilterRule](#enum-filterrule)<br>
&emsp;4.4\. [enum NestedLayout](#enum-nestedlayout)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [binary_layout](#binary_layout)<br>
&emsp;5.2\. [defaults](#defaults)<br>
&emsp;5.3\. [enums_as_names](#enums_as_names)<br>
&emsp;5.4\. [filter_mode](#filter_mode)<br>
&emsp;5.5\. [full_precision_floats](#full_precision_floats)<br>
&emsp;5.6\. [include_type_marker](#include_type_marker)<br>
&emsp;5.7\. [infer_types](#infer_types)<br>
&emsp;5.8\. [max_record_size](#max_record_size)<br>
&emsp;5.9\. [nested_mode](#nested_mode)<br>
&emsp;5.10\. [property_filter](#property_filter)<br>
&emsp;5.11\. [sort_keys](#sort_keys)<br>
&emsp;5.12\. [sqlite_mode](#sqlite_mode)
<!-- /toc -->

## Description

`SerializerOptions` holds the options of `ResourceTextSerializer.serialize()`, `ResourceTextSerializer.deserialize()`, `ResourceTextSerializer.resource_to_dictionary()`, `TOML.serialize()` and `DataTable.create_from_array()` (and the save and load methods of `DataTable`). It is a [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html), so a set of options can be edited in the Inspector and saved as a preset (`.tres`) that gives the same output when loaded again.

`SerializerOptions.new()` has the class defaults, which are the same as the defaults of the project settings under `filesystem/resources/text_formats/`. Passing `null` instead uses the current values of these project settings, like [ResourceSaver](https://docs.godotengine.org/en/stable/classes/class_resourcesaver.html) and [ResourceLoader](https://docs.godotengine.org/en/stable/classes/class_resourceloader.html) do. Options that a format does not use are ignored. The binary table format (`DataTable.FORMAT_BINARY`, `.gdtable`) reads `binary_layout`.

The text options (indentation, delimiter, declaration, ...) are not here: they are properties of the format classes [JSON](Class-JSON), [CSV](Class-CSV), [INI](Class-INI), [XML](Class-XML) and [YAML](Class-YAML). Pass an instance of one of them as the last argument of a method (for example `format` of `ResourceTextSerializer.serialize()`) to use its text options. The editor's save dialogs do not offer the text formats (see [ResourceTextSerializer](https://docs.godotengine.org/en/stable/classes/class_resourcetextserializer.html)); write them with `ResourceSaver.save()` and a path with the format's extension.

`property_filter` chooses the properties that are written. Each entry is `p:name` for one property (`p:visible`, or a nested field such as `p:data.price`), `c:Class` for every property that the class itself declares (also a script class by its `class_name`), or `t:Type` for every property of a Variant type (`t:Color`). An entry without a prefix is a property. Entries can be mixed. Only stored properties count; an unknown entry prints one warning and is ignored. An empty filter writes all properties. `filter_mode` decides whether the listed properties are the only ones written or are left out. In include mode, the columns of a table follow the order of the filter. See [enum FilterRule](#enum-filterrule).

`nested_mode` decides how a nested resource is written. See [enum NestedLayout](#enum-nestedlayout): CSV and INI flatten nested resources into one column per field by default, `NESTED_FLATTEN` does that for the other formats too (columns `data.name`, `data.price`).

**GDScript**
```gdscript
var json = JSON.new()
json.indent = "\t"
var options = SerializerOptions.new()
options.sort_keys = true
var text = ResourceTextSerializer.serialize(settings, ResourceTextSerializer.FORMAT_JSON, options, json)

# Only the Control part of the properties, the color properties and the price of nested items, as CSV columns
var csv = CSV.new()
csv.delimiter = ";"
var table_options = SerializerOptions.new()
table_options.property_filter = PackedStringArray(["c:Control", "t:Color", "p:data.price"])
table_options.nested_mode = SerializerOptions.NESTED_FLATTEN
var table = DataTable.create_from_array(items, null, table_options)
table.save("user://items.csv", null, csv)

# A preset made in the Inspector:
var preset = load("res://export_options.tres") as SerializerOptions
var xml = ResourceTextSerializer.serialize(settings, ResourceTextSerializer.FORMAT_XML, preset)
```

**C#**
```csharp
var json = new Json { Indent = "\t" };
var options = new SerializerOptions { SortKeys = true };
string text = ResourceTextSerializer.Serialize(settings, ResourceTextSerializer.Format.Json, options, json);

// Only the Control part of the properties, the color properties and the price of nested items, as CSV columns
var csv = new Csv { Delimiter = ";" };
var tableOptions = new SerializerOptions { NestedMode = SerializerOptions.NestedLayout.Flatten };
tableOptions.PropertyFilter = new[] { "c:Control", "t:Color", "p:data.price" };
var table = DataTable.CreateFromArray(items, null, tableOptions);
table.Save("user://items.csv", null, csv);

// A preset made in the Inspector:
var preset = GD.Load<SerializerOptions>("res://export_options.tres");
string xml = ResourceTextSerializer.Serialize(settings, ResourceTextSerializer.Format.Xml, preset);
```

**C++ (GDExtension)**
```cpp
Ref<SerializerOptions> options;
options.instantiate();
options->set_sort_keys(true);
Ref<JSON> json;
json.instantiate();
json->set_indent("\t");
String text = ResourceTextSerializer::get_singleton()->serialize(settings, ResourceTextSerializer::FORMAT_JSON, options, json);

// A preset made in the Inspector:
Ref<SerializerOptions> preset = ResourceLoader::get_singleton()->load("res://export_options.tres");
String xml = ResourceTextSerializer::get_singleton()->serialize(settings, ResourceTextSerializer::FORMAT_XML, preset);
```

## Tutorials

- [Guide: Text-Serialization](Text-Serialization)

## Properties

| Type | Name | Default |
|---|---|---|
| `TableLayout` | [binary_layout](#binary_layout) | `0` |
| `Resource` | [defaults](#defaults) |  |
| `bool` | [enums_as_names](#enums_as_names) | `true` |
| `FilterRule` | [filter_mode](#filter_mode) | `0` |
| `bool` | [full_precision_floats](#full_precision_floats) | `false` |
| `bool` | [include_type_marker](#include_type_marker) | `true` |
| `bool` | [infer_types](#infer_types) | `true` |
| `int` | [max_record_size](#max_record_size) | `16777216` |
| `NestedLayout` | [nested_mode](#nested_mode) | `0` |
| `PackedStringArray` | [property_filter](#property_filter) |  |
| `bool` | [sort_keys](#sort_keys) | `false` |
| `SqliteWriteMode` | [sqlite_mode](#sqlite_mode) | `0` |

## Enumerations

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

### enum FilterRule

| Constant | Value | Description |
|---|---|---|
| `FILTER_INCLUDE_ONLY` | 0 | `property_filter` lists the only properties that are written. |
| `FILTER_EXCLUDE` | 1 | `property_filter` lists the properties that are left out; all others are written. |

### enum NestedLayout

| Constant | Value | Description |
|---|---|---|
| `NESTED_DEFAULT` | 0 | The default of the format: an object for JSON, YAML, TOML and XML, one column per field for CSV and INI. |
| `NESTED_OBJECT` | 1 | A nested resource is an object (or a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html)) in every format. |
| `NESTED_FLATTEN` | 2 | One column per field of the nested resource, named `data.name`, `data.price` and so on. |
| `NESTED_PATH` | 3 | A nested resource is written as its resource path. |

## Property Descriptions

### binary_layout
`TableLayout` **binary_layout** = `0`
- `void set_binary_layout(value: TableLayout)`
- `TableLayout get_binary_layout()`

Layout of a binary table (`DataTable.FORMAT_BINARY`, `.gdtable`) that `DataTable.save()` or `to_bytes()` writes: `TABLE_LAYOUT_ROWS`, `TABLE_LAYOUT_COLUMNS` or `TABLE_LAYOUT_RAW`. Readers take ROWS and COLUMNS from the file header; RAW needs this option set when reading. See [Binary table format](Binary-Table-Format#layouts).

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

### filter_mode
`FilterRule` **filter_mode** = `0`
- `void set_filter_mode(value: FilterRule)`
- `FilterRule get_filter_mode()`

What `property_filter` does: `FILTER_INCLUDE_ONLY` writes only the listed properties, `FILTER_EXCLUDE` writes all properties except the listed ones.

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

### infer_types
`bool` **infer_types** = `true`
- `void set_infer_types(value: bool)`
- `bool is_infer_types()`

If `true`, `DataTable.create_from_text()` gives the text cells of CSV, INI and XML columns without a schema the type of their literals: `int`, `float`, `bool`, else [String](https://docs.godotengine.org/en/stable/classes/class_string.html). Only a text that writes back unchanged counts as a number or `bool`; `01234`, `+5` and `TRUE` stay [String](https://docs.godotengine.org/en/stable/classes/class_string.html)s. If `false`, such columns are [String](https://docs.godotengine.org/en/stable/classes/class_string.html) columns.

### max_record_size
`int` **max_record_size** = `16777216`
- `void set_max_record_size(value: int)`
- `int get_max_record_size()`

The largest record, in bytes, that a [RecordReader](Class-RecordReader) reads (and the codecs of `DataTable.load()` for the text formats): the length of a CSV row, an INI section, a JSON, YAML or TOML record or an XML record element. A larger record stops the reader with `ERR_OUT_OF_MEMORY`, so a file without line breaks or with a missing closing bracket cannot fill the memory. Raise it for tables with very large cells.

### nested_mode
`NestedLayout` **nested_mode** = `0`
- `void set_nested_mode(value: NestedLayout)`
- `NestedLayout get_nested_mode()`

How a nested resource is written: `NESTED_DEFAULT` (an object for JSON, YAML, TOML and XML, one column per field for CSV and INI), `NESTED_OBJECT` (an object everywhere), `NESTED_FLATTEN` (one column per field, `data.name`) or `NESTED_PATH` (the resource path).

### property_filter
`PackedStringArray` **property_filter**
- `void set_property_filter(value: PackedStringArray)`
- `PackedStringArray get_property_filter()`

The properties to write, as entries of the form `p:name` (one property, or a nested field such as `p:data.price`), `c:Class` (every property the class declares itself) or `t:Type` (every property of a Variant type such as `t:Color`). No prefix means `p:`. Entries can be mixed; an unknown entry prints one warning. Empty writes all properties. See `filter_mode`.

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
