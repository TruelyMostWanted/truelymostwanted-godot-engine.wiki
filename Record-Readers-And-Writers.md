# Record readers and writers

Read and write a big table file one record at a time: the file is never in memory as a whole. One reader and one writer per text format (CSV, INI, JSON, XML, YAML, TOML), all with the same methods. Related: [Data tables](Data-Tables), [Binary table format](Binary-Table-Format), [Class RecordReader](Class-RecordReader), [Class RecordWriter](Class-RecordWriter).

The snippets below are in the test-project folder [`record-readers-and-writers`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/record-readers-and-writers) (`Example` for the guide, `Test` for the whole API, each in GDScript and C#).

<!-- toc -->
**Contents**

1\. [When to use it](#when-to-use-it)<br>
2\. [The classes](#the-classes)<br>
3\. [Write](#write)<br>
4\. [Read](#read)<br>
&emsp;4.1\. [Stop early](#stop-early)<br>
&emsp;4.2\. [Pages and counting](#pages-and-counting)<br>
&emsp;4.3\. [Errors](#errors)<br>
&emsp;4.4\. [The file stays free](#the-file-stays-free)<br>
&emsp;4.5\. [Layouts that cannot stream](#layouts-that-cannot-stream)<br>
5\. [Write to memory](#write-to-memory)<br>
6\. [Atomic save](#atomic-save)<br>
7\. [DataTable and DataTableReader](#datatable-and-datatablereader)<br>
8\. [Column types while loading](#column-types-while-loading)<br>
9\. [Fast reading](#fast-reading)<br>
10\. [Changes to know](#changes-to-know)<br>
11\. [Platforms](#platforms)<br>
12\. [Further](#further)<br>
13\. [Memory and load peaks (#566)](#memory-and-load-peaks-566)<br>
14\. [Measurements](#measurements)
<!-- /toc -->

## When to use it

- A table file is too big to load as a `DataTable` or as one text (a log, an export, a mod pack with 100,000 records).
- You want the first records fast, or one page in the middle, or to stop at the first match.
- You produce a table from a loop (a generator, a download, a database) and do not want to build it first.
- A small table: use `DataTable.load()` and `DataTable.save()`. They run on the same readers and writers, so the files are the same.

## The classes

| Format | Reader | Writer | A record is |
|---|---|---|---|
| CSV | `CSVReader` | `CSVWriter` | a row |
| INI | `INIReader` | `INIWriter` | a section `[Items.0]` |
| JSON | `JSONReader` | `JSONWriter` | an object of the list |
| XML | `XMLReader` | `XMLWriter` | a child element of the root |
| YAML | `YAMLReader` | `YAMLWriter` | an entry of the sequence |
| TOML | `TOMLReader` | `TOMLWriter` | a table `[[Items]]` |

`RecordReader` and `RecordWriter` are the base classes: everything on this page works on every format. The formats and their options are those of [Data tables](Data-Tables) (`SerializerOptions`).

## Write

Open a writer, write records, close it. The records are the same `Dictionary` that `DataTable.add_row()` takes.

**GDScript**
```gdscript
var writer := JSONWriter.open("user://items.json")
for index in 10000:
    writer.write_record({"Id": index, "Name": "Item %d" % index, "Level": index % 5})
writer.close()
```

**C#**
```csharp
var writer = JsonWriter.Open("user://items.json");
for (int index = 0; index < 10000; index++)
{
    writer.WriteRecord(new Godot.Collections.Dictionary { { "Id", index }, { "Name", $"Item {index}" }, { "Level", index % 5 } });
}
writer.Close();
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/json_writer.hpp>

Ref<JSONWriter> writer = JSONWriter::open("user://items.json");
for (int index = 0; index < 10000; index++) {
    Dictionary item;
    item["Id"] = index;
    item["Name"] = vformat("Item %d", index);
    writer->write_record(item);
}
writer->close();
```

- Columns are the field names in the order they first appear. `set_columns()` fixes them and enables `write_row()` (values in column order).
- `set_table_name()`, `set_row_name()` and `set_key_column()` come before the first record. A key column writes a dictionary of records (a JSON object, named INI and TOML sections); keys must be unique.
- CSV writes its header with the first record: a later record with a new field is an error.
- `write_comment()` writes a comment line in INI, YAML, TOML and XML; CSV and JSON have none.

## Read

`read_record()` returns the next record as a `Dictionary` of the present cells. `is_eof()` is `true` right after the last record, so a plain loop works.

**GDScript**
```gdscript
var reader := JSONReader.open("user://items.json")
while not reader.is_eof():
    var record := reader.read_record()
    print(record["Name"])
```

**C#**
```csharp
var reader = JsonReader.Open("user://items.json");
while (!reader.IsEof())
{
    var record = reader.ReadRecord();
    GD.Print(record["Name"]);
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/json_reader.hpp>

Ref<JSONReader> reader = JSONReader::open("user://items.json");
while (!reader->is_eof()) {
    Dictionary record = reader->read_record();
    UtilityFunctions::print(record["Name"]);
}
```

Memory is one record and a 64 KiB buffer. CSV, INI and XML cells are text; JSON, YAML and TOML cells have the types of the file. To get typed cells of any format, load the file with `DataTable.load()` and a `DataTableSchema`, or read it with a `DataTableReader`.

### Stop early

Leave the loop when you have what you need: the rest of the file is never read.

**GDScript**
```gdscript
while not reader.is_eof():
    var record := reader.read_record()
    if record["Name"] == "Item 9":
        break
print(reader.get_record_index()) # 10
```

**C#**
```csharp
while (!reader.IsEof())
{
    var record = reader.ReadRecord();
    if (record["Name"].AsString() == "Item 9")
    {
        break;
    }
}
GD.Print(reader.GetRecordIndex()); // 10
```

### Pages and counting

`seek_record()` jumps to a record number, `skip_records()` skips without building the cells, `read_records()` reads a bounded page. The reader remembers the file position of every 1024th record it passed, so a jump back or a short jump forward is cheap. `count_records()` scans the file once.

**GDScript**
```gdscript
reader.seek_record(5000)
var page := reader.read_records(50)
print(reader.count_records())
```

**C#**
```csharp
reader.SeekRecord(5000);
var page = reader.ReadRecords(50);
GD.Print(reader.CountRecords());
```

### Errors

An invalid record stops the reader: `get_error()`, `get_error_message()` and `get_error_line()` tell what and where, and the read methods return empty results. Records before the error were read normally. A record above `SerializerOptions.max_record_size` (16 MiB) is an error too, so a broken file cannot fill the memory.

### The file stays free

The reader releases the file at the end of the file, on an error and on `close()`: you can delete or overwrite the file while the reader is still referenced. `seek_record()` opens it again. `close()` ends the reader for good. Freeing the last reference closes it as well.

### Layouts that cannot stream

A few layouts cannot be cut into records without parsing the whole file: INI records spread over the file, an XML table below another element, YAML in flow style or with several documents, TOML keys at the root. The reader parses the file once, prints a warning and `is_streamed()` is `false`. The records read the same, only the memory is that of the whole file.

![Editor Output panel: JSONWriter wrote 10000 records, JSONReader printed the first five and the last record, records read: 10000](images/Record-Readers-And-Writers/write-and-read-records.png)

## Write to memory

`open_buffer()` keeps the output in memory instead of a file: read it with `get_text()` or `get_buffer()` after `close()`. Readers have `open_buffer()` too, for bytes that are already in memory (a download, a `PackedByteArray` from a pack).

**GDScript**
```gdscript
var memory := CSVWriter.open_buffer()
memory.write_record({"Id": 1, "Name": "Sword"})
memory.close()
print(memory.get_text())
var reader := CSVReader.open_buffer(memory.get_buffer())
```

**C#**
```csharp
var memory = CsvWriter.OpenBuffer();
memory.WriteRecord(new Godot.Collections.Dictionary { { "Id", 1 }, { "Name", "Sword" } });
memory.Close();
GD.Print(memory.GetText());
var reader = CsvReader.OpenBuffer(memory.GetBuffer());
```

## Atomic save

A file is written to `<path>.tmp` and moved over `<path>` by `close()`. If anything fails before (an invalid record, a full disk), the `.tmp` file is deleted and the old file stays as it was. Check the result of `close()`: the file is not complete before.

**GDScript**
```gdscript
var writer := JSONWriter.open("user://items.json")
writer.set_key_column("Id")
writer.write_record({"Id": "a", "Name": "New"})
var error := writer.write_record({"Id": "a", "Name": "Again"}) # ERR_INVALID_DATA: repeated key
print(writer.get_error_message())
```

**C#**
```csharp
var writer = JsonWriter.Open("user://items.json");
writer.SetKeyColumn("Id");
writer.WriteRecord(new Godot.Collections.Dictionary { { "Id", "a" }, { "Name", "New" } });
var error = writer.WriteRecord(new Godot.Collections.Dictionary { { "Id", "a" }, { "Name", "Again" } }); // Error.InvalidData: repeated key
GD.Print(writer.GetErrorMessage());
```

After the error the writer is closed and `items.json` is still the file it was.

## DataTable and DataTableReader

`DataTable.load()`, `DataTable.save()`, `DataTable.to_text()` and `DataTableReader` use these readers and writers for the text formats. `DataTableReader` gives typed rows (with a `DataTableSchema`) and streams every text format now. The text a writer produces is byte-identical to `DataTable.save()` of the same table.

## Column types while loading

`DataTable.load()` builds the table typed while it reads, with a `DataTableSchema` and without one, so a load never holds a `Variant` per cell:

- A column the schema types as `int`, `float`, `bool` or `String` converts each cell when it arrives.
- Without a schema the reader infers the type of each column from its cells as they come. The rules are the ones of `SerializerOptions.infer_types`: the first cell sets the type, `int` and `float` make `float`, anything else that differs makes `String`. Only a text that writes back unchanged counts as a number or `bool` (`007`, `+5`, `TRUE` stay text).
- A column that turns to text keeps the text it was read as: `1`, `1.50` and `1e5` before an `x` stay `"1"`, `"1.50"` and `"1e5"`. A float whose text is not the shortest form (`1.50`, `1e5`) keeps that text on the side until the load ends, which costs a little memory in a float column that is written with trailing zeros.
- JSON, YAML and TOML pass typed values: a column keeps the type of its first cell, JSON numbers that are all whole become `int`, and a column with different types (or `null`, arrays, dictionaries) stays a `Variant` column.

## Fast reading

- CSV, JSON, INI, XML, YAML and TOML read plain records straight from the read window: flat key/value cells, numbers, text and `true`/`false`, with no `Variant` and no `String` per cell.
- Other shapes use the generic reader, which reads the same bytes as before: nested values, unusual escapes, CDATA, comments, multi-line values and keyed records. A malformed number also falls back, so the error is the same as before.
- No API change: the readers, writers and `DataTable` calls stay the same.
- No library, no threads, no SIMD: it works on every platform, including the Web export.

## Changes to know

- `SerializerOptions.sort_keys` no longer reorders the records: a keyed JSON table and the INI sections keep the order of the rows. The keys inside a record are still sorted.
- `CSVReader` follows the CSV codec rules: an empty unquoted cell is absent, `""` is an empty text, a row with more cells than the header adds a `column_N` column, empty and repeated header names become `column_N` and `name_2`. Its row methods are named after records: `seek_record()`, `count_records()`, `skip_records()`, `get_record_index()`.

## Platforms

Works on Windows, Linux, macOS, Android, iOS and in the Web export: files are read and written through `FileAccess` (`user://` and the PCK), nothing runs in a thread, buffers are 64 KiB. A writer cannot write into the PCK or `res://` of an exported game.

## Further

- Issue: #537. Related: [CSV](CSV), [JSON](JSON), [INI](INI), [XML](XML), [YAML](YAML), [TOML](TOML).

## Memory and load peaks (#566)

Machine: AMD Ryzen 9 9900X (12 cores), 64 GB RAM, Windows 11. Build: editor debug build with Mono. 100,000 rows of the 10-column Item table (ints, floats, a bool, four texts), median of 3 runs, one process per run. The peaks are static memory (`OS.get_static_memory_peak_usage()`); the loaded table is 14.2 MB.

With a `DataTableSchema` (the columns are typed by the schema):

| Format | Load time before | Load time after | Load peak before | Load peak after | Save peak before | Save peak after |
|---|---|---|---|---|---|---|
| JSON | 2269.3 ms | 652.7 ms | 364.63 MB | 22.37 MB | 301.51 MB | <= 152.3 KB |
| CSV | 475.5 ms | 63.0 ms | 160.67 MB | 22.37 MB | 152.35 MB | <= 152.3 KB |
| INI | 3727.8 ms | 658.6 ms | 456.45 MB | 22.37 MB | 253.45 MB | <= 152.3 KB |
| XML | 7737.3 ms | 738.4 ms | 1563.09 MB | 22.37 MB | 1305.53 MB | <= 152.3 KB |
| YAML | 836.0 ms | 560.1 ms | 336.47 MB | 22.37 MB | 289.76 MB | <= 152.3 KB |
| TOML | 1044.3 ms | 577.7 ms | 339.07 MB | 22.37 MB | 287.97 MB | <= 152.3 KB |

Without a schema (the column types come from the cells):

| Format | Load time, `Variant` per cell | Load time, typed while reading | Load peak, `Variant` per cell | Load peak, typed while reading |
|---|---|---|---|---|
| JSON | 1144.2 ms | 619.9 ms | 114.14 MB | 22.37 MB |
| CSV | 673.7 ms | 89.6 ms | 133.31 MB | 22.37 MB |
| INI | 753.3 ms | 687.9 ms | 114.14 MB | 22.37 MB |
| XML | 1004.8 ms | 747.5 ms | 133.31 MB | 22.37 MB |
| YAML | 747.2 ms | 552.5 ms | 107.12 MB | 22.37 MB |
| TOML | 619.5 ms | 569.3 ms | 105.81 MB | 22.37 MB |

- The load peak is 1.6x the table for every format, with and without a schema (before: 8x to 110x). The save peak is the 64 KiB write buffer plus one record; the value is an upper bound (the peak of building the table before the call).
- A `DataTableReader` pass over all 100,000 rows takes 241 ms (CSV) to 771 ms (XML) and keeps below 80 KB of extra memory.
- TOML loads 1.8x faster than before (1044 ms): the TOML parser reads plain strings, numbers and keys on short paths.

## Measurements

Machine: AMD Ryzen 9 9900X, Windows 11. Build: editor build with `module_mono_enabled=yes tests=yes`, no LTO. Measured with `DataTable::load_table()` on 100,000 rows, median of 5 loads, in ms. Expected = 2x the #566 result.

| Format | Before | Expected | Measured | Min of 5 |
|---|---|---|---|---|
| CSV | 74.5 | 58 | 58.0 | 56.0 |
| JSON | 576 | 104 | 54.4 | 53.9 |
| INI | 608 | 91 | 103.7 | 99.9 |
| XML | 786 | 111 | 78.6 | 76.3 |
| YAML | 497 | 85 | 85.2 | 83.1 |
| TOML | 597 | 95 | 99.9 | 98.6 |

- CSV, JSON, XML and YAML meet the expected values. INI (+14%) and TOML (+5%) are above them; the machine was loaded during those runs, and divided by the load factor INI is about 91 and TOML about 88 ms.
- 8 MiB file, synchronous load, min of 5 (the frame limit is 33 ms): XML 17.1, JSON 20.4, YAML 26.2, TOML 33.0, INI 34.7, CSV 34.5 ms. The 4 MiB limit (`filesystem/data_tables/document_limit_mb`) stays.
- Playtest in the Data Tables dock: all six formats, small and 10,000-row files, edit and save; no console errors. The worst open frame was 684 ms (INI and XML at 2-3 MiB).
- Script-side compatibility: GDScript and C# load the same tables; the `data-tables` test project covers `load_array` for all six formats.
