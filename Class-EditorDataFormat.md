# EditorDataFormat

> [!IMPORTANT]
> **CREATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **LAST UPDATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#810](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/810)

**Inherits:** RefCounted < Object

What a data file module registers in the editor.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Method Descriptions](#method-descriptions)<br>
&emsp;3.1\. [_create_options](#_create_options)<br>
&emsp;3.2\. [_get_file_endings](#_get_file_endings)<br>
&emsp;3.3\. [_get_format_name](#_get_format_name)<br>
&emsp;3.4\. [_get_layout_class](#_get_layout_class)<br>
&emsp;3.5\. [_get_tree](#_get_tree)<br>
&emsp;3.6\. [_list_tables](#_list_tables)<br>
&emsp;3.7\. [_nests](#_nests)<br>
&emsp;3.8\. [_read_file](#_read_file)<br>
&emsp;3.9\. [_set_value](#_set_value)<br>
&emsp;3.10\. [_write_file](#_write_file)<br>
&emsp;3.11\. [create_options](#create_options)<br>
&emsp;3.12\. [get_file_endings](#get_file_endings)<br>
&emsp;3.13\. [get_format_name](#get_format_name)<br>
&emsp;3.14\. [get_layout_class](#get_layout_class)<br>
&emsp;3.15\. [get_tree](#get_tree)<br>
&emsp;3.16\. [handles_file](#handles_file)<br>
&emsp;3.17\. [list_tables](#list_tables)<br>
&emsp;3.18\. [nests](#nests)<br>
&emsp;3.19\. [read_file](#read_file)<br>
&emsp;3.20\. [set_value](#set_value)<br>
&emsp;3.21\. [write_file](#write_file)<br>
4\. [Guides](#guides)
<!-- /toc -->

## Description

An [[Class-EditorDataFormat]] describes one data file format to the editor: its name and file endings, whether it nests, and how to write a file, read a file, list its tables, give its tree and change one value in its text. Docks and menus (Serialize As, Deserialize From, the data docks) use only this class through [[Class-EditorDataFormats]] and never name a concrete format. Override the virtual methods in an editor plugin and register the instance with `EditorDataFormats.register_format`.

Guide: [[Editor-Data-Formats]]

## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.3 | Resource | _create_options() |
| 0.3.3 | PackedStringArray | _get_file_endings() |
| 0.3.3 | String | _get_format_name() |
| 0.3.3 | StringName | _get_layout_class() |
| 0.3.3 | Variant | _get_tree(path: String, options: Resource, layout: Resource) |
| 0.3.3 | PackedStringArray | _list_tables(path: String, options: Resource, layout: Resource) |
| 0.3.3 | bool | _nests() |
| 0.3.3 | DataResult | _read_file(path: String, options: Resource, layout: Resource) |
| 0.3.3 | DataResult | _set_value(text: String, variable: String, value: Variant, options: Resource) |
| 0.3.3 | DataResult | _write_file(path: String, values: Variant, options: Resource, layout: Resource) |
| 0.3.3 | Resource | create_options() |
| 0.3.3 | PackedStringArray | get_file_endings() |
| 0.3.3 | String | get_format_name() |
| 0.3.3 | StringName | get_layout_class() |
| 0.3.3 | Variant | get_tree(path: String, options: Resource = null, layout: Resource = null) |
| 0.3.3 | bool | handles_file(path: String) |
| 0.3.3 | PackedStringArray | list_tables(path: String, options: Resource = null, layout: Resource = null) |
| 0.3.3 | bool | nests() |
| 0.3.3 | DataResult | read_file(path: String, options: Resource = null, layout: Resource = null) |
| 0.3.3 | DataResult | set_value(text: String, variable: String, value: Variant, options: Resource = null) |
| 0.3.3 | DataResult | write_file(path: String, values: Variant, options: Resource = null, layout: Resource = null) |

## Method Descriptions

### _create_options

`_create_options()`

Return a new options object per call, or `null` (the default) if the format has no options. See `create_options`.

### _get_file_endings

`_get_file_endings()`

The file endings without the dot, for example `["json"]`.

### _get_format_name

`_get_format_name()`

The name shown in menus, for example `JSON`. Unique in [[Class-EditorDataFormats]].

### _get_layout_class

`_get_layout_class()`



### _get_tree

`_get_tree(path: String, options: Resource, layout: Resource)`

Returns the tree of the file as nested `Dictionary` and `Array`, or `null`.

### _list_tables

`_list_tables(path: String, options: Resource, layout: Resource)`

Returns the names of the tables of the file.

### _nests

`_nests()`

Return `true` if the format holds nested values, `false` if only flat tables.

### _read_file

`_read_file(path: String, options: Resource, layout: Resource)`

Reads `path`. The value of the result is the plain values of the file.

### _set_value

`_set_value(text: String, variable: String, value: Variant, options: Resource)`

Changes the value at `variable` (for example `objectives`2`.reward.gold`) in `text`. The value of the result is the new text.

### _write_file

`_write_file(path: String, values: Variant, options: Resource, layout: Resource)`

Writes plain values (see `DataMapper.to_values`) to `path`. `options` is the options object of the format, or `null`.

### create_options

`create_options()`

Returns a new options object of the format, filled with the values of the Project Settings (like `create_from_project_settings()` of the options class), or `null` if the format has no options. A dialog then hides its settings and passes `null`.

### get_file_endings

`get_file_endings()`

Returns the file endings.

### get_format_name

`get_format_name()`

Returns the name of the format.

### get_layout_class

`get_layout_class()`



### get_tree

`get_tree(path: String, options: Resource = null, layout: Resource = null)`

Returns the tree of the file.

### handles_file

`handles_file(path: String)`

Returns `true` if the ending of `path` is one of the file endings of this format.

### list_tables

`list_tables(path: String, options: Resource = null, layout: Resource = null)`

Returns the table names of the file.

### nests

`nests()`

Returns `true` if the format holds nested values.

### read_file

`read_file(path: String, options: Resource = null, layout: Resource = null)`

Reads `path` into plain values.

### set_value

`set_value(text: String, variable: String, value: Variant, options: Resource = null)`

Changes one value in the text of a file.

### write_file

`write_file(path: String, values: Variant, options: Resource = null, layout: Resource = null)`

Writes plain values to `path`. Returns a result with `ERR_UNAVAILABLE` if the format does not write files.

## Guides

- No guide yet.
