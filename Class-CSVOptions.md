# CSVOptions

> [!IMPORTANT]
> **CREATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **LAST UPDATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#810](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/810)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

How the CSV classes read and write a file.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [build_on_worker](#build_on_worker)<br>
&emsp;4.2\. [header](#header)<br>
&emsp;4.3\. [key](#key)<br>
&emsp;4.4\. [layout](#layout)<br>
&emsp;4.5\. [line_ending](#line_ending)<br>
&emsp;4.6\. [mapping](#mapping)<br>
&emsp;4.7\. [separator](#separator)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [create_from_project_settings](#create_from_project_settings)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Description

[CSVOptions](Class-CSVOptions) holds what a CSV call needs: the [key](#key) column, the [separator](#separator), whether the first line holds the column names ([header](#header)) and the [line_ending](#line_ending). [layout](#layout), [build_on_worker](#build_on_worker) and [mapping](#mapping) are the parts every data file format has. `CSVOptions.new()` has the defaults of the engine, the same in every project; [create_from_project_settings](#create_from_project_settings) gives the values of the Project Settings `data_files/csv/*` and `data_files/mapping/*`. A call without options uses the project values.

See [CSV](CSV).

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.3.3 | `bool` | [build_on_worker](#build_on_worker) | `false` |
| 0.3.3 | `bool` | [header](#header) | `true` |
| 0.3.3 | `String` | [key](#key) | `""` |
| 0.3.3 | `DataLayout` | [layout](#layout) |  |
| 0.3.3 | `int` | [line_ending](#line_ending) | `0` |
| 0.3.3 | `DataMapperOptions` | [mapping](#mapping) | `null` |
| 0.3.3 | `String` | [separator](#separator) | `""` |

## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.3 | `CSVOptions` | [create_from_project_settings](#create_from_project_settings)() static |

## Property Descriptions

### build_on_worker
If `true`, a `request_` call builds objects of classes without a converter on the worker thread. Nodes are always built on the main thread. Ignored without threads (Web).

### header
If `true`, the first line holds the column names. If `false`, the names come from [layout](#layout); a deserializer builds it from the type of the call when [layout](#layout) is `null`.

### key
The name of the key column. With a typed [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) target the file is keyed by that column; with an [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) target the lines are read in order and a key that appears twice is `@GlobalScope.ERR_DUPLICATE_SYMBOL`. Empty with a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html): the generated column [code skip-lint]key[/code]. A name that is no variable is `@GlobalScope.ERR_INVALID_PARAMETER`.

### layout
The names and types of the columns. It types the text cells when a call names no type; without a type and a layout all cells stay [String](https://docs.godotengine.org/en/stable/classes/class_string.html).

### line_ending
The line ending that is written between lines and after the last one. Reading accepts both. Values of the enum `LineEndingStyle`: `LINE_ENDING_LF` (default) and `LINE_ENDING_CRLF`.

### mapping
How objects become values: enum form, color form, name case and selection. Setting `null` gives a fresh default.

### separator
One character, not a double quote or a line break. Empty: written `,` (tab for a `.tsv` path), detected on reading from the first line (`,`, `;` or tab). Other text is refused with an error.

## Method Descriptions

### create_from_project_settings
Returns options filled from the Project Settings `data_files/csv/*` and `data_files/mapping/*`.

## Example

**GDScript**
```gdscript
var options := CSVOptions.new()
options.key = "id"
options.separator = ";"
CSVSerializer.serialize_to_file("user://items.csv", items.entries, options)
```

**C#**
```csharp
var options = new CsvOptions { Key = "id", Separator = ";" };
CsvSerializer.SerializeToFile("user://items.csv", items.Entries, options);
```

## Guides

- No guide yet.
