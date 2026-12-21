# TOMLReader

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#537](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/537) [!560](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/560)

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Reads a TOML file record by record.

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
4\. [Guides](#guides)
<!-- /toc -->

## Description

[TOMLReader](Class-TOMLReader) reads the records of a TOML 1.0 file one at a time. A record is a `[[name]]` table with its sub-tables. Without [TOMLOptions](Class-TOMLOptions) `name`, a file whose only entry is such a list reads that list; any other file is one record, the top table. With a name, the entry of that name is read. See [TOML](TOML).

**GDScript**
```gdscript
var reader = TOMLReader.open("user://items.toml")
while not reader.is_eof():
	var record = reader.read_record()
reader.close()
```

**C#**
```csharp
var reader = TomlReader.Open("user://items.toml");
while (!reader.IsEof())
{
    var record = reader.ReadRecord();
}
reader.Close();
```


## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.0 | `void` | [close](#close)() |
| 0.3.0 | `int` | [get_line](#get_line)() const |
| 0.3.3 | `DataResult` | [get_result](#get_result)() const |
| 0.3.0 | `bool` | [is_eof](#is_eof)() const |
| 0.3.0 | `bool` | [is_open](#is_open)() const |
| 0.3.0 | `TOMLReader` | [open](#open)(path: String, options: TOMLOptions = null) static |
| 0.3.0 | `Variant` | [read_record](#read_record)() |
| 0.3.0 | `Array` | [read_records](#read_records)(count: int) |


## Method Descriptions

### close
Closes the file. Records already read stay valid.

### get_line
Returns the 1-based number of the line read last.

### get_result
Returns the state of the reader: the error with its line, or `OK`, and the warnings.

### is_eof
Returns `true` after the last record and after an error.

### is_open
Returns `true` while the file is open.

### open
Opens the file at `path` and returns the reader. `options` is a [TOMLOptions](Class-TOMLOptions).

### read_record
Returns the next record.

### read_records
Returns up to `count` records.


## Guides

- [Binary table format](Binary-Table-Format)
- [Large data tables](Large-Data-Tables)

