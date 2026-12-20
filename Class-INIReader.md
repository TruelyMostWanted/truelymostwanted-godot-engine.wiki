# INIReader

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#537](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/537) [!560](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/560)

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Reads an INI file record by record.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Method Descriptions](#method-descriptions)<br>
&emsp;3.1\. [close](#close)<br>
&emsp;3.2\. [get_line](#get_line)<br>
&emsp;3.3\. [get_result](#get_result)<br>
&emsp;3.4\. [is_eof](#is_eof)<br>
&emsp;3.5\. [is_open](#is_open)<br>
&emsp;3.6\. [open](#open)<br>
&emsp;3.7\. [read_record](#read_record)<br>
&emsp;3.8\. [read_records](#read_records)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description

[INIReader](Class-INIReader) reads the records of an INI file one at a time; one chunk of 64 KiB and one record are in memory, not the file. A record is a top section with its sub-sections (`[0]`, `[0/reward]`, `[0/objectives/0]`), or the keys of a file without sections. The label of the section is dropped. Values are text; [INIDeserializer](Class-INIDeserializer) types them.

Lines that start with `;` or `#` are comments. A file with a section twice fails with `ERR_INVALID_DATA`; a sub-section that does not follow its record fails with `ERR_PARSE_ERROR`. One record of more than 16 MiB fails with `ERR_OUT_OF_MEMORY`.

## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.0 | void | [close](#close)() |
| 0.3.0 | int | [get_line](#get_line)() const |
| 0.3.0 | DataResult | [get_result](#get_result)() const |
| 0.3.0 | bool | [is_eof](#is_eof)() const |
| 0.3.0 | bool | [is_open](#is_open)() const |
| 0.3.0 | static INIReader | [open](#open)(path: String, options: INIOptions = null) |
| 0.3.0 | Variant | [read_record](#read_record)() |
| 0.3.0 | Array | [read_records](#read_records)(count: int) |

## Method Descriptions

### close

`void close()`

Closes the file. Records already read stay valid.

### get_line

`int get_line() const`

Returns the 1-based number of the line read last.

### get_result

`DataResult get_result() const`

Returns the state of the reader: the error with its line, or `OK`, and the warnings (a key twice, keys before the first section of a file with sections). See [DataResult](Class-DataResult).

### is_eof

`bool is_eof() const`

Returns `true` after the last record and after an error.

### is_open

`bool is_open() const`

Returns `true` if the file is open.

### open

`static INIReader open(path: String, options: INIOptions = null)`

Opens the file at `path`. Always returns a reader; after a failed open [`is_open()`](#is_open) is `false` and [`get_result()`](#get_result) holds the error. See [INIOptions](Class-INIOptions).

### read_record

`Variant read_record()`

Returns the next record as a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) of text values, or `null` at the end and after an error.

### read_records

`Array read_records(count: int)`

Returns up to `count` records.

## Example

**GDScript**
```gdscript
var reader = INIReader.open("user://items.ini")
while not reader.is_eof():
    var record = reader.read_record()
```

**C#**
```csharp
var reader = IniReader.Open("user://items.ini");
while (!reader.IsEof())
{
    var record = reader.ReadRecord();
}
```

## Guides

- [Binary table format](Binary-Table-Format)
- [Large data tables](Large-Data-Tables)
