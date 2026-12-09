# RecordReader

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Base class of the readers that read a table file record by record.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Method descriptions](#method-descriptions)<br>
&emsp;3.1\. [close](#close)<br>
&emsp;3.2\. [count_records](#count_records)<br>
&emsp;3.3\. [get_error](#get_error)<br>
&emsp;3.4\. [get_error_line](#get_error_line)<br>
&emsp;3.5\. [get_error_message](#get_error_message)<br>
&emsp;3.6\. [get_line](#get_line)<br>
&emsp;3.7\. [get_path](#get_path)<br>
&emsp;3.8\. [get_record_index](#get_record_index)<br>
&emsp;3.9\. [get_table_name](#get_table_name)<br>
&emsp;3.10\. [get_warning](#get_warning)<br>
&emsp;3.11\. [is_eof](#is_eof)<br>
&emsp;3.12\. [is_keyed](#is_keyed)<br>
&emsp;3.13\. [is_open](#is_open)<br>
&emsp;3.14\. [is_streamed](#is_streamed)<br>
&emsp;3.15\. [parse_document](#parse_document)<br>
&emsp;3.16\. [read_record](#read_record)<br>
&emsp;3.17\. [read_records](#read_records)<br>
&emsp;3.18\. [seek_record](#seek_record)<br>
&emsp;3.19\. [skip_records](#skip_records)
<!-- /toc -->

## Description

A [RecordReader](Class-RecordReader) reads a text table file one record at a time, as a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) of the present cells keyed by column name. Memory use is one record and a 64 KiB read buffer, not the size of the file, so it suits files that are too large to load as a [DataTable](Class-DataTable). There is one subclass per format: [CSVReader](Class-CSVReader), [INIReader](Class-INIReader), [JSONReader](Class-JSONReader), [XMLReader](Class-XMLReader), [YAMLReader](Class-YAMLReader) and [TOMLReader](Class-TOMLReader). A record is a row of a CSV file, a section of an INI file, an element of a JSON, YAML or TOML list, or a child element of the XML root. The syntax and the table layouts are the ones [`DataTable.load()`](Class-DataTable#load) reads from the same format.

A reader is opened with the static `open()` of its subclass (or `open_buffer()` for bytes already in memory). It cannot be created with `new()`.

Records are read in order with [`read_record()`](#read_record) or [`read_records()`](#read_records). [`skip_records()`](#skip_records) and [`seek_record()`](#seek_record) move to a record number, for example to show one page of a table: the reader remembers the file position of every 1024th record it has passed, so a jump reads at most 1024 records after the nearest known position. [`count_records()`](#count_records) reads the file once to count the records, on the calling thread.

The reader looks one record ahead, so [`is_eof()`](#is_eof) is `true` right after the last record has been read. At the end of the file, on an error and on [`close()`](#close) the reader releases the file at once: the file can be deleted or overwritten while the reader is still referenced. [`seek_record()`](#seek_record) opens it again. [`close()`](#close) ends the reader for good.

If a record is invalid, the reader stops: [`get_error()`](#get_error) returns the error and the read methods return empty results. Records before the error are read normally. A record that is larger than [`SerializerOptions.max_record_size`](Class-SerializerOptions#max_record_size) is an error too.

**Whole file fallback:** a few layouts cannot be cut into records without parsing the whole file: INI records spread over several places of the file, an XML table below another element, YAML in flow style or with several documents, TOML keys at the root. The reader then parses the file once when it opens, prints a warning, and [`is_streamed()`](#is_streamed) returns `false`. The records are read the same way, but the memory use is that of the whole file.

The file is read through [FileAccess](https://docs.godotengine.org/en/stable/classes/class_fileaccess.html), so `res://`, `user://` and packed files work on every platform, including the Web export. Nothing is read in a thread.

**GDScript**
```gdscript
var reader = JSONReader.open("user://items.json")
while not reader.is_eof():
	var record = reader.read_record()
	print(record["Name"])
	if record["Name"] == "Sword":
		break # Stops early: the rest of the file is never read.
reader.close()
```

**C#**
```csharp
var reader = JsonReader.Open("user://items.json");
while (!reader.IsEof())
{
    var record = reader.ReadRecord();
    GD.Print(record["Name"]);
    if ((string)record["Name"] == "Sword")
    {
        break; // Stops early: the rest of the file is never read.
    }
}
reader.Close();
```

**Note:** A reader should be used by one thread at a time.

See the guide [Record readers and writers](Record-Readers-And-Writers).

## Methods

| Return | Method |
|---|---|
| void | [close](#close)() |
| int | [count_records](#count_records)() |
| int | [get_error](#get_error)() const |
| int | [get_error_line](#get_error_line)() const |
| String | [get_error_message](#get_error_message)() const |
| int | [get_line](#get_line)() const |
| String | [get_path](#get_path)() const |
| int | [get_record_index](#get_record_index)() const |
| String | [get_table_name](#get_table_name)() const |
| String | [get_warning](#get_warning)() const |
| bool | [is_eof](#is_eof)() const |
| `bool` | [is_keyed](#is_keyed)() const |
| bool | [is_open](#is_open)() const |
| bool | [is_streamed](#is_streamed)() const |
| Dictionary | [read_record](#read_record)() |
| Array | [read_records](#read_records)(int count) |
| Variant | [parse_document](#parse_document)() |
| int | [seek_record](#seek_record)(int record) |
| int | [skip_records](#skip_records)(int count) |

## Method descriptions

### close

`void close()`

Closes the file and frees the buffers. The reader is at its end afterwards; reading and [`seek_record()`](#seek_record) fail with an error. The file is also closed when the last reference to the reader goes away.

### count_records

`int count_records()`

Returns the number of records. The first call reads on to the end of the file and returns to the current record (a full scan for a large file); later calls return the stored number. Returns `-1` if the file has an invalid record (see [`get_error()`](#get_error)) or the reader is closed.

### get_error

`int get_error() const`

Returns `OK`, or the error of the invalid record that stopped the reader (`ERR_PARSE_ERROR`, `ERR_INVALID_DATA` for a file that holds no table, `ERR_OUT_OF_MEMORY` for a record above [`SerializerOptions.max_record_size`](Class-SerializerOptions#max_record_size)). See [`get_error_message()`](#get_error_message).

### get_error_line

`int get_error_line() const`

Returns the 1-based line of the error, or `0` if there is none.

### get_error_message

`String get_error_message() const`

Returns the message of the error, for example `Line 7: the quoted cell is not closed.`, or an empty string if there is none.

### get_line

`int get_line() const`

Returns the 1-based line of the next record. A record that spans several lines makes it larger than the record number.

### get_path

`String get_path() const`

Returns the path the reader was opened with, or an empty string for `open_buffer()`.

### get_record_index

`int get_record_index() const`

Returns the index (from `0`) of the record that the next [`read_record()`](#read_record) returns.

### get_table_name

`String get_table_name() const`

Returns the name of the table as the file gives it: the key a JSON or YAML list is under, the root element of an XML file, the section prefix of an INI file. Returns an empty string if the file does not name its table (a JSON list at the root, CSV).

### get_warning

`String get_warning() const`

Returns why the reader does not stream (the file is read whole once, see [`is_streamed()`](#is_streamed)), or an empty string.

### is_eof

`bool is_eof() const`

Returns `true` if there are no more records: right after the last one has been read, or when the file has none, or on an error, or when the reader is closed.

### is_keyed
`bool` **is_keyed**() const

Returns `true` if the records carry their key in the field `Key`: a dictionary of records, INI sections by name, or a CSV whose first header cell is empty. [DataTable](Class-DataTable) makes that field its [`DataTable.key_column`](Class-DataTable#key_column).

### is_open

`bool is_open() const`

Returns `true` until [`close()`](#close) is called. A reader that has read to the end of the file is still open: it released the file, and [`seek_record()`](#seek_record) opens it again.

### is_streamed

`bool is_streamed() const`

Returns `true` if the file is read record by record, and `false` if the layout of the file made the reader parse it whole once (see the description).

### parse_document

`Variant parse_document()`

Reads the whole file or buffer as one tree (`Dictionary` or `Array`) with the document parser of the format, the same one the reader uses for nested records and for files that do not stream. The tree is the `data` the format class (`JSON`, `CSV`, `INI`, `XML`, `YAML`, `TOML`) gets from the same text. The text properties of the `format` given to `open()` apply (for example `CSV.delimiter`); that instance is not changed. The record position does not change. Returns `null` on an error: see [`get_error_message()`](#get_error_message) and [`get_error_line()`](#get_error_line).

Use [`read_record()`](#read_record) for large tables (one record in memory) and `parse_document()` for a small file when you need the nesting (sub-sections, child elements); it keeps the whole file in memory.

**GDScript**
```gdscript
var reader := JSONReader.open("user://items.json")
var first := reader.read_record()
var tree = reader.parse_document()
if tree == null:
	print(reader.get_error_message())
```

**C#**
```csharp
var reader = JsonReader.Open("user://items.json");
var first = reader.ReadRecord();
var tree = reader.ParseDocument();
if (tree.VariantType == Variant.Type.Nil)
{
    GD.Print(reader.GetErrorMessage());
}
```

**C++ (GDExtension)**
```cpp
Ref<JSONReader> reader = JSONReader::open("user://items.json");
Dictionary first = reader->read_record();
Variant tree = reader->parse_document();
if (tree.get_type() == Variant::NIL) {
	UtilityFunctions::print(reader->get_error_message());
}
```

### read_record

`Dictionary read_record()`

Reads the next record: the present cells keyed by column name. Returns an empty [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) at the end of the file or on an error, and also for a record whose cells are all absent: use [`is_eof()`](#is_eof) and [`get_error()`](#get_error) to tell them apart. CSV and XML cells are text; INI cells follow [`INI.value_style`](Class-INI#value_style); JSON, YAML and TOML cells have the types of the file.

### read_records

`Array read_records(int count)`

Reads up to `count` records. The records are all in memory at once: read large files in pages with a bounded `count`. Fewer are returned at the end of the file or on an error.

### seek_record

`int seek_record(int record)`

Moves to the record `record` (from `0`; [`read_record()`](#read_record) then returns it; the number of records is the end of the file and returns `OK`) and clears the error. Returns `ERR_FILE_EOF` if the file has fewer records (the reader is at the end), the error of an invalid record before it, and `ERR_UNCONFIGURED` if the reader is closed. Moving back, or forward within 1024 records, is cheap once the reader has passed the record; a first jump far ahead reads every record on the way (without building them). After the end of the file or an error, the file is opened again.

### skip_records

`int skip_records(int count)`

Skips `count` records without building their cells. Returns `OK`, `ERR_FILE_EOF` if the file ends first, or the error of an invalid record.
