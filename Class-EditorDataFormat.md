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
&emsp;3.1\. [_check_text](#_check_text)<br>
&emsp;3.2\. [_create_options](#_create_options)<br>
&emsp;3.3\. [_edit_text](#_edit_text)<br>
&emsp;3.4\. [_get_file_endings](#_get_file_endings)<br>
&emsp;3.5\. [_get_format_name](#_get_format_name)<br>
&emsp;3.6\. [_get_layout_class](#_get_layout_class)<br>
&emsp;3.7\. [_get_tree](#_get_tree)<br>
&emsp;3.8\. [_get_tree_from_text](#_get_tree_from_text)<br>
&emsp;3.9\. [_list_tables](#_list_tables)<br>
&emsp;3.10\. [_nests](#_nests)<br>
&emsp;3.11\. [_read_file](#_read_file)<br>
&emsp;3.12\. [_write_file](#_write_file)<br>
&emsp;3.13\. [check_text](#check_text)<br>
&emsp;3.14\. [create_options](#create_options)<br>
&emsp;3.15\. [edit_text](#edit_text)<br>
&emsp;3.16\. [get_file_endings](#get_file_endings)<br>
&emsp;3.17\. [get_format_name](#get_format_name)<br>
&emsp;3.18\. [get_layout_class](#get_layout_class)<br>
&emsp;3.19\. [get_tree](#get_tree)<br>
&emsp;3.20\. [get_tree_from_text](#get_tree_from_text)<br>
&emsp;3.21\. [handles_file](#handles_file)<br>
&emsp;3.22\. [list_tables](#list_tables)<br>
&emsp;3.23\. [make_edit](#make_edit)<br>
&emsp;3.24\. [nests](#nests)<br>
&emsp;3.25\. [read_file](#read_file)<br>
&emsp;3.26\. [write_file](#write_file)<br>
4\. [Guides](#guides)
<!-- /toc -->

## Description

An [[Class-EditorDataFormat]] describes one data file format to the editor: its name and file endings, whether it nests, and how to write a file, read a file, list its tables, give its tree, and check and edit its text. Docks and menus (Serialize As, Deserialize From, the data docks) use only this class through [[Class-EditorDataFormats]] and never name a concrete format. Override the virtual methods in an editor plugin and register the instance with `EditorDataFormats.register_format`.

Guide: [[Editor-Data-Formats]]

## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.3 | DataResult | _check_text(text: String, options: Resource) |
| 0.3.3 | Resource | _create_options() |
| 0.3.3 | DataResult | _edit_text(text: String, edit: Dictionary, options: Resource) |
| 0.3.3 | PackedStringArray | _get_file_endings() |
| 0.3.3 | String | _get_format_name() |
| 0.3.3 | StringName | _get_layout_class() |
| 0.3.3 | Variant | _get_tree(path: String, options: Resource, layout: Resource) |
| 0.3.3 | Variant | _get_tree_from_text(text: String, options: Resource) |
| 0.3.3 | PackedStringArray | _list_tables(path: String, options: Resource, layout: Resource) |
| 0.3.3 | bool | _nests() |
| 0.3.3 | DataResult | _read_file(path: String, options: Resource, layout: Resource) |
| 0.3.3 | DataResult | _write_file(path: String, values: Variant, options: Resource, layout: Resource) |
| 0.3.3 | DataResult | check_text(text: String, options: Resource = null) |
| 0.3.3 | Resource | create_options() |
| 0.3.3 | DataResult | edit_text(text: String, edit: Dictionary, options: Resource = null) |
| 0.3.3 | PackedStringArray | get_file_endings() |
| 0.3.3 | String | get_format_name() |
| 0.3.3 | StringName | get_layout_class() |
| 0.3.3 | Variant | get_tree(path: String, options: Resource = null, layout: Resource = null) |
| 0.3.3 | Variant | get_tree_from_text(text: String, options: Resource = null) |
| 0.3.3 | bool | handles_file(path: String) |
| 0.3.3 | PackedStringArray | list_tables(path: String, options: Resource = null, layout: Resource = null) |
| 0.3.3 | Dictionary | make_edit(action: String, path: PackedStringArray, key: String = "", value: Variant = null, index: int = -1) static |
| 0.3.3 | bool | nests() |
| 0.3.3 | DataResult | read_file(path: String, options: Resource = null, layout: Resource = null) |
| 0.3.3 | DataResult | write_file(path: String, values: Variant, options: Resource = null, layout: Resource = null) |

## Method Descriptions

### _check_text

`_check_text(text: String, options: Resource)`

Returns whether the format reads `text`: a `DataResult` without an error, or one with the error and its line. See `check_text`.

### _create_options

`_create_options()`

Return a new options object per call, or `null` (the default) if the format has no options. See `create_options`.

### _edit_text

`_edit_text(text: String, edit: Dictionary, options: Resource)`

Applies `edit` (see `make_edit`) to `text`. The value of the result is the new text. The text outside the edit (comments, indentation) stays as it is.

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

### _get_tree_from_text

`_get_tree_from_text(text: String, options: Resource)`

Returns the tree of `text`, the unsaved text of a document, as nested `Dictionary` and `Array`.

### _list_tables

`_list_tables(path: String, options: Resource, layout: Resource)`

Returns the names of the tables of the file.

### _nests

`_nests()`

Return `true` if the format holds nested values, `false` if only flat tables.

### _read_file

`_read_file(path: String, options: Resource, layout: Resource)`

Reads `path`. The value of the result is the plain values of the file.

### _write_file

`_write_file(path: String, values: Variant, options: Resource, layout: Resource)`

Writes plain values (see `DataMapper.to_values`) to `path`. `options` is the options object of the format, or `null`.

### check_text

`check_text(text: String, options: Resource = null)`

Checks whether the format reads `text`. The result has no value, only the error with its line. The Script tab of a data file marks this line while you type. Returns `ERR_UNAVAILABLE` if the format does not implement `_check_text`; the Script tab then shows no errors.

### create_options

`create_options()`

Returns a new options object of the format, filled with the values of the Project Settings (like `create_from_project_settings()` of the options class), or `null` if the format has no options. A dialog then hides its settings and passes `null`.

### edit_text

`edit_text(text: String, edit: Dictionary, options: Resource = null)`

Applies one edit to `text` and returns the new text in the value of the result. Comments and formatting outside the edit stay as they are. Returns `ERR_UNAVAILABLE` if the format has no text edits.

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

### get_tree_from_text

`get_tree_from_text(text: String, options: Resource = null)`

Returns the tree of `text`, so a dock shows what the Script tab shows. Returns `null` if the text does not parse.

### handles_file

`handles_file(path: String)`

Returns `true` if the ending of `path` is one of the file endings of this format.

### list_tables

`list_tables(path: String, options: Resource = null, layout: Resource = null)`

Returns the table names of the file.

### make_edit

`make_edit(action: String, path: PackedStringArray, key: String = "", value: Variant = null, index: int = -1)` static

Returns the edit `Dictionary` for `edit_text`. `action` is `"set_value"`, `"add_value"`, `"add_container"`, `"rename"`, `"remove"` or `"move"`. `path` is the node, `key` the new name (add, rename), `value` the new value (set, add) and `index` the new position (move).

### nests

`nests()`

Returns `true` if the format holds nested values.

### read_file

`read_file(path: String, options: Resource = null, layout: Resource = null)`

Reads `path` into plain values.

### write_file

`write_file(path: String, values: Variant, options: Resource = null, layout: Resource = null)`

Writes plain values to `path`. Returns a result with `ERR_UNAVAILABLE` if the format does not write files.

## Guides

- No guide yet.
