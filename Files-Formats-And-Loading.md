# Files, formats and loading

> [!IMPORTANT]
> **VERSION:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#526](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/526)

Where the code for reading and writing a data file lives, and which call to use. Short version: **the logic sits in the format layer, the objects and the loaders only call it.**

Layers, from the disk up: file access, format layer, objects, entry points. See the guides [Data Tables](Data-Tables), [Text Serialization](Text-Serialization), [Binary Table Format](Binary-Table-Format) and [Data Docks](Data-Docks).

<!-- toc -->
**Contents**

1\. [The layers](#the-layers)<br>
2\. [1. File access](#1-file-access)<br>
3\. [2. Format layer](#2-format-layer)<br>
4\. [3. Objects](#3-objects)<br>
5\. [4. Entry points](#4-entry-points)<br>
&emsp;5.1\. [Godot precedent](#godot-precedent)<br>
6\. [Call path of one load and one save](#call-path-of-one-load-and-one-save)<br>
7\. [Whole file or record by record](#whole-file-or-record-by-record)<br>
8\. [Which entry point](#which-entry-point)<br>
9\. [Examples](#examples)<br>
10\. [Class pages](#class-pages)
<!-- /toc -->

## The layers

```mermaid
flowchart TB
    subgraph L4["4. Entry points (thin)"]
        A1["CSVDeserializer.deserialize_from_file() / JSONSerializer.serialize_to_file() ..."]
        A2["ResourceLoader.load() / ResourceSaver.save()"]
        A3["DataTableReader.open()"]
    end
    subgraph L3["3. Objects"]
        O1["DataTable"]
        O2["TOML, YAML, INI, XML, CSV (text + data), JSON"]
        O3["DataTableReader (cursor)"]
    end
    subgraph L2["2. Format layer (the logic)"]
        F1["Serializer / Deserializer, Reader / Writer per format module"]
        F2["DataMapper (objects and plain values), TextValues (plain values and text)"]
        F3["DataTableBinary (.gdtable)"]
        F4["Row cursors (csv, json, gdtable, SQLite)"]
    end
    subgraph L1["1. File access"]
        D1["FileAccess / DirAccess"]
        D2["res:// user:// PCK path prefixes"]
    end
    A1 --> F1
    A2 --> O1
    A2 --> O2
    A3 --> O3
    O1 --> F3
    O3 --> F4
    O2 --> F2
    F1 --> F2
    F1 --> D1
    F3 --> D1
    F4 --> D1
    D1 --> D2
```

- Each layer calls only the layer below it.
- A new text format is one new module with its own Serializer, Deserializer, Reader and Writer. A new table format registers a codec or a row cursor.

## 1. File access

- Every file goes through `FileAccess` and `DirAccess`: no `fopen`, no `std::fstream`.
- So `res://`, `user://`, files in a PCK and the [path prefixes](Path-Prefixes) work the same on every platform, also in the Web export.
- On the Web, write only to `user://`; `res://` and the PCK are read-only.
- Nothing in this layer knows a format.

## 2. Format layer

- **The format modules** (`json`, `csv`, `ini`, `xml`, `yaml`, `toml`): each has a `<Format>Serializer` and `<Format>Deserializer` (typed values to and from text and files), a `<Format>Reader` and `<Format>Writer` (record by record) and `<Format>Options`. The type always comes from the call, never from the file.
- **`DataMapper`** (`core/io/data_mapper.h`): objects, typed arrays and resources to plain values and back. Every format is built on it.
- **`TextValues`** (`core/io/text_values.h`): one write and one read function per text format for a tree of plain values. A format whose module is off returns `ERR_UNAVAILABLE`.
- **`DataTableBinary`** (`core/io/data_table_binary.cpp`): the `.gdtable` format, see [Binary Table Format](Binary-Table-Format).
- **Row cursors** (`DataTableRowCursor`): the modules `csv`, `json` and `sqlite` and the binary format register one per file ending. `DataTableReader` opens a file through it.
- **SQLite** (`modules/sqlite`): a table as a database table, see [SQLite](SQLite).
- A writer writes to `file.tmp` and renames it at the end, so a failed save leaves the old file.

## 3. Objects

- **`DataTable`**: typed columns, rows stored per column; the model of the docks.
- **`TOML`, `YAML`, `INI`, `XML`, `CSV`**: one file as a resource. `text` is the text with its comments, `data` its parsed content, read-only. Changing a value means a changed copy of `data` and the serializer.
- **`JSON`**: Godot's own class, a `Resource` without `text`.
- **`DataTableReader`**: a cursor over a table file (`open()`, `read_row()`, `seek_row()`, `is_eof()`). It owns its file and frees it at the end.
- Objects hold data and signals. They do not parse.

## 4. Entry points

- **`<Format>Serializer` / `<Format>Deserializer`**: static functions for files and text, for example `CSVDeserializer.deserialize_from_file(path)` (records, or the type you name) and `JSONSerializer.serialize_to_file(path, value)`. The `try_` variants return a `DataResult` and print nothing.
- **`ResourceLoader.load()` / `ResourceSaver.save()`**: a `.gdtable` is a `DataTable` (`ResourceFormatLoaderDataTable`, `ResourceFormatSaverDataTable`). A `.toml`, `.yaml`, `.ini`, `.xml`, `.csv` or `.tsv` file loads as its resource (`ResourceFormatLoaderTextData`), a `.json` file as `JSON`.
- A `.csv` that you want as a table does not go through `ResourceLoader`: its cache would hold the `CSV` resource, not a table. Read it with `CSVDeserializer` and make the table with `DataTable.create_from_records()`.

### Godot precedent

- `Image.load_from_file()` and `ResourceFormatLoaderImage` both call `ImageLoader` and its `ImageFormatLoader`s.
- `JSON.parse()` and `ResourceFormatLoaderJSON` both end in the same parser.
- Here: the serializers and the resource loaders of a format end in the same code of its module.
- Rule: no parsing in the object, no parsing in the `ResourceLoader` glue.

## Call path of one load and one save

```mermaid
sequenceDiagram
    participant U as Script or C++
    participant D as CSVDeserializer
    participant M as DataMapper
    participant F as FileAccess
    participant S as CSVSerializer
    U->>D: deserialize_from_file("user://items.csv")
    D->>F: open and read
    F-->>D: lines
    D->>M: cells to values (layout or type)
    M-->>D: records
    D-->>U: Array of records
    U->>U: DataTable.create_from_records(records)
    U->>S: serialize_to_file("user://items.json", records) (JSONSerializer)
    S->>F: write file.tmp
    F-->>S: rename to the file
    S-->>U: OK
```

## Whole file or record by record

- **Whole file** (`<Format>Deserializer`, `DataTable` as a resource): the result is in memory afterwards.
- **Record by record**: `<Format>Reader` and `<Format>Writer` take one record at a time, and `DataTableReader` one row at a time. Their class pages say what each format does; this page promises no size limit.
- Where the time goes: not in `FileAccess` but in building a `String` and a `Variant` per cell.
- No numbers are measured for 0.3.3 here; the pages of the classes have none either.

## Which entry point

- **Table or resource?** Table when you want typed rows and columns (`DataTable`). Resource (`TOML`, `INI`, ...) when you want the file with its comments and its read-only `data`.
- **Threads:** nothing is read in a thread by itself. Load in your own thread, with `ResourceLoader.load_threaded_request()` for resources, or use the `request_` functions of the serializers.
- **Cache:** only `ResourceLoader` caches. The deserializers and `DataTableReader` read the file every time.
- **Web:** one thread, little memory: read big files record by record, write to `user://`.

| I want to ... | Use |
|---|---|
| Records or typed objects from a text file | `<Format>Deserializer.deserialize_from_file(path)` |
| A table from records | `DataTable.create_from_records(records)` |
| Write records or objects to a text file | `<Format>Serializer.serialize_to_file(path, value)` |
| Use a `.gdtable` as a resource (Inspector, `preload`) | `ResourceLoader.load()` / `ResourceSaver.save()` |
| Read a file row by row, typed | `DataTableReader` |
| Read or write records as dictionaries | `JSONReader`, `CSVWriter`, ... |
| Read a file with its comments | `TOML`, `YAML`, `INI`, `XML`, `CSV` resources |
| Parse a string | `<Format>Deserializer.deserialize()`, `JSON.parse()` |

## Examples

**Load a CSV as a table and save it as JSON**

GDScript
```gdscript
var records: Array = CSVDeserializer.deserialize_from_file("user://items.csv")
var table := DataTable.create_from_records(records)
JSONSerializer.serialize_to_file("user://items.json", records)
```

C#
```csharp
Godot.Collections.Array records = CsvDeserializer.DeserializeFromFile("user://items.csv").AsGodotArray();
DataTable table = DataTable.CreateFromRecords(records);
JsonSerializer.SerializeToFile("user://items.json", records);
```

C++ (GDExtension)
```cpp
#include <godot_cpp/classes/csv_deserializer.hpp>
#include <godot_cpp/classes/data_table.hpp>
#include <godot_cpp/classes/json_serializer.hpp>

Array records = CSVDeserializer::deserialize_from_file("user://items.csv");
Ref<DataTable> table = DataTable::create_from_records(records);
JSONSerializer::serialize_to_file("user://items.json", records);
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

**Read a file row by row**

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

## Class pages

- [DataTable](Class-DataTable), [DataTableReader](Class-DataTableReader), [DataResult](Class-DataResult)
- [JSON](Class-JSON), [INI](Class-INI), [CSV](Class-CSV)
- [CSVSerializer](Class-CSVSerializer), [CSVDeserializer](Class-CSVDeserializer), [JSONSerializer](Class-JSONSerializer), [CSVReader](Class-CSVReader), [CSVWriter](Class-CSVWriter)
- [ResourceLoader](Class-ResourceLoader), [ResourceSaver](Class-ResourceSaver)
