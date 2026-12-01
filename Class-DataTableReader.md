# DataTableReader

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Reads a table file row by row.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Method Descriptions](#method-descriptions)<br>
&emsp;3.1\. [close](#close)<br>
&emsp;3.2\. [get_columns](#get_columns)<br>
&emsp;3.3\. [get_row_count](#get_row_count)<br>
&emsp;3.4\. [get_row_index](#get_row_index)<br>
&emsp;3.5\. [is_eof](#is_eof)<br>
&emsp;3.6\. [is_open](#is_open)<br>
&emsp;3.7\. [open](#open)<br>
&emsp;3.8\. [read_into](#read_into)<br>
&emsp;3.9\. [read_row](#read_row)<br>
&emsp;3.10\. [read_rows](#read_rows)<br>
&emsp;3.11\. [seek_row](#seek_row)<br>
4\. [Example](#example)
<!-- /toc -->

## Description

`DataTableReader` reads a table file in any [DataTable.Format](Data-Tables#formats) one row at a time, as a `Dictionary` of the present cells keyed by column name. `DataTable.FORMAT_BINARY` (both layouts), `DataTable.FORMAT_CSV` (through [CSVReader](Class-CSVReader)) and `DataTable.FORMAT_SQLITE` stream from the file: memory use is one row and a read buffer (a buffer per column for the columns layout), not the size of the file. The other formats are read whole once when the reader opens them and then iterated.

The cells have the types of their columns, as with `DataTable.load()`: the types the file declares, or the types of the `DataTableSchema` passed to `open()`. Text cells of untyped columns (CSV) become numbers or bools with `SerializerOptions.infer_types`, cell by cell. A cell that does not convert to its column type is absent from the row.

The file is read through `FileAccess`, so `res://`, `user://` and packed files work on every platform, including the Web export. Nothing is read in a thread. `close()`, a new `open()`, an error and freeing the reader release the file.

See the guide [Binary table format](Binary-Table-Format) for the `.gdtable` layouts.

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

**C++ (GDExtension)**
```cpp
Ref<DataTableReader> reader;
reader.instantiate();
if (reader->open("user://items.gdtable") == OK) {
    while (!reader->is_eof()) {
        Dictionary row = reader->read_row();
        UtilityFunctions::print(row["Name"]);
    }
}
```

## Methods

| Return | Method |
|---|---|
| `void` | [close](#close)() |
| `DataTableColumn[]` | [get_columns](#get_columns)() const |
| `int` | [get_row_count](#get_row_count)() const |
| `int` | [get_row_index](#get_row_index)() const |
| `bool` | [is_eof](#is_eof)() const |
| `bool` | [is_open](#is_open)() const |
| `Error` | [open](#open)(path: `String`, options: `SerializerOptions` = null, schema: `DataTableSchema` = null) |
| `Error` | [read_into](#read_into)(target: `Object`) |
| `Dictionary` | [read_row](#read_row)() |
| `Dictionary[]` | [read_rows](#read_rows)(count: `int`) |
| `Error` | [seek_row](#seek_row)(row: `int`) |

## Method Descriptions

### close
`void` **close**()

Closes the file and frees the buffers. `is_eof()` returns `true` afterwards.

### get_columns
`DataTableColumn[]` **get_columns**() const

Returns the columns found so far: a copy of the schema column of the same name, else a new column with the type the file declares (`TYPE_NIL` for a Variant column).

### get_row_count
`int` **get_row_count**() const

Returns the number of rows, or `-1` if the file does not tell before its end (CSV, a streamed `.gdtable`). Returns `0` when the reader is closed.

### get_row_index
`int` **get_row_index**() const

Returns the index of the next row that `read_row()` returns.

### is_eof
`bool` **is_eof**() const

Returns `true` if there are no more rows, or the reader is closed.

### is_open
`bool` **is_open**() const

Returns `true` between a successful `open()` and `close()` or a read error.

### open
`Error` **open**(path: `String`, options: `SerializerOptions` = null, schema: `DataTableSchema` = null)

Opens the file at `path` in the format of its extension and closes the previous file. `options` are the options of `DataTable.load()` (`null`: the defaults). `schema` gives the types of the columns of the same name, and the columns of a `TABLE_LAYOUT_RAW` file. Returns `ERR_CANT_OPEN` and prints an error if the file cannot be read.

### read_into
`Error` **read_into**(target: `Object`)

Reads the next row and sets the property of `target` of each present cell (cells without a property are ignored). Returns `ERR_FILE_EOF` at the end.

### read_row
`Dictionary` **read_row**()

Reads the next row: the present cells keyed by column name. Returns an empty `Dictionary` at the end, and also for a row whose cells are all absent: use [is_eof](#is_eof) to tell them apart. On a read error, prints it, closes the reader and returns an empty `Dictionary`.

### read_rows
`Dictionary[]` **read_rows**(count: `int`)

Reads up to `count` rows; fewer at the end of the file.

### seek_row
`Error` **seek_row**(row: `int`)

Moves to `row`, so the next `read_row()` returns it. Binary rows jump to the nearest known 1024th row and read forward from there; formats that cannot seek are opened again and read forward. Returns `ERR_PARAMETER_RANGE_ERROR` if `row` is after the end; the reader then stays at its row. If the file cannot be read up to `row`, it prints the error and closes the reader.

## Example

Read the rows of a RAW file with a schema:

**GDScript**
```gdscript
var schema := DataTableSchema.create_from_dictionary({ "Id": TYPE_INT, "Name": TYPE_STRING })
var options := SerializerOptions.new()
options.binary_layout = SerializerOptions.TABLE_LAYOUT_RAW
var reader := DataTableReader.new()
if reader.open("user://items.raw.gdtable", options, schema) == OK:
    var rows: Array[Dictionary] = reader.read_rows(100)
    print(rows)
```

**C#**
```csharp
var schema = DataTableSchema.CreateFromDictionary(new Dictionary { { "Id", (int)Variant.Type.Int }, { "Name", (int)Variant.Type.String } });
var options = new SerializerOptions { TableLayout = SerializerOptions.TableLayout.Raw };
var reader = new DataTableReader();
if (reader.Open("user://items.raw.gdtable", options, schema) == Error.Ok)
{
    var rows = reader.ReadRows(100);
    GD.Print(rows.Length);
}
```

**C++ (GDExtension)**
```cpp
Ref<SerializerOptions> options;
options.instantiate();
options->set_binary_layout(SerializerOptions::TABLE_LAYOUT_RAW);
Ref<DataTableSchema> schema;  // filled with the columns Id and Name
Ref<DataTableReader> reader;
reader.instantiate();
if (reader->open("user://items.raw.gdtable", options, schema) == OK) {
    TypedArray<Dictionary> rows = reader->read_rows(100);
}
```
