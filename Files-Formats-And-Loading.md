# Files, formats and loading

Where the code for reading and writing a data file lives, and which call to use. Short version: **the logic sits in the format layer, the objects and the loaders only call it.**

Layers, from the disk up: file access, format layer, objects, entry points. See the guides [Data Tables](Data-Tables), [Record Readers And Writers](Record-Readers-And-Writers), [Binary Table Format](Binary-Table-Format) and [Data Docks](Data-Docks).

<!-- toc -->
**Contents**

1\. [The layers](#the-layers)<br>
2\. [1. File access](#1-file-access)<br>
3\. [2. Format layer](#2-format-layer)<br>
4\. [3. Objects](#3-objects)<br>
5\. [4. Entry points](#4-entry-points)<br>
&emsp;5.1\. [Godot precedent](#godot-precedent)<br>
6\. [Call path of one load and one save](#call-path-of-one-load-and-one-save)<br>
7\. [Streaming vs whole file](#streaming-vs-whole-file)<br>
8\. [Which entry point](#which-entry-point)<br>
9\. [Examples](#examples)<br>
10\. [Class pages](#class-pages)
<!-- /toc -->

## The layers

```mermaid
flowchart TB
    subgraph L4["4. Entry points (thin)"]
        A1["DataTable.load() / save() / load_table()"]
        A2["ResourceLoader.load() / ResourceSaver.save()"]
        A3["TextDataFile.load() / save()"]
    end
    subgraph L3["3. Objects"]
        O1["DataTable"]
        O2["JSON, INI, CSV, XML, YAML, TOML"]
        O3["DataTableReader (cursor)"]
    end
    subgraph L2["2. Format layer (the logic)"]
        F1["DataTableCodec per format"]
        F2["RecordReader / RecordWriter (64 KiB RecordWindow)"]
        F3["DataTableBinary (.gdtable)"]
        F4["SQLite codec"]
    end
    subgraph L1["1. File access"]
        D1["FileAccess / DirAccess"]
        D2["res:// user:// PCK path prefixes"]
    end
    A1 --> O1
    A2 --> O1
    A2 --> O2
    A3 --> O2
    O1 --> F1
    O3 --> F1
    O2 --> F2
    F1 --> F2
    F1 --> F3
    F1 --> F4
    F2 --> D1
    F3 --> D1
    F4 --> D1
    D1 --> D2
```

- Each layer calls only the layer below it.
- A new format is one new codec in layer 2. Every entry point gets it for free.

## 1. File access

- Every file goes through `FileAccess` and `DirAccess`: no `fopen`, no `std::fstream`.
- So `res://`, `user://`, files in a PCK and the [path prefixes](Path-Prefixes) work the same on every platform, also in the Web export.
- On the Web, write only to `user://`; `res://` and the PCK are read-only.
- Nothing in this layer knows a format.

## 2. Format layer

- **`DataTableCodec`** (`core/io/data_table_codec.h`): one per `DataTable.Format` (JSON, CSV, INI, XML, YAML, TOML, BINARY, SQLite). It reads rows into a `DataTableRowSink` and writes from a `DataTableRowSource`. YAML, TOML and SQLite register theirs from their modules. A codec that can stream offers a `DataTableRowCursor`.
- **`RecordReader` / `RecordWriter`** (`core/io/record_reader.*`, `record_writer.*`): one reader and one writer per text format. They work record by record through one 64 KiB `RecordWindow`. A writer writes to `file.tmp` and renames it at the end, so a failed save leaves the old file.
- **`TextDataFile`** resources: `CSV`, `INI`, `XML`, `TOML`, `YAML` keep the text document (comments survive a save); `JSON` stays Godot's class.
- **`DataTableBinary`** (`core/io/data_table_binary.cpp`): the `.gdtable` format, see [Binary Table Format](Binary-Table-Format).
- **SQLite codec** (`modules/sqlite`): a table as a database table, read through a cursor.
- Layouts that cannot be cut into records (YAML flow style, TOML keys at the root, ...) use the **parse-once fallback**: the file is parsed at open, a warning is printed, memory is that of the file.

## 3. Objects

- **`DataTable`**: typed columns, rows stored per column; the model of the docks.
- **`JSON`, `INI`, `CSV`, `XML`, `YAML`, `TOML`**: the document of one file, with its own editing API.
- **`DataTableReader`**: a cursor over a table file (`open()`, `read_row()`, `seek_row()`, `is_eof()`). It owns its file and frees it at the end.
- Objects hold data and signals. They do not parse.

## 4. Entry points

- **`DataTable.load()`, `save()`, `load_table()`**: call the codec of the file's format. `load_table()` is static and returns a new table.
- **`ResourceLoader.load()` / `ResourceSaver.save()`**: through `ResourceFormatLoaderDataTable` and `ResourceFormatSaverDataTable`. Today **`.gdtable` only**. The text resources have their own format loaders (`.json`, `.ini`, `.csv`, ...) and return `JSON`, `INI`, ... resources.
- A `.csv` that is read as a table never goes through `ResourceLoader`: its cache would mix the `DataTable` with the `CSV` resource.

### Godot precedent

- `Image.load_from_file()` and `ResourceFormatLoaderImage` both call `ImageLoader` and its `ImageFormatLoader`s.
- `JSON.parse()` and `ResourceFormatLoaderJSON` both end in the same parser.
- Here: `DataTable.load()` and `ResourceFormatLoaderDataTable` both end in the codec.
- Rule: no parsing in the object, no parsing in the `ResourceLoader` glue.

## Call path of one load and one save

```mermaid
sequenceDiagram
    participant U as Script or C++
    participant T as DataTable
    participant C as DataTableCodec
    participant R as RecordReader / RecordWriter
    participant F as FileAccess
    U->>T: load("user://items.csv")
    T->>C: pick the codec by format
    C->>R: open reader
    R->>F: read 64 KiB window
    loop every record
        R-->>C: record (typed cells)
        C-->>T: DataTableRowSink.set_int / set_text ...
    end
    R->>F: close
    T-->>U: OK
    U->>T: save("user://items.csv")
    T->>C: write from DataTableRowSource
    C->>R: open writer (items.csv.tmp)
    loop every record
        C->>R: write_record
        R->>F: flush 64 KiB window
    end
    R->>F: close and rename .tmp to items.csv
```

## Streaming vs whole file

- **Whole file** (`DataTable.load()`): the table is in memory afterwards. The load peak is 1.6x the table, for every format (before the readers: 8x to 110x).
- **Streaming** (`DataTableReader`, `RecordReader`, `RecordWriter`): memory is one record plus a 64 KiB window, whatever the file size.
- Why a window: one read call per 64 KiB instead of per line, and a bounded buffer. A record larger than `max_record_size` is an error.
- Where the time goes: not in `FileAccess` but in building a `String` and a `Variant` per cell. The codecs fill typed columns directly (`set_int()`, `set_text()`), so no `Variant` is made per cell.
- Numbers (100,000 rows, AMD Ryzen 9 9900X, Windows 11, editor debug build with Mono, median of 3): JSON load 2269 ms -> 653 ms, CSV 476 ms -> 63 ms, XML load peak 1563 MB -> 22 MB. Details: [Record Readers And Writers, Measurements](Record-Readers-And-Writers#measurements) (#537).

## Which entry point

- **Table or resource?** Table when you want typed rows and columns (`DataTable`). Resource (`JSON`, `INI`, ...) when you want the document with its comments and its own API.
- **Threads:** nothing is read in a thread by itself. Load in your own thread or with `ResourceLoader.load_threaded_request()` for `.gdtable`.
- **Cache:** only `ResourceLoader` caches. `DataTable.load_table()` and `DataTableReader` read the file every time.
- **Web:** one thread, little memory: prefer `DataTableReader` or a `RecordReader` for big files, write to `user://`.

| I want to ... | Use |
|---|---|
| Load a whole table of any format | `DataTable.load_table(path)` |
| Fill a table I already have | `table.load(path)` |
| Save a table | `table.save(path)` |
| Use a `.gdtable` as a resource (Inspector, `preload`) | `ResourceLoader.load()` / `ResourceSaver.save()` |
| Read a big file row by row, typed | `DataTableReader` |
| Read or write records as dictionaries | `JSONReader`, `CSVWriter`, ... |
| Edit a document with comments | `INI`, `YAML`, `TOML`, `XML`, `CSV` |
| Parse a string | `create_from_text()`, `JSON.parse()` |

## Examples

**Load and save a table**

GDScript
```gdscript
var table := DataTable.load_table("user://items.csv")
table.save("user://items.json")
```

C#
```csharp
var table = DataTable.LoadTable("user://items.csv");
table.Save("user://items.json");
```

C++ (GDExtension)
```cpp
#include <godot_cpp/classes/data_table.hpp>

Ref<DataTable> table = DataTable::load_table("user://items.csv");
table->save("user://items.json");
```

**Load as a resource (`.gdtable`)**

GDScript
```gdscript
var table := load("user://items.gdtable") as DataTable
ResourceSaver.save(table, "user://items_copy.gdtable")
```

C#
```csharp
var table = GD.Load<DataTable>("user://items.gdtable");
ResourceSaver.Save(table, "user://items_copy.gdtable");
```

C++ (GDExtension)
```cpp
Ref<DataTable> table = ResourceLoader::get_singleton()->load("user://items.gdtable");
ResourceSaver::get_singleton()->save(table, "user://items_copy.gdtable");
```

**Stream a big file**

GDScript
```gdscript
var reader := DataTableReader.new()
if reader.open("user://items.csv") == OK:
    while not reader.is_eof():
        print(reader.read_row()["Name"])
```

C#
```csharp
var reader = new DataTableReader();
if (reader.Open("user://items.csv") == Error.Ok)
{
    while (!reader.IsEof())
    {
        GD.Print(reader.ReadRow()["Name"]);
    }
}
```

C++ (GDExtension)
```cpp
#include <godot_cpp/classes/data_table_reader.hpp>

Ref<DataTableReader> reader;
reader.instantiate();
if (reader->open("user://items.csv") == OK) {
    while (!reader->is_eof()) {
        UtilityFunctions::print(reader->read_row()["Name"]);
    }
}
```

![Editor Output panel: CSV loaded as a table with 3 rows, saved to JSON (OK), start of the JSON text, then three names streamed with DataTableReader](images/Files-Formats-And-Loading/load-and-stream-table.png)

## Class pages

- [DataTable](Class-DataTable), [DataTableReader](Class-DataTableReader), [DataTableSchema](Class-DataTableSchema)
- [RecordReader](Class-RecordReader), [RecordWriter](Class-RecordWriter), [TextDataFile](Class-TextDataFile)
- [JSON](Class-JSON), [INI](Class-INI), [CSV](Class-CSV)
- [ResourceLoader](Class-ResourceLoader), [ResourceSaver](Class-ResourceSaver)
