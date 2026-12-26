# DataMapper

> [!IMPORTANT]
> **CREATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **LAST UPDATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#810](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/810)

**Inherits:** Object

Maps objects, typed arrays, typed dictionaries and resources to plain values and back.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Method Descriptions](#method-descriptions)<br>
&emsp;3.1\. [from_values](#from_values)<br>
&emsp;3.2\. [from_values_into](#from_values_into)<br>
&emsp;3.3\. [has_converter](#has_converter)<br>
&emsp;3.4\. [register_converter](#register_converter)<br>
&emsp;3.5\. [tables_to_values](#tables_to_values)<br>
&emsp;3.6\. [to_values](#to_values)<br>
&emsp;3.7\. [try_from_values](#try_from_values)<br>
&emsp;3.8\. [try_from_values_into](#try_from_values_into)<br>
&emsp;3.9\. [try_to_values](#try_to_values)<br>
&emsp;3.10\. [unregister_converter](#unregister_converter)<br>
&emsp;3.11\. [values_to_tables](#values_to_tables)<br>
4\. [Guides](#guides)<br>
5\. [Planned Changes](#planned-changes)<br>
&emsp;5.1\. [Version 0.4.0](#version-040)
<!-- /toc -->

## Description

[[Class-DataMapper]] turns objects into plain values (dictionaries, arrays, text, numbers, booleans, `null`) and back. The type comes from the call, never from the data: a typed array carries the type of its elements, and `from_values` takes a script class, a class name, a `Variant.Type` or a typed target. Every format of the data files is built on it.
		Settings apply on three levels: the Project Settings `data_files/mapping/...` apply to a call without options, a [[Class-DataMapperOptions]] object sets one call, and a converter (`register_converter`) sets one class. Default values are always written, so every record has the same names.
		[[Class-DataMapper]] is not a server: it runs nothing. Its lists are safe to read from worker threads.
		

Guide: [[Data-Mapper]]

## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.3 | Variant | from_values(values: Variant, type: Variant, options: DataMapperOptions = null) |
| 0.3.3 | int | from_values_into(values: Variant, target: Variant, options: DataMapperOptions = null) |
| 0.3.3 | bool | has_converter(type_or_object: Variant) |
| 0.3.3 | int | register_converter(type: Variant, to_values: Callable, from_values: Callable) |
| 0.3.3 | Variant | tables_to_values(tables: Dictionary, table_name: String, key: String = "") |
| 0.3.3 | Variant | to_values(value: Variant, options: DataMapperOptions = null) |
| 0.3.3 | DataResult | try_from_values(values: Variant, type: Variant, options: DataMapperOptions = null) |
| 0.3.3 | DataResult | try_from_values_into(values: Variant, target: Variant, options: DataMapperOptions = null) |
| 0.3.3 | DataResult | try_to_values(value: Variant, options: DataMapperOptions = null) |
| 0.3.3 | bool | unregister_converter(type: Variant) |
| 0.3.3 | Dictionary | values_to_tables(values: Variant, table_name: String, key: String = "") |

## Method Descriptions

### from_values

`from_values(values: Variant, type: Variant, options: DataMapperOptions = null)`

Returns a new object or value of `type` built from plain `values`. `type` is a script class, an engine class name as text, a `Variant.Type` or a typed target. `null` returns the values unchanged. Text is accepted for every simple type (`"120"` for an `int`). Returns `null` and prints the error on failure (`ERR_INVALID_PARAMETER`, `ERR_INVALID_DATA`).

### from_values_into

`from_values_into(values: Variant, target: Variant, options: DataMapperOptions = null)`

Fills `target`, a typed `Array`, a typed `Dictionary` or an `Object`, in place. An array or dictionary is cleared and filled, and is unchanged after an error. An object keeps the variables set before an error. Returns `ERR_UNAVAILABLE` if the class of an object target has a converter.

### has_converter

`has_converter(type_or_object: Variant)`

Returns `true` if a converter applies. A `Script`, `StringName` or `String` is read as a type; any other `Object` is asked by its script, then its class. A converter of a parent class counts.

### register_converter

`register_converter(type: Variant, to_values: Callable, from_values: Callable)`

Registers the rules of one class as a pair. `type` is a `Script` or a class name. `to_values` takes the object and optionally the [[Class-DataMapperOptions]] and returns plain values; `from_values` takes the values and optionally the options and returns the object. Replaces an existing converter of the same class; a converter of a parent class applies to its children, the closest class wins. A converter that runs on a worker thread has to be thread-safe itself.

### tables_to_values

`tables_to_values(tables: Dictionary, table_name: String, key: String = "")`

The reverse of `values_to_tables`. Returns the record list, or a dictionary of records keyed by `key`. A missing inner table is an error (`ERR_FILE_NOT_FOUND`), never read as empty; a `parent` without an outer row is `ERR_INVALID_DATA`.

### to_values

`to_values(value: Variant, options: DataMapperOptions = null)`

Returns the plain values of `value` (objects, typed arrays, typed dictionaries, resources). Returns `null` and prints the error on failure; `try_to_values` does not print. Fails with `ERR_CYCLIC_LINK` if an object holds itself and with `ERR_DUPLICATE_SYMBOL` if two variable names collide or a variable is named `key`, `index`, `parent` or `value`. Without `options`, the Project Settings `data_files/mapping/...` apply.

### try_from_values

`try_from_values(values: Variant, type: Variant, options: DataMapperOptions = null)`

Like `from_values`, but returns a [[Class-DataResult]] and never prints.

### try_from_values_into

`try_from_values_into(values: Variant, target: Variant, options: DataMapperOptions = null)`

Like `from_values_into`, but returns a [[Class-DataResult]] and never prints.

### try_to_values

`try_to_values(value: Variant, options: DataMapperOptions = null)`

Like `to_values`, but returns a [[Class-DataResult]] and never prints.

### unregister_converter

`unregister_converter(type: Variant)`

Removes the converter of `type`. Returns `true` if one was removed.

### values_to_tables

`values_to_tables(values: Variant, table_name: String, key: String = "")`

Turns an `Array` of records into flat tables: a dictionary of table name to rows. Inner lists become tables named `table.variable`, linked by `parent`; `index` is only in tables that own inner tables. Nested objects become columns such as `reward.gold`. `key` names the variable that links the inner rows instead of `index`. Fails with `ERR_DUPLICATE_SYMBOL` or `ERR_INVALID_PARAMETER`.

## Guides

- No guide yet.

## Planned Changes

### Version 0.4.0

Features: [#919](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/919) (Frozen). When a feature is released, its rows and texts move into the sections above.

#### Feature #919

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#919](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/919)

- **[tables_to_values](#tables_to_values):** with `key`, it returns a dictionary of records keyed by it, also when the tables were made without a key.
