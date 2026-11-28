# DataTable

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

A table of typed columns described by a [DataSchema](https://docs.godotengine.org/en/stable/classes/class_dataschema.html), stored column by column.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Signals](#signals)<br>
&emsp;4.1\. [cells_changed(row: `int`, column: `int`, row_count: `int`, column_count: `int`)](#cells_changedrow-int-column-int-row_count-int-column_count-int)<br>
&emsp;4.2\. [columns_changed()](#columns_changed)<br>
&emsp;4.3\. [rows_inserted(row: `int`, count: `int`)](#rows_insertedrow-int-count-int)<br>
&emsp;4.4\. [rows_removed(row: `int`, count: `int`)](#rows_removedrow-int-count-int)<br>
5\. [Enumerations](#enumerations)<br>
&emsp;5.1\. [enum SortOrder](#enum-sortorder)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [schema](#schema)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [_erase_cell](#_erase_cell)<br>
&emsp;7.2\. [_get_cell](#_get_cell)<br>
&emsp;7.3\. [_get_row_count](#_get_row_count)<br>
&emsp;7.4\. [_get_sorted_rows](#_get_sorted_rows)<br>
&emsp;7.5\. [_has_cell](#_has_cell)<br>
&emsp;7.6\. [_insert_column](#_insert_column)<br>
&emsp;7.7\. [_insert_rows](#_insert_rows)<br>
&emsp;7.8\. [_remove_column](#_remove_column)<br>
&emsp;7.9\. [_remove_rows](#_remove_rows)<br>
&emsp;7.10\. [_set_cell](#_set_cell)<br>
&emsp;7.11\. [add_column](#add_column)<br>
&emsp;7.12\. [add_row](#add_row)<br>
&emsp;7.13\. [create_from_csv](#create_from_csv)<br>
&emsp;7.14\. [create_from_records](#create_from_records)<br>
&emsp;7.15\. [erase_cell](#erase_cell)<br>
&emsp;7.16\. [find_column](#find_column)<br>
&emsp;7.17\. [find_rows](#find_rows)<br>
&emsp;7.18\. [get_cell](#get_cell)<br>
&emsp;7.19\. [get_column](#get_column)<br>
&emsp;7.20\. [get_column_count](#get_column_count)<br>
&emsp;7.21\. [get_column_name](#get_column_name)<br>
&emsp;7.22\. [get_column_type](#get_column_type)<br>
&emsp;7.23\. [get_row](#get_row)<br>
&emsp;7.24\. [get_row_count](#get_row_count)<br>
&emsp;7.25\. [get_sorted_rows](#get_sorted_rows)<br>
&emsp;7.26\. [has_cell](#has_cell)<br>
&emsp;7.27\. [insert_row](#insert_row)<br>
&emsp;7.28\. [remove_column](#remove_column)<br>
&emsp;7.29\. [remove_rows](#remove_rows)<br>
&emsp;7.30\. [rename_column](#rename_column)<br>
&emsp;7.31\. [set_cell](#set_cell)<br>
&emsp;7.32\. [set_column_type](#set_column_type)<br>
&emsp;7.33\. [set_row](#set_row)<br>
&emsp;7.34\. [sort_rows](#sort_rows)<br>
&emsp;7.35\. [to_csv](#to_csv)<br>
&emsp;7.36\. [to_records](#to_records)<br>
&emsp;7.37\. [validate](#validate)
<!-- /toc -->

## Description

A `DataTable` holds rows and columns of data, for example the items of a game, the rows of a [CSV](https://docs.godotengine.org/en/stable/classes/class_csv.html) file or the records of a JSON array. Each column is a [DataField](https://docs.godotengine.org/en/stable/classes/class_datafield.html) of `schema`: its name, its `Variant.Type` and its rules. Cells are converted to the column type when they are set: text and numbers convert, as `"42"` or `42.0` in an `int` column, and any value becomes text in a [String](https://docs.godotengine.org/en/stable/classes/class_string.html) column.

Cells are stored per column (Structure of Arrays): an `int`, `float`, [String](https://docs.godotengine.org/en/stable/classes/class_string.html) or `bool` column is one packed array, any other type (and a column without a fixed type, `TYPE_NIL`) is an [Array](https://docs.godotengine.org/en/stable/classes/class_array.html). `get_column()` returns a packed column without copying it, for fast reads in games.

A row does not need to have every cell. A cell that is not set is absent: `has_cell()` returns `false`, `get_cell()` returns `null`, and `get_row()` and `to_records()` leave its key out. So records with optional keys keep their shape in a round trip, and `null` stays a value of its own in a column without a fixed type.

**GDScript**
```gdscript
var table = DataTable.new()
table.add_column(&"id", TYPE_INT)
table.add_column(&"name", TYPE_STRING)
table.add_column(&"hp", TYPE_INT)
table.add_row({ "id": 1, "name": "Archer", "hp": 40 })
table.add_row({ "id": 2, "name": "Knight" })
table.set_cell(1, table.find_column(&"hp"), 55)

var hp_values = table.get_column(table.find_column(&"hp")) # PackedInt64Array(40, 55)
table.rows_inserted.connect(func(row, count): print("%d rows inserted at %d" % [count, row]))
```

**C#**
```csharp
var table = new DataTable();
table.AddColumn("id", Variant.Type.Int);
table.AddColumn("name", Variant.Type.String);
table.AddColumn("hp", Variant.Type.Int);
table.AddRow(new Godot.Collections.Dictionary { { "id", 1 }, { "name", "Archer" }, { "hp", 40 } });
table.AddRow(new Godot.Collections.Dictionary { { "id", 2 }, { "name", "Knight" } });
table.SetCell(1, table.FindColumn("hp"), 55);

long[] hpValues = table.GetColumn(table.FindColumn("hp")).AsInt64Array(); // [40, 55]
table.RowsInserted += (row, count) => GD.Print($"{count} rows inserted at {row}");
```

**Signals:** every change emits one of `cells_changed`, `rows_inserted`, `rows_removed` or `columns_changed`, and then `Resource.changed`. A view connects to the specific signals to update only what changed.

**Columns and schema:** a new table has no `schema` (`null`); the first `add_column()` creates the table's own schema. Assign a saved [DataSchema](https://docs.godotengine.org/en/stable/classes/class_dataschema.html) to share the columns between tables. Changing the schema directly (adding, removing or retyping a [DataField](https://docs.godotengine.org/en/stable/classes/class_datafield.html)) updates the table: cells follow their field, or a field of the same name.

**Other storage:** by default the cells live in memory. A script, a GDExtension or an engine subclass can override `_get_row_count()`, `_get_cell()`, `_has_cell()`, `_set_cell()`, `_erase_cell()`, `_insert_rows()`, `_remove_rows()`, `_insert_column()` and `_remove_column()` to expose the data of another source, such as a file or a database, without copying it. Override all of them; the columns still come from `schema`.

**Conversion:** `create_from_records()` and `to_records()` convert from and to an [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) of [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) records (JSON, YAML, TOML), `create_from_csv()` and `to_csv()` from and to a [CSV](https://docs.godotengine.org/en/stable/classes/class_csv.html) resource.

## Properties

| Type | Name | Default |
|---|---|---|
| `DataSchema` | [schema](#schema) |  |

## Methods

| Return | Signature |
|---|---|
| `void` | [_erase_cell](#_erase_cell)(row: `int`, column: `int`) virtual |
| `Variant` | [_get_cell](#_get_cell)(row: `int`, column: `int`) virtual const |
| `int` | [_get_row_count](#_get_row_count)() virtual const |
| `PackedInt32Array` | [_get_sorted_rows](#_get_sorted_rows)(column: `int`, order: `int`) virtual const |
| `bool` | [_has_cell](#_has_cell)(row: `int`, column: `int`) virtual const |
| `void` | [_insert_column](#_insert_column)(column: `int`) virtual |
| `void` | [_insert_rows](#_insert_rows)(row: `int`, count: `int`) virtual |
| `void` | [_remove_column](#_remove_column)(column: `int`) virtual |
| `void` | [_remove_rows](#_remove_rows)(row: `int`, count: `int`) virtual |
| `void` | [_set_cell](#_set_cell)(row: `int`, column: `int`, value: `Variant`) virtual |
| `void` | [add_column](#add_column)(name: `StringName`, type: `Variant.Type` = `0`, at: `int` = `-1`) |
| `void` | [add_row](#add_row)(values: `Dictionary` = `{}`) |
| `DataTable` | [create_from_csv](#create_from_csv)(csv: `CSV`, schema: `DataSchema` = `null`) static |
| `DataTable` | [create_from_records](#create_from_records)(records: `Array`) static |
| `void` | [erase_cell](#erase_cell)(row: `int`, column: `int`) |
| `int` | [find_column](#find_column)(name: `StringName`) const |
| `PackedInt32Array` | [find_rows](#find_rows)(column: `int`, value: `Variant`) const |
| `Variant` | [get_cell](#get_cell)(row: `int`, column: `int`) const |
| `Variant` | [get_column](#get_column)(column: `int`) const |
| `int` | [get_column_count](#get_column_count)() const |
| `StringName` | [get_column_name](#get_column_name)(column: `int`) const |
| `Variant.Type` | [get_column_type](#get_column_type)(column: `int`) const |
| `Dictionary` | [get_row](#get_row)(row: `int`) const |
| `int` | [get_row_count](#get_row_count)() const |
| `PackedInt32Array` | [get_sorted_rows](#get_sorted_rows)(column: `int`, order: `SortOrder` = `0`) const |
| `bool` | [has_cell](#has_cell)(row: `int`, column: `int`) const |
| `void` | [insert_row](#insert_row)(row: `int`, values: `Dictionary` = `{}`) |
| `void` | [remove_column](#remove_column)(column: `int`) |
| `void` | [remove_rows](#remove_rows)(row: `int`, count: `int` = `1`) |
| `void` | [rename_column](#rename_column)(column: `int`, name: `StringName`) |
| `void` | [set_cell](#set_cell)(row: `int`, column: `int`, value: `Variant`) |
| `DataValidation` | [set_column_type](#set_column_type)(column: `int`, type: `Variant.Type`) |
| `void` | [set_row](#set_row)(row: `int`, values: `Dictionary`) |
| `void` | [sort_rows](#sort_rows)(column: `int`, order: `SortOrder` = `0`) |
| `CSV` | [to_csv](#to_csv)() const |
| `Array` | [to_records](#to_records)() const |
| `DataValidation` | [validate](#validate)(options: `DataValidationOptions` = `null`) const |

## Signals

### cells_changed(row: `int`, column: `int`, row_count: `int`, column_count: `int`)

Emitted when the cells of a block changed (set, erased or reordered): `row_count` rows from `row` and `column_count` columns from `column`.

### columns_changed()

Emitted when a column was added, removed, renamed or retyped, or when `schema` changed. The cells of every row may have moved.

### rows_inserted(row: `int`, count: `int`)

Emitted after `count` rows were inserted at `row`.

### rows_removed(row: `int`, count: `int`)

Emitted after `count` rows starting at `row` were removed.

## Enumerations

### enum SortOrder

| Constant | Value | Description |
|---|---|---|
| `SORT_ORDER_ASCENDING` | 0 | Smallest value first. |
| `SORT_ORDER_DESCENDING` | 1 | Largest value first. |

## Property Descriptions

### schema
`DataSchema` **schema**
- `void set_schema(value: DataSchema)`
- `DataSchema get_schema()`

The columns of the table: one [DataField](https://docs.godotengine.org/en/stable/classes/class_datafield.html) per column, in column order. `null` in a new table: the first `add_column()` (or `create_from_records()`, `create_from_csv()`) creates the table's own schema, which is copied with the table by `Resource.duplicate()`. Assign a saved [DataSchema](https://docs.godotengine.org/en/stable/classes/class_dataschema.html) to share the columns between tables. When a schema is assigned, the cells of each column follow the field of the same name. Setting `null` removes all columns.

## Method Descriptions

### _erase_cell
`void` **_erase_cell**(row: `int`, column: `int`) virtual

Storage: makes the cell absent. Called by `erase_cell()` and `set_row()` with valid indices for a present cell.

### _get_cell
`Variant` **_get_cell**(row: `int`, column: `int`) virtual const

Storage: returns the value of a present cell, of the column type. Called with valid indices, only after `_has_cell()` returned `true`.

### _get_row_count
`int` **_get_row_count**() virtual const

Storage: returns the number of rows.

### _get_sorted_rows
`PackedInt32Array` **_get_sorted_rows**(column: `int`, order: `int`) virtual const

Returns the row order for `get_sorted_rows()`; `order` is a `SortOrder` value. Override it when the storage can sort itself (a database query, an index) instead of reading every cell through `_get_cell()`. Must return every row index exactly once. The default sorts stably by the cells, absent cells last.

### _has_cell
`bool` **_has_cell**(row: `int`, column: `int`) virtual const

Storage: returns `true` if the cell is present, `false` if it is absent.

### _insert_column
`void` **_insert_column**(column: `int`) virtual

Storage: inserts a column at `column` whose cells are all absent. The column is already in `schema` when this is called.

### _insert_rows
`void` **_insert_rows**(row: `int`, count: `int`) virtual

Storage: inserts `count` rows at `row` whose cells are all absent. The rows at and after `row` move down.

### _remove_column
`void` **_remove_column**(column: `int`) virtual

Storage: removes the cells of the column at `column`. The column is still in `schema` when this is called.

### _remove_rows
`void` **_remove_rows**(row: `int`, count: `int`) virtual

Storage: removes `count` rows starting at `row`. The rows after them move up.

### _set_cell
`void` **_set_cell**(row: `int`, column: `int`, value: `Variant`) virtual

Storage: sets the cell and makes it present. `value` is already converted to the column type.

### add_column
`void` **add_column**(name: `StringName`, type: `Variant.Type` = `0`, at: `int` = `-1`)

Adds a column named `name` of type `type` at the position `at` (`-1`: at the end). Its cells are absent in every row. `TYPE_NIL` makes a column that holds any [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html). A new [DataField](https://docs.godotengine.org/en/stable/classes/class_datafield.html) is added to `schema`; set its rules (range, enum, required) through `DataSchema.get_field()`.

Prints an error if the name is empty or already used, or if `type` is not a data type (`TYPE_OBJECT`, `TYPE_RID`, `TYPE_CALLABLE` and `TYPE_SIGNAL` are not).

### add_row
`void` **add_row**(values: `Dictionary` = `{}`)

Adds a row at the end. `values` maps column names to values; the cells of the other columns are absent. Values are converted to the column type (text and numbers convert); a value that does not convert, and a key that is not a column, prints an error and is left out.

### create_from_csv
`DataTable` **create_from_csv**(csv: `CSV`, schema: `DataSchema` = `null`) static

Creates a table from the rows of `csv`. The columns are named after `CSV.header` (or `column_1`, `column_2`, … without one). The matching field of `schema` (by header name, or by position without a header) is copied into the table's schema with its type and rules; other columns are [String](https://docs.godotengine.org/en/stable/classes/class_string.html) columns.

Cells are converted from text to the column type. An empty cell of a typed column, and a cell that does not convert, is absent; a warning reports the number of cells that do not convert.

### create_from_records
`DataTable` **create_from_records**(records: `Array`) static

Creates a table from an [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) of [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) records, such as a parsed JSON, YAML or TOML array. The columns are the keys of all records, in the order they first appear. A column gets the type of its values if they all have the same type; otherwise (also for `int` and `float` values together) it holds any [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html), so every value keeps its type. Keys that are not [String](https://docs.godotengine.org/en/stable/classes/class_string.html)s (YAML and TOML can have `int` keys) become [String](https://docs.godotengine.org/en/stable/classes/class_string.html) column names. A key that a record does not have is an absent cell, so `to_records()` gives back the same records.

### erase_cell
`void` **erase_cell**(row: `int`, column: `int`)

Makes the cell absent: `has_cell()` returns `false` and the key is left out of `get_row()`. Does nothing if the cell is already absent.

### find_column
`int` **find_column**(name: `StringName`) const

Returns the index of the column named `name`, or `-1`.

### find_rows
`PackedInt32Array` **find_rows**(column: `int`, value: `Variant`) const

Returns the rows whose cell in `column` equals `value`, converted to the column type first. Absent cells never match.

### get_cell
`Variant` **get_cell**(row: `int`, column: `int`) const

Returns the value of the cell, or `null` if it is absent. Use `has_cell()` to tell an absent cell from a `null` value in a column without a fixed type.

### get_column
`Variant` **get_column**(column: `int`) const

Returns the cells of `column` as one array: a [PackedInt64Array](https://docs.godotengine.org/en/stable/classes/class_packedint64array.html) for an `int` column, a [PackedFloat64Array](https://docs.godotengine.org/en/stable/classes/class_packedfloat64array.html) for a `float` column, a [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) for a [String](https://docs.godotengine.org/en/stable/classes/class_string.html) column, a [PackedByteArray](https://docs.godotengine.org/en/stable/classes/class_packedbytearray.html) of `0` and `1` for a `bool` column, and an [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) for any other column. Absent cells hold the default value of the type (`0`, `""`, `null`).

For a table in memory, a packed column is shared with the table until the next change of the column: that change copies the column once while you still hold the returned array. An [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) column is always a copy. For a table with its own storage (see `_get_cell()`) the array is built from the cells.

### get_column_count
`int` **get_column_count**() const

Returns the number of columns, the number of fields of `schema`.

### get_column_name
`StringName` **get_column_name**(column: `int`) const

Returns the name of the column, the `DataField.name` of its field.

### get_column_type
`Variant.Type` **get_column_type**(column: `int`) const

Returns the type of the column. `TYPE_NIL` means the column holds any [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html).

### get_row
`Dictionary` **get_row**(row: `int`) const

Returns the present cells of the row as a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) of column names ([String](https://docs.godotengine.org/en/stable/classes/class_string.html)) and values, in column order. Absent cells are left out.

### get_row_count
`int` **get_row_count**() const

Returns the number of rows.

### get_sorted_rows
`PackedInt32Array` **get_sorted_rows**(column: `int`, order: `SortOrder` = `0`) const

Returns the row indices in the order of the cells of `column`, without changing the data. The order is the one of `sort_rows()`: stable, absent cells last in both orders. [DataGrid](https://docs.godotengine.org/en/stable/classes/class_datagrid.html) uses it to sort its view.

### has_cell
`bool` **has_cell**(row: `int`, column: `int`) const

Returns `true` if the cell is present, `false` if it is absent.

### insert_row
`void` **insert_row**(row: `int`, values: `Dictionary` = `{}`)

Inserts a row at `row` (up to `get_row_count()`) with the cells in `values`, like `add_row()`. The rows at and after `row` move down.

### remove_column
`void` **remove_column**(column: `int`)

Removes the column and its cells, and its field from `schema`.

### remove_rows
`void` **remove_rows**(row: `int`, count: `int` = `1`)

Removes `count` rows starting at `row`. Prints an error if a row is out of range.

### rename_column
`void` **rename_column**(column: `int`, name: `StringName`)

Renames the column (its field in `schema`). Prints an error if the name is empty or used by another column.

### set_cell
`void` **set_cell**(row: `int`, column: `int`, value: `Variant`)

Sets the cell to `value`, converted to the column type (for example the text `"42"` or the float `42.0` in an `int` column; any value becomes text in a [String](https://docs.godotengine.org/en/stable/classes/class_string.html) column). Prints an error and keeps the cell if the value does not convert. To make a cell absent, use `erase_cell()`.

### set_column_type
`DataValidation` **set_column_type**(column: `int`, type: `Variant.Type`)

Changes the type of the column and converts its cells (text and numbers convert, as when a cell is set). Cells that do not convert become absent; the returned [DataValidation](https://docs.godotengine.org/en/stable/classes/class_datavalidation.html) lists them as `DataValidation.ISSUE_KIND_TYPE_MISMATCH` with their row and column, so they can be shown or undone.

### set_row
`void` **set_row**(row: `int`, values: `Dictionary`)

Replaces the cells of the row with `values`: the cells of columns that `values` does not have become absent.

### sort_rows
`void` **sort_rows**(column: `int`, order: `SortOrder` = `0`)

Sorts the rows by the cells of `column`. The sort is stable: rows with equal cells keep their order. Absent cells come last in both orders. In a column without a fixed type, values of different types are ordered by type.

This changes the data. To show the rows in another order without changing them, use `get_sorted_rows()`.

### to_csv
`CSV` **to_csv**() const

Returns the table as a [CSV](https://docs.godotengine.org/en/stable/classes/class_csv.html) resource: the column names as `CSV.header` and one row of text per table row. Absent cells are empty; numbers, `bool`s and text are written plainly, other values with `var_to_str()`.

### to_records
`Array` **to_records**() const

Returns the rows as an [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) of [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) records, as `get_row()` returns them. Absent cells are left out. The result can be written as JSON, YAML or TOML.

### validate
`DataValidation` **validate**(options: `DataValidationOptions` = `null`) const

Validates the rows against the rules of `schema` (required fields, unique values, ranges, enums, patterns) and returns every issue with its row. See `DataSchema.validate()`.
