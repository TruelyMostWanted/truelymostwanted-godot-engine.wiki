# TextFile

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#609](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/609)

**Inherits:** `Resource`

**Inherited By:** TextDataFile


<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Method Descriptions](#method-descriptions)<br>
&emsp;4.1\. [get_error_column](#get_error_column)<br>
&emsp;4.2\. [get_error_line](#get_error_line)<br>
&emsp;4.3\. [get_error_message](#get_error_message)<br>
&emsp;4.4\. [get_text](#get_text)<br>
&emsp;4.5\. [has_text](#has_text)<br>
&emsp;4.6\. [load](#load)<br>
&emsp;4.7\. [load_text](#load_text)<br>
&emsp;4.8\. [save](#save)<br>
&emsp;4.9\. [set_text](#set_text)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description

`TextFile` reads and writes plain text. [load](#load) reads a file, [save](#save) writes one. The extensions are `.txt` and `.log`. For a text that is parsed into values, use TextDataFile or one of its classes. See [Guide: Text Files](Text-Files).

**GDScript**
```gdscript
var log := TextFile.new()
log.set_text("started\n")
log.save("user://run.log")
```

**C#**
```csharp
var log = new TextFile();
log.SetText("started\n");
log.Save("user://run.log");
```

**C++ (GDExtension)**
```cpp
Ref<TextFile> log;
log.instantiate();
log->set_text("started\n");
log->save("user://run.log");
```


## Properties

None.


## Methods

| Version | Return | Signature |
|---|---|---|
| 0.3.0 | `bool` | [has_text](#has_text)() const |
| 0.3.0 | `String` | [get_text](#get_text)() const |
| 0.3.0 | `Error` | [load](#load)(path: `String`) |
| 0.3.0 | `Error` | [load_text](#load_text)(path: `String`) |
| 0.3.0 | `Error` | [save](#save)(path: `String`) |
| 0.3.0 | `void` | [set_text](#set_text)(text: `String`) |
| 0.3.0 | `String` | [get_error_message](#get_error_message)() const |
| 0.3.0 | `int` | [get_error_line](#get_error_line)() const |
| 0.3.0 | `int` | [get_error_column](#get_error_column)() const |


## Method Descriptions

### get_error_column
`int` **get_error_column**() const

The column of the last error, starting at 1. `0` if there is no error.

### get_error_line
`int` **get_error_line**() const

The line of the last error, starting at 1. `0` if there is no error.

### get_error_message
`String` **get_error_message**() const

The text of the last error. Empty if there is no error.

### get_text
`String` **get_text**() const

Returns the text of the resource.

### has_text
`bool` **has_text**() const

Returns `true` if the resource holds text.

### load
`Error` **load**(path: `String`)

Reads the file at `path` into the resource and returns `OK` on success. On failure, read [get_error_message](#get_error_message).

### load_text
`Error` **load_text**(path: `String`)

Reads the file at `path` as text. Kept for compatibility with Godot. Same as [load](#load).


Reads the file again from the path the resource was loaded from.

### save
`Error` **save**(path: `String`)

Writes the text to the file at `path` and returns `OK` on success. The extension must be `.txt` or `.log`, otherwise the result is `ERR_FILE_UNRECOGNIZED`.

### set_text
`void` **set_text**(text: `String`)

Sets the text of the resource.

**GDScript**
```gdscript
var log := TextFile.new()
log.set_text("started\n")
```

**C#**
```csharp
var log = new TextFile();
log.SetText("started\n");
```

**C++ (GDExtension)**
```cpp
Ref<TextFile> log;
log.instantiate();
log->set_text("started\n");
```


## Guides

- [Guide: Text Files](Text-Files)
- [Markdown Files](Markdown-Files)

