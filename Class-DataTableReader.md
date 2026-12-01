# DataTableReader

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Reads a table file row by row.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Method descriptions](#method-descriptions)<br>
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
4\. [Example](#example)
<!-- /toc -->

## Description

[DataTableReader](Class-DataTableReader) reads a table file in any `DataTable.Format` one row at a time, as a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) of the present cells keyed by column name. `DataTable.FORMAT_BINARY` (both layouts), the text formats (`DataTable.FORMAT_CSV`, JSON, INI, XML, YAML and TOML, through a [RecordReader](Class-RecordReader)) and `DataTable.FORMAT_SQLITE` stream from the file: memory use is one row (one record for a text format) and a read buffer (a buffer per column for the column layout), not the size of the file. A few layouts of the text formats cannot be cut into records and are parsed whole once ([`RecordReader.is_streamed()`](Class-RecordReader#is_streamed)).

The cells have the types of their columns, as with [`DataTable.load()`](Class-DataTable#load): the types the file declares, or the types of the [DataTableSchema](Class-DataTableSchema) passed to [`open()`](#open). Text cells of untyped columns (CSV) become numbers or bools with [`SerializerOptions.infer_types`](Class-SerializerOptions#infer_types), cell by cell. A cell that does not convert to its column type is absent from the row.

The file is read through [FileAccess](https://docs.godotengine.org/en/stable/classes/class_fileaccess.html), so `res://`, `user://` and packed files work on every platform, including the Web export. Nothing is read in a thread. [`close()`](#close), a new [`open()`](#open), an error and freeing the reader release the file.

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
if (reader.Open("user://items.gdtable") == Error.Ok)
{
    while (!reader.IsEof())
    {
        var row = reader.ReadRow();
        GD.Print(row["Name"]);
    }
}
```

See the guide [Record readers and writers](Record-Readers-And-Writers).

## Methods

| Return | Method |
|---|---|
| void | [close](#close)() |
| PackedInt64Array | [get_absent_cells](#get_absent_cells)(column: int) const |
| DataTableColumn[] | [get_columns](#get_columns)() const |
| StringName | [get_key_column](#get_key_column)() const |
| int | [get_row_count](#get_row_count)() const |
| int | [get_row_index](#get_row_index)() const |
| bool | [is_eof](#is_eof)() const |
| bool | [is_open](#is_open)() const |
| int | [open](#open)(String path, SerializerOptions options = null, DataTableSchema schema = null) |
| Array | [read_columns](#read_columns)(count: int) |
| int | [read_each_into](#read_each_into)(Object target, Callable callback, count: int = -1) |
| int | [read_object](#read_object)(target: Object) |
| Dictionary | [read_row](#read_row)() |
| int | [read_rows](#read_rows)(table: DataTable, max_rows: int = 4096, max_usec: int = 0) |
| int | [seek_row](#seek_row)(int row) |

## Method descriptions

### close

`void close()`

Closes the file and frees the buffers. [`is_eof()`](#is_eof) returns `true` afterwards.

### get_absent_cells
`PackedInt64Array get_absent_cells(column: int) const`

Returns the absent cells of `column` among the rows of the last `read_columns()` as a bitmap: bit `row % 64` of word `row / 64` is set if the row has no cell. Empty if all cells are present. Valid until the next call of `read_columns()`, which replaces it.

### get_columns

`DataTableColumn[] get_columns() const`

Returns the columns found so far: a copy of the schema column of the same name, else a new column with the type the file declares ([constant @GlobalScope.TYPE_NIL] for a Variant column).

### get_key_column
`StringName get_key_column() const`

Returns the column that holds the row keys of the file (the key column of [DataTable.key_column](Class-DataTable#key_column)), or an empty name if the file has none. Call it before `read_row()` to find the keys.

- `DataTableReader.get_key_column()` returns the key column of an opened file, or an empty name. Use it before `read_row()` to find the keys.

```gdscript
var reader := DataTableReader.new()
reader.open("user://levels.gdtable")
print(reader.get_key_column()) # Level
reader.close()
```

```csharp
var reader = new DataTableReader();
reader.Open("user://levels.gdtable");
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

`int open(String path, SerializerOptions options = null, DataTableSchema schema = null)`

Opens the file at `path` in the format of its extension and closes the previous file. `options` are the options of [`DataTable.load()`](Class-DataTable#load) (`null`: the defaults). `schema` gives the types of the columns of the same name, and the columns of a `SerializerOptions.TABLE_LAYOUT_RAW` file. Returns `ERR_CANT_OPEN` and prints an error if the file cannot be read.

### read_columns
`Array read_columns(count: int)`

Reads up to `count` rows (fewer at the end of the file) as one array per column, in the order of `get_columns()`: a `PackedInt64Array` for an `int` column, a `PackedFloat64Array` for a `float` column, a `PackedByteArray` of `0` and `1` for a `bool` column, a `PackedStringArray` for a `String` column and an `Array` for any other column. An absent cell holds the default of the type; `get_absent_cells()` tells which cells are absent. Call it again for the next page: the memory stays bounded by one page, and there is no `Dictionary` per row. If a row cannot be read, an error is printed, the reader is closed and the page holds the rows before it; check `is_eof()`.

### read_each_into
`int read_each_into(target: Object, callback: Callable, count: int = -1)`

Reads the remaining rows (at most `count`, `-1` for all) into the **one** object `target` and calls `callback(target)` after each row. This allocates no object per row. **Do not keep `target`** (or let the callback store it): the next row overwrites its properties, so copy what you need. A cell the row does not have resets its property to the value it had before the first row. If the callback returns `true`, reading stops after that row. Returns the number of rows read.

### read_object

`int read_object(target: Object)`

Reads the next row and sets the property of `target` for each cell that is present in the row (cells without a property are ignored). Returns `ERR_FILE_EOF` at the end of the file.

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

Read the rows of a RAW file with a schema:

**GDScript**
```gdscript
var schema := DataTableSchema.create_from_dictionary({ "Id": TYPE_INT, "Name": TYPE_STRING })
var options := SerializerOptions.new()
options.binary_layout = SerializerOptions.TABLE_LAYOUT_RAW
var reader := DataTableReader.new()
if reader.open("user://items.raw.gdtable", options, schema) == OK:
    var table := DataTable.new()
    while reader.read_rows(table, 100) == OK:
        pass
    print(table.get_row_count())
```

**C#**
```csharp
var schema = DataTableSchema.CreateFromDictionary(new Dictionary { { "Id", (int)Variant.Type.Int }, { "Name", (int)Variant.Type.String } });
var options = new SerializerOptions { TableLayout = SerializerOptions.TableLayout.Raw };
var reader = new DataTableReader();
if (reader.Open("user://items.raw.gdtable", options, schema) == Error.Ok)
{
    var table = new DataTable();
    while (reader.ReadRows(table, 100) == Error.Ok)
    {
    }
    GD.Print(table.GetRowCount());
}
```

**C++ (GDExtension)**
```cpp
Ref<SerializerOptions> options;
options.instantiate();
options->set_binary_layout(SerializerOptions::TABLE_LAYOUT_RAW);
Ref<DataTableSchema> schema;  // filled with the columns Id and Name
Ref<DataTable> table;
table.instantiate();
Ref<DataTableReader> reader;
reader.instantiate();
if (reader->open("user://items.raw.gdtable", options, schema) == OK) {
    while (reader->read_rows(table, 100) == OK) {
    }
    UtilityFunctions::print(table->get_row_count());
}
```

Read each row into one reused object, and read a page of columns:

**GDScript**
```gdscript
var reader := DataTableReader.new()
reader.open("user://items.csv", null, schema)
var item := Item.new()
var total := 0
reader.read_each_into(item, func(row: Item) -> bool:
    total += row.buy_price # copy the values, do not keep row
    return false)

reader.open("user://items.gdtable")
while not reader.is_eof():
    var page: Array = reader.read_columns(4096)
    var prices: PackedInt64Array = page[3]
```

**C#**
```csharp
var reader = new DataTableReader();
reader.Open("user://items.csv", null, schema);
var item = new Item();
long total = 0;
reader.ReadEachInto(item, Callable.From((GodotObject row) =>
{
    total += ((Item)row).BuyPrice; // copy the values, do not keep row
    return false;
}));

reader.Open("user://items.gdtable");
while (!reader.IsEof())
{
    var page = reader.ReadColumns(4096);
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
