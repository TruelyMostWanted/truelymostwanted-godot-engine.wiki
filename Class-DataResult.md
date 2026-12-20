# DataResult

> [!IMPORTANT]
> **CREATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **LAST UPDATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#810](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/810)

**Inherits:** RefCounted < Object

What a `try_` call of the data files returns: the value, or the error with its place.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Method Descriptions](#method-descriptions)<br>
&emsp;3.1\. [create](#create)<br>
&emsp;3.2\. [get_error](#get_error)<br>
&emsp;3.3\. [get_error_column](#get_error_column)<br>
&emsp;3.4\. [get_error_line](#get_error_line)<br>
&emsp;3.5\. [get_error_message](#get_error_message)<br>
&emsp;3.6\. [get_error_variable](#get_error_variable)<br>
&emsp;3.7\. [get_value](#get_value)<br>
&emsp;3.8\. [get_warnings](#get_warnings)<br>
&emsp;3.9\. [is_ok](#is_ok)<br>
4\. [Guides](#guides)
<!-- /toc -->

## Description

Every `try_` call of [[Class-DataMapper]] and of the format classes returns a [[Class-DataResult]] and never prints. `is_ok` tells whether the call worked; `get_value` is the result. On failure, `get_error_message` says what went wrong and `get_error_variable` names the failing variable (for example `objectives`2`.reward.gold`). Calls of a format also fill `get_error_line` and `get_error_column` (1-based). `get_warnings` lists variables that were missing or unknown, one entry per variable name and kind with a count, at most 100 entries.
		

Guide: [[Data-Mapper]]

## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.3 | DataResult | create(value: Variant, error: int, message: String = "", line: int = 0, column: int = 0, variable: String = "", warnings: PackedStringArray = PackedStringArray()) |
| 0.3.3 | int | get_error() |
| 0.3.3 | int | get_error_column() |
| 0.3.3 | int | get_error_line() |
| 0.3.3 | String | get_error_message() |
| 0.3.3 | String | get_error_variable() |
| 0.3.3 | Variant | get_value() |
| 0.3.3 | PackedStringArray | get_warnings() |
| 0.3.3 | bool | is_ok() |

## Method Descriptions

### create

`create(value: Variant, error: int, message: String = "", line: int = 0, column: int = 0, variable: String = "", warnings: PackedStringArray = PackedStringArray())`

Creates a result. Format modules written in GDScript or GDExtension return their own results with it. If `error` is not `OK`, `value` is dropped and `get_value` returns `null`.

### get_error

`get_error()`

Returns the `Error` code, `OK` if the call worked.

### get_error_column

`get_error_column()`

Returns the column of the failure, 1-based; `0` if there is none.

### get_error_line

`get_error_line()`

Returns the line of the failing record, 1-based; `0` if there is none.

### get_error_message

`get_error_message()`

Returns the error text, or an empty string.

### get_error_variable

`get_error_variable()`

Returns the path of the failing variable, or an empty string.

### get_value

`get_value()`

Returns the value of the call; `null` after an error.

### get_warnings

`get_warnings()`

Returns the warnings of the call.

### is_ok

`is_ok()`

Returns `true` if the call worked.

## Guides

- [Data File Inspector](Data-File-Inspector)
- [Data tables](Data-Tables)
- [Files, formats and loading](Files-Formats-And-Loading)
- [Load rows into your own classes](Load-Rows-Into-Your-Own-Classes)
- [Editing Catalogs](Localization-Editor)
