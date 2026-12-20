# DataTable

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#478](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/478) [!494](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/494)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

A table of typed columns described by a [DataTableSchema](https://docs.godotengine.org/en/stable/classes/class_datatableschema.html), stored column by column.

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
&emsp;5.2\. [enum Format](#enum-format)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [columns](#columns)<br>
&emsp;6.2\. [key_column](#key_column)<br>
&emsp;6.3\. [row_name](#row_name)<br>
&emsp;6.4\. [rows](#rows)<br>
&emsp;6.5\. [schema](#schema)<br>
&emsp;6.6\. [table_name](#table_name)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [add_column](#add_column)<br>
&emsp;7.2\. [add_columns](#add_columns)<br>
&emsp;7.3\. [add_row](#add_row)<br>
&emsp;7.4\. [add_rows](#add_rows)<br>
&emsp;7.5\. [apply_operation](#apply_operation)<br>
&emsp;7.6\. [apply_to_nodes](#apply_to_nodes)<br>
&emsp;7.7\. [clear_rows](#clear_rows)<br>
&emsp;7.8\. [create_from_array](#create_from_array)<br>
&emsp;7.9\. [create_from_bytes](#create_from_bytes)<br>
&emsp;7.10\. [create_from_nodes](#create_from_nodes)<br>
&emsp;7.11\. [create_from_records](#create_from_records)<br>
&emsp;7.12\. [create_from_text](#create_from_text)<br>
&emsp;7.13\. [create_matrix](#create_matrix)<br>
&emsp;7.14\. [erase_cell](#erase_cell)<br>
&emsp;7.15\. [fill_array](#fill_array)<br>
&emsp;7.16\. [find_column](#find_column)<br>
&emsp;7.17\. [find_row](#find_row)<br>
&emsp;7.18\. [find_rows](#find_rows)<br>
&emsp;7.19\. [get_absent_cells](#get_absent_cells)<br>
&emsp;7.20\. [get_cell](#get_cell)<br>
&emsp;7.21\. [get_column_count](#get_column_count)<br>
&emsp;7.22\. [get_column_name](#get_column_name)<br>
&emsp;7.23\. [get_column_type](#get_column_type)<br>
&emsp;7.24\. [get_column_types](#get_column_types)<br>
&emsp;7.25\. [get_column_values](#get_column_values)<br>
&emsp;7.26\. [get_file_table_names](#get_file_table_names)<br>
&emsp;7.27\. [get_format_issue](#get_format_issue)<br>
&emsp;7.28\. [get_row](#get_row)<br>
&emsp;7.29\. [get_row_count](#get_row_count)<br>
&emsp;7.30\. [get_sorted_rows](#get_sorted_rows)<br>
&emsp;7.31\. [get_value](#get_value)<br>
&emsp;7.32\. [has_cell](#has_cell)<br>
&emsp;7.33\. [has_value](#has_value)<br>
&emsp;7.34\. [insert_row](#insert_row)<br>
&emsp;7.35\. [insert_rows](#insert_rows)<br>
&emsp;7.36\. [load](#load)<br>
&emsp;7.37\. [load_array](#load_array)<br>
&emsp;7.38\. [load_table](#load_table)<br>
&emsp;7.39\. [remove_column](#remove_column)<br>
&emsp;7.40\. [remove_rows](#remove_rows)<br>
&emsp;7.41\. [rename_column](#rename_column)<br>
&emsp;7.42\. [revert_operation](#revert_operation)<br>
&emsp;7.43\. [save](#save)<br>
&emsp;7.44\. [save_array](#save_array)<br>
&emsp;7.45\. [set_cell](#set_cell)<br>
&emsp;7.46\. [set_column_type](#set_column_type)<br>
&emsp;7.47\. [set_column_values](#set_column_values)<br>
&emsp;7.48\. [set_row](#set_row)<br>
&emsp;7.49\. [set_value](#set_value)<br>
&emsp;7.50\. [sort_rows](#sort_rows)<br>
&emsp;7.51\. [to_bytes](#to_bytes)<br>
&emsp;7.52\. [to_text](#to_text)<br>
&emsp;7.53\. [validate](#validate)<br>
8\. [Example](#example)<br>
9\. [Guides](#guides)
<!-- /toc -->

## Description

A `DataTable` holds rows and columns of data, for example the items of a game, the rows of a [CSV](https://docs.godotengine.org/en/stable/classes/class_csv.html) file or the records of a JSON array. Each column is a [DataTableColumn](https://docs.godotengine.org/en/stable/classes/class_datatablecolumn.html) of `schema`: its name, its `Variant.Type` and its rules. Cells are converted to the column type when they are set: text and numbers convert, as `"42"` or `42.0` in an `int` column, and any value becomes text in a [String](https://docs.godotengine.org/en/stable/classes/class_string.html) column.

Cells are stored per column (Structure of Arrays): an `int`, `float` or `bool` column is one packed array, a [String](https://docs.godotengine.org/en/stable/classes/class_string.html) or [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html) column is one block of UTF-8 text plus a 4-byte offset per row (the storage of [LocalizationCatalog](https://docs.godotengine.org/en/stable/classes/class_localizationcatalog.html)), any other type (and a column without a fixed type, `TYPE_NIL`) is an [Array](https://docs.godotengine.org/en/stable/classes/class_array.html). `get_column_values()` returns a numeric column without copying it, for fast reads in games.

**Performance:** a text cell costs its UTF-8 bytes plus 4 bytes instead of a [String](https://docs.godotengine.org/en/stable/classes/class_string.html) of 4 bytes per character with its own allocation (about a quarter of the memory for 40 characters of Latin text). Reading a text cell decodes it into a new [String](https://docs.godotengine.org/en/stable/classes/class_string.html); reading a [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html) cell also interns it, so read a [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html) column once and keep the values when you look them up often.

A row does not need to have every cell. A cell that is not set is absent: `has_cell()` returns `false`, `get_cell()` returns `null`, and `get_row()` and `rows` leave its key out. So records with optional keys keep their shape in a round trip, and `null` stays a value of its own in a column without a fixed type.



**Signals:** every change emits one of `cells_changed`, `rows_inserted`, `rows_removed` or `columns_changed`, and then `Resource.changed`. A view connects to the specific signals to update only what changed.

**Columns and schema:** a new table has no `schema` (`null`); the first column (`add_column()`, `add_columns()` or `columns`) creates the table's own schema. Assign a saved [DataTableSchema](https://docs.godotengine.org/en/stable/classes/class_datatableschema.html) to share the columns between tables. Changing the columns (through `columns` or the schema: adding, removing or retyping a [DataTableColumn](https://docs.godotengine.org/en/stable/classes/class_datatablecolumn.html)) updates the table: cells follow their column, or a column of the same name.

**Conversion:** `create_from_records()` and `rows` convert from and to an [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) of [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) records. `create_from_array()` and `fill_array()` do the same for a typed array of resources (`Array[Item]`); `save_array()` and `load_array()` read and write such an array as a file, without the table.

**Formats:** `to_text()`, `to_bytes()`, `save()` and `create_from_text()`, `create_from_bytes()`, `load()`, `load_table()` write and read the table as JSON, CSV, INI, XML, YAML, TOML and SQLite, one codec per format (YAML, TOML and SQLite come from their modules). `get_format_issue()` tells whether a table fits a format.

A table with a key column can be a lookup table: `get_value()` and `set_value()` read and write a cell by its row key and column name. See [Data Tables: Row header and matrix tables](Data-Tables#row-header-and-matrix-tables).

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.3.0 | `DataTableColumn[]` | [columns](#columns) | `[]` |
| 0.3.0 | `StringName` | [key_column](#key_column) | `&""` |
| 0.3.0 | `StringName` | [row_name](#row_name) | `&""` |
| 0.3.0 | `Dictionary[]` | [rows](#rows) |  |
| 0.3.0 | `DataTableSchema` | [schema](#schema) |  |
| 0.3.0 | `StringName` | [table_name](#table_name) | `&""` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.3.0 | `void` | [add_column](#add_column)(name: `StringName`, type: `Variant.Type` = `0`, at: `int` = `-1`) |
| 0.3.0 | `void` | [add_columns](#add_columns)(columns: `Dictionary`) |
| 0.3.0 | `void` | [add_row](#add_row)(values: `Dictionary` = `{}`) |
| 0.3.0 | `void` | [add_rows](#add_rows)(rows: `Dictionary[]`) |
| 0.3.0 | `Error` | [apply_operation](#apply_operation)(operation: `DataOperation`) |
| 0.3.0 | `Error` | [apply_to_nodes](#apply_to_nodes)(root: `Node`) const |
| 0.3.0 | `void` | [clear_rows](#clear_rows)() |
| 0.3.0 | `DataTable` | [create_from_array](#create_from_array)(array: `Array`, schema: `DataTableSchema` = `null`, options: `SerializerOptions` = `null`) static |
| 0.3.0 | `DataTable` | [create_from_bytes](#create_from_bytes)(bytes: `PackedByteArray`, format: `Format`, schema: `DataTableSchema` = `null`, options: `SerializerOptions` = `null`, text_format: `Resource` = `null`) static |
| 0.3.0 | `DataTable` | [create_from_nodes](#create_from_nodes)(root: `Node`, mode: `Node.NodeTableMode`, options: `SerializerOptions` = `null`, use_relative_paths: `bool` = `true`) static |
| 0.3.0 | `DataTable` | [create_from_records](#create_from_records)(records: `Array`) static |
| 0.3.0 | `DataTable` | [create_from_text](#create_from_text)(text: `String`, format: `Format`, schema: `DataTableSchema` = `null`, options: `SerializerOptions` = `null`, text_format: `Resource` = `null`) static |
| 0.3.0 | `DataTable` | [create_matrix](#create_matrix)(row_keys: `Array`, column_keys: `PackedStringArray`, type: `Variant.Type`, default: `Variant` = `null`, key_column: `StringName` = `&""`, key_type: `Variant.Type` = `4`) static |
| 0.3.0 | `void` | [erase_cell](#erase_cell)(row: `int`, column: `int`) |
| 0.3.0 | `Error` | [fill_array](#fill_array)(target: `Array`) const |
| 0.3.0 | `int` | [find_column](#find_column)(name: `StringName`) const |
| 0.3.0 | `int` | [find_row](#find_row)(key: `Variant`) const |
| 0.3.0 | `PackedInt32Array` | [find_rows](#find_rows)(column: `int`, value: `Variant`) const |
| 0.3.0 | `PackedInt64Array` | [get_absent_cells](#get_absent_cells)(column: `int`) const |
| 0.3.0 | `Variant` | [get_cell](#get_cell)(row: `int`, column: `int`) const |
| 0.3.0 | `int` | [get_column_count](#get_column_count)() const |
| 0.3.0 | `StringName` | [get_column_name](#get_column_name)(column: `int`) const |
| 0.3.0 | `Variant.Type` | [get_column_type](#get_column_type)(column: `int`) const |
| 0.3.0 | `Dictionary` | [get_column_types](#get_column_types)() const |
| 0.3.0 | `Variant` | [get_column_values](#get_column_values)(column: `int`) const |
| 0.3.0 | `PackedStringArray` | [get_file_table_names](#get_file_table_names)(path: `String`) static |
| 0.3.0 | `String` | [get_format_issue](#get_format_issue)(format: `Format`) const |
| 0.3.0 | `Dictionary` | [get_row](#get_row)(row: `int`) const |
| 0.3.0 | `int` | [get_row_count](#get_row_count)() const |
| 0.3.0 | `PackedInt32Array` | [get_sorted_rows](#get_sorted_rows)(column: `int`, order: `SortOrder` = `0`) const |
| 0.3.0 | `Variant` | [get_value](#get_value)(row_key: `Variant`, column: `StringName`, default: `Variant` = `null`) const |
| 0.3.0 | `bool` | [has_cell](#has_cell)(row: `int`, column: `int`) const |
| 0.3.0 | `bool` | [has_value](#has_value)(row_key: `Variant`, column: `StringName`) const |
| 0.3.0 | `void` | [insert_row](#insert_row)(at: `int`, values: `Dictionary` = `{}`) |
| 0.3.0 | `void` | [insert_rows](#insert_rows)(at: `int`, rows: `Dictionary[]`) |
| 0.3.0 | `Error` | [load](#load)(path: `String`, options: `SerializerOptions` = `null`, text_format: `Resource` = `null`) |
| 0.3.0 | `Error` | [load_array](#load_array)(path: `String`, target: `Array`, options: `SerializerOptions` = `null`, validation: `DataTableValidation` = `null`, text_format: `Resource` = `null`) static |
| 0.3.0 | `DataTable` | [load_table](#load_table)(path: `String`, schema: `DataTableSchema` = `null`, options: `SerializerOptions` = `null`, text_format: `Resource` = `null`) static |
| 0.3.0 | `void` | [remove_column](#remove_column)(column: `int`) |
| 0.3.0 | `void` | [remove_rows](#remove_rows)(at: `int`, count: `int` = `1`) |
| 0.3.0 | `void` | [rename_column](#rename_column)(column: `int`, name: `StringName`) |
| 0.3.0 | `Error` | [revert_operation](#revert_operation)(operation: `DataOperation`) |
| 0.3.0 | `Error` | [save](#save)(path: `String`, options: `SerializerOptions` = `null`, text_format: `Resource` = `null`) const |
| 0.3.0 | `Error` | [save_array](#save_array)(array: `Array`, path: `String`, options: `SerializerOptions` = `null`, text_format: `Resource` = `null`) static |
| 0.3.0 | `void` | [set_cell](#set_cell)(row: `int`, column: `int`, value: `Variant`) |
| 0.3.0 | `DataTableValidation` | [set_column_type](#set_column_type)(column: `int`, type: `Variant.Type`) |
| 0.3.0 | `Error` | [set_column_values](#set_column_values)(column: `int`, values: `Variant`, absent: `PackedInt64Array` = `PackedInt64Array()`) |
| 0.3.0 | `void` | [set_row](#set_row)(row: `int`, values: `Dictionary`) |
| 0.3.0 | `void` | [set_value](#set_value)(row_key: `Variant`, column: `StringName`, value: `Variant`) |
| 0.3.0 | `void` | [sort_rows](#sort_rows)(column: `int`, order: `SortOrder` = `0`) |
| 0.3.0 | `PackedByteArray` | [to_bytes](#to_bytes)(format: `Format`, options: `SerializerOptions` = `null`, text_format: `Resource` = `null`) const |
| 0.3.0 | `String` | [to_text](#to_text)(format: `Format`, options: `SerializerOptions` = `null`, text_format: `Resource` = `null`) const |
| 0.3.0 | `DataTableValidation` | [validate](#validate)(options: `DataTableValidationOptions` = `null`) const |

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

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.3.0 | `SORT_ORDER_ASCENDING` | 0 | Smallest value first. |
| 0.3.0 | `SORT_ORDER_DESCENDING` | 1 | Largest value first. |

### enum Format

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.3.0 | `FORMAT_JSON` | 0 | JSON: a list of records. |
| 0.3.0 | `FORMAT_CSV` | 1 | CSV: a header line and one line per row (`.csv`, `.tsv`). |
| 0.3.0 | `FORMAT_INI` | 2 | INI: one section per row (`.ini`, `.cfg`). |
| 0.3.0 | `FORMAT_XML` | 3 | XML: a root element with one element per row. |
| 0.3.0 | `FORMAT_YAML` | 4 | YAML: the table name with a list of records (module `yaml`). |
| 0.3.0 | `FORMAT_TOML` | 5 | TOML: an array of tables (module `toml`). |
| 0.3.0 | `FORMAT_BINARY` | 6 | Binary table file (`.gdtable`) with rows, column types and absent cells; see [Binary table format](Binary-Table-Format). |
| 0.3.0 | `FORMAT_SQLITE` | 7 | SQLite: a table of a database (`.db`, `.sqlite`); as text an SQL script (module `sqlite`). |
| 0.3.0 | `FORMAT_MAX` | 8 | The number of formats. |

## Property Descriptions

### columns
`DataTableColumn[]` **columns** = `[]`
- `void set_columns(value: DataTableColumn[])`
- `DataTableColumn[] get_columns()`

The columns of the table, in order: the `DataTableSchema.columns` of `schema`. Setting them prints an error and changes nothing if an entry is `null` or two columns have the same name; otherwise it sets the columns of the schema (creating the table's own schema if it has none); cells of a column that stays, or of a column with the same name, are kept and converted. The getter returns a copy of the list, so change it and assign it back.

**Note:** Not saved on its own: the columns are saved with `schema`.

### key_column
`StringName` **key_column** = `&""`
- `void set_key_column(value: StringName)`
- `StringName get_key_column()`

The column that identifies each row, the row header of a [DataTableGrid](Class-DataTableGrid). It is a proxy to `schema.key_column`: setting it sets the key of the schema, and empty means no key. The data is not moved.

Only a `String` or `int` column can be the key column (see [Data Tables: Key types](Data-Tables#key-types)); another type prints an error and changes nothing. Without a schema, a built-in one is created. A saved schema shared with other tables is duplicated first, so the other tables do not change. `rename_column()` of the key column also renames `key_column`.

### row_name
`StringName` **row_name** = `&""`
- `void set_row_name(value: StringName)`
- `StringName get_row_name()`

The name of one row, such as `Item`. Formats that name each row use it, such as an XML element per row. Empty: the format's default.

### rows
`Dictionary[]` **rows**
- `void set_rows(value: Dictionary[])`
- `Dictionary[] get_rows()`

Every row as a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) of column name and value, in row order; absent cells are left out. Setting it replaces all rows, like `clear_rows()` and then `add_rows()`; it is not atomic: if a row has a value that does not convert, an error is printed and that cell stays absent, and a row key that is not a column is ignored. For scripts: the cells are stored per column, so reading this property builds every record.

### schema
`DataTableSchema` **schema**
- `void set_schema(value: DataTableSchema)`
- `DataTableSchema get_schema()`

The columns of the table: one [DataTableColumn](https://docs.godotengine.org/en/stable/classes/class_datatablecolumn.html) per column, in column order. `null` in a new table: the first `add_column()` (or `create_from_records()`, `create_from_text()`) creates the table's own schema, which is copied with the table by `Resource.duplicate()`. Assign a saved [DataTableSchema](https://docs.godotengine.org/en/stable/classes/class_datatableschema.html) to share the columns between tables. When a schema is assigned, the cells of each column follow the column of the same name. Setting `null` removes all columns.

### table_name
`StringName` **table_name** = `&""`
- `void set_table_name(value: StringName)`
- `StringName get_table_name()`

The name of the table, such as `Items`. Formats that name their tables use it, such as a YAML or TOML key, an XML root element or a database table. Empty: the format's default.

## Method Descriptions

### add_column
`void` **add_column**(name: `StringName`, type: `Variant.Type` = `0`, at: `int` = `-1`)

Adds a column named `name` of type `type` at the position `at` (`-1`: at the end). Its cells are absent in every row. `TYPE_NIL` makes a column that holds any [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html). A new [DataTableColumn](https://docs.godotengine.org/en/stable/classes/class_datatablecolumn.html) is added to `schema`; set its rules (range, enum, required) through `DataTableSchema.get_column()`.

Prints an error if the name is empty or already used, or if `type` is not a data type (`TYPE_OBJECT`, `TYPE_RID`, `TYPE_CALLABLE` and `TYPE_SIGNAL` are not).

### add_columns
`void` **add_columns**(columns: `Dictionary`)

Adds one column per entry of `columns`, a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) of column name and `Variant.Type`, at the end and in order, like `add_column()`. If a key is not a [String](https://docs.godotengine.org/en/stable/classes/class_string.html), a name is empty or already used, or a type is not a data type, prints an error and adds no column.

### add_row
`void` **add_row**(values: `Dictionary` = `{}`)

Adds a row at the end. `values` maps column names to values; the cells of the other columns are absent. Values are converted to the column type (text and numbers convert); a value that does not convert, and a key that is not a column, prints an error and is left out.

### add_rows
`void` **add_rows**(rows: `Dictionary[]`)

Appends one row per [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) of `rows`, like `add_row()`, and emits `rows_inserted` once.

### apply_operation

`Error` **apply_operation**(operation: `DataOperation`)

Applies `operation` (do and redo) and emits the usual signals (`cells_changed`, `rows_inserted`, `rows_removed`, `columns_changed`). The operation is checked first: on an error nothing changes. Returns `ERR_BUSY` while a background load fills the table, `ERR_ALREADY_IN_USE` if the operation is applied already. Undo it with `revert_operation()`.

### apply_to_nodes
`Error` **apply_to_nodes**(root: `Node`) const

Writes the cells of a node table back to the nodes. Each row's node is found by its `node_path` from `root`. Only present cells whose value differs from the property are set; an absent cell leaves the property unchanged, and a column the node does not have is ignored. A cell is converted to the type of the property; a resource cell is loaded from its path or created from its fields (a Dictionary); a dotted column (`material.albedo_color`) sets the field of the nested resource. A row whose node does not exist prints one warning and is skipped. Returns `ERR_INVALID_DATA` if the table has no `node_path` column.

### clear_rows
`void` **clear_rows**()

Removes every row and keeps the columns. Emits `rows_removed` if the table had rows.

### create_from_array
`DataTable` **create_from_array**(array: `Array`, schema: `DataTableSchema` = `null`, options: `SerializerOptions` = `null`) static

Creates a table from an [Array](https://docs.godotengine.org/en/stable/classes/class_array.html). A typed array of resources (`Array[Item]`, a class or a script) has one column per stored property of the class, in declaration order (without `script` and the properties of [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)); an empty typed array gives the columns and no rows. `row_name` is the name of the class. A resource-valued property is decided over all elements: if every resource in it is saved in a file, the column holds their paths; a built-in resource (a sub-resource without a path) is a Dictionary of its fields with its class under `$type`; if the property holds both, each cell keeps its own form, the path or the Dictionary. A `null` resource is an absent cell. An `Array[Dictionary]` or an untyped array is a list of records, as in `create_from_records()`.

`schema` gives the columns instead of the class: each is read from the property or key of the same name, and a missing one is an absent cell. The elements must be of a [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) class; other arrays print an error and return `null`.

`options` chooses the columns and their layout: `SerializerOptions.property_filter`, `SerializerOptions.filter_mode` and `SerializerOptions.nested_mode` select the properties, and the `text_format` argument of `save()` gives the text options of the file. `null` uses the defaults. The same filter applies to `save_array()`: CSV and INI flatten nested resources by default. A property is flattened only when all its resources are built in and of the declared class; a property that also holds resources in files, or a derived class, stays one column of paths and records.

**GDScript**
```gdscript
var items: Array[Item] = [Item.new(), Item.new()]
var table = DataTable.create_from_array(items)
table.save("user://items.csv")

# Only the price of nested items as a semicolon-separated CSV
var csv = CSV.new()
csv.delimiter = ";"
var options = SerializerOptions.new()
options.property_filter = PackedStringArray(["p:name", "p:data.price"])
var filtered = DataTable.create_from_array(items, null, options)
filtered.save("user://items.csv", null, csv)
```

**C#**
```csharp
var table = DataTable.CreateFromArray(items);
table.Save("user://items.csv");
```

### create_from_bytes
`DataTable` **create_from_bytes**(bytes: `PackedByteArray`, format: `Format`, schema: `DataTableSchema` = `null`, options: `SerializerOptions` = `null`, text_format: `Resource` = `null`) static

Like `create_from_text()`, from bytes: the database image for `FORMAT_SQLITE`, UTF-8 text for the text formats.

`text_format`: A [JSON](Class-JSON) (or [CSV](Class-CSV), [INI](Class-INI), [XML](Class-XML) or [YAML](Class-YAML)) whose properties set the text, for example [`JSON.indent`](Class-JSON#indent); `null` uses the project settings.

### create_from_nodes
`DataTable` **create_from_nodes**(root: `Node`, mode: `Node.NodeTableMode`, options: `SerializerOptions` = `null`, use_relative_paths: `bool` = `true`) static

Creates a table with one row per node of `root` that `mode` selects, in tree order. The first column `node_path` is the `key_column`: relative to `root` (`"."` for `root` itself) or absolute (then `root` must be inside the tree). The other columns are the stored properties of the nodes in the order they are first seen (without `script`), chosen and ordered by `SerializerOptions.property_filter` and `filter_mode` as in `create_from_array()`. A node without a column's property has an absent cell; a column has the type of its first present value. A resource is a Dictionary of its fields (`NESTED_DEFAULT`, `NESTED_OBJECT`), one column per field (`NESTED_FLATTEN`: `material.albedo_color`, up to 4 levels) or its path (`NESTED_PATH`; a resource without a path is an absent cell). A table has no file format yet, so the default is the object layout; `save()` and `to_text()` of a table made here write it as dotted columns when the file is CSV or TSV and `nested_mode` is default (a loaded CSV applies back with `apply_to_nodes()`). Other tables are not changed. Other objects are absent cells.

### create_from_records
`DataTable` **create_from_records**(records: `Array`) static

Creates a table from an [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) of [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) records, such as a parsed JSON, YAML or TOML array. The columns are the keys of all records, in the order they first appear. A column gets the type of its values if they all have the same type; otherwise (also for `int` and `float` values together) it holds any [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html), so every value keeps its type. Keys that are not [String](https://docs.godotengine.org/en/stable/classes/class_string.html)s (YAML and TOML can have `int` keys) become [String](https://docs.godotengine.org/en/stable/classes/class_string.html) column names. A key that a record does not have is an absent cell, so `rows` gives back the same records.

### create_from_text
`DataTable` **create_from_text**(text: `String`, format: `Format`, schema: `DataTableSchema` = `null`, options: `SerializerOptions` = `null`, text_format: `Resource` = `null`) static

Creates a table from `text` in `format`, or returns `null` and prints the error. The columns are those of the file, in order; `table_name` and `row_name` are the names found in the file.

A column of `schema` with the same name is copied into the table's schema with its type and rules, and the cells are converted to its type. Other columns get the type of their cells: one type, or `float` for `int` and `float` cells. Text cells (CSV, INI, XML) count as the type of their literal (with `SerializerOptions.infer_types`); only a text that writes back unchanged is a number or a `bool` (the texts `01234`, `+5`, `-0`, `TRUE` and `inf` stay [String](https://docs.godotengine.org/en/stable/classes/class_string.html)s, and an `inf` or `nan` needs a schema); JSON numbers that are all whole become an `int` column. A cell that does not convert is absent; a warning reports how many.

A dictionary of records (`{"sword": {...}}`) gives a first column `Key` with the dictionary keys, which becomes the schema's `DataTableSchema.key_column`. Records can be at the root or under one key (`{"Items": [...]}`); INI sections can be `[Items.0]` or `[Items/0]`; XML cells can be child elements or attributes.

`text_format`: A [JSON](Class-JSON) (or [CSV](Class-CSV), [INI](Class-INI), [XML](Class-XML) or [YAML](Class-YAML)) whose properties set the text, for example [`JSON.indent`](Class-JSON#indent); `null` uses the project settings.

**GDScript**
```gdscript
var table = DataTable.create_from_text("[{\"Id\": 1, \"Name\": \"Sword\"}]", DataTable.FORMAT_JSON)
print(table.get_cell(0, 1)) # Sword
```

**C#**
```csharp
var table = DataTable.CreateFromText("[{\"Id\": 1, \"Name\": \"Sword\"}]", DataTable.Format.Json);
GD.Print(table.GetCell(0, 1)); // Sword
```

### create_matrix
`DataTable` **create_matrix**(row_keys: `Array`, column_keys: `PackedStringArray`, type: `Variant.Type`, default: `Variant` = `null`, key_column: `StringName` = `&""`, key_type: `Variant.Type` = `TYPE_STRING`) static

Creates a table with one key column and one column per entry of `column_keys`, all of `type`. Each row is one entry of `row_keys`, and every value cell starts as `default`. `key_column` names the key column; empty means `Key`. `key_type` is `TYPE_STRING` or `TYPE_INT`; `row_keys` must convert to it.

The table has a built-in schema whose `extra_columns` is `MATCH_TEMPLATE` with `type` as the template: `set_value()` of an unknown column adds it with that type. Prints an error and returns `null` if `key_type` or `type` is not allowed, or a key does not convert.

**GDScript**
```gdscript
var levels := DataTable.create_matrix(range(1, 51), ["hp", "attack"], TYPE_INT, 0, &"Level", TYPE_INT)
```

**C#**
```csharp
var levels = DataTable.CreateMatrix(new Godot.Collections.Array { 1, 2, 3 }, new string[] { "hp", "attack" }, Variant.Type.Int, 0, "Level", Variant.Type.Int);
```

### erase_cell
`void` **erase_cell**(row: `int`, column: `int`)

Makes the cell absent: `has_cell()` returns `false` and the key is left out of `get_row()`. Does nothing if the cell is already absent.

### fill_array
`Error` **fill_array**(target: `Array`) const

Clears `target` and adds one element per row. The element type comes from the typed `target`: a class or script gives one new instance per row whose properties are set from the cells; `Array[Dictionary]` and an untyped array get one record per row (an absent cell leaves its key out).

A cell that is absent, and a property without a column, keep the default of the property. A cell is converted to the type of its property (text and whole numbers convert; the path of a resource is loaded); one that does not convert keeps the default. A column without a property is ignored. Each case prints one warning per column, not per cell.

Returns `ERR_INVALID_PARAMETER` if `target` is typed with something else than a class, a script or [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html), `ERR_LOCKED` if it is read-only, and `ERR_CANT_CREATE` if the class cannot be instantiated (not a [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html), abstract).

### find_column
`int` **find_column**(name: `StringName`) const

Returns the index of the column named `name`, or `-1`.

### find_row
`int` **find_row**(key: `Variant`) const

Returns the first row whose cell in the `DataTableSchema.key_column` of `schema` is `key` (converted to the column type), or `-1`. The first call builds an index of the keys; every change of rows, cells or columns drops it, so lookups between changes are fast, but a loop that alternates changes and lookups rebuilds it every time (it costs one pass over the rows, and a copy of the key column is kept until the next change). Prints an error if the schema has no key column or the table has no column of that name.

**Note:** Not thread-safe: the index is built inside this method. Call it once before several threads read the table.

### find_rows
`PackedInt32Array` **find_rows**(column: `int`, value: `Variant`) const

Returns the rows whose cell in `column` equals `value`, converted to the column type first. Absent cells never match.

### get_absent_cells
`PackedInt64Array` **get_absent_cells**(column: `int`) const

Returns the absent cells of `column` as a bitmap: bit `row % 64` of word `row / 64` is set if the row has no cell. Empty if all cells are present. Use it with `get_column_values()`, whose absent cells hold the default of the type.

### get_cell
`Variant` **get_cell**(row: `int`, column: `int`) const

Returns the value of the cell, or `null` if it is absent. Use `has_cell()` to tell an absent cell from a `null` value in a column without a fixed type.

### get_column_count
`int` **get_column_count**() const

Returns the number of columns, the number of columns of `schema`.

### get_column_name
`StringName` **get_column_name**(column: `int`) const

Returns the name of the column, the `DataTableColumn.name` of its column.

### get_column_type
`Variant.Type` **get_column_type**(column: `int`) const

Returns the type of the column. `TYPE_NIL` means the column holds any [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html).

### get_column_types
`Dictionary` **get_column_types**() const

Returns the columns as a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) of column name and `Variant.Type`, in column order. The short form of `columns`, the same shape as `add_columns()` takes.

### get_column_values
`Variant` **get_column_values**(column: `int`) const

Returns the cells of `column` as one array: a [PackedInt64Array](https://docs.godotengine.org/en/stable/classes/class_packedint64array.html) for an `int` column, a [PackedFloat64Array](https://docs.godotengine.org/en/stable/classes/class_packedfloat64array.html) for a `float` column, a [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) for a [String](https://docs.godotengine.org/en/stable/classes/class_string.html) column, a [PackedByteArray](https://docs.godotengine.org/en/stable/classes/class_packedbytearray.html) of `0` and `1` for a `bool` column, and an [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) for any other column. Absent cells hold the default value of the type (`0`, `""`, `null`).

For a table in memory, a numeric or `bool` column is shared with the table until the next change of the column: that change copies the column once while you still hold the returned array. A text column is decoded into a new [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) (an [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) of [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html) for a [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html) column), and an [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) column is always a copy.

### get_file_table_names
`PackedStringArray` **get_file_table_names**(path: `String`) static

Returns the names of the tables in the file at `path`: the tables of an INI file in file order, the tables of a SQLite database by name. In INI, every section prefix before `.` or `/` is a table (`[Audiobus.Master]` and `[Audiobus.Music]` are the table `Audiobus`), and a section without a separator is a table with one row (`[Window](https://docs.godotengine.org/en/stable/classes/class_window.html)`). Set `table_name` to one of them before `load()`. Returns an empty array for a format with one table per file, or if the file cannot be read.

```gdscript
var names := DataTable.get_file_table_names("user://audio.ini") # ["Audiobus", "Window"]
var buses := DataTable.new()
buses.table_name = &"Audiobus"
buses.load("user://audio.ini")
print(buses.get_value("Music", &"volume_db"))
```

### get_format_issue
`String` **get_format_issue**(format: `Format`) const

Returns an empty [String](https://docs.godotengine.org/en/stable/classes/class_string.html) if the table fits `format`; otherwise why not: the format has no codec in this build, or a column is nested ([Array](https://docs.godotengine.org/en/stable/classes/class_array.html), [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html)) and the format is flat (CSV, XML, SQLite store such cells as text), e.g. `column 'stats' is nested, CSV is flat`; a column name that is no XML name (`Max HP`; it is written escaped); or the first column `Key` is the key column and a row has no `Key` or a repeated one, so the table cannot be written as a dictionary of records (JSON, YAML, TOML, INI).

### get_row
`Dictionary` **get_row**(row: `int`) const

Returns the present cells of the row as a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) of column names ([String](https://docs.godotengine.org/en/stable/classes/class_string.html)) and values, in column order. Absent cells are left out.

### get_row_count
`int` **get_row_count**() const

Returns the number of rows.

### get_sorted_rows
`PackedInt32Array` **get_sorted_rows**(column: `int`, order: `SortOrder` = `0`) const

Returns the row indices in the order of the cells of `column`, without changing the data. The order is the one of `sort_rows()`: stable, absent cells last in both orders. [DataTableGrid](https://docs.godotengine.org/en/stable/classes/class_datatablegrid.html) uses it to sort its view.

### get_value
`Variant` **get_value**(row_key: `Variant`, column: `StringName`, default: `Variant` = `null`) const

Returns the cell of the row with key `row_key` in the column named `column`. `row_key` is converted to the key type, so `3` and `"3"` find the same row when the key is an `int`. Returns `default` if there is no such row, no such column or the cell is absent.

If several rows have the same key, the first one is used. The first call builds the key index (`find_row()`); later calls are fast until the next change.

**GDScript**
```gdscript
var factor: float = armor.get_value("Fire", &"Plate")
```

**C#**
```csharp
double factor = armor.GetValue("Fire", "Plate").AsDouble();
```

### has_cell
`bool` **has_cell**(row: `int`, column: `int`) const

Returns `true` if the cell is present, `false` if it is absent.

### has_value
`bool` **has_value**(row_key: `Variant`, column: `StringName`) const

Returns `true` if the row with key `row_key` has a present cell in `column`. Use it to tell an absent cell from a value that is `null`.

### insert_row
`void` **insert_row**(at: `int`, values: `Dictionary` = `{}`)

Inserts a row at `at` (up to `get_row_count()`) with the cells in `values`, like `add_row()`. The rows at and after `at` move down. A source that adds rows only at its end (a localization catalog, a database table in the editor) refuses other rows and changes nothing.

### insert_rows
`void` **insert_rows**(at: `int`, rows: `Dictionary[]`)

Inserts one row per [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) of `rows` at `at` (up to `get_row_count()`), like `insert_row()`, and emits `rows_inserted` once. The rows at and after `at` move down.

### load
`Error` **load**(path: `String`, options: `SerializerOptions` = `null`, text_format: `Resource` = `null`)

Replaces the columns and rows with the table of the file at `path`, in the format of its extension (`.json`, `.csv`, `.tsv`, `.ini`, `.cfg`, `.xml`, `.yaml`, `.yml`, `.toml`, `.db`, `.sqlite`). The current `schema` gives the types of the columns with the same name, as in `create_from_text()`; the table then has its own schema. `table_name` selects the table of a file with several (SQLite). On an error the table stays unchanged.

`text_format`: A [JSON](Class-JSON) (or [CSV](Class-CSV), [INI](Class-INI), [XML](Class-XML) or [YAML](Class-YAML)) whose properties set the text, for example [`JSON.indent`](Class-JSON#indent); `null` uses the project settings.

### load_array
`Error` **load_array**(path: `String`, target: `Array`, options: `SerializerOptions` = `null`, validation: `DataTableValidation` = `null`, text_format: `Resource` = `null`) static

Reads the file at `path` into `target`, as `load_table()` followed by `fill_array()`, but for a typed array of your own classes without building the table: each row becomes an element while the file is read. `target` is cleared only if the file reads. For `Array[Dictionary]` and untyped arrays the cell types are inferred like in `load_table()`.

A column is matched to a stored property of the element class by name (`@export` in GDScript, `[Export]` in C#). Values are written with the setter of the property, so setters and `_set()` run. Integer properties with an enum (an enum hint or an enum type) also read the name of a member, in any spelling (`"TWO_HANDED"`, `"two handed"`), or its number.

A column without a property, a property without a column and a cell that does not convert are not errors: they are reported once per column, as a warning, or as `DataTableValidation.ISSUE_KIND_UNKNOWN_COLUMN`, `DataTableValidation.ISSUE_KIND_MISSING_COLUMN` and `DataTableValidation.ISSUE_KIND_TYPE_MISMATCH` in `validation` if you pass one. `validation` is ignored when `target` is an `Array[Dictionary]` or untyped: records have no properties to compare with. A property that rejects a value (a typed array, a resource of another class, a setter that keeps the old value of another type) counts as a cell that does not convert; a setter that only adjusts the value (a clamp) is accepted. Enum names are matched without case, spaces, underscores and dashes; if two names of one enum are the same after that, the first one is used and a warning is printed. Use [DataTableArrayIndex](Class-DataTableArrayIndex) to find the loaded elements by a key.

```gdscript
var validation := DataTableValidation.new()
DataTable.load_array("user://items.csv", items, null, validation)
for i in validation.get_issue_count():
    print(validation.get_issue_message(i))
```

`text_format`: A [JSON](Class-JSON) (or [CSV](Class-CSV), [INI](Class-INI), [XML](Class-XML) or [YAML](Class-YAML)) whose properties set the text, for example [`JSON.indent`](Class-JSON#indent); `null` uses the project settings.

### load_table
`DataTable` **load_table**(path: `String`, schema: `DataTableSchema` = `null`, options: `SerializerOptions` = `null`, text_format: `Resource` = `null`) static

Returns a new table loaded with `load()` from `path`, with the types of `schema`, or `null` on an error. The file is read directly, never through the [ResourceLoader](https://docs.godotengine.org/en/stable/classes/class_resourceloader.html) and its cache, so a `.csv` that is also loaded as a [CSV](https://docs.godotengine.org/en/stable/classes/class_csv.html) stays a [CSV](https://docs.godotengine.org/en/stable/classes/class_csv.html) there. Use this (or `create_from_text()`) to read a data file as a table; the loader returns a `DataTable` only for `.tres` and `.res`.

`text_format`: A [JSON](Class-JSON) (or [CSV](Class-CSV), [INI](Class-INI), [XML](Class-XML) or [YAML](Class-YAML)) whose properties set the text, for example [`JSON.indent`](Class-JSON#indent); `null` uses the project settings.

### remove_column
`void` **remove_column**(column: `int`)

Removes the column and its cells, and its column from `schema`.

### remove_rows
`void` **remove_rows**(at: `int`, count: `int` = `1`)

Removes `count` rows starting at `at`. Prints an error if a row is out of range.

### rename_column
`void` **rename_column**(column: `int`, name: `StringName`)

Renames the column (its column in `schema`). Prints an error if the name is empty or used by another column.

### revert_operation

`Error` **revert_operation**(operation: `DataOperation`)

Undoes `operation`, which must be the last operation applied to this table (LIFO). Returns `ERR_INVALID_DATA` if the row or column count changed since it was applied, `ERR_DOES_NOT_EXIST` if it is not applied, and `ERR_BUSY` while a background load fills the table. Emits the same signals as the edit.

### save
`Error` **save**(path: `String`, options: `SerializerOptions` = `null`, text_format: `Resource` = `null`) const

Writes the table to `path` in the format of its extension, as `to_text()` or `to_bytes()`. A `.tsv` file uses tabs. SQLite writes into the database at `path`: `SerializerOptions.sqlite_mode` replaces the table `table_name` or appends to it; other tables stay. To save a table as a resource, use `ResourceSaver.save()` with `.tres` or `.res`.

`text_format`: A [JSON](Class-JSON) (or [CSV](Class-CSV), [INI](Class-INI), [XML](Class-XML) or [YAML](Class-YAML)) whose properties set the text, for example [`JSON.indent`](Class-JSON#indent); `null` uses the project settings.

### save_array
`Error` **save_array**(array: `Array`, path: `String`, options: `SerializerOptions` = `null`, text_format: `Resource` = `null`) static

Writes `array` to `path` in the format of its extension, as `create_from_array()` followed by `save()`, but without building the table: the codec reads the cells from the elements. The columns are those of `create_from_array()`.

`text_format`: A [JSON](Class-JSON) (or [CSV](Class-CSV), [INI](Class-INI), [XML](Class-XML) or [YAML](Class-YAML)) whose properties set the text, for example [`JSON.indent`](Class-JSON#indent); `null` uses the project settings.

### set_cell
`void` **set_cell**(row: `int`, column: `int`, value: `Variant`)

Sets the cell to `value`, converted to the column type (for example the text `"42"` or the float `42.0` in an `int` column; any value becomes text in a [String](https://docs.godotengine.org/en/stable/classes/class_string.html) column). Prints an error and keeps the cell if the value does not convert. To make a cell absent, use `erase_cell()`.

### set_column_type
`DataTableValidation` **set_column_type**(column: `int`, type: `Variant.Type`)

Changes the type of the column and converts its cells (text and numbers convert, as when a cell is set). Cells that do not convert become absent; the returned [DataTableValidation](https://docs.godotengine.org/en/stable/classes/class_datatablevalidation.html) lists them as `DataTableValidation.ISSUE_KIND_TYPE_MISMATCH` with their row and column, so they can be shown or undone.

### set_column_values
`Error` **set_column_values**(column: `int`, values: `Variant`, absent: `PackedInt64Array` = `PackedInt64Array()`)

Replaces all cells of `column` with `values`, without a `Dictionary` per row. The array has the type `get_column_values()` returns for the column: `PackedInt64Array` for an `int` column, `PackedFloat64Array` for `float`, `PackedByteArray` of `0` and `1` for `bool`, `PackedStringArray` for `String` and `Array` for any other column. `absent` is a bitmap as `get_absent_cells()` returns it: a set bit makes that cell absent. A table without rows takes its rows from the array (the other columns get absent cells); else the array must have one value per row. Returns `ERR_INVALID_PARAMETER` for a wrong array type and `ERR_PARAMETER_RANGE_ERROR` for a wrong size.

```gdscript
var table := DataTable.new()
table.add_column("id", TYPE_INT)
table.add_column("name", TYPE_STRING)
table.set_column_values(0, PackedInt64Array([1, 2, 3]))
table.set_column_values(1, PackedStringArray(["a", "", "c"]), PackedInt64Array([2])) # row 1 has no name
```

### set_row
`void` **set_row**(row: `int`, values: `Dictionary`)

Replaces the cells of the row with `values`: the cells of columns that `values` does not have become absent.

### set_value
`void` **set_value**(row_key: `Variant`, column: `StringName`, value: `Variant`)

Sets the cell of the row with key `row_key` in the column `column`. `row_key` is converted to the key type. If no row has the key, a row is added with that key. If `column` does not exist, it is added with the template type when the table is a matrix (see `create_matrix()`); otherwise prints an error and changes nothing.

**GDScript**
```gdscript
levels.set_value(10, &"hp", 420)
```

**C#**
```csharp
levels.SetValue(10, "hp", 420);
```

### sort_rows
`void` **sort_rows**(column: `int`, order: `SortOrder` = `0`)

Sorts the rows by the cells of `column`. The sort is stable: rows with equal cells keep their order. Absent cells come last in both orders. In a column without a fixed type, values of different types are ordered by type.

This changes the data. To show the rows in another order without changing them, use `get_sorted_rows()`.

### to_bytes
`PackedByteArray` **to_bytes**(format: `Format`, options: `SerializerOptions` = `null`, text_format: `Resource` = `null`) const

Returns the table in `format` as bytes: the database image for `FORMAT_SQLITE`, the text of `to_text()` as UTF-8 for the text formats.

`text_format`: A [JSON](Class-JSON) (or [CSV](Class-CSV), [INI](Class-INI), [XML](Class-XML) or [YAML](Class-YAML)) whose properties set the text, for example [`JSON.indent`](Class-JSON#indent); `null` uses the project settings.

### to_text
`String` **to_text**(format: `Format`, options: `SerializerOptions` = `null`, text_format: `Resource` = `null`) const

Returns the table in `format`. The text is canonical: no comments, the order of `options` and the indent of `text_format`. Absent cells are left out (an empty CSV field, `NULL` in SQLite); an empty text in CSV is `""`. Cells of other types than `bool`, `int`, `float`, [String](https://docs.godotengine.org/en/stable/classes/class_string.html), [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) and [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) are written as Godot Variant text (e.g. `Vector2(1, 2)`); read back with a schema, a table is restored exactly, with these limits: a `float` is written with the shortest text that reads back as the same number (CSV, INI and XML also keep `inf` and `nan`, CSV and XML `-0.0`; JSON writes `-0.0` as `0.0` and `nan` as `null`; numbers below about `1e-307` are not exact); a table with a repeated or absent `Key` cannot be written as a dictionary of records (error); CSV and XML are flat, see `get_format_issue()`. In XML, characters that are not allowed in a name are written as `_xHHHH_` (`Max HP` is `Max_x0020_HP`) and read back.

The shapes: JSON a list of records (under `table_name` with [`JSON.root_key`](Class-JSON#root_key)); CSV a header and one line per row; INI one section per row (`[Items.0]`, separator [`INI.list_separator`](Class-INI#list_separator)); XML `<Items><Item><Id>1</Id>...` or attributes ([`XML.cell_style`](Class-XML#cell_style)); YAML `Items:` with a list; TOML `[[Items]]`; SQLite a `CREATE TABLE` and one `INSERT` per row. A table whose first column is `Key` and the schema's key column is written as a dictionary of records in JSON, YAML, TOML and INI (`[Items.sword]`); CSV, XML and SQLite keep `Key` as a normal column. Without `table_name`, the list is `Rows`, without `row_name` the XML row is `Row`.

`text_format`: A [JSON](Class-JSON) (or [CSV](Class-CSV), [INI](Class-INI), [XML](Class-XML) or [YAML](Class-YAML)) whose properties set the text, for example [`JSON.indent`](Class-JSON#indent); `null` uses the project settings.

**GDScript**
```gdscript
var table = DataTable.load_table("res://data/items.yaml")
table.save("user://items.toml")
print(table.to_text(DataTable.FORMAT_CSV))
```

**C#**
```csharp
var table = DataTable.LoadTable("res://data/items.yaml");
table.Save("user://items.toml");
GD.Print(table.ToText(DataTable.Format.Csv));
```

### validate
`DataTableValidation` **validate**(options: `DataTableValidationOptions` = `null`) const

Validates the rows against the rules of `schema` (required columns, unique values, ranges, enums, patterns) and returns every issue with its row. See `DataTableSchema.validate()`. If `DataTableSchema.key_column` is set, a row without a key is an `DataTableValidation.ISSUE_KIND_EMPTY_REQUIRED` issue and a repeated key a `DataTableValidation.ISSUE_KIND_DUPLICATE_KEY` issue, also when the column is not marked unique.

## Example

**GDScript**
```gdscript
var table = DataTable.new()
table.table_name = &"Units"
table.add_columns({ &"id": TYPE_INT, &"name": TYPE_STRING, &"hp": TYPE_INT })
table.rows = [
	{ "id": 1, "name": "Archer", "hp": 40 },
	{ "id": 2, "name": "Knight" }, # hp is absent.
]
table.add_row({ "id": 3, "name": "Mage", "hp": 30 })
table.set_cell(1, table.find_column(&"hp"), 55)

table.schema.key_column = &"id"
print(table.get_row(table.find_row(3))["name"]) # Mage
var hp_values = table.get_column_values(table.find_column(&"hp")) # PackedInt64Array(40, 55, 30)
table.rows_inserted.connect(func(row, count): print("%d rows inserted at %d" % [count, row]))
```

**C#**
```csharp
var table = new DataTable { TableName = "Units" };
table.AddColumns(new Godot.Collections.Dictionary
{
	{ "id", (int)Variant.Type.Int },
	{ "name", (int)Variant.Type.String },
	{ "hp", (int)Variant.Type.Int },
});
table.AddRows(new Godot.Collections.Array<Godot.Collections.Dictionary>
{
	new() { { "id", 1 }, { "name", "Archer" }, { "hp", 40 } },
	new() { { "id", 2 }, { "name", "Knight" } }, // hp is absent.
});
table.AddRow(new Godot.Collections.Dictionary { { "id", 3 }, { "name", "Mage" }, { "hp", 30 } });
table.SetCell(1, table.FindColumn("hp"), 55);

table.Schema.KeyColumn = "id";
GD.Print(table.GetRow(table.FindRow(3))["name"]); // Mage
long[] hpValues = table.GetColumnValues(table.FindColumn("hp")).AsInt64Array(); // [40, 55, 30]
table.RowsInserted += (row, count) => GD.Print($"{count} rows inserted at {row}");
```

## Guides

- [Data File Inspector](Data-File-Inspector)
- [Data grid](Data-Table-Grid)
- [Data tables](Data-Tables)
- [Files, formats and loading](Files-Formats-And-Loading)
- [Packed Array Views](Packed-Array-Views)
- [Subtitles dock](Subtitles-Dock)
