# XMLReader

**Inherits:** [RecordReader](Class-RecordReader) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Reads an XML table file record by record.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Method descriptions](#method-descriptions)<br>
&emsp;3.1\. [open](#open)<br>
&emsp;3.2\. [open_buffer](#open_buffer)
<!-- /toc -->

## Description

[XMLReader](Class-XMLReader) reads an XML table file, one element at a time. The root element is the table and each of its child elements is a record. The attributes and the child elements of a record are its cells, as text: `<Item Id="1"/>` and `<Item><Id>1</Id></Item>` are the same record (see [`SerializerOptions.xml_cell_style`](Class-SerializerOptions#xml_cell_style)). Names that are no XML names are written as `_xHHHH_` and read back. It is the format [XMLWriter](Class-XMLWriter) and [`DataTable.save()`](Class-DataTable#save) write.

The reader cuts one record element out of the file and parses only that element with [XMLParser](https://docs.godotengine.org/en/stable/classes/class_xmlparser.html). If the table is below another element, the file is parsed once ([`RecordReader.is_streamed()`](Class-RecordReader#is_streamed) returns `false`).

**GDScript**
```gdscript
var reader = XMLReader.open("user://items.xml")
while not reader.is_eof():
	print(reader.read_record())
```

**C#**
```csharp
var reader = XmlReader.Open("user://items.xml");
while (!reader.IsEof())
{
    GD.Print(reader.ReadRecord());
}
```

See [RecordReader](Class-RecordReader) for reading, seeking, errors and the whole file fallback.

See the guide [Record readers and writers](Record-Readers-And-Writers).

## Methods

| Return | Method |
|---|---|
| static XMLReader | [open](#open)(String path, SerializerOptions options = null) |
| static XMLReader | [open_buffer](#open_buffer)(PackedByteArray bytes, SerializerOptions options = null) |

## Method descriptions

### open

`static XMLReader open(String path, SerializerOptions options = null)`

Opens the file at `path` and reads what comes before the first record. `options` `null` uses the defaults. Returns `null` and prints an error if the file cannot be opened or holds no table.

### open_buffer

`static XMLReader open_buffer(PackedByteArray bytes, SerializerOptions options = null)`

Like [`open()`](#open), for a document that is already in memory, for example from a download. The bytes are kept until the reader is closed.
