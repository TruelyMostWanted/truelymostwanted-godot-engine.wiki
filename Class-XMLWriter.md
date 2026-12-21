# XMLWriter

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#5](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/5)

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Writes records as XML elements.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Method Descriptions](#method-descriptions)<br>
&emsp;3.1\. [close](#close)<br>
&emsp;3.2\. [open](#open)<br>
&emsp;3.3\. [write_record](#write_record)<br>
&emsp;3.4\. [write_records](#write_records)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description

[XMLWriter](Class-XMLWriter) writes records as `record` elements (or [XMLOptions](Class-XMLOptions) `record_name`) below one top element ([XMLOptions](Class-XMLOptions) `name`). A simple value is an attribute, a nested object or a list of objects a child element, a list of simple values one attribute text. The declaration `<?xml version="1.0" encoding="UTF-8"?>` is always written; line breaks in an attribute are written `&#10;`. No type marker, no text, CDATA or comment is written. A text with a character that XML 1.0 cannot hold fails with `ERR_INVALID_DATA` and writes nothing.

The writer writes to `<path>.tmp` and renames the file on `close`. A writer freed without `close`, or after an error, deletes the temp file and leaves the old file as it was. An XML file has one top element, so a write replaces the whole file. See [XML](XML).

## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.0 | `Error` | [close](#close)() |
| 0.3.0 | `XMLWriter` | [open](#open)(path: String, options: XMLOptions = null) static |
| 0.3.0 | `Error` | [write_record](#write_record)(record: Variant) |
| 0.3.0 | `Error` | [write_records](#write_records)(records: Array) |

## Method Descriptions

### close
Writes what is left, renames the temp file and returns the first error of the writer.

### open
Opens `path` for writing. Always returns a writer; an error shows at the first write or at `close`.

### write_record
Writes one record: a `Dictionary` of plain values, or an object that [DataMapper](Data-Mapper) maps.

### write_records
Writes the records one after the other.

## Example

**GDScript**
```gdscript
var writer = XMLWriter.open("user://items.xml")
writer.write_records(items)
writer.close()
```

**C#**
```csharp
var writer = XmlWriter.Open("user://items.xml");
writer.WriteRecords(items);
writer.Close();
```

## Guides

- No guide yet.
