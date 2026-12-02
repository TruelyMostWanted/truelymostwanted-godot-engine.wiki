# CSV

**Inherits:** [TextDataFormat](Class-TextDataFormat) < [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Reads and writes CSV text as arrays, and list resources as CSV.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [data](#data)<br>
&emsp;5.2\. [delimiter](#delimiter)<br>
&emsp;5.3\. [header](#header)<br>
&emsp;5.4\. [headers](#headers)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [append_row](#append_row)<br>
&emsp;6.2\. [append_typed_row](#append_typed_row)<br>
&emsp;6.3\. [deserialize](#deserialize)<br>
&emsp;6.4\. [find_column](#find_column)<br>
&emsp;6.5\. [find_rows](#find_rows)<br>
&emsp;6.6\. [get_cell](#get_cell)<br>
&emsp;6.7\. [get_cells](#get_cells)<br>
&emsp;6.8\. [get_column](#get_column)<br>
&emsp;6.9\. [get_column_count](#get_column_count)<br>
&emsp;6.10\. [get_row](#get_row)<br>
&emsp;6.11\. [get_row_as_dictionary](#get_row_as_dictionary)<br>
&emsp;6.12\. [get_row_count](#get_row_count)<br>
&emsp;6.13\. [get_typed_column](#get_typed_column)<br>
&emsp;6.14\. [get_typed_row](#get_typed_row)<br>
&emsp;6.15\. [insert_column](#insert_column)<br>
&emsp;6.16\. [insert_row](#insert_row)<br>
&emsp;6.17\. [parse_string](#parse_string)<br>
&emsp;6.18\. [remove_column](#remove_column)<br>
&emsp;6.19\. [remove_row](#remove_row)<br>
&emsp;6.20\. [serialize](#serialize)<br>
&emsp;6.21\. [set_cell](#set_cell)<br>
&emsp;6.22\. [set_cells](#set_cells)<br>
&emsp;6.23\. [set_row](#set_row)<br>
&emsp;6.24\. [stringify](#stringify)<br>
&emsp;6.25\. [validate_translation](#validate_translation)
<!-- /toc -->

## Description

`CSV` converts comma-separated values ([RFC 4180](https://www.rfc-editor.org/rfc/rfc4180)) to an [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) of rows and back, with row, cell and column methods. Files with the extension `.csv` or `.tsv` load as `CSV`; for `.tsv` without the format properties, the separator is a tab. Parsing, errors, [`TextDataFormat.load()`](Class-TextDataFormat#load) and [`TextDataFormat.save()`](Class-TextDataFormat#save) come from [TextDataFormat](Class-TextDataFormat); `parse_string()` and `stringify()` work on data without an instance, `serialize()` and `deserialize()` on resources.

Cells that contain the delimiter, a double quote, a line break or leading or trailing spaces are written in double quotes, and a double quote inside is doubled (`""`). The delimiter comes from [`CSV.delimiter`](#delimiter) (one character, for example `;` or a tab).

The [`TextDataFormat.data`](Class-TextDataFormat#data) of an instance is an [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) of rows, each row a [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html). With [`CSV.headers`](#headers) (the default), the first line names the columns: it is stored in `header` and is not part of the data, and `get_row_as_dictionary()` keys a row by column name. Without it, `header` is empty and every line is a data row. Columns are `int` indices; `find_column()` resolves a name. Cells are always [String](https://docs.godotengine.org/en/stable/classes/class_string.html)s, there is no type guessing (`007` stays `"007"`).

The static `parse_string()` returns an [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) of [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) keyed by column name when headers are on, and an [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) of [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) otherwise.

In the editor, a CSV file opens in the text editor and in the **CSV Table** bottom dock at the same time: cells are typed and checked by a [DataTableSchema](Class-DataTableSchema) (found by [`DataTableSchema.file_patterns`](Class-DataTableSchema#file_patterns)), translation tables are checked with `validate_translation()`, and both editors always show the same data.

**GDScript**
```gdscript
var csv = CSV.new()
if csv.parse("name,level\nAnn,3\n\"Bob, the 2nd\",7\n") == OK:
	for i in csv.get_row_count():
		print(csv.get_cell(i, csv.find_column("name")), " ", int(csv.get_cell(i, 1)))
else:
	print(csv.get_error_message()) # For example "Line 2: ..."; the line alone is csv.get_error_line().

print(CSV.stringify([{ "name": "Ann", "level": 3 }]))
# name,level
# Ann,3
```

**C#**
```csharp
var csv = new Csv();
if (csv.Parse("name,level\nAnn,3\n\"Bob, the 2nd\",7\n") == Error.Ok)
{
	for (int i = 0; i < csv.GetRowCount(); i++)
	{
		GD.Print(csv.GetCell(i, csv.FindColumn("name")), " ", csv.GetCell(i, 1).ToInt());
	}
}
else
{
	GD.Print(csv.GetErrorMessage()); // For example "Line 2: ..."; the line alone is csv.GetErrorLine().
}

var rows = new Godot.Collections.Array { new Godot.Collections.Dictionary { { "name", "Ann" }, { "level", 3 } } };
GD.Print(Csv.Stringify(rows));
```

**C++ (GDExtension)**
```cpp
Ref<CSV> csv;
csv.instantiate();
if (csv->parse("name,level\nAnn,3\n") == OK) {
	Array rows = csv->get_data();
	Dictionary first = rows[0];
	UtilityFunctions::print(first["level"]); // Prints 3
}
```

**Resource and files:** `CSV` is a [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) (see [TextDataFormat](Class-TextDataFormat)). `load("res://x.csv")` of a plain file returns an instance, while files with a `$type` marker load as the serialized resource. Plain files load with the project default options. The instance methods [`TextDataFormat.load()`](Class-TextDataFormat#load) and [`TextDataFormat.save()`](Class-TextDataFormat#save) work like `ConfigFile.load()` and `ConfigFile.save()`: they do not use the resource cache and do not set `Resource.resource_path`. In exported games `res://` is read-only, so save to `user://`.

**Changes:** changing the data ([`TextDataFormat.data`](Class-TextDataFormat#data) in the inspector, [`TextDataFormat.data`](Class-TextDataFormat#data), `set_cell()`, `append_row()` ...) drops the kept parsed text, so comments and formatting of the file are lost on the next save. A `null` format argument uses the project settings.

**Import:** In the editor, a `.csv` file whose header has locale columns is imported as a translation (importer "CSV Translation") and loads as [Translation](https://docs.godotengine.org/en/stable/classes/class_translation.html). Other CSV files use the "CSV Dataset" importer and load as `CSV`; so do files imported with **Keep File**.

**Note:** The static methods can be called from any thread. A `CSV` instance should be used by one thread at a time.

## Tutorials

- [Guide: CSV](CSV)
- [Guide: Text serialization](Text-Serialization)

## Properties

| Type | Name | Default |
|---|---|---|
| `Variant` | [data](#data) | `[]` |
| `String` | [delimiter](#delimiter) | `","` |
| `PackedStringArray` | [header](#header) | `PackedStringArray()` |
| `bool` | [headers](#headers) | `true` |

## Methods

| Return | Signature |
|---|---|
| `void` | [append_row](#append_row)(values: `PackedStringArray`) |
| `Error` | [append_typed_row](#append_typed_row)(values: `Dictionary`, schema: `DataTableSchema`) |
| `Resource` | [deserialize](#deserialize)(text: `String`, type_hint: `StringName` = `&""`, options: `SerializerOptions` = `null`, format: `CSV` = `null`) static |
| `int` | [find_column](#find_column)(name: `String`) const |
| `PackedInt32Array` | [find_rows](#find_rows)(column: `int`, value: `String`) const |
| `String` | [get_cell](#get_cell)(row: `int`, column: `int`) const |
| `Array` | [get_cells](#get_cells)(row: `int`, column: `int`, row_count: `int`, column_count: `int`) const |
| `PackedStringArray` | [get_column](#get_column)(column: `int`) const |
| `int` | [get_column_count](#get_column_count)() const |
| `PackedStringArray` | [get_row](#get_row)(row: `int`) const |
| `Dictionary` | [get_row_as_dictionary](#get_row_as_dictionary)(row: `int`) const |
| `int` | [get_row_count](#get_row_count)() const |
| `Variant` | [get_typed_column](#get_typed_column)(column: `int`, schema: `DataTableSchema`) const |
| `Dictionary` | [get_typed_row](#get_typed_row)(row: `int`, schema: `DataTableSchema`) const |
| `void` | [insert_column](#insert_column)(column: `int`, name: `String` = `""`, value: `String` = `""`) |
| `void` | [insert_row](#insert_row)(row: `int`, values: `PackedStringArray`) |
| `Array` | [parse_string](#parse_string)(text: `String`, options: `SerializerOptions` = `null`, format: `CSV` = `null`) static |
| `void` | [remove_column](#remove_column)(column: `int`) |
| `void` | [remove_row](#remove_row)(row: `int`) |
| `String` | [serialize](#serialize)(resource: `Resource`, options: `SerializerOptions` = `null`, format: `CSV` = `null`) static |
| `void` | [set_cell](#set_cell)(row: `int`, column: `int`, value: `String`) |
| `void` | [set_cells](#set_cells)(row: `int`, column: `int`, cells: `Array`) |
| `void` | [set_row](#set_row)(row: `int`, values: `PackedStringArray`) |
| `String` | [stringify](#stringify)(data: `Array`, options: `SerializerOptions` = `null`, format: `CSV` = `null`) static |
| `DataTableValidation` | [validate_translation](#validate_translation)(options: `DataTableValidationOptions` = `null`) const |

## Property Descriptions

### data
`Variant` **data** = `[]`
- `void set_data(value: Variant)`
- `Variant get_data()`

### delimiter
`String` **delimiter** = `","`
- `void set_delimiter(value: String)`
- `String get_delimiter()`

The delimiter between cells, one character, for example `;` for spreadsheets in many European languages or `\t` for tab-separated values. A `.tsv` path gets a tab if the delimiter is still `,`. Other values (empty, longer than one character, a quote or a line break) fall back to `,`.

### header
`PackedStringArray` **header** = `PackedStringArray()`
- `void set_header(value: PackedStringArray)`
- `PackedStringArray get_header()`

The names of the columns. Filled by [`TextDataFormat.parse()`](Class-TextDataFormat#parse) only if [`CSV.headers`](#headers) is on; empty otherwise. `find_column()` and `get_row_as_dictionary()` use it, and it is written as the first line, with unnamed columns added for rows that are wider, so the text parses again. Changing it drops the kept parsed text.

### headers
`bool` **headers** = `true`
- `void set_headers(value: bool)`
- `bool has_headers()`

If `true`, the first row holds the column names and reading maps the cells by these names. If `false`, there is no header row and the cells are read by position. Use the same value for writing and reading.

## Method Descriptions

### append_row
`void` **append_row**(values: `PackedStringArray`)

Adds `values` as a new row at the end. Drops the kept parsed text.

### append_typed_row
`Error` **append_typed_row**(values: `Dictionary`, schema: `DataTableSchema`)

Adds a row from typed `values`, keyed by the column names of `header` (by the field names of `schema` in order if there is no header). Numbers, booleans and strings are written plainly, other types with `var_to_str()`. A missing key writes the field's [`DataTableColumn.default_value`](Class-DataTableColumn#default_value). Returns `ERR_INVALID_DATA` and adds nothing if a value does not convert to the type of its field.

### deserialize
`Resource` **deserialize**(text: `String`, type_hint: `StringName` = `&""`, options: `SerializerOptions` = `null`, format: `CSV` = `null`) static

Creates a list [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) of the class `type_hint` from CSV `text`: every row becomes one element of its typed array of resources. CSV has no type marker, so `type_hint` is needed. Returns `null` and prints an error if the text can't be read. The same as `ResourceTextSerializer.deserialize(text, ResourceTextSerializer.FORMAT_CSV, type_hint, options)`.

`format`: A `CSV` whose properties set the text, for example [`CSV.delimiter`](#delimiter); `null` uses the project settings.

### find_column
`int` **find_column**(name: `String`) const

Returns the index of the column named `name` in `header`, or `-1` if there is no such column.

### find_rows
`PackedInt32Array` **find_rows**(column: `int`, value: `String`) const

Returns the indices of all rows whose cell in `column` equals `value`.

### get_cell
`String` **get_cell**(row: `int`, column: `int`) const

Returns the cell at `row` and `column`, or an empty [String](https://docs.godotengine.org/en/stable/classes/class_string.html) if the row is shorter than `column`. Prints an error if `row` is out of range.

### get_cells
`Array` **get_cells**(row: `int`, column: `int`, row_count: `int`, column_count: `int`) const

Returns a block of `row_count` rows and `column_count` columns starting at `row` and `column`, as an [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) of [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html). Rows past the last row are left out; cells missing in a row are empty strings. With `stringify()` and a tab delimiter, the block becomes text that spreadsheets paste.

### get_column
`PackedStringArray` **get_column**(column: `int`) const

Returns the cells of `column` in all rows. Rows that are shorter give an empty [String](https://docs.godotengine.org/en/stable/classes/class_string.html).

### get_column_count
`int` **get_column_count**() const

Returns the number of columns: the larger of the size of `header` and the length of the longest row.

### get_row
`PackedStringArray` **get_row**(row: `int`) const

Returns the cells of the row at index `row`. Prints an error and returns an empty array if `row` is out of range.

### get_row_as_dictionary
`Dictionary` **get_row_as_dictionary**(row: `int`) const

Returns the row at index `row` as a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) keyed by the column names of `header`. Prints an error if `header` is empty or `row` is out of range.

### get_row_count
`int` **get_row_count**() const

Returns the number of data rows, not counting the header.

### get_typed_column
`Variant` **get_typed_column**(column: `int`, schema: `DataTableSchema`) const

Returns the cells of `column` converted to the type of its field in `schema`: a [PackedInt64Array](https://docs.godotengine.org/en/stable/classes/class_packedint64array.html) for `int`, [PackedFloat64Array](https://docs.godotengine.org/en/stable/classes/class_packedfloat64array.html) for `float`, [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) for strings, [PackedVector2Array](https://docs.godotengine.org/en/stable/classes/class_packedvector2array.html), [PackedVector3Array](https://docs.godotengine.org/en/stable/classes/class_packedvector3array.html), [PackedVector4Array](https://docs.godotengine.org/en/stable/classes/class_packedvector4array.html) or [PackedColorArray](https://docs.godotengine.org/en/stable/classes/class_packedcolorarray.html) for those types, an [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) for other types. Empty and unconvertible cells give the field's [`DataTableColumn.default_value`](Class-DataTableColumn#default_value) (0 in packed number arrays).

### get_typed_row
`Dictionary` **get_typed_row**(row: `int`, schema: `DataTableSchema`) const

Returns the row at index `row` as a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) of typed values, keyed by the column names of `header` (by field name, or column index, if there is no header). Each cell is converted to the type of its field in `schema` (by header name, or by position without a header); empty and unconvertible cells give the field's [`DataTableColumn.default_value`](Class-DataTableColumn#default_value), cells without a field stay strings.

### insert_column
`void` **insert_column**(column: `int`, name: `String` = `""`, value: `String` = `""`)

Inserts a column at index `column` (from `0` to `get_column_count()`); the following columns move right. `name` goes into `header` if the CSV has a header or `name` is not empty, and every row gets `value` in the new column. Emits `Resource.changed` once and drops the kept parsed text.

**GDScript**
```gdscript
var csv = CSV.new()
csv.parse("id,name\n1,Ann\n")
csv.insert_column(1, "team", "red")
print(csv.encode_to_text()) # Prints "id,team,name\n1,red,Ann\n"
```

**C#**
```csharp
var csv = new Csv();
csv.Parse("id,name\n1,Ann\n");
csv.InsertColumn(1, "team", "red");
GD.Print(csv.EncodeToText()); // Prints "id,team,name\n1,red,Ann\n"
```

### insert_row
`void` **insert_row**(row: `int`, values: `PackedStringArray`)

Inserts `values` as a new row at index `row`; the following rows move down. Drops the kept parsed text.

### parse_string
`Array` **parse_string**(text: `String`, options: `SerializerOptions` = `null`, format: `CSV` = `null`) static

Parses the CSV `text` and returns its rows, like [`TextDataFormat.parse()`](Class-TextDataFormat#parse). Returns an empty [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) and prints the error if the text can't be read.

`format`: A `CSV` whose properties set the text, for example [`CSV.delimiter`](#delimiter); `null` uses the project settings.

### remove_column
`void` **remove_column**(column: `int`)

Removes the column at index `column` (below `get_column_count()`) from `header` and from every row; the following columns move left. Emits `Resource.changed` once and drops the kept parsed text.

### remove_row
`void` **remove_row**(row: `int`)

Removes the row at index `row`. Drops the kept parsed text.

### serialize
`String` **serialize**(resource: `Resource`, options: `SerializerOptions` = `null`, format: `CSV` = `null`) static

Returns a list `resource` as CSV text: the resource needs exactly one typed array of resources with simple properties, and every element becomes one row. Use [`ResourceTextSerializer.can_serialize()`](Class-ResourceTextSerializer#can_serialize) to check a resource first. Returns an empty [String](https://docs.godotengine.org/en/stable/classes/class_string.html) and prints an error if the resource can't be written. The same as `ResourceTextSerializer.serialize(resource, ResourceTextSerializer.FORMAT_CSV, options)`.

`format`: A `CSV` whose properties set the text, for example [`CSV.delimiter`](#delimiter); `null` uses the project settings.

### set_cell
`void` **set_cell**(row: `int`, column: `int`, value: `String`)

Sets the cell at `row` and `column` to `value`. A row that is shorter is padded with empty cells. Drops the kept parsed text.

### set_cells
`void` **set_cells**(row: `int`, column: `int`, cells: `Array`)

Writes a block of cells (an [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) of [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html), one per row) with its first cell at `row` and `column`. Rows past the last row are appended, short rows are extended. `row` may be `get_row_count()` to append the block. Emits `Resource.changed` once for the whole block.

Paste tab-separated text copied from a spreadsheet:

**GDScript**
```gdscript
var csv_format = CSV.new()
csv_format.delimiter = "\t"
csv_format.headers = false
csv.set_cells(0, 1, CSV.parse_string(DisplayServer.clipboard_get(), null, csv_format))
```

**C#**
```csharp
var csvFormat = new Csv { Delimiter = "\t", Headers = false };
csv.SetCells(0, 1, Csv.ParseString(DisplayServer.ClipboardGet(), null, csvFormat));
```

### set_row
`void` **set_row**(row: `int`, values: `PackedStringArray`)

Replaces the row at index `row` with `values`. Drops the kept parsed text.

### stringify
`String` **stringify**(data: `Array`, options: `SerializerOptions` = `null`, format: `CSV` = `null`) static

Writes the rows in `data` as CSV text. Rows are either all [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html)s or all arrays ([Array](https://docs.godotengine.org/en/stable/classes/class_array.html) or [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html)). For dictionaries, the columns are the keys in order of first appearance (sorted with [`SerializerOptions.sort_keys`](Class-SerializerOptions#sort_keys)), a header row is written unless [`CSV.headers`](#headers) is off, and a missing key is an empty cell. Values are converted with `str()`, `null` is an empty cell. Returns an empty [String](https://docs.godotengine.org/en/stable/classes/class_string.html) and prints an error if a row has another type.

`format`: A `CSV` whose properties set the text, for example [`CSV.delimiter`](#delimiter); `null` uses the project settings.

### validate_translation
`DataTableValidation` **validate_translation**(options: `DataTableValidationOptions` = `null`) const

Validates the CSV as a translation table, with the rules of the CSV translation importer: column 0 holds the keys, columns named `?context` and `?plural` hold the message context and plural form, columns starting with `_` are ignored, all other columns are locales. Rows whose key is `?pluralrule` and rows without a key (further plural forms) are not checked. The importer uses the same header checks.

The result contains:

- `DataTableValidation.ISSUE_KIND_INVALID_LOCALE` for a header cell that is no locale (the importer ignores the column), for a locale whose language code is unknown (the importer imports it anyway), and once without a position when no column starts with a known language code (the file is no translation table; rows are not checked then).
- `DataTableValidation.ISSUE_KIND_DUPLICATE_KEY` for a second `?context` or `?plural` column, and for a key used twice in the same context (the later row replaces the earlier one on import).
- `DataTableValidation.ISSUE_KIND_EMPTY_REQUIRED` for each missing translation: an empty locale cell in a row with a key. The field of the issue is the name of the locale column.
- `DataTableValidation.ISSUE_KIND_MISSING_FIELD` if the CSV has no `header`.

Rows and columns are 0-based (`row` counts data rows, without the header); header issues have no row. With [`DataTableValidationOptions.keep_positions`](Class-DataTableValidationOptions#keep_positions) and text kept by [`TextDataFormat.parse()`](Class-TextDataFormat#parse), issues also get their line.

**GDScript**
```gdscript
var csv = CSV.new()
csv.parse(FileAccess.get_file_as_string("res://translations/ui.csv"))
var result = csv.validate_translation()
for i in result.get_issue_count():
    print(result.get_issue_message(i))
```

**C#**
```csharp
var csv = new Csv();
csv.Parse(FileAccess.GetFileAsString("res://translations/ui.csv"));
DataTableValidation result = csv.ValidateTranslation();
for (int i = 0; i < result.GetIssueCount(); i++)
{
    GD.Print(result.GetIssueMessage(i));
}
```
