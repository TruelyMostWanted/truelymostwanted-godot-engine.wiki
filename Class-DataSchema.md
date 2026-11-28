# DataSchema

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Describes the fields of a data file and validates data against them, for any format.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Enumerations](#enumerations)<br>
&emsp;4.1\. [enum ExtraFields](#enum-extrafields)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [extra_field_template](#extra_field_template)<br>
&emsp;5.2\. [extra_fields](#extra_fields)<br>
&emsp;5.3\. [fields](#fields)<br>
&emsp;5.4\. [file_patterns](#file_patterns)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [add_field](#add_field)<br>
&emsp;6.2\. [convert_value](#convert_value)<br>
&emsp;6.3\. [create_from_dictionary](#create_from_dictionary)<br>
&emsp;6.4\. [create_from_resource](#create_from_resource)<br>
&emsp;6.5\. [find_field](#find_field)<br>
&emsp;6.6\. [get_field](#get_field)<br>
&emsp;6.7\. [remove_field](#remove_field)<br>
&emsp;6.8\. [validate](#validate)
<!-- /toc -->

## Description

A `DataSchema` is an ordered list of [DataField](Class-DataField)s that describes the keys, columns or attributes of a data file, independent of its format: [CSV](Class-CSV), [INI](Class-INI), [JSON](Class-JSON), [TOML](Class-TOML), [YAML](Class-YAML) and [XML](Class-XML). `validate()` checks parsed data and returns a [DataValidation](Class-DataValidation) with every issue and its position. Save a schema as a `.tres` file and edit it in the inspector, or create one in code with `create_from_dictionary()`.

`validate()` understands three shapes of data: a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) (fields by key, such as a JSON object or the sections of an [INI](Class-INI) file), an [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) of [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) records (such as a JSON array; the index is the issue row) and an [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) of rows ([PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html), fields by position). [`TextDataFormat.validate()`](Class-TextDataFormat#validate) validates the data of a format resource and adds lines; [CSV](Class-CSV) matches its columns to the fields by header name.

Nested data is validated through [`DataField.schema`](Class-DataField#schema) ([Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) values) and [`DataField.element_schema`](Class-DataField#element_schema) or [`DataField.element_type`](Class-DataField#element_type) ([Array](https://docs.godotengine.org/en/stable/classes/class_array.html) values), at any depth.

**GDScript**
```gdscript
var schema = DataSchema.create_from_dictionary({
	"id": TYPE_INT,
	"name": TYPE_STRING,
	"stats": { "attack": TYPE_INT },
	"tags": [TYPE_STRING],
})
schema.get_field("id").unique = true

var result = schema.validate(JSON.parse_string(FileAccess.get_file_as_string("res://data/items.json")))
for i in result.get_issue_count():
	print("%s: %s" % [result.get_issue_path(i), result.get_issue_message(i)])
```

**C#**
```csharp
var schema = DataSchema.CreateFromDictionary(new Godot.Collections.Dictionary
{
	{ "id", (int)Variant.Type.Int },
	{ "name", (int)Variant.Type.String },
	{ "stats", new Godot.Collections.Dictionary { { "attack", (int)Variant.Type.Int } } },
	{ "tags", new Godot.Collections.Array { (int)Variant.Type.String } },
});
schema.GetField("id").Unique = true;

DataValidation result = schema.Validate(Json.ParseString(FileAccess.GetFileAsString("res://data/items.json")));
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
| `DataField` | [extra_field_template](#extra_field_template) |  |
| `ExtraFields` | [extra_fields](#extra_fields) | `0` |
| `DataField[]` | [fields](#fields) | `[]` |
| `PackedStringArray` | [file_patterns](#file_patterns) | `PackedStringArray()` |

## Methods

| Return | Signature |
|---|---|
| `void` | [add_field](#add_field)(field: `DataField`) |
| `Variant` | [convert_value](#convert_value)(field_name: `StringName`, text: `String`) const |
| `DataSchema` | [create_from_dictionary](#create_from_dictionary)(dictionary: `Dictionary`) static |
| `DataSchema` | [create_from_resource](#create_from_resource)(resource: `Resource`, options: `SerializerOptions` = `null`) static |
| `int` | [find_field](#find_field)(name: `StringName`) const |
| `DataField` | [get_field](#get_field)(name: `StringName`) const |
| `void` | [remove_field](#remove_field)(index: `int`) |
| `DataValidation` | [validate](#validate)(data: `Variant`, options: `DataValidationOptions` = `null`) const |

## Enumerations

### enum ExtraFields

| Constant | Value | Description |
|---|---|---|
| `EXTRA_FIELDS_REJECT` | 0 | Keys and columns that are not in `fields` are reported as `DataValidation.ISSUE_KIND_UNKNOWN_FIELD`. Catches typos. |
| `EXTRA_FIELDS_ALLOW` | 1 | Keys and columns that are not in `fields` are accepted without checks. |
| `EXTRA_FIELDS_MATCH_TEMPLATE` | 2 | Keys and columns that are not in `fields` are validated against `extra_field_template`. |
| `EXTRA_FIELDS_MAX` | 3 | Represents the size of the `ExtraFields` enum. |

## Property Descriptions

### extra_field_template
`DataField` **extra_field_template**
- `void set_extra_field_template(value: DataField)`
- `DataField get_extra_field_template()`

With `EXTRA_FIELDS_MATCH_TEMPLATE`, every key that is not in `fields` is validated against this field. For example, a template of type [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) with a nested [`DataField.schema`](Class-DataField#schema) validates every section of an [INI](Class-INI) file.

### extra_fields
`ExtraFields` **extra_fields** = `0`
- `void set_extra_fields(value: ExtraFields)`
- `ExtraFields get_extra_fields()`

What happens with keys and columns that are not in `fields`.

### fields
`DataField[]` **fields** = `[]`
- `void set_fields(value: DataField[])`
- `DataField[] get_fields()`

The fields, in file order (the column order of a CSV file without header).

### file_patterns
`PackedStringArray` **file_patterns** = `PackedStringArray()`
- `void set_file_patterns(value: PackedStringArray)`
- `PackedStringArray get_file_patterns()`

Glob patterns of the files this schema describes (such as `"res://data/items_*.csv"`). Used by the editor to find the schema of an open file when this schema is listed in `ProjectSettings.filesystem/data/schema_files`; not used at runtime, where the schema is passed to `validate()` directly.

## Method Descriptions

### add_field
`void` **add_field**(field: `DataField`)

Adds `field` at the end of `fields`.

### convert_value
`Variant` **convert_value**(field_name: `StringName`, text: `String`) const

Converts `text` (a CSV cell, an XML attribute) to the type of the field `field_name`. Empty text gives [`DataField.default_value`](Class-DataField#default_value). Returns `null` if the text does not convert, and prints an error if the field does not exist.

### create_from_dictionary
`DataSchema` **create_from_dictionary**(dictionary: `Dictionary`) static

Creates a schema from a short form: each key is a field name, each value a `Variant.Type`, a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) (a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) field with that nested schema) or an [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) with one element (an [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) field with that element type or element schema). The fields are [`DataField.required`](Class-DataField#required).

### create_from_resource
`DataSchema` **create_from_resource**(resource: `Resource`, options: `SerializerOptions` = `null`) static

Creates a schema from the stored properties of `resource`, the properties that [ResourceTextSerializer](Class-ResourceTextSerializer) writes. Pass an instance of a class or script to describe its layout (for example `MyItem.new()`). Each property becomes an optional [DataField](Class-DataField) with its type; enum and range hints are kept. A built-in resource property becomes a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) field with a nested schema, a resource saved in a file is a [String](https://docs.godotengine.org/en/stable/classes/class_string.html) field (its path), and a resource property that is not set stays untyped because it can be either. An array gets the [`DataField.element_type`](Class-DataField#element_type) of its typed elements; an array of built-in resources, or an empty array of a script class, gets an [`DataField.element_schema`](Class-DataField#element_schema). The properties of [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) itself (`Resource.resource_name`, `Resource.resource_local_to_scene`) are left out. With [`SerializerOptions.enums_as_names`](Class-SerializerOptions#enums_as_names) (the default), enum properties are [String](https://docs.godotengine.org/en/stable/classes/class_string.html) fields with the names. Extra fields are allowed, so the type marker of the text formats passes. Cycles are cut at a depth of 6 levels.

In the editor, the inspector of a `DataSchema` has the button **Generate from Resource...** that does this for a chosen class.

### find_field
`int` **find_field**(name: `StringName`) const

Returns the index of the field `name` in `fields`, or `-1`.

### get_field
`DataField` **get_field**(name: `StringName`) const

Returns the field `name`, or `null`.

### remove_field
`void` **remove_field**(index: `int`)

Removes the field at `index` from `fields`.

### validate
`DataValidation` **validate**(data: `Variant`, options: `DataValidationOptions` = `null`) const

Validates `data` (a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html), an [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) of [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) records or an [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) of rows) and returns every issue with its field, path, row and column. Other data gives one `DataValidation.ISSUE_KIND_TYPE_MISMATCH`. `options` limits the number of issues; `null` keeps at most 1000.

Each value is checked in this order: missing ([`DataField.required`](Class-DataField#required)), empty ([`DataField.allow_empty`](Class-DataField#allow_empty)), type ([`DataField.type`](Class-DataField#type)), range or enum ([`DataField.hint`](Class-DataField#hint)), [`DataField.pattern`](Class-DataField#pattern), nested schemas; then [`DataField.unique`](Class-DataField#unique) across rows. Keys that are not fields are handled by `extra_fields`.

**Note:** `validate()` has no text, so issues get no lines. Use [`TextDataFormat.validate()`](Class-TextDataFormat#validate), or [`DataValidation.resolve_lines()`](Class-DataValidation#resolve_lines) with the text (for [JSON](Class-JSON)).
