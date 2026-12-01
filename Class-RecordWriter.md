# RecordWriter

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Base class of the writers that write a table file record by record.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Method descriptions](#method-descriptions)<br>
&emsp;3.1\. [close](#close)<br>
&emsp;3.2\. [get_buffer](#get_buffer)<br>
&emsp;3.3\. [get_columns](#get_columns)<br>
&emsp;3.4\. [get_error](#get_error)<br>
&emsp;3.5\. [get_error_message](#get_error_message)<br>
&emsp;3.6\. [get_key_column](#get_key_column)<br>
&emsp;3.7\. [get_path](#get_path)<br>
&emsp;3.8\. [get_record_count](#get_record_count)<br>
&emsp;3.9\. [get_row_name](#get_row_name)<br>
&emsp;3.10\. [get_table_name](#get_table_name)<br>
&emsp;3.11\. [get_text](#get_text)<br>
&emsp;3.12\. [is_open](#is_open)<br>
&emsp;3.13\. [set_columns](#set_columns)<br>
&emsp;3.14\. [set_key_column](#set_key_column)<br>
&emsp;3.15\. [set_row_name](#set_row_name)<br>
&emsp;3.16\. [set_table_name](#set_table_name)<br>
&emsp;3.17\. [write_comment](#write_comment)<br>
&emsp;3.18\. [write_record](#write_record)<br>
&emsp;3.19\. [write_records](#write_records)<br>
&emsp;3.20\. [write_row](#write_row)
<!-- /toc -->

## Description

A [RecordWriter](Class-RecordWriter) writes a text table file one record at a time, from a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) of cells keyed by column name or from an [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) of values. Memory use is one record and a 64 KiB write buffer, not the size of the document, so it suits tables that are too large to build a [DataTable](Class-DataTable) or a whole text for. There is one subclass per format: [CSVWriter](Class-CSVWriter), [INIWriter](Class-INIWriter), [JSONWriter](Class-JSONWriter), [XMLWriter](Class-XMLWriter), [YAMLWriter](Class-YAMLWriter) and [TOMLWriter](Class-TOMLWriter). The text is the same that [`DataTable.save()`](Class-DataTable#save) writes in that format. They cannot be created with `new()` (except [XMLWriter](Class-XMLWriter), which also writes plain XML elements): open one with the static `open()` of its subclass, or `open_buffer()` to keep the output in memory.

**Setup:** set the table name, row name, key column and columns first ([`set_table_name()`](#set_table_name), [`set_row_name()`](#set_row_name), [`set_key_column()`](#set_key_column), [`set_columns()`](#set_columns)); they cannot change after the first record. Without [`set_columns()`](#set_columns), the columns are the field names of the records in the order they first appear. A cell that a record does not have is absent in the file. With a key column the records are written as a dictionary of records; the keys must be unique, a missing or repeated key is an error.

**Atomic save:** a file is written to `path.tmp` and moved over `path` by [`close()`](#close). If anything fails before that (an invalid record, a full disk), the temporary file is deleted and the original file is left as it was. Freeing the last reference to a writer closes it. On an error the writer is closed: [`get_error()`](#get_error) returns the error, and the writing methods return it.

**Whole document:** [`close()`](#close) writes what ends the document (a closing bracket, the closing root element). Call it, and check its result: the file is not complete before.

The file is written through [FileAccess](https://docs.godotengine.org/en/stable/classes/class_fileaccess.html), so `user://` works on every platform, including the Web export. Nothing is written in a thread.

**GDScript**
```gdscript
var writer = JSONWriter.open("user://items.json")
for i in 100000:
	writer.write_record({"Id": i, "Name": "Item %d" % i})
if writer.close() != OK:
	print(writer.get_error_message())

# In memory.
var memory = CSVWriter.open_buffer()
memory.write_record({"Id": 1, "Name": "Sword"})
memory.close()
print(memory.get_text())
```

**C#**
```csharp
var writer = JsonWriter.Open("user://items.json");
for (int i = 0; i < 100000; i++)
{
    writer.WriteRecord(new Godot.Collections.Dictionary { { "Id", i }, { "Name", $"Item {i}" } });
}
if (writer.Close() != Error.Ok)
{
    GD.Print(writer.GetErrorMessage());
}

// In memory.
var memory = CsvWriter.OpenBuffer();
memory.WriteRecord(new Godot.Collections.Dictionary { { "Id", 1 }, { "Name", "Sword" } });
memory.Close();
GD.Print(memory.GetText());
```

**Note:** A writer should be used by one thread at a time.

See the guide [Record readers and writers](Record-Readers-And-Writers).

## Methods

| Return | Method |
|---|---|
| int | [close](#close)() |
| PackedByteArray | [get_buffer](#get_buffer)() const |
| PackedStringArray | [get_columns](#get_columns)() const |
| int | [get_error](#get_error)() const |
| String | [get_error_message](#get_error_message)() const |
| String | [get_key_column](#get_key_column)() const |
| String | [get_path](#get_path)() const |
| int | [get_record_count](#get_record_count)() const |
| String | [get_row_name](#get_row_name)() const |
| String | [get_table_name](#get_table_name)() const |
| String | [get_text](#get_text)() const |
| bool | [is_open](#is_open)() const |
| void | [set_columns](#set_columns)(PackedStringArray columns) |
| void | [set_key_column](#set_key_column)(String column) |
| void | [set_row_name](#set_row_name)(String name) |
| void | [set_table_name](#set_table_name)(String name) |
| int | [write_comment](#write_comment)(String text) |
| int | [write_record](#write_record)(Dictionary record) |
| int | [write_records](#write_records)(Array records) |
| int | [write_row](#write_row)(Array values) |

## Method descriptions

### close

`int close()`

Writes the end of the document, flushes the buffer and replaces the file with the temporary file. Returns `OK`, or the error that stopped the writer. A closed writer cannot write; [`get_text()`](#get_text) and [`get_buffer()`](#get_buffer) work on a closed `open_buffer()` writer. Calling [`close()`](#close) again returns the same result.

### get_buffer

`PackedByteArray get_buffer() const`

Returns the output of an `open_buffer()` writer as UTF-8 bytes. Call it after [`close()`](#close) for the complete document. Prints an error and returns an empty array for a writer that writes a file.

### get_columns

`PackedStringArray get_columns() const`

Returns the columns: the ones set with [`set_columns()`](#set_columns), then the field names found in the records so far.

### get_error

`int get_error() const`

Returns `OK`, or the error that stopped the writer: `ERR_INVALID_DATA` for a record that does not fit (a missing or repeated key, a field that is no column after the header), `ERR_INVALID_PARAMETER`, or `ERR_FILE_CANT_WRITE`. See [`get_error_message()`](#get_error_message).

### get_error_message

`String get_error_message() const`

Returns the message of the error, or an empty string if there is none.

### get_key_column

`String get_key_column() const`

Returns the key column, or an empty string if records are written as a list.

### get_path

`String get_path() const`

Returns the path the writer was opened with, or an empty string for `open_buffer()`.

### get_record_count

`int get_record_count() const`

Returns the number of records written so far.

### get_row_name

`String get_row_name() const`

Returns the name of one record element, for the formats that name it (XML).

### get_table_name

`String get_table_name() const`

Returns the name of the table, for the formats that name it (the INI section prefix, the XML root element, the YAML and TOML key, the JSON root key). Empty means the default `Items`.

### get_text

`String get_text() const`

Returns the output of an `open_buffer()` writer as text. Call it after [`close()`](#close) for the complete document. Prints an error and returns an empty string for a writer that writes a file.

### is_open

`bool is_open() const`

Returns `true` until [`close()`](#close) is called or an error stops the writer.

### set_columns

`void set_columns(PackedStringArray columns)`

Sets the columns and their order (CSV header, INI key order). Call it before the first record. [`write_row()`](#write_row) needs it.

### set_key_column

`void set_key_column(String column)`

Sets the column whose text is the key of each record: the records are written as a dictionary of records (JSON object, YAML mapping, INI and TOML named sections) with the key column left out of the record. Call it before the first record.

### set_row_name

`void set_row_name(String name)`

Sets the name of one record element, for the formats that name it (XML). Call it before the first record.

### set_table_name

`void set_table_name(String name)`

Sets the name of the table, for the formats that name it. Call it before the first record.

### write_comment

`int write_comment(String text)`

Writes `text` as a comment line at the current place of the file, for the formats that have comments (INI, YAML, TOML, XML). Returns `ERR_UNAVAILABLE` for CSV and JSON, and for YAML in flow style, `ERR_INVALID_PARAMETER` if the text has a line break (or `--` in XML).

### write_record

`int write_record(Dictionary record)`

Writes one record: the cells keyed by column name. Fields that are no column yet add a column, until the header of the format is written (CSV: with the first record). Returns `OK`, or the error that stopped the writer.

### write_records

`int write_records(Array records)`

Writes each element of `records` with [`write_record()`](#write_record) ([Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html)) or [`write_row()`](#write_row) ([Array](https://docs.godotengine.org/en/stable/classes/class_array.html)) and stops at the first error.

### write_row

`int write_row(Array values)`

Writes one record from the values in the order of the columns ([`set_columns()`](#set_columns)); fewer values than columns leave the last cells absent. Returns `ERR_INVALID_PARAMETER` if there are more values than columns.
