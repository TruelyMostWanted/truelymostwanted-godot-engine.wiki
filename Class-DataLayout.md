# DataLayout

> [!IMPORTANT]
> **CREATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **LAST UPDATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#810](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/810)

**Inherits:** Resource < RefCounted < Object

The names and types of one record.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [columns](#columns)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [convert_values](#convert_values)<br>
&emsp;5.2\. [create_from_array](#create_from_array)<br>
&emsp;5.3\. [create_from_class](#create_from_class)<br>
&emsp;5.4\. [create_from_record](#create_from_record)<br>
&emsp;5.5\. [find_column](#find_column)<br>
&emsp;5.6\. [get_column](#get_column)<br>
6\. [Guides](#guides)
<!-- /toc -->

## Description

A [[Class-DataLayout]] holds the `columns` of a record: names and types only, no defaults and no rules. Formats that hold no types (CSV, INI, XML) and the data docks use it. A layout file named `name_data_layout.ext` next to the data file holds the columns as a record set.

Guide: [[Data-Layout]]

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.3.3 | DataLayoutColumn[] | columns | `[]` |

## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.3 | DataResult | convert_values(values: Variant) |
| 0.3.3 | DataLayout | create_from_array(array: Array, options: DataMapperOptions = null) |
| 0.3.3 | DataLayout | create_from_class(type: Variant, options: DataMapperOptions = null) |
| 0.3.3 | DataLayout | create_from_record(record: Dictionary) |
| 0.3.3 | int | find_column(name: String) |
| 0.3.3 | DataLayoutColumn | get_column(name: String) |

## Property Descriptions

### columns

The ordered columns.

## Method Descriptions

### convert_values

`convert_values(values: Variant)`

Types the text values of one record or a list of records, as read from CSV, INI or XML. The value of the result is a typed copy. A cell that does not convert keeps its text and adds a warning with the variable, the first record and the count; reading goes on. Returns an error only if `values` is no record or list.

### create_from_array

`create_from_array(array: Array, options: DataMapperOptions = null)`

Returns a layout from the element type of a typed array, or from the first element of an untyped one. An empty untyped array gives an empty layout.

### create_from_class

`create_from_class(type: Variant, options: DataMapperOptions = null)`

Returns a layout with one column per stored variable of `type`, a script class or the name of a class. `DataMapperOptions.selection` picks the columns. Returns `null` and prints an error for an unknown type or two names that differ only in case.

### create_from_record

`create_from_record(record: Dictionary)`

Returns a layout from the types of the values of `record`. A text is guessed as `int`, `float`, `bool` or `String`; a text with a leading zero stays a `String`.

### find_column

`find_column(name: String)`

Returns the index of the column called `name` in any of the four name cases, or `-1`. A file column with a part, such as `grid_size.x`, matches by its first segment.

### get_column

`get_column(name: String)`

Returns the column found by `find_column`, or `null`.

## Guides

- [Data File Inspector](Data-File-Inspector)
- [Data tables](Data-Tables)
