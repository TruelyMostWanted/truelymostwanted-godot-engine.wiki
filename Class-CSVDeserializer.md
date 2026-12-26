# CSVDeserializer

> [!IMPORTANT]
> **CREATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **LAST UPDATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#810](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/810)

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Turns CSV text and files into typed values.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Method Descriptions](#method-descriptions)<br>
&emsp;3.1\. [deserialize](#deserialize)<br>
&emsp;3.2\. [deserialize_from_file](#deserialize_from_file)<br>
&emsp;3.3\. [deserialize_from_file_into](#deserialize_from_file_into)<br>
&emsp;3.4\. [deserialize_into](#deserialize_into)<br>
&emsp;3.5\. [deserialize_tables_into](#deserialize_tables_into)<br>
&emsp;3.6\. [request_deserialize_from_file_into](#request_deserialize_from_file_into)<br>
&emsp;3.7\. [try_deserialize](#try_deserialize)<br>
&emsp;3.8\. [try_deserialize_from_file](#try_deserialize_from_file)<br>
&emsp;3.9\. [try_deserialize_from_file_into](#try_deserialize_from_file_into)<br>
&emsp;3.10\. [try_deserialize_into](#try_deserialize_into)<br>
&emsp;3.11\. [try_deserialize_tables_into](#try_deserialize_tables_into)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description

[CSVDeserializer](Class-CSVDeserializer) reads CSV into the type the call names: a script class, a class name, a typed [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) or [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html), or a typed target that is filled in place. The file never holds the type. Text cells are converted by the type or by `CSVOptions.layout`; an empty cell of a text, list or [DateTime](Class-DateTime) variable reads as the empty value of its type (an empty [String](https://docs.godotengine.org/en/stable/classes/class_string.html), [Array](https://docs.godotengine.org/en/stable/classes/class_array.html), packed array or date), any other empty cell leaves the class default. Without a type and a layout all cells stay [String](https://docs.godotengine.org/en/stable/classes/class_string.html).
A type with a list of objects inside a record has inner tables. File calls read `items.effects.csv` next to `items.csv`; a missing file is `@GlobalScope.ERR_FILE_NOT_FOUND`. Text calls refuse such a type: use [deserialize_tables_into](#deserialize_tables_into).

See [CSV](CSV).

## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.3 | `Variant` | [deserialize](#deserialize)(text: String, type: Variant = null, options: CSVOptions = null) static |
| 0.3.3 | `Variant` | [deserialize_from_file](#deserialize_from_file)(path: String, type: Variant = null, options: CSVOptions = null) static |
| 0.3.3 | `int` | [deserialize_from_file_into](#deserialize_from_file_into)(path: String, target: Variant, options: CSVOptions = null) static |
| 0.3.3 | `int` | [deserialize_into](#deserialize_into)(text: String, target: Variant, options: CSVOptions = null) static |
| 0.3.3 | `int` | [deserialize_tables_into](#deserialize_tables_into)(tables: Dictionary, target: Variant, options: CSVOptions = null) static |
| 0.3.3 | `LoadRequest` | [request_deserialize_from_file_into](#request_deserialize_from_file_into)(path: String, target: Variant, options: CSVOptions = null) static |
| 0.3.3 | `DataResult` | [try_deserialize](#try_deserialize)(text: String, type: Variant = null, options: CSVOptions = null) static |
| 0.3.3 | `DataResult` | [try_deserialize_from_file](#try_deserialize_from_file)(path: String, type: Variant = null, options: CSVOptions = null) static |
| 0.3.3 | `DataResult` | [try_deserialize_from_file_into](#try_deserialize_from_file_into)(path: String, target: Variant, options: CSVOptions = null) static |
| 0.3.3 | `DataResult` | [try_deserialize_into](#try_deserialize_into)(text: String, target: Variant, options: CSVOptions = null) static |
| 0.3.3 | `DataResult` | [try_deserialize_tables_into](#try_deserialize_tables_into)(tables: Dictionary, target: Variant, options: CSVOptions = null) static |

## Method Descriptions

### deserialize
Returns the CSV `text` as `type`. A class is one record; a typed [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) or [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) holds all lines. `null` gives an [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) of plain records.

### deserialize_from_file
Like [deserialize](#deserialize), from the file at `path`.

### deserialize_from_file_into
Fills `target` from the file at `path`.

### deserialize_into
Fills `target` from the CSV `text`.

### deserialize_tables_into
Fills `target` from tables: table name to CSV text. The shortest name is the main table; every other name must start with the main name and a dot.

### request_deserialize_from_file_into
Like [deserialize_from_file_into](#deserialize_from_file_into), as a [LoadRequest](Class-LoadRequest). Nodes and script objects are built on the main thread. The outcome is in `LoadRequest.get_result` (a [DataResult](Class-DataResult)) and `LoadRequest.get_error` when the request is done.

### try_deserialize
Like [deserialize](#deserialize), but returns a [DataResult](Class-DataResult) and prints nothing.

### try_deserialize_from_file
Like [deserialize_from_file](#deserialize_from_file), but returns a [DataResult](Class-DataResult) and prints nothing. Without a `type`, the inner tables are the files `<name>.<variable>.csv` next to the file whose rows carry an `index` column.

### try_deserialize_from_file_into
Like [deserialize_from_file_into](#deserialize_from_file_into), but returns a [DataResult](Class-DataResult) and prints nothing.

### try_deserialize_into
Like [deserialize_into](#deserialize_into), but returns a [DataResult](Class-DataResult) and prints nothing.

### try_deserialize_tables_into
Like [deserialize_tables_into](#deserialize_tables_into), but returns a [DataResult](Class-DataResult) and prints nothing.

## Example

**GDScript**
```gdscript
var entries: Array[Item] = []
CSVDeserializer.deserialize_from_file_into("user://items.csv", entries)
```

**C#**
```csharp
var entries = new Godot.Collections.Array<Item>();
CsvDeserializer.DeserializeFromFileInto("user://items.csv", entries);
```

## Guides

- [Data tables](Data-Tables)
- [Files, formats and loading](Files-Formats-And-Loading)
