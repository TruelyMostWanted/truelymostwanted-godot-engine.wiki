# DataTableColumn

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

One column of a [DataTable](https://docs.godotengine.org/en/stable/classes/class_datatable.html) or [DataTableSchema](https://docs.godotengine.org/en/stable/classes/class_datatableschema.html): a key, column or attribute of a data file.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [allow_empty](#allow_empty)<br>
&emsp;4.2\. [default_value](#default_value)<br>
&emsp;4.3\. [description](#description-1)<br>
&emsp;4.4\. [element_schema](#element_schema)<br>
&emsp;4.5\. [element_type](#element_type)<br>
&emsp;4.6\. [hint](#hint)<br>
&emsp;4.7\. [hint_string](#hint_string)<br>
&emsp;4.8\. [name](#name)<br>
&emsp;4.9\. [pattern](#pattern)<br>
&emsp;4.10\. [required](#required)<br>
&emsp;4.11\. [schema](#schema)<br>
&emsp;4.12\. [type](#type)<br>
&emsp;4.13\. [unique](#unique)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [set_enum_values](#set_enum_values)<br>
&emsp;5.2\. [set_range](#set_range)
<!-- /toc -->

## Description

A `DataTableColumn` describes one value of a data file the way Godot describes typed values everywhere: a `type`, a `hint` and a `hint_string`, like an exported property. On top of that it holds the rules of a data file: `required`, `unique`, `allow_empty`, a `default_value`, a regular expression `pattern` and nested schemas for [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) and [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) values.

The `hint_string` is parsed and the `pattern` compiled once when they are set, so validating many values costs no string splitting.

**GDScript**
```gdscript
var hp = DataTableColumn.new()
hp.name = &"hp"
hp.type = TYPE_INT
hp.required = true
hp.set_range(0, 100)

var rarity = DataTableColumn.new()
rarity.name = &"rarity"
rarity.set_enum_values(["common", "rare", "epic"])
```

**C#**
```csharp
var hp = new DataTableColumn();
hp.Name = "hp";
hp.Type = Variant.Type.Int;
hp.Required = true;
hp.SetRange(0, 100);

var rarity = new DataTableColumn();
rarity.Name = "rarity";
rarity.SetEnumValues(["common", "rare", "epic"]);
```

**Note:** The property `name` is set with `set_column_name()`; `set_name()` is the setter of `Resource.resource_name`.

## Properties

| Type | Name | Default |
|---|---|---|
| `bool` | [allow_empty](#allow_empty) | `true` |
| `Variant` | [default_value](#default_value) | `null` |
| `String` | [description](#description) | `""` |
| `DataTableSchema` | [element_schema](#element_schema) |  |
| `Variant.Type` | [element_type](#element_type) | `0` |
| `PropertyHint` | [hint](#hint) | `0` |
| `String` | [hint_string](#hint_string) | `""` |
| `StringName` | [name](#name) | `&""` |
| `String` | [pattern](#pattern) | `""` |
| `bool` | [required](#required) | `false` |
| `DataTableSchema` | [schema](#schema) |  |
| `Variant.Type` | [type](#type) | `4` |
| `bool` | [unique](#unique) | `false` |

## Methods

| Return | Signature |
|---|---|
| `void` | [set_enum_values](#set_enum_values)(values: `PackedStringArray`) |
| `void` | [set_range](#set_range)(min: `float`, max: `float`, step: `float` = `1.0`) |

## Property Descriptions

### allow_empty
`bool` **allow_empty** = `true`
- `void set_allow_empty(value: bool)`
- `bool is_allow_empty()`

If `true`, an empty value (`null` or an empty string, such as an empty CSV cell) is accepted and not checked further. If `false`, it is reported as `DataTableValidation.ISSUE_KIND_EMPTY_REQUIRED`.

### default_value
`Variant` **default_value** = `null`
- `void set_default_value(value: Variant)`
- `Variant get_default_value()`

The value of an empty or unconvertible cell in the typed access of [CSV](https://docs.godotengine.org/en/stable/classes/class_csv.html) (`CSV.get_typed_row()`, `CSV.get_typed_column()`) and in `DataTableSchema.convert_value()`, and the value written by `CSV.append_typed_row()` for a missing key.

### description
`String` **description** = `""`
- `void set_description(value: String)`
- `String get_description()`

A description of the field for people editing the data, for example as a tooltip in an editor.

### element_schema
`DataTableSchema` **element_schema**
- `void set_element_schema(value: DataTableSchema)`
- `DataTableSchema get_element_schema()`

For an [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) field: the schema every element ([Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html)) is validated against. `DataTableColumn.unique` fields of this schema are unique within the array.

### element_type
`Variant.Type` **element_type** = `0`
- `void set_element_type(value: Variant.Type)`
- `Variant.Type get_element_type()`

For an [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) field without `element_schema`: the type every element must have (`TYPE_NIL` = any).

### hint
`PropertyHint` **hint** = `0`
- `void set_hint(value: PropertyHint)`
- `PropertyHint get_hint()`

How `hint_string` is read, as for an exported property. Validation uses `PROPERTY_HINT_RANGE` (`"min,max[,step][,or_greater][,or_less]"`) and `PROPERTY_HINT_ENUM` (`"A,B:5,C"`); editors can use any hint to build an editor for the value.

### hint_string
`String` **hint_string** = `""`
- `void set_hint_string(value: String)`
- `String get_hint_string()`

The details of `hint`, as for an exported property. See `set_range()` and `set_enum_values()`.

### name
`StringName` **name** = `&""`
- `void set_column_name(value: StringName)`
- `StringName get_column_name()`

The key, column name or attribute name of the field.

### pattern
`String` **pattern** = `""`
- `void set_pattern(value: String)`
- `String get_pattern()`

A regular expression (see [RegEx](https://docs.godotengine.org/en/stable/classes/class_regex.html)) the whole value must match, as text, for example `"[A-Z]{2}[0-9]+"`. Values that do not match are reported as `DataTableValidation.ISSUE_KIND_PATTERN_MISMATCH`. Empty means no check.

### required
`bool` **required** = `false`
- `void set_required(value: bool)`
- `bool is_required()`

If `true`, a missing key or CSV column is reported as `DataTableValidation.ISSUE_KIND_MISSING_COLUMN`.

### schema
`DataTableSchema` **schema**
- `void set_schema(value: DataTableSchema)`
- `DataTableSchema get_schema()`

For a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) field: the schema its keys are validated against.

### type
`Variant.Type` **type** = `4`
- `void set_value_type(value: Variant.Type)`
- `Variant.Type get_value_type()`

The type of the value (`TYPE_NIL` = any). Text values (CSV cells, XML attributes, plain INI values) are accepted if they convert: `int` and `float` as numbers, `bool` as `true`, `false`, `1` or `0`, other types in the syntax of `str_to_var()` (`Vector2(1, 2)`). An `int` field also accepts a `float` without fraction, as JSON numbers are floats. Only data types can be set: not [Object](https://docs.godotengine.org/en/stable/classes/class_object.html), [RID](https://docs.godotengine.org/en/stable/classes/class_rid.html), [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html) or [Signal](https://docs.godotengine.org/en/stable/classes/class_signal.html).

### unique
`bool` **unique** = `false`
- `void set_unique(value: bool)`
- `bool is_unique()`

If `true`, the value must differ in every row of a table or every entry of a list of records. Repeated values are reported as `DataTableValidation.ISSUE_KIND_DUPLICATE_KEY`.

## Method Descriptions

### set_enum_values
`void` **set_enum_values**(values: `PackedStringArray`)

Sets `hint` to `PROPERTY_HINT_ENUM` and `hint_string` to `values` joined with commas. A [String](https://docs.godotengine.org/en/stable/classes/class_string.html) field then accepts only these names; an `int` field accepts their values (0, 1, 2, ..., or the values given as `"Name:5"`).

### set_range
`void` **set_range**(min: `float`, max: `float`, step: `float` = `1.0`)

Sets `hint` to `PROPERTY_HINT_RANGE` and `hint_string` to `"min,max,step"`. Numbers outside `min` and `max` are reported as `DataTableValidation.ISSUE_KIND_OUT_OF_RANGE`. Add `or_greater` or `or_less` to `hint_string` to open a side of the range.
