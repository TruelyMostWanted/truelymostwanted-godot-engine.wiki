# CSVReader

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#439](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/439) [!454](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/454)

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Reads a CSV file line by line.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Method Descriptions](#method-descriptions)<br>
&emsp;3.1\. [close](#close)<br>
&emsp;3.2\. [get_column_names](#get_column_names)<br>
&emsp;3.3\. [get_line](#get_line)<br>
&emsp;3.4\. [get_result](#get_result)<br>
&emsp;3.5\. [get_separator](#get_separator)<br>
&emsp;3.6\. [is_eof](#is_eof)<br>
&emsp;3.7\. [is_open](#is_open)<br>
&emsp;3.8\. [open](#open)<br>
&emsp;3.9\. [read_record](#read_record)<br>
&emsp;3.10\. [read_records](#read_records)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description

[CSVReader](Class-CSVReader) reads a CSV file ([RFC 4180](https://www.rfc-editor.org/rfc/rfc4180), UTF-8, a byte order mark is skipped) one line at a time. Memory use is one 64 KiB chunk and one record. One record is one line: a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) from column name to [String](https://docs.godotengine.org/en/stable/classes/class_string.html); names such as `reward.gold` stay as they are. Fewer cells than names: the rest is absent (counted as one warning in [`get_result()`](#get_result)). More cells: `ERR_INVALID_DATA` with the line.

[`open()`](#open) always returns a reader. After a failed open [`is_open()`](#is_open) is `false` and [`get_result()`](#get_result) holds the error. [`read_record()`](#read_record) returns `null` at the end and after an error.

The cells stay text. [CSVDeserializer](Class-CSVDeserializer) types them. To read a CSV file as a table with typed columns, use [DataTableReader](Class-DataTableReader).

## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.0 | void | [close](#close)() |
| 0.3.3 | PackedStringArray | [get_column_names](#get_column_names)() const |
| 0.3.0 | int | [get_line](#get_line)() const |
| 0.3.3 | DataResult | [get_result](#get_result)() const |
| 0.3.3 | String | [get_separator](#get_separator)() const |
| 0.3.0 | bool | [is_eof](#is_eof)() const |
| 0.3.0 | bool | [is_open](#is_open)() const |
| 0.3.0 | static CSVReader | [open](#open)(path: String, options: CSVOptions = null) |
| 0.3.0 | Variant | [read_record](#read_record)() |
| 0.3.0 | Array | [read_records](#read_records)(count: int) |

## Method Descriptions

### close

`void close()`

Closes the file. Called at the end or on an error by itself.

### get_column_names

`PackedStringArray get_column_names() const`

Returns the column names, before the first record is read.

### get_line

`int get_line() const`

Returns the first line of the last record. The line of column names is line 1; a quoted cell may span lines.

### get_result

`DataResult get_result() const`

Returns the state: `OK` or the error with its line and column, and the warnings so far. It never holds a value. See [DataResult](Class-DataResult).

### get_separator

`String get_separator() const`

Returns the separator that is used, detected or set.

### is_eof

`bool is_eof() const`

Returns `true` when no record is left, and after an error.

### is_open

`bool is_open() const`

Returns `true` if the file is open.

### open

`static CSVReader open(path: String, options: CSVOptions = null)`

Opens the file at `path` and reads the line of column names. `options` `null` uses the project defaults. See [CSVOptions](Class-CSVOptions).

### read_record

`Variant read_record()`

Returns the next line as a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html), or `null` at the end and after an error.

### read_records

`Array read_records(count: int)`

Returns up to `count` records.

## Example

**GDScript**
```gdscript
var reader := CSVReader.open("user://items.csv")
while not reader.is_eof():
    var record = reader.read_record()
    if record == null:
        break
    print(record)
```

**C#**
```csharp
var reader = CsvReader.Open("user://items.csv");
while (!reader.IsEof())
{
    var record = reader.ReadRecord();
    if (record.VariantType == Variant.Type.Nil)
    {
        break;
    }
    GD.Print(record);
}
```

## Guides

- [Files, formats and loading](Files-Formats-And-Loading)
