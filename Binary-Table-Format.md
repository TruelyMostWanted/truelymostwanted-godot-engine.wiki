# Binary table format

A `DataTable` can be saved as a binary file with the extension `.gdtable`. The file keeps the rows, the columns and their types, and reads back as the same table. Use it for tools, networking, modding and large tables where text formats are too big or too slow to load.

The snippets below are in the test-project folder `binary-table-format` (see [Data tables](Data-Tables) for the other formats).

<!-- toc -->
**Contents**

1\. [When to use it](#when-to-use-it)<br>
2\. [Save and load](#save-and-load)<br>
3\. [As a resource](#as-a-resource)<br>
4\. [Layouts](#layouts)<br>
5\. [Read row by row](#read-row-by-row)<br>
6\. [Byte layout](#byte-layout)<br>
&emsp;6.1\. [Header](#header)<br>
&emsp;6.2\. [Columns](#columns)<br>
&emsp;6.3\. [Body](#body)<br>
&emsp;6.4\. [Cells and bitmaps](#cells-and-bitmaps)<br>
&emsp;6.5\. [RAW layout](#raw-layout)<br>
&emsp;6.6\. [Version](#version)<br>
7\. [RAW example](#raw-example)<br>
8\. [Key column](#key-column)<br>
9\. [Platforms](#platforms)<br>
10\. [Measurements](#measurements)
<!-- /toc -->

## When to use it

- Tools and build steps that read big tables fast.
- Network packets and saved games where size and load time matter.
- Modding: a compact file with the types stored in it.
- Not for hand editing. Use [CSV](CSV), JSON or YAML for files people edit.

## Save and load

The format is `DataTable.FORMAT_BINARY`, and the extension `.gdtable` selects it.

**GDScript**
```gdscript
var items := DataTable.new()
items.add_column(&"Id", TYPE_INT)
items.add_column(&"Name", TYPE_STRING)
items.add_row({ "Id": 1, "Name": "Sword" })
items.save("user://items.gdtable")
var loaded := DataTable.load_table("user://items.gdtable")
```

**C#**
```csharp
var items = new DataTable();
items.AddColumn("Id", Variant.Type.Int);
items.AddColumn("Name", Variant.Type.String);
items.AddRow(new Dictionary { { "Id", 1 }, { "Name", "Sword" } });
items.Save("user://items.gdtable");
DataTable loaded = DataTable.LoadTable("user://items.gdtable");
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/data_table.hpp>

Ref<DataTable> items;
items.instantiate();
items->add_column("Id", Variant::INT);
items->add_column("Name", Variant::STRING);
items->save("user://items.gdtable");
Ref<DataTable> loaded = DataTable::load_table("user://items.gdtable");
```

To keep the bytes in memory (for a network packet, for example), use `to_bytes()` and `create_from_bytes()`:

**GDScript**
```gdscript
var bytes: PackedByteArray = items.to_bytes(DataTable.FORMAT_BINARY)
var copy := DataTable.create_from_bytes(bytes, DataTable.FORMAT_BINARY)
```

**C#**
```csharp
byte[] bytes = items.ToBytes(DataTable.Format.Binary);
DataTable copy = DataTable.CreateFromBytes(bytes, DataTable.Format.Binary);
```

**C++ (GDExtension)**
```cpp
PackedByteArray bytes = items->to_bytes(DataTable::FORMAT_BINARY);
Ref<DataTable> copy = DataTable::create_from_bytes(bytes, DataTable::FORMAT_BINARY);
```

`load_table(path, schema, options)` and `create_from_bytes(bytes, format, schema, options)` take a [DataTableSchema](Data-Tables#share-columns-with-a-schema) and [SerializerOptions](Class-SerializerOptions) as well. `DataTable.save_array()` and `DataTable.load_array()` work with the format too.

## As a resource

![A .gdtable file open in the Data Table dock](images/Binary-Table-Format/gdtable-in-data-table-dock.png)

A `.gdtable` file is a `DataTable` resource. `load()` returns the table, `ResourceSaver.save()` writes it, and the FileSystem dock lists the file, opens it in the [Data Table dock](Data-Tables) on double-click and offers "Open in Data Table Dock" in its context menu. Edits in the dock are saved with the file (the rows layout). The other table files (`.csv`, `.json`, ...) keep their own resource types; read them with `load_table()`.

**GDScript**
```gdscript
var items: DataTable = load("res://data/items.gdtable")
ResourceSaver.save(items, "res://data/items_copy.gdtable")
```

**C#**
```csharp
var items = GD.Load<DataTable>("res://data/items.gdtable");
ResourceSaver.Save(items, "res://data/items_copy.gdtable");
```

**C++ (GDExtension)**
```cpp
Ref<DataTable> items = ResourceLoader::get_singleton()->load("res://data/items.gdtable");
ResourceSaver::get_singleton()->save(items, "res://data/items_copy.gdtable");
```

## Layouts

Set the layout in `SerializerOptions.binary_layout` before you save.

| Layout | Value | Use |
|---|---|---|
| `TABLE_LAYOUT_ROWS` | 0 (default) | One row after another. Can be streamed by [DataTableReader](Class-DataTableReader). |
| `TABLE_LAYOUT_COLUMNS` | 1 | One column after another. Good for reading a few columns of a big table. Needs a row count, so it cannot be streamed. |
| `TABLE_LAYOUT_RAW` | 2 | No header, no names, no types. The smallest file, for code that knows the layout. Needs a schema (or the class of `load_array()`) to read. |

The reader takes ROWS or COLUMNS from the file header. RAW must be set in the options to read, and the schema gives the columns.

**GDScript**
```gdscript
var options := SerializerOptions.new()
options.binary_layout = SerializerOptions.TABLE_LAYOUT_COLUMNS
var columns_bytes: PackedByteArray = items.to_bytes(DataTable.FORMAT_BINARY, options)
var raw := SerializerOptions.new()
raw.binary_layout = SerializerOptions.TABLE_LAYOUT_RAW
var raw_bytes: PackedByteArray = items.to_bytes(DataTable.FORMAT_BINARY, raw)
```

**C#**
```csharp
var options = new SerializerOptions { TableLayout = SerializerOptions.TableLayout.Columns };
byte[] columnsBytes = items.ToBytes(DataTable.Format.Binary, options);
var raw = new SerializerOptions { TableLayout = SerializerOptions.TableLayout.Raw };
byte[] rawBytes = items.ToBytes(DataTable.Format.Binary, raw);
```

**C++ (GDExtension)**
```cpp
Ref<SerializerOptions> options;
options.instantiate();
options->set_binary_layout(SerializerOptions::TABLE_LAYOUT_COLUMNS);
PackedByteArray columns_bytes = items->to_bytes(DataTable::FORMAT_BINARY, options);
```

## Read row by row

[DataTableReader](Class-DataTableReader) reads a `.gdtable` file one row at a time. Memory is one row and a read buffer (a small buffer per column with the columns layout), not the size of the file.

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

- A file of another format than binary, CSV and SQLite is read whole once when the reader opens it.
- The reader of a COLUMNS file walks the file once when it opens it, to find where each column starts; a file whose columns do not fit fails then, before the first row.
- A RAW file needs `open(path, options, schema)` with the RAW layout in the options.
- `seek_row()` is cheap on the rows layout after the reader has passed a row (see the class page).

## Byte layout

All numbers are little-endian. The file starts with the header, unless it is RAW.

### Header

| Offset | Size | Field |
|---|---|---|
| 0 | 4 | magic `GDTB` |
| 4 | 2 | `version_major` (`1`) |
| 6 | 2 | `version_minor` (`0`) |
| 8 | 4 | `flags` (see below) |
| 12 | 4 | `column_count` |
| 16 | 4 | `row_count` (`0xFFFFFFFF` = streamed: rows end at the end of the file; rows layout only) |
| 20 | str | `table_name` |

Flags:

| Bit | Name | Meaning |
|---|---|---|
| 1 | `COLUMN_MAJOR` | the body is in the columns layout |
| 2 | `HAS_ABSENT` | absent bitmaps are present |
| 4 | `HAS_NAMES` | column names are present (writers always set it) |

### Columns

For each column, in order:

- the name as `str`, if `HAS_NAMES` is set
- `u8` Variant type (`0` = any `Variant`)
- `u8` column flags: `1` INT32, `2` FLOAT32, `4` NULLABLE

Writers set INT32 on an INT column, and FLOAT32 on a FLOAT column, only when every value fits without change.

### Body

**Rows layout:** for each row, an absent bitmap over the NULLABLE columns (if `HAS_ABSENT`), then the present cells in column order.

**Columns layout:** for each column, an absent bitmap over the rows (if NULLABLE), then the present cells.

### Cells and bitmaps

| Type | Encoding |
|---|---|
| int | `i64`, or `i32` with INT32 |
| float | `f64`, or `f32` with FLOAT32 |
| bool | `u8` |
| String | `str` |
| other types, and "any" columns | `u32` length, then `encode_variant()` bytes (`var_to_bytes`, no objects) |

- `str` = `u32` byte length, then UTF-8 text.
- Bitmap: bit `i` is in byte `i / 8`, lowest bit first. A set bit means absent. The bitmap is `ceil(n / 8)` bytes.

### RAW layout

- No header. The file starts with `u32` row count.
- Then every row: every cell in column order, with no bitmap.
- Int is `i32` and float is `f32` (like C# `int` and `float`). String is `str`. Other types are as above.
- An absent cell is written as the default of its type.
- An int outside the `i32` range fails the write.

### Version

- A reader refuses a higher major version, with an error that says this build reads version 1.
- A reader reads a higher minor version.
- A table without columns has no rows in the file.
- Bytes after the body of a file with a row count are ignored; in a streamed file every byte up to the end belongs to the rows.
- Readers check every count against the bytes left before they allocate anything, so a corrupt file fails with an error instead of using a lot of memory.

## RAW example

A RAW table with one INT column `Id` = `7` and one String column `Name` = `"ab"` (the names are not in the file, the schema gives them):

```
01 00 00 00    row_count = 1
07 00 00 00    Id (i32) = 7
02 00 00 00    Name length = 2
61 62          "ab"
```

Hex: `01 00 00 00 | 07 00 00 00 | 02 00 00 00 61 62`

## Key column

Each column of a `.gdtable` file has a KEY flag (version 1.1); the key column is the flagged column. A file with two key flags uses the first. The names and types are stored exactly.

See [Data Tables: Key types per format](Data-Tables#key-types-per-format).

## Platforms

Works on Windows, Linux, macOS, Android, iOS and in the Web export. Files are read through `FileAccess`, so `user://` and the PCK work everywhere. The Web export is single-threaded and needs no thread for reading. The format is little-endian on every platform.

## Measurements

Machine: AMD Ryzen 9 9900X (12 cores), 64 GB RAM, Windows 11. Build: editor debug build with Mono. 100,000 rows of the 10-column Item table (ints, floats, a bool, four texts), median of 3 runs, one process per run.

| Format | Load time | Load peak / resident |
|---|---|---|
| `.gdtable` rows | 21 ms | 1.6x |
| `.gdtable` columns | 33 ms | 1.6x |
| CSV | 330 ms | 11.2x |
| `.res` | 1309 ms | 5.4x |

`DataTableReader` reads all 100,000 rows with `read_row()` in 140 ms (rows) and 184 ms (columns); its memory stays below 1 MB for both layouts.
