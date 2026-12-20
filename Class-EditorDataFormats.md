# EditorDataFormats

> [!IMPORTANT]
> **CREATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **LAST UPDATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#810](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/810)

**Inherits:** Object

The list of the data file formats registered in the editor.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Method Descriptions](#method-descriptions)<br>
&emsp;3.1\. [get_file_filters](#get_file_filters)<br>
&emsp;3.2\. [get_format](#get_format)<br>
&emsp;3.3\. [get_format_for_file](#get_format_for_file)<br>
&emsp;3.4\. [get_format_names](#get_format_names)<br>
&emsp;3.5\. [get_formats](#get_formats)<br>
&emsp;3.6\. [has_format](#has_format)<br>
&emsp;3.7\. [register_format](#register_format)<br>
&emsp;3.8\. [unregister_format](#unregister_format)<br>
4\. [Guides](#guides)
<!-- /toc -->

## Description

[[Class-EditorDataFormats]] holds the [[Class-EditorDataFormat]] of every module. Serialize As, Deserialize From and the data docks ask it for formats by name or by file ending. Only available in the editor.

Guide: [[Editor-Data-Formats]]

## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.3 | PackedStringArray | get_file_filters() |
| 0.3.3 | EditorDataFormat | get_format(name: String) |
| 0.3.3 | EditorDataFormat | get_format_for_file(path: String) |
| 0.3.3 | PackedStringArray | get_format_names() |
| 0.3.3 | EditorDataFormat[] | get_formats() |
| 0.3.3 | bool | has_format(name: String) |
| 0.3.3 | int | register_format(format: EditorDataFormat) |
| 0.3.3 | bool | unregister_format(name: String) |

## Method Descriptions

### get_file_filters

`get_file_filters()`

Returns one file dialog filter per format, for example `*.json ; JSON`.

### get_format

`get_format(name: String)`

Returns the format with this name, or `null`.

### get_format_for_file

`get_format_for_file(path: String)`

Returns the format whose file ending matches `path`, or `null`.

### get_format_names

`get_format_names()`

Returns the names of all registered formats.

### get_formats

`get_formats()`

Returns all registered formats, in the order they were registered.

### has_format

`has_format(name: String)`

Returns `true` if a format with this name is registered.

### register_format

`register_format(format: EditorDataFormat)`

Registers `format`. Returns `ERR_INVALID_PARAMETER` if it has no name or no file ending, and `ERR_ALREADY_EXISTS` if the name is taken.

### unregister_format

`unregister_format(name: String)`

Removes the format with this name. Returns `true` if one was removed.

## Guides

- No guide yet.
