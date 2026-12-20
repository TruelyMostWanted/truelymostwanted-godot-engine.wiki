# TOMLWriter

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#537](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/537) [!560](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/560)

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Writes records as TOML tables.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Method Descriptions](#method-descriptions)<br>
&emsp;3.1\. [close](#close)<br>
&emsp;3.2\. [open](#open)<br>
&emsp;3.3\. [write_record](#write_record)<br>
&emsp;3.4\. [write_records](#write_records)<br>
4\. [Guides](#guides)
<!-- /toc -->

## Description

[TOMLWriter](Class-TOMLWriter) writes records as `[[name]]` tables ([TOMLOptions](Class-TOMLOptions) `name`, else the file name without its ending, else `records`), nested objects as sub-tables and lists of records as nested array tables. It writes to `<path>.tmp` and renames the file on `close()`. A writer freed without `close()`, or after an error, deletes the temp file and leaves the old file as it was. See [TOML](TOML).

**GDScript**
```gdscript
var writer = TOMLWriter.open("user://items.toml")
writer.write_records(items)
writer.close()
```

**C#**
```csharp
var writer = TomlWriter.Open("user://items.toml");
writer.WriteRecords(items);
writer.Close();
```


## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.0 | `int` (Error) | [close](#close)() |
| 0.3.0 | `TOMLWriter` | [open](#open)(path: String, options: TOMLOptions = null) static |
| 0.3.0 | `int` (Error) | [write_record](#write_record)(record: Variant) |
| 0.3.0 | `int` (Error) | [write_records](#write_records)(records: Array) |


## Method Descriptions

### close
Closes the file and renames the temp file to its path. Returns an [Error](https://docs.godotengine.org/en/stable/classes/class_%40globalscope.html#enum-globalscope-error).

### open
Opens a writer for `path`. `options` is a [TOMLOptions](Class-TOMLOptions).

### write_record
Writes one record as a table.

### write_records
Writes an array of records as `[[name]]` tables.


## Guides

- No guide yet.

