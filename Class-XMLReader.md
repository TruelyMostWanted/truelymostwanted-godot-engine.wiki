# XMLReader

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#537](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/537) [!560](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/560)

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Reads an XML file record by record.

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

[XMLReader](Class-XMLReader) reads the records of an XML file one at a time; one chunk of 64 KiB and one record are in memory, not the file. A record is a child element of the top element, whatever its name, or the top element itself when it has an attribute. A record is a `Dictionary` of its attributes and child elements; an element with only text is the text. Values are text; [XMLDeserializer](Class-XMLDeserializer) types them. Text and CDATA are the value `text`; comments and processing instructions are dropped. With [XMLOptions](Class-XMLOptions) `name` set, the top element must have that name. See [XML](XML).

## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.0 | `void` | [close](#close)() |
| 0.3.0 | `int` | [get_line](#get_line)() const |
| 0.3.3 | `DataResult` | [get_result](#get_result)() const |
| 0.3.0 | `bool` | [is_eof](#is_eof)() |
| 0.3.0 | `bool` | [is_open](#is_open)() const |
| 0.3.0 | `XMLReader` | [open](#open)(path: String, options: XMLOptions = null) static |
| 0.3.0 | `Variant` | [read_record](#read_record)() |
| 0.3.0 | `Array` | [read_records](#read_records)(count: int) |

## Method Descriptions

### close
Closes the file. Records already read stay valid.

### get_line
Returns the 1-based number of the line read last.

### get_result
Returns the state of the reader: the error with its line, or `OK`, and the warnings (a name used as attribute and child, a skipped `DOCTYPE`).

### is_eof
Returns `true` after the last record and after an error.

### is_open
Returns `true` if the file is open.

### open
Opens the file at `path`. Always returns a reader; after a failed open `is_open` is `false` and `get_result` holds the error.

### read_record
Returns the next record, a `Dictionary` of text values (or a `String` for an element with only text), or `null` at the end and after an error.

### read_records
Returns up to `count` records.

## Example

**GDScript**
```gdscript
var reader = XMLReader.open("user://items.xml")
while not reader.is_eof():
	var record = reader.read_record()
reader.close()
```

**C#**
```csharp
var reader = XmlReader.Open("user://items.xml");
while (!reader.IsEof())
{
    var record = reader.ReadRecord();
}
reader.Close();
```

## Guides

- [Binary table format](Binary-Table-Format)
- [Large data tables](Large-Data-Tables)
