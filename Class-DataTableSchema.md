# DataTableSchema

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

Describes the fields of a data file and validates data against them, for any format.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Enumerations](#enumerations)<br>
&emsp;4.1\. [enum ExtraColumnPolicy](#enum-extracolumnpolicy)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [columns](#columns)<br>
&emsp;5.2\. [extra_column_template](#extra_column_template)<br>
&emsp;5.3\. [extra_columns](#extra_columns)<br>
&emsp;5.4\. [file_patterns](#file_patterns)<br>
&emsp;5.5\. [key_column](#key_column)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [add_column](#add_column)<br>
&emsp;6.2\. [convert_value](#convert_value)<br>
&emsp;6.3\. [create_from_class](#create_from_class)<br>
&emsp;6.4\. [create_from_data](#create_from_data)<br>
&emsp;6.5\. [create_from_resource](#create_from_resource)<br>
&emsp;6.6\. [find_column](#find_column)<br>
&emsp;6.7\. [get_column](#get_column)<br>
&emsp;6.8\. [remove_column](#remove_column)<br>
&emsp;6.9\. [validate](#validate)
<!-- /toc -->

## Description

A `DataTableSchema` is an ordered list of [DataTableColumn](https://docs.godotengine.org/en/stable/classes/class_datatablecolumn.html)s that describes the keys, columns or attributes of a data file, independent of its format: [CSV](https://docs.godotengine.org/en/stable/classes/class_csv.html), [INI](https://docs.godotengine.org/en/stable/classes/class_ini.html), [JSON](https://docs.godotengine.org/en/stable/classes/class_json.html), [TOML](https://docs.godotengine.org/en/stable/classes/class_toml.html), [YAML](https://docs.godotengine.org/en/stable/classes/class_yaml.html) and [XML](https://docs.godotengine.org/en/stable/classes/class_xml.html). `validate()` checks parsed data and returns a [DataTableValidation](https://docs.godotengine.org/en/stable/classes/class_datatablevalidation.html) with every issue and its position. Save a schema as a `.tres` file and edit it in the inspector, or create one in code with `create_from_data()`.

`validate()` understands three shapes of data: a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) (fields by key, such as a JSON object or the sections of an [INI](https://docs.godotengine.org/en/stable/classes/class_ini.html) file), an [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) of [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) records (such as a JSON array; the index is the issue row) and an [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) of rows ([PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html), fields by position). `TextDataFile.validate()` validates the data of a format resource and adds lines; [CSV](https://docs.godotengine.org/en/stable/classes/class_csv.html) matches its columns to the fields by header name.

Nested data is validated through `DataTableColumn.schema` ([Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) values) and `DataTableColumn.element_schema` or `DataTableColumn.element_type` ([Array](https://docs.godotengine.org/en/stable/classes/class_array.html) values), at any depth.

**GDScript**
```gdscript
var schema = DataTableSchema.create_from_data({
	"id": TYPE_INT,
	"name": TYPE_STRING,
	"stats": { "attack": TYPE_INT },
	"tags": [TYPE_STRING],
})
schema.get_column("id").unique = true

var result = schema.validate(JSON.parse_string(FileAccess.get_file_as_string("res://data/items.json")))
for i in result.get_issue_count():
	print("%s: %s" % [result.get_issue_path(i), result.get_issue_message(i)])
```

**C#**
```csharp
var schema = DataTableSchema.CreateFromData(new Godot.Collections.Dictionary
{
	{ "id", (int)Variant.Type.Int },
	{ "name", (int)Variant.Type.String },
	{ "stats", new Godot.Collections.Dictionary { { "attack", (int)Variant.Type.Int } } },
	{ "tags", new Godot.Collections.Array { (int)Variant.Type.String } },
});
schema.GetColumn("id").Unique = true;

DataTableValidation result = schema.Validate(Json.ParseString(FileAccess.GetFileAsString("res://data/items.json")));
for (int i = 0; i < result.GetIssueCount(); i++)
{
	GD.Print($"{result.GetIssuePath(i)}: {result.GetIssueMessage(i)}");
}
```

Validation is explicit: nothing is validated on load or when data changes.

**Note:** Validation only reads the schema, so it can run on any thread while the schema is not changed.

## Properties

| Type | Name | Default |
|---|---|---|
| `DataTableColumn[]` | [columns](#columns) | `[]` |
| `DataTableColumn` | [extra_column_template](#extra_column_template) |  |
| `ExtraColumnPolicy` | [extra_columns](#extra_columns) | `0` |
| `PackedStringArray` | [file_patterns](#file_patterns) | `PackedStringArray()` |
| `StringName` | [key_column](#key_column) | `&""` |

## Methods

| Return | Signature |
|---|---|
| `void` | [add_column](#add_column)(column: `DataTableColumn`) |
| `Variant` | [convert_value](#convert_value)(column_name: `StringName`, text: `String`) const |
| `DataTableSchema` | [create_from_class](#create_from_class)(type: `Variant`) static |
| `DataTableSchema` | [create_from_data](#create_from_data)(dictionary: `Dictionary`) static |
| `DataTableSchema` | [create_from_resource](#create_from_resource)(resource: `Resource`, options: `SerializerOptions` = `null`) static |
| `int` | [find_column](#find_column)(name: `StringName`) const |
| `DataTableColumn` | [get_column](#get_column)(name: `StringName`) const |
| `void` | [remove_column](#remove_column)(index: `int`) |
| `DataTableValidation` | [validate](#validate)(data: `Variant`, options: `DataTableValidationOptions` = `null`) const |

## Enumerations

### enum ExtraColumnPolicy

| Constant | Value | Description |
|---|---|---|
| `EXTRA_COLUMN_POLICY_REJECT` | 0 | Keys and columns that are not in `columns` are reported as `DataTableValidation.ISSUE_KIND_UNKNOWN_COLUMN`. Catches typos. |
| `EXTRA_COLUMN_POLICY_ALLOW` | 1 | Keys and columns that are not in `columns` are accepted without checks. |
| `EXTRA_COLUMN_POLICY_MATCH_TEMPLATE` | 2 | Keys and columns that are not in `columns` are validated against `extra_column_template`. |
| `EXTRA_COLUMN_POLICY_MAX` | 3 | Represents the size of the `ExtraColumnPolicy` enum. |

## Property Descriptions

### columns
`DataTableColumn[]` **columns** = `[]`
- `void set_columns(value: DataTableColumn[])`
- `DataTableColumn[] get_columns()`

The columns, in file order (the column order of a CSV file without header). A [DataTable](https://docs.godotengine.org/en/stable/classes/class_datatable.html) that uses this schema has these columns (see `DataTable.columns`).

### extra_column_template
`DataTableColumn` **extra_column_template**
- `void set_extra_column_template(value: DataTableColumn)`
- `DataTableColumn get_extra_column_template()`

With `EXTRA_COLUMN_POLICY_MATCH_TEMPLATE`, every key that is not in `columns` is validated against this field. For example, a template of type [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) with a nested `DataTableColumn.schema` validates every section of an [INI](https://docs.godotengine.org/en/stable/classes/class_ini.html) file.

### extra_columns
`ExtraColumnPolicy` **extra_columns** = `0`
- `void set_extra_columns(value: ExtraColumnPolicy)`
- `ExtraColumnPolicy get_extra_columns()`

What happens with keys and columns that are not in `columns`.

### file_patterns
`PackedStringArray` **file_patterns** = `PackedStringArray()`
- `void set_file_patterns(value: PackedStringArray)`
- `PackedStringArray get_file_patterns()`

Glob patterns of the files this schema describes (such as `"res://data/items_*.csv"`). Used by the editor to find the schema of an open file when this schema is listed in `ProjectSettings.filesystem/data_tables/schema_files`; not used at runtime, where the schema is passed to `validate()` directly.

### key_column
`StringName` **key_column** = `&""`
- `void set_key_column(value: StringName)`
- `StringName get_key_column()`

The name of the column that identifies a row, such as `id`. `DataTable.find_row()` looks rows up by it. Empty: no key. Set `DataTableColumn.unique` on the column to have `validate()` report repeated keys.

## Method Descriptions

### add_column
`void` **add_column**(column: `DataTableColumn`)

Adds `column` at the end of `columns`.

### convert_value
`Variant` **convert_value**(column_name: `StringName`, text: `String`) const

Converts `text` (a CSV cell, an XML attribute) to the type of the field `column_name`. Empty text gives `DataTableColumn.default_value`. Returns `null` if the text does not convert, and prints an error if the field does not exist.

### create_from_class
`DataTableSchema` **create_from_class**(type: `Variant`) static

Creates a schema with one [DataTableColumn](https://docs.godotengine.org/en/stable/classes/class_datatablecolumn.html) per stored property of a class, without an instance. `type` is a class name (an engine class or a global script class, such as `&"Item"`), a [Script](https://docs.godotengine.org/en/stable/classes/class_script.html), or a typed [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) whose elements are of the class (also an empty one). The columns follow the declaration order, base classes first: the properties a script exports (`@export`, `@export_storage`, `[Export]` in C#) and the stored properties of an engine class. The properties of [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) (`resource_*`), `script` and `metadata/*` are left out. An enum property stays an `int` column with the enum hint, a range keeps its range hint, a typed array gets its `DataTableColumn.element_type`, and a resource property becomes a [String](https://docs.godotengine.org/en/stable/classes/class_string.html) column with `PROPERTY_HINT_FILE_PATH` for its path. Properties of other types (such as [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html)) are left out.

**GDScript**
```gdscript
var schema = DataTableSchema.create_from_class(Item) # Or &"Item", or a typed array of Item.
var table = DataTable.new()
table.schema = schema
```

**C#**
```csharp
var schema = DataTableSchema.CreateFromClass("Item");
var table = new DataTable { Schema = schema };
```

### create_from_data
`DataTableSchema` **create_from_data**(dictionary: `Dictionary`) static

Creates a schema from a short form: each key is a field name, each value a `Variant.Type`, a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) (a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) field with that nested schema) or an [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) with one element (an [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) field with that element type or element schema). The fields are `DataTableColumn.required`.

### create_from_resource
`DataTableSchema` **create_from_resource**(resource: `Resource`, options: `SerializerOptions` = `null`) static

Creates a schema from the stored properties of `resource`, the properties that [ResourceTextSerializer](https://docs.godotengine.org/en/stable/classes/class_resourcetextserializer.html) writes. Pass an instance of a class or script to describe its layout (for example `MyItem.new()`). Each property becomes an optional [DataTableColumn](https://docs.godotengine.org/en/stable/classes/class_datatablecolumn.html) with its type; enum and range hints are kept. A built-in resource property becomes a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) field with a nested schema, a resource saved in a file is a [String](https://docs.godotengine.org/en/stable/classes/class_string.html) field (its path), and a resource property that is not set stays untyped because it can be either. An array gets the `DataTableColumn.element_type` of its typed elements; an array of built-in resources, or an empty array of a script class, gets an `DataTableColumn.element_schema`. The properties of [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) itself (`Resource.resource_name`, `Resource.resource_local_to_scene`) are left out. With `SerializerOptions.enums_as_names` (the default), enum properties are [String](https://docs.godotengine.org/en/stable/classes/class_string.html) fields with the names. Extra fields are allowed, so the type marker of the text formats passes. Cycles are cut at a depth of 6 levels.

In the editor, the inspector of a `DataTableSchema` has the button **Generate from Resource...** that does this for a chosen class. The schema field of the data docks has **New from Resource Class...** for a new schema file.

### find_column
`int` **find_column**(name: `StringName`) const

Returns the index of the field `name` in `columns`, or `-1`.

### get_column
`DataTableColumn` **get_column**(name: `StringName`) const

Returns the field `name`, or `null`.

### remove_column
`void` **remove_column**(index: `int`)

Removes the field at `index` from `columns`.

### validate
`DataTableValidation` **validate**(data: `Variant`, options: `DataTableValidationOptions` = `null`) const

Validates `data` (a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html), an [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) of [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) records or an [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) of rows) and returns every issue with its field, path, row and column. Other data gives one `DataTableValidation.ISSUE_KIND_TYPE_MISMATCH`. `options` limits the number of issues; `null` keeps at most 1000.

Each value is checked in this order: missing (`DataTableColumn.required`), empty (`DataTableColumn.allow_empty`), type (`DataTableColumn.type`), range or enum (`DataTableColumn.hint`), `DataTableColumn.pattern`, nested schemas; then `DataTableColumn.unique` across rows. Keys that are not fields are handled by `extra_columns`.

**Note:** `validate()` has no text, so issues get no lines. Use `TextDataFile.validate()`, or `DataTableValidation.resolve_lines()` with the text (for [JSON](https://docs.godotengine.org/en/stable/classes/class_json.html)).
