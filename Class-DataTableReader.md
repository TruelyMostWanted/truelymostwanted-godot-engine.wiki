# DataTableReader

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#528](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/528)

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Reads a table file row by row.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Method Descriptions](#method-descriptions)<br>
&emsp;3.1\. [close](#close)<br>
&emsp;3.2\. [get_absent_cells](#get_absent_cells)<br>
&emsp;3.3\. [get_columns](#get_columns)<br>
&emsp;3.4\. [get_key_column](#get_key_column)<br>
&emsp;3.5\. [get_row_count](#get_row_count)<br>
&emsp;3.6\. [get_row_index](#get_row_index)<br>
&emsp;3.7\. [is_eof](#is_eof)<br>
&emsp;3.8\. [is_open](#is_open)<br>
&emsp;3.9\. [open](#open)<br>
&emsp;3.10\. [read_columns](#read_columns)<br>
&emsp;3.11\. [read_each_into](#read_each_into)<br>
&emsp;3.12\. [read_object](#read_object)<br>
&emsp;3.13\. [read_row](#read_row)<br>
&emsp;3.14\. [read_rows](#read_rows)<br>
&emsp;3.15\. [seek_row](#seek_row)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)<br>
6\. [Planned Changes](#planned-changes)<br>
&emsp;6.1\. [Version 0.4.0](#version-040)
<!-- /toc -->

## Description

[DataTableReader](Class-DataTableReader) reads a table file in the formats that register a row cursor one row at a time, as a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) of the present cells keyed by column name. `DataTable.FORMAT_BINARY` (both layouts), `DataTable.FORMAT_CSV`, `DataTable.FORMAT_JSON` and `DataTable.FORMAT_SQLITE` stream from the file: memory use is one row (one record for a text format) and a read buffer (a buffer per column for the column layout), not the size of the file. A JSON file whose top value is an object is read whole once, up to 16 MiB.

Other formats are read by the reader of their module: [INIReader](Class-INIReader), [XMLReader](Class-XMLReader), [YAMLReader](Class-YAMLReader) and [TOMLReader](Class-TOMLReader). `open()` returns `ERR_CANT_OPEN` for an INI, XML, YAML or TOML file.

The cells have the types of their columns: the types the file declares, or the types of the [DataLayout](Class-DataLayout) passed to [`open()`](#open). Text cells of untyped columns (CSV) become numbers or bools, cell by cell. A cell that does not convert to its column type is absent from the row.

The file is read through [FileAccess](https://docs.godotengine.org/en/stable/classes/class_fileaccess.html), so `res://`, `user://` and packed files work on every platform, including the Web export. Nothing is read in a thread. [`close()`](#close), a new [`open()`](#open), an error and freeing the reader release the file.



See the guide [Record readers and writers](Text-Serialization).

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.3.0 | void | [close](#close)() |
| 0.3.0 | PackedInt64Array | [get_absent_cells](#get_absent_cells)(column: int) const |
| 0.3.0 | DataLayoutColumn[] | [get_columns](#get_columns)() const |
| 0.3.0 | StringName | [get_key_column](#get_key_column)() const |
| 0.3.0 | int | [get_row_count](#get_row_count)() const |
| 0.3.0 | int | [get_row_index](#get_row_index)() const |
| 0.3.0 | bool | [is_eof](#is_eof)() const |
| 0.3.0 | bool | [is_open](#is_open)() const |
| 0.3.0 | int | [open](#open)(path: String, layout: DataLayout = null) |
| 0.3.0 | Array | [read_columns](#read_columns)(count: int) |
| 0.3.0 | int | [read_each_into](#read_each_into)(Object target, Callable callback, count: int = -1) |
| 0.3.0 | int | [read_object](#read_object)(target: Object) |
| 0.3.0 | Dictionary | [read_row](#read_row)() |
| 0.3.0 | int | [read_rows](#read_rows)(table: DataTable, max_rows: int = 4096, max_usec: int = 0) |
| 0.3.0 | int | [seek_row](#seek_row)(int row) |

## Method Descriptions

### close

`void close()`

Closes the file and frees the buffers. [`is_eof()`](#is_eof) returns `true` afterwards.

### get_absent_cells
`PackedInt64Array get_absent_cells(column: int) const`

Returns the absent cells of `column` among the rows of the last `read_columns()` as a bitmap: bit `row % 64` of word `row / 64` is set if the row has no cell. Empty if all cells are present. Valid until the next call of `read_columns()`, which replaces it.

### get_columns

`DataLayoutColumn[] get_columns() const`

Returns the columns found so far: a copy of the layout column of the same name, else a new column with the type the file declares ([constant @GlobalScope.TYPE_NIL] for a Variant column).

### get_key_column
`StringName get_key_column() const`

Returns the column that holds the row keys of the file (the key column of [DataTable.key_column](Class-DataTable#key_column)), or an empty name if the file has none. Keyed JSON files, SQLite tables `WITHOUT ROWID` and `.gdtable`/binary files with a key column declare one. Valid after [`open()`](#open).

```gdscript
var reader := DataTableReader.new()
reader.open("user://levels.gdtable")
print(reader.get_key_column()) # Level
reader.close()
```

```csharp
var reader = new DataTableReader();
reader.Open(path: "user://levels.gdtable");
GD.Print(reader.GetKeyColumn()); // Level
reader.Close();
```

```cpp
Ref<DataTableReader> reader;
reader.instantiate();
reader->open("user://levels.gdtable");
print_line(reader->get_key_column());
reader->close();
```

### get_row_count

`int get_row_count() const`

Returns the number of rows, or `-1` if the file does not tell before its end (the text formats, a streamed `.gdtable`). Returns `0` when the reader is closed.

### get_row_index

`int get_row_index() const`

Returns the index of the next row that [`read_row()`](#read_row) returns.

### is_eof

`bool is_eof() const`

Returns `true` if there are no more rows, or the reader is closed.

### is_open

`bool is_open() const`

Returns `true` between a successful [`open()`](#open) and [`close()`](#close) or a read error.

### open

`int open(path: String, layout: DataLayout = null)`

Opens the file at `path` in the format of its extension and closes the previous file. `layout` gives the types of the columns of the same name (the exact name). Returns `ERR_CANT_OPEN` and prints an error if the file cannot be read, also for an INI, XML, YAML or TOML file.

### read_columns
`Array read_columns(count: int)`

Reads up to `count` rows (fewer at the end of the file) as one array per column, in the order of `get_columns()`: a `PackedInt64Array` for an `int` column, a `PackedFloat64Array` for a `float` column, a `PackedByteArray` of `0` and `1` for a `bool` column, a `PackedStringArray` for a `String` column and an `Array` for any other column. An absent cell holds the default of the type; `get_absent_cells()` tells which cells are absent. Call it again for the next page: the memory stays bounded by one page, and there is no `Dictionary` per row. If a row cannot be read, an error is printed, the reader is closed and the page holds the rows before it; check `is_eof()`.

### read_each_into
`int read_each_into(target: Object, callback: Callable, count: int = -1)`

Reads the remaining rows (at most `count`, `-1` for all) into the **one** object `target`, as [`read_object()`](#read_object) does, and calls `callback` with it after each row. This allocates no object per row. **Do not keep `target`** (or let the callback store it): the next row overwrites its properties, so copy what you need. A cell the row does not have resets its property to the value it had before the first row. If the callback returns `true`, reading stops after that row. Returns the number of rows read.

### read_object

`int read_object(target: Object)`

Reads the next row and sets the property of `target` for each cell that is present in the row, in any name case (the column `item_name` sets `item_name` or `ItemName`). Returns `ERR_FILE_EOF` at the end of the file.

### read_row

`Dictionary read_row()`

Reads the next row: the present cells keyed by column name. Returns an empty [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) at the end, and also for a row whose cells are all absent: use [`is_eof()`](#is_eof) to tell them apart. On a read error, prints it, closes the reader and returns an empty [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html).

### read_rows

`int read_rows(table: DataTable, max_rows: int = 4096, max_usec: int = 0)`

Reads up to `max_rows` rows into `table`, and stops after `max_usec` microseconds if that is greater than `0`. Missing columns are added; their types follow the cells (an int and a float give a float, a number or bool with a String gives a String) and are set before the rows arrive. Each call emits one `rows_inserted` signal of `DataTable`. Returns `OK` when more rows follow, `ERR_FILE_EOF` at the end, or the error code of a read error; the rows read before an error stay in `table` and the reader closes.

### seek_row

`int seek_row(int row)`

Moves to `row`, so the next [`read_row()`](#read_row) returns it. Binary rows jump to the nearest known 1024th row and read forward from there; formats that cannot seek are opened again and read forward. Returns `ERR_PARAMETER_RANGE_ERROR` if `row` is after the end; the reader then stays at its row. If the file cannot be read up to `row`, prints the error and closes the reader.

## Example

Read the rows of a file with a layout, a page at a time, into a table:

**GDScript**
```gdscript
var layout := DataLayout.new()
var id := DataLayoutColumn.new()
id.name = &"id"
id.value_type = TYPE_INT
var item_name := DataLayoutColumn.new()
item_name.name = &"name"
item_name.value_type = TYPE_STRING
layout.columns = [id, item_name]

var reader := DataTableReader.new()
if reader.open("user://items.csv", layout) == OK:
    var table := DataTable.new()
    while reader.read_rows(table, 100) == OK:
        pass
    print(table.get_row_count())
```

**C#**
```csharp
var id = new DataLayoutColumn { Name = "id", ValueType = Variant.Type.Int };
var itemName = new DataLayoutColumn { Name = "name", ValueType = Variant.Type.String };
var layout = new DataLayout { Columns = new Godot.Collections.Array<DataLayoutColumn> { id, itemName } };

var reader = new DataTableReader();
if (reader.Open(path: "user://items.csv", layout: layout) == Error.Ok)
{
    var table = new DataTable();
    while (reader.ReadRows(table: table, maxRows: 100) == Error.Ok)
    {
    }
    GD.Print(table.GetRowCount());
}
```

**C++ (GDExtension)**
```cpp
Ref<DataLayout> layout;  // filled with the columns id and name
Ref<DataTable> table;
table.instantiate();
Ref<DataTableReader> reader;
reader.instantiate();
if (reader->open("user://items.csv", layout) == OK) {
    while (reader->read_rows(table, 100) == OK) {
    }
    UtilityFunctions::print(table->get_row_count());
}
```

Read each row into one reused object, and read a page of columns:

**GDScript**
```gdscript
var reader := DataTableReader.new()
reader.open("user://items.csv", layout)
var item := Item.new()
var totals := [0] # A lambda changes the content of an array, not a local number.
reader.read_each_into(item, func(row: Item) -> bool:
    totals[0] += row.buy_price # copy the values, do not keep row
    return false)

reader.open("user://items.gdtable")
while not reader.is_eof():
    var page: Array = reader.read_columns(4096)
    var prices: PackedInt64Array = page[3]
```

**C#**
```csharp
var reader = new DataTableReader();
reader.Open(path: "user://items.csv", layout: layout);
var item = new Item();
long total = 0;
reader.ReadEachInto(target: item, callback: Callable.From(func: (GodotObject row) =>
{
    total += ((Item)row).BuyPrice; // copy the values, do not keep row
    return false;
}));

reader.Open(path: "user://items.gdtable");
while (!reader.IsEof())
{
    var page = reader.ReadColumns(count: 4096);
    long[] prices = page[3].AsInt64Array();
}
```

**C++ (GDExtension)**
```cpp
Ref<DataTableReader> reader;
reader.instantiate();
reader->open("user://items.gdtable");
Array page = reader->read_columns(4096);
PackedInt64Array absent = reader->get_absent_cells(0);
```

**GDScript**
```gdscript
var reader := DataTableReader.new()
if reader.open("user://items.gdtable") == OK:
    while not reader.is_eof():
        var row := reader.read_row()
        print(row["Name"])
```

**C#**
```csharp
var reader = new DataTableReader();
if (reader.Open(path: "user://items.gdtable") == Error.Ok)
{
    while (!reader.IsEof())
    {
        var row = reader.ReadRow();
        GD.Print(row["Name"]);
    }
}
```

## Guides

- [Binary table format](Binary-Table-Format)
- [Compact table files](Compact-Table-Files)
- [Data tables](Data-Tables)
- [Files, formats and loading](Files-Formats-And-Loading)
- [Large data tables](Large-Data-Tables)

## Planned Changes

### Version 0.4.0

Features: [#916](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/916) (Frozen). When a feature is released, its rows and texts move into the sections above.

#### Feature #916

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#916](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/916)

- **Does:** also opens `.parquet` files, row by row or page by page, with the types of the file.
- **Does not:** read one column alone. That is `read_column_values()` of [ParquetReader](Class-ParquetReader#read_column_values).

No new call. For a `.parquet` file the calls behave like this:

| Call | Behaviour |
|---|---|
| `open()` | Reads the names and types of the columns. A column that cannot be read stays in `get_columns()` with the type `TYPE_NIL`, and a warning names it. |
| `get_row_count()` | The number of rows, right after `open()`. |
| `read_row()` | A missing value is left out of the `Dictionary`, and so is a column that cannot be read. |
| `read_columns()` | A missing value is 0 or empty, `get_absent_cells()` says which ones. For a column that cannot be read these are all rows. |
| `seek_row()` | Jumps to the group of the row and reads on from there. |

- On invalid input, a file that is no Parquet file or is cut: `open()` returns the error, as for every format.
- [DataTableView](Class-DataTableView) and the Tables dock show `.parquet` files with it. In the dock you can change them with Edit Mode. The reader itself never writes.
- A file with a column that cannot be read is view only in the dock, because saving would lose that column.

**GDScript**
```gdscript
var reader := DataTableReader.new()
if reader.open("user://drops.parquet") == OK:
    print(reader.get_row_count())
```

**C#**
```csharp
var reader = new DataTableReader();
if (reader.Open(path: "user://drops.parquet") == Error.Ok)
{
    GD.Print(reader.GetRowCount());
}
```

##### Decisions
| Question | Decision |
|---|---|
| One column cannot be read. Why does the file open here, but not in `ParquetDeserializer`? | This reader fills tables to look at, and the column stays visible. A game that loads all data must notice the gap. (decided by the agent, 2026-12-19) |
