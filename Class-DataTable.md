# DataTable

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#478](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/478) [!494](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/494) [#879](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/879)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

A table of typed columns described by a [DataLayout](Class-DataLayout), stored column by column.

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
&emsp;6.3\. [layout](#layout)<br>
&emsp;6.4\. [row_name](#row_name)<br>
&emsp;6.5\. [rows](#rows)<br>
&emsp;6.6\. [table_name](#table_name)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [add_column](#add_column)<br>
&emsp;7.2\. [add_columns](#add_columns)<br>
&emsp;7.3\. [add_row](#add_row)<br>
&emsp;7.4\. [add_rows](#add_rows)<br>
&emsp;7.5\. [apply_operation](#apply_operation)<br>
&emsp;7.6\. [clear_rows](#clear_rows)<br>
&emsp;7.7\. [create_from_array](#create_from_array)<br>
&emsp;7.8\. [create_from_records](#create_from_records)<br>
&emsp;7.9\. [create_matrix](#create_matrix)<br>
&emsp;7.10\. [erase_cell](#erase_cell)<br>
&emsp;7.11\. [fill_array](#fill_array)<br>
&emsp;7.12\. [find_column](#find_column)<br>
&emsp;7.13\. [find_row](#find_row)<br>
&emsp;7.14\. [find_rows](#find_rows)<br>
&emsp;7.15\. [get_absent_cells](#get_absent_cells)<br>
&emsp;7.16\. [get_cell](#get_cell)<br>
&emsp;7.17\. [get_column_count](#get_column_count)<br>
&emsp;7.18\. [get_column_name](#get_column_name)<br>
&emsp;7.19\. [get_column_type](#get_column_type)<br>
&emsp;7.20\. [get_column_types](#get_column_types)<br>
&emsp;7.21\. [get_column_values](#get_column_values)<br>
&emsp;7.22\. [get_row](#get_row)<br>
&emsp;7.23\. [get_row_count](#get_row_count)<br>
&emsp;7.24\. [get_sorted_rows](#get_sorted_rows)<br>
&emsp;7.25\. [get_value](#get_value)<br>
&emsp;7.26\. [has_cell](#has_cell)<br>
&emsp;7.27\. [has_value](#has_value)<br>
&emsp;7.28\. [insert_row](#insert_row)<br>
&emsp;7.29\. [insert_rows](#insert_rows)<br>
&emsp;7.30\. [remove_column](#remove_column)<br>
&emsp;7.31\. [remove_rows](#remove_rows)<br>
&emsp;7.32\. [rename_column](#rename_column)<br>
&emsp;7.33\. [revert_operation](#revert_operation)<br>
&emsp;7.34\. [set_cell](#set_cell)<br>
&emsp;7.35\. [set_column_type](#set_column_type)<br>
&emsp;7.36\. [set_column_values](#set_column_values)<br>
&emsp;7.37\. [set_row](#set_row)<br>
&emsp;7.38\. [set_value](#set_value)<br>
&emsp;7.39\. [sort_rows](#sort_rows)<br>
&emsp;7.40\. [validate](#validate)<br>
8\. [Example](#example)<br>
9\. [Guides](#guides)
<!-- /toc -->

## Description

A `DataTable` holds rows and columns of data, for example the items of a game, the rows of a [CSV](Class-CSV) file or the records of a JSON array. Each column is a [DataLayoutColumn](Class-DataLayoutColumn) of `layout`: its name and its `Variant.Type`. Cells are converted to the column type when they are set: text and numbers convert, as `"42"` or `42.0` in an `int` column, and any value becomes text in a [String](https://docs.godotengine.org/en/stable/classes/class_string.html) column.

Cells are stored per column (Structure of Arrays): an `int`, `float` or `bool` column is one packed array, a [String](https://docs.godotengine.org/en/stable/classes/class_string.html) or [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html) column is one block of UTF-8 text plus a 4-byte offset per row (the storage of [LocalizationCatalog](Class-LocalizationCatalog)), any other type (and a column without a fixed type, `TYPE_NIL`) is an [Array](Class-Array). `get_column_values()` returns a numeric column without copying it, for fast reads in games.

**Performance:** a text cell costs its UTF-8 bytes plus 4 bytes instead of a [String](https://docs.godotengine.org/en/stable/classes/class_string.html) of 4 bytes per character with its own allocation (about a quarter of the memory for 40 characters of Latin text). Reading a text cell decodes it into a new [String](https://docs.godotengine.org/en/stable/classes/class_string.html); reading a [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html) cell also interns it, so read a [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html) column once and keep the values when you look them up often.

A row does not need to have every cell. A cell that is not set is absent: `has_cell()` returns `false`, `get_cell()` returns `null`, and `get_row()` and `rows` leave its key out. So records with optional keys keep their shape in a round trip, and `null` stays a value of its own in a column without a fixed type.

A `.gdtable` file (the binary table format) is a `DataTable` resource: `load()` and `ResourceLoader.load()` return the table, `ResourceSaver.save()` writes it, and the FileSystem dock lists it and opens it as a table.

**Signals:** every change emits one of `cells_changed`, `rows_inserted`, `rows_removed` or `columns_changed`, and then `Resource.changed`. A view connects to the specific signals to update only what changed.

**Columns and layout:** a new table has no `layout` (`null`); the first column (`add_column()`, `add_columns()` or `columns`) creates the table's own layout. Assign a saved [DataLayout](Class-DataLayout) to share the columns between tables. Changing the columns (through `columns` or the layout: adding, removing or retyping a [DataLayoutColumn](Class-DataLayoutColumn)) updates the table: cells follow their column, or a column of the same name.

**Conversion:** `create_from_records()` and `rows` convert from and to an [Array](Class-Array) of [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) records. `create_from_array()` and `fill_array()` do the same for a typed array of resources (`Array[Item]`).

A table with a key column can be a lookup table: `get_value()` and `set_value()` read and write a cell by its row key and column name. See [Data Tables: Row header and matrix tables](Data-Tables#row-header-and-matrix-tables).

Up to 0.3.2, the class also wrote and read files (`save()`, `load_table()`, `to_text()`) and had a schema. How to change old code: [Migrate From 0.3.2 To 0.3.3](Migrate-From-0.3.2-To-0.3.3#data-tables).

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.3.0 | `DataLayoutColumn[]` | [columns](#columns) | `[]` |
| 0.3.0 | `StringName` | [key_column](#key_column) |  |
| 0.3.3 | `DataLayout` | [layout](#layout) |  |
| 0.3.0 | `StringName` | [row_name](#row_name) | `&""` |
| 0.3.0 | `Dictionary[]` | [rows](#rows) |  |
| 0.3.0 | `StringName` | [table_name](#table_name) | `&""` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.3.0 | `void` | [add_column](#add_column)(name: `StringName`, type: `Variant.Type` = `0`, at: `int` = `-1`) |
| 0.3.0 | `void` | [add_columns](#add_columns)(columns: `Dictionary`) |
| 0.3.0 | `void` | [add_row](#add_row)(values: `Dictionary` = `{}`) |
| 0.3.0 | `void` | [add_rows](#add_rows)(rows: `Dictionary[]`) |
| 0.3.0 | `Error` | [apply_operation](#apply_operation)(operation: `DataOperation`) |
| 0.3.0 | `void` | [clear_rows](#clear_rows)() |
| 0.3.0 | `DataTable` | [create_from_array](#create_from_array)(array: `Array`, layout: `DataLayout` = `null`, options: `DataMapperOptions` = `null`) static |
| 0.3.0 | `DataTable` | [create_from_records](#create_from_records)(records: `Array`) static |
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
| 0.3.0 | `Dictionary` | [get_row](#get_row)(row: `int`) const |
| 0.3.0 | `int` | [get_row_count](#get_row_count)() const |
| 0.3.0 | `PackedInt32Array` | [get_sorted_rows](#get_sorted_rows)(column: `int`, order: `SortOrder` = `0`) const |
| 0.3.0 | `Variant` | [get_value](#get_value)(row_key: `Variant`, column: `StringName`, default: `Variant` = `null`) const |
| 0.3.0 | `bool` | [has_cell](#has_cell)(row: `int`, column: `int`) const |
| 0.3.0 | `bool` | [has_value](#has_value)(row_key: `Variant`, column: `StringName`) const |
| 0.3.0 | `void` | [insert_row](#insert_row)(at: `int`, values: `Dictionary` = `{}`) |
| 0.3.0 | `void` | [insert_rows](#insert_rows)(at: `int`, rows: `Dictionary[]`) |
| 0.3.0 | `void` | [remove_column](#remove_column)(column: `int`) |
| 0.3.0 | `void` | [remove_rows](#remove_rows)(at: `int`, count: `int` = `1`) |
| 0.3.0 | `void` | [rename_column](#rename_column)(column: `int`, name: `StringName`) |
| 0.3.0 | `Error` | [revert_operation](#revert_operation)(operation: `DataOperation`) |
| 0.3.0 | `void` | [set_cell](#set_cell)(row: `int`, column: `int`, value: `Variant`) |
| 0.3.0 | `DataResult` | [set_column_type](#set_column_type)(column: `int`, type: `Variant.Type`) |
| 0.3.0 | `Error` | [set_column_values](#set_column_values)(column: `int`, values: `Variant`, absent: `PackedInt64Array` = `PackedInt64Array()`) |
| 0.3.0 | `void` | [set_row](#set_row)(row: `int`, values: `Dictionary`) |
| 0.3.0 | `void` | [set_value](#set_value)(row_key: `Variant`, column: `StringName`, value: `Variant`) |
| 0.3.0 | `void` | [sort_rows](#sort_rows)(column: `int`, order: `SortOrder` = `0`) |
| 0.3.0 | `DataResult` | [validate](#validate)() const |

## Signals

### cells_changed(row: `int`, column: `int`, row_count: `int`, column_count: `int`)

Emitted when the cells of a block changed (set, erased or reordered): `row_count` rows from `row` and `column_count` columns from `column`.

### columns_changed()

Emitted when a column was added, removed, renamed or retyped, or when `layout` changed. The cells of every row may have moved.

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
| 0.3.0 | `FORMAT_BINARY` | 6 | Binary table file `.gdtable`: a header with the columns and their types, then the cells row by row or column by column. Read it row by row with [DataTableReader](Class-DataTableReader). |
| 0.3.0 | `FORMAT_SQLITE` | 7 | SQLite: a table of a database (`.db`, `.sqlite`); as text an SQL script (module `sqlite`). |
| 0.3.0 | `FORMAT_MAX` | 8 | The number of formats. |

## Property Descriptions

### columns
`DataLayoutColumn[]` **columns** = `[]`
- `void set_columns(value: DataLayoutColumn[])`
- `DataLayoutColumn[] get_columns()`

The columns of the table, in order: the `DataLayout.columns` of `layout`. Setting them prints an error and changes nothing if an entry is `null` or two columns have the same name; otherwise it sets the columns of the layout (creating the table's own layout if it has none); cells of a column that stays, or of a column with the same name, are kept and converted. The getter returns a copy of the list, so change it and assign it back.

**Note:** Not saved on its own: the columns are saved with `layout`.

### key_column
`StringName` **key_column**
- `void set_key_column(value: StringName)`
- `StringName get_key_column()`

The column whose cells are the row keys: `find_row()`, `get_value()` and the row header of [DataTableGrid](Class-DataTableGrid) use it, and keyed formats write it as a dictionary of records. A proxy to `DataLayout.key_column` of `layout`: without a layout the table's own layout is created, and a saved layout shared with other tables is duplicated first, so the other tables do not change. Only [String](https://docs.godotengine.org/en/stable/classes/class_string.html), [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html), `int` and untyped columns can be key columns; an unknown column or another type prints an error. Empty: no key column. `rename_column()` keeps it on the renamed column.

### layout
`DataLayout` **layout**
- `void set_layout(value: DataLayout)`
- `DataLayout get_layout()`

The columns of the table: one [DataLayoutColumn](Class-DataLayoutColumn) per column, in column order. `null` in a new table: the first `add_column()` (or `create_from_records()`) creates the table's own layout. Assign a saved [DataLayout](Class-DataLayout) to share the columns between tables. When a layout is assigned, the cells of each column follow the column of the same name. Setting `null` removes all columns.

### row_name
`StringName` **row_name** = `&""`
- `void set_row_name(value: StringName)`
- `StringName get_row_name()`

The name of one row, such as `Item`. `create_from_array()` sets it to the name of the class. A `.gdtable` file does not keep it: it is empty after loading.

### rows
`Dictionary[]` **rows**
- `void set_rows(value: Dictionary[])`
- `Dictionary[] get_rows()`

Every row as a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) of column name and value, in row order; absent cells are left out. Setting it replaces all rows, like `clear_rows()` and then `add_rows()`; it is not atomic: if a row has a value that does not convert, an error is printed and that cell stays absent, and a row key that is not a column is ignored. For scripts: the cells are stored per column, so reading this property builds every record.

### table_name
`StringName` **table_name** = `&""`
- `void set_table_name(value: StringName)`
- `StringName get_table_name()`

The name of the table, such as `Items`. Formats that name their tables use it, such as a YAML or TOML key, an XML root element, an INI section prefix or a database table. Empty: the format's default.

## Method Descriptions

### add_column
`void` **add_column**(name: `StringName`, type: `Variant.Type` = `0`, at: `int` = `-1`)

Adds a column named `name` of type `type` at the position `at` (`-1`: at the end). Its cells are absent in every row. `TYPE_NIL` makes a column that holds any [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html). A new [DataLayoutColumn](Class-DataLayoutColumn) is added to `layout`; set its kind (enum, resource path) through `DataLayout.get_column()`.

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

Applies `operation` (do and redo) and emits the usual signals (`cells_changed`, `rows_inserted`, `rows_removed`, `columns_changed`). The operation is checked first: on an error nothing changes. Returns `ERR_BUSY` while a background load fills the table (see `DataTableContainer.load_table()`), `ERR_ALREADY_IN_USE` if the operation is applied already. Undo it with `revert_operation()`.

### clear_rows
`void` **clear_rows**()

Removes every row and keeps the columns. Emits `rows_removed` if the table had rows.

### create_from_array
`DataTable` **create_from_array**(array: `Array`, layout: `DataLayout` = `null`, options: `DataMapperOptions` = `null`) static

Creates a table from an [Array](Class-Array). A typed array of resources (`Array[Item]`, a class or a script) has one column per stored property of the class, in declaration order (without `script` and the properties of [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)); an empty typed array gives the columns and no rows. `row_name` is the name of the class. A resource-valued property is decided over all elements: if every resource in it is saved in a file, the column holds their paths; a built-in resource (a sub-resource without a path) is a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) of its fields with its class under `$type`; if the property holds both, each cell keeps its own form, the path or the [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html). A `null` resource is an absent cell. An `Array[Dictionary]` or an untyped array is a list of records, as in `create_from_records()`.

The columns have the property names in snake_case (`ItemName` of a C# class is the column `item_name`), or in the case of `DataMapperOptions.name_case`.

`layout` gives the columns instead of the class: each is read from the property of the same name in any name case, or from the key of the same name, and a missing one is an absent cell. The elements must be of a [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) class; other arrays print an error and return `null`.

`options` chooses the columns: `DataMapperOptions.selection` selects the properties, in any name case, and `DataMapperOptions.name_case` gives the case of the column names. `null` uses the Project Settings.

**GDScript**
```gdscript
var items: Array[Item] = [Item.new(), Item.new()]
var table = DataTable.create_from_array(items)

# Only the properties name and price
var options = DataMapperOptions.new()
options.selection = PropertySelection.new()
options.selection.properties = PackedStringArray(["name", "price"])
var filtered = DataTable.create_from_array(items, null, options)
```

**C#**
```csharp
var table = DataTable.CreateFromArray(items);
```

### create_from_records
`DataTable` **create_from_records**(records: `Array`) static

Creates a table from an [Array](Class-Array) of [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) records, such as a parsed JSON, YAML or TOML array. The columns are the keys of all records, in the order they first appear. A column gets the type of its values if they all have the same type; otherwise (also for `int` and `float` values together) it holds any [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html), so every value keeps its type. Keys that are not [String](https://docs.godotengine.org/en/stable/classes/class_string.html)s (YAML and TOML can have `int` keys) become [String](https://docs.godotengine.org/en/stable/classes/class_string.html) column names. A key that a record does not have is an absent cell, so `rows` gives back the same records.

### create_matrix
`DataTable` **create_matrix**(row_keys: `Array`, column_keys: `PackedStringArray`, type: `Variant.Type`, default: `Variant` = `null`, key_column: `StringName` = `&""`, key_type: `Variant.Type` = `4`) static

Creates a matrix table: a `key_column` named `key_column` (`Key` if empty) of `key_type` with one row per entry of `row_keys`, and one column of `type` per entry of `column_keys`. Every cell is `default`, or absent if it is `null`. `set_value()` adds an unknown column with the type `type`. `key_type` must be `TYPE_STRING` or `TYPE_INT`; otherwise an error is printed and `null` is returned.

**GDScript**
```gdscript
var levels := DataTable.create_matrix(range(1, 51), ["hp", "attack"], TYPE_INT, 0, &"Level", TYPE_INT)
levels.set_value(10, &"hp", 420)
```

**C#**
```csharp
var levels = DataTable.CreateMatrix(new Godot.Collections.Array { 1, 2, 3 }, ["hp", "attack"], Variant.Type.Int, 0, "Level", Variant.Type.Int);
levels.SetValue(2, "hp", 420);
```

### erase_cell
`void` **erase_cell**(row: `int`, column: `int`)

Makes the cell absent: `has_cell()` returns `false` and the key is left out of `get_row()`. Does nothing if the cell is already absent.

### fill_array
`Error` **fill_array**(target: `Array`) const

Clears `target` and adds one element per row. The element type comes from the typed `target`: a class or script gives one new instance per row whose properties are set from the cells (the column `item_name` sets `item_name` or `ItemName`); `Array[Dictionary]` and an untyped array get one record per row (an absent cell leaves its key out).

A cell that is absent, and a property without a column, keep the default of the property. A cell is converted to the type of its property (text and whole numbers convert; the path of a resource is loaded); one that does not convert keeps the default. A column without a property is ignored. Each case prints one warning per column, not per cell.

Returns `ERR_INVALID_PARAMETER` if `target` is typed with something else than a class, a script or [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html), `ERR_LOCKED` if it is read-only, and `ERR_CANT_CREATE` if the class cannot be instantiated (not a [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html), abstract).

### find_column
`int` **find_column**(name: `StringName`) const

Returns the index of the column named `name`, or `-1`.

### find_row
`int` **find_row**(key: `Variant`) const

Returns the first row whose cell in the `key_column` is `key` (converted to the column type), or `-1`. The first call builds an index of the keys; every change of rows, cells or columns drops it, so lookups between changes are fast, but a loop that alternates changes and lookups rebuilds it every time (it costs one pass over the rows, and a copy of the key column is kept until the next change). Prints an error if the table has no key column or no column of that name.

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

Returns the number of columns, the number of columns of `layout`.

### get_column_name
`StringName` **get_column_name**(column: `int`) const

Returns the name of the column, the `DataLayoutColumn.name` of its column.

### get_column_type
`Variant.Type` **get_column_type**(column: `int`) const

Returns the type of the column. `TYPE_NIL` means the column holds any [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html).

### get_column_types
`Dictionary` **get_column_types**() const

Returns the columns as a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) of column name and `Variant.Type`, in column order. The short form of `columns`, the same shape as `add_columns()` takes.

### get_column_values
`Variant` **get_column_values**(column: `int`) const

Returns the cells of `column` as one array: a [PackedInt64Array](https://docs.godotengine.org/en/stable/classes/class_packedint64array.html) for an `int` column, a [PackedFloat64Array](https://docs.godotengine.org/en/stable/classes/class_packedfloat64array.html) for a `float` column, a [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) for a [String](https://docs.godotengine.org/en/stable/classes/class_string.html) column, a [PackedByteArray](https://docs.godotengine.org/en/stable/classes/class_packedbytearray.html) of `0` and `1` for a `bool` column, and an [Array](Class-Array) for any other column. Absent cells hold the default value of the type (`0`, `""`, `null`).

For a table in memory, a numeric or `bool` column is shared with the table until the next change of the column: that change copies the column once while you still hold the returned array. A text column is decoded into a new [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) (an [Array](Class-Array) of [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html) for a [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html) column), and an [Array](Class-Array) column is always a copy.

### get_row
`Dictionary` **get_row**(row: `int`) const

Returns the present cells of the row as a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) of column names ([String](https://docs.godotengine.org/en/stable/classes/class_string.html)) and values, in column order. Absent cells are left out.

### get_row_count
`int` **get_row_count**() const

Returns the number of rows.

### get_sorted_rows
`PackedInt32Array` **get_sorted_rows**(column: `int`, order: `SortOrder` = `0`) const

Returns the row indices in the order of the cells of `column`, without changing the data. The order is the one of `sort_rows()`: stable, absent cells last in both orders. [DataTableGrid](Class-DataTableGrid) uses it to sort its view.

### get_value
`Variant` **get_value**(row_key: `Variant`, column: `StringName`, default: `Variant` = `null`) const

Returns the cell of the row whose `key_column` cell is `row_key` in the column `column`, or `default` if there is no such row, no such column, or the cell is absent. `row_key` is converted to the type of the key column, so `3` and `"3"` find the same row. Uses the index of `find_row()`: fast after the first call.

### has_cell
`bool` **has_cell**(row: `int`, column: `int`) const

Returns `true` if the cell is present, `false` if it is absent.

### has_value
`bool` **has_value**(row_key: `Variant`, column: `StringName`) const

Returns `true` if the row of `row_key` has a cell in the column `column`. See `get_value()`.

### insert_row
`void` **insert_row**(at: `int`, values: `Dictionary` = `{}`)

Inserts a row at `at` (up to `get_row_count()`) with the cells in `values`, like `add_row()`. The rows at and after `at` move down. A source that adds rows only at its end (a localization catalog, a database table in the editor) refuses other rows and changes nothing.

### insert_rows
`void` **insert_rows**(at: `int`, rows: `Dictionary[]`)

Inserts one row per [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) of `rows` at `at` (up to `get_row_count()`), like `insert_row()`, and emits `rows_inserted` once. The rows at and after `at` move down.

### remove_column
`void` **remove_column**(column: `int`)

Removes the column and its cells, and its column from `layout`.

### remove_rows
`void` **remove_rows**(at: `int`, count: `int` = `1`)

Removes `count` rows starting at `at`. Prints an error if a row is out of range.

### rename_column
`void` **rename_column**(column: `int`, name: `StringName`)

Renames the column (its column in `layout`). Prints an error if the name is empty or used by another column.

### revert_operation
`Error` **revert_operation**(operation: `DataOperation`)

Undoes `operation`, which must be the last operation applied to this table (LIFO). Returns `ERR_INVALID_DATA` if the row or column count changed since it was applied, `ERR_DOES_NOT_EXIST` if it is not applied, and `ERR_BUSY` while a background load fills the table. Emits the same signals as the edit.

### set_cell
`void` **set_cell**(row: `int`, column: `int`, value: `Variant`)

Sets the cell to `value`, converted to the column type (for example the text `"42"` or the float `42.0` in an `int` column; any value becomes text in a [String](https://docs.godotengine.org/en/stable/classes/class_string.html) column). Prints an error and keeps the cell if the value does not convert. To make a cell absent, use `erase_cell()`.

### set_column_type
`DataResult` **set_column_type**(column: `int`, type: `Variant.Type`)

Changes the type of the column and converts its cells (text and numbers convert, as when a cell is set). Cells that do not convert become absent; the returned [DataResult](Class-DataResult) lists them in its warnings, so they can be shown or undone.

### set_column_values
`Error` **set_column_values**(column: `int`, values: `Variant`, absent: `PackedInt64Array` = `PackedInt64Array()`)

Replaces all cells of `column` with `values`, without a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) per row. The array has the type `get_column_values()` returns for the column: [PackedInt64Array](https://docs.godotengine.org/en/stable/classes/class_packedint64array.html) for an `int` column, [PackedFloat64Array](https://docs.godotengine.org/en/stable/classes/class_packedfloat64array.html) for `float`, [PackedByteArray](https://docs.godotengine.org/en/stable/classes/class_packedbytearray.html) of `0` and `1` for `bool`, [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) for [String](https://docs.godotengine.org/en/stable/classes/class_string.html) and [Array](Class-Array) for any other column. `absent` is a bitmap as `get_absent_cells()` returns it: a set bit makes that cell absent. A table without rows takes its rows from the array (the other columns get absent cells); else the array must have one value per row. Returns `ERR_INVALID_PARAMETER` for a wrong array type and `ERR_PARAMETER_RANGE_ERROR` for a wrong size.

### set_row
`void` **set_row**(row: `int`, values: `Dictionary`)

Replaces the cells of the row with `values`: the cells of columns that `values` does not have become absent.

### set_value
`void` **set_value**(row_key: `Variant`, column: `StringName`, value: `Variant`)

Sets the cell of the row whose `key_column` cell is `row_key` in the column `column`. A new key adds a row. An unknown column is added with the type of the matrix when the table is a matrix (see `create_matrix()`); otherwise an error is printed. Prints an error if the table has no key column.

### sort_rows
`void` **sort_rows**(column: `int`, order: `SortOrder` = `0`)

Sorts the rows by the cells of `column`. The sort is stable: rows with equal cells keep their order. Absent cells come last in both orders. In a column without a fixed type, values of different types are ordered by type.

This changes the data. To show the rows in another order without changing them, use `get_sorted_rows()`.

### validate
`DataResult` **validate**() const

Checks the key column and returns every problem as a warning of the [DataResult](Class-DataResult), with its row. If `key_column` is set, a row without a key and a repeated key are problems.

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

table.key_column = &"id"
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

table.KeyColumn = "id";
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
