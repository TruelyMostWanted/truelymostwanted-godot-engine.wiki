# CSVSerializer

> [!IMPORTANT]
> **CREATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **LAST UPDATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#810](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/810)

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Turns values into CSV text and files.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Method Descriptions](#method-descriptions)<br>
&emsp;3.1\. [request_serialize_to_file](#request_serialize_to_file)<br>
&emsp;3.2\. [serialize](#serialize)<br>
&emsp;3.3\. [serialize_tables](#serialize_tables)<br>
&emsp;3.4\. [serialize_to_file](#serialize_to_file)<br>
&emsp;3.5\. [try_serialize](#try_serialize)<br>
&emsp;3.6\. [try_serialize_tables](#try_serialize_tables)<br>
&emsp;3.7\. [try_serialize_to_file](#try_serialize_to_file)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description

[CSVSerializer](Class-CSVSerializer) writes an array of objects, a typed [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) or one object as CSV. No type marker is written: the caller names the type when reading. A nested object becomes columns such as `reward.gold`; a list of simple values becomes one cell joined by commas; a list of objects becomes its own table `data.effects` with a `parent` column. The names `key`, `index`, `parent` and `value` are generated columns: a variable of such a name stops the call with an error that names it.
[serialize_to_file](#serialize_to_file) writes `items.csv` and one file per inner table (`items.effects.csv`); all files are renamed together. [serialize](#serialize) of a value with inner tables fails and names [serialize_tables](#serialize_tables).

See [CSV](CSV).

## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.3 | `LoadRequest` | [request_serialize_to_file](#request_serialize_to_file)(path: String, value: Variant, options: CSVOptions = null) static |
| 0.3.3 | `String` | [serialize](#serialize)(value: Variant, options: CSVOptions = null) static |
| 0.3.3 | `Dictionary` | [serialize_tables](#serialize_tables)(value: Variant, options: CSVOptions = null) static |
| 0.3.3 | `int` | [serialize_to_file](#serialize_to_file)(path: String, value: Variant, options: CSVOptions = null) static |
| 0.3.3 | `DataResult` | [try_serialize](#try_serialize)(value: Variant, options: CSVOptions = null) static |
| 0.3.3 | `DataResult` | [try_serialize_tables](#try_serialize_tables)(value: Variant, options: CSVOptions = null) static |
| 0.3.3 | `DataResult` | [try_serialize_to_file](#try_serialize_to_file)(path: String, value: Variant, options: CSVOptions = null) static |

## Method Descriptions

### request_serialize_to_file
Like [serialize_to_file](#serialize_to_file), but the files are written on a worker thread and the call returns a [LoadRequest](Class-LoadRequest) at once. The outcome is in `LoadRequest.get_result` (a [DataResult](Class-DataResult)) and `LoadRequest.get_error` when the request is done.

### serialize
Returns `value` as CSV text. Prints an error and returns an empty text on failure.

### serialize_tables
Returns a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) from table name (`data`, `data.effects`) to CSV text.

### serialize_to_file
Writes `value` to `path` and one file next to it per inner table. The files are written as `.tmp` files and renamed together.

### try_serialize
Like [serialize](#serialize), but returns a [DataResult](Class-DataResult) and prints nothing.

### try_serialize_tables
Like [serialize_tables](#serialize_tables), but returns a [DataResult](Class-DataResult) and prints nothing.

### try_serialize_to_file
Like [serialize_to_file](#serialize_to_file), but returns a [DataResult](Class-DataResult) and prints nothing.

## Example

**GDScript**
```gdscript
CSVSerializer.serialize_to_file("user://items.csv", items.entries)
var result := CSVSerializer.try_serialize(items.entries)
if not result.is_ok():
print(result.get_error_message())
```

**C#**
```csharp
CsvSerializer.SerializeToFile("user://items.csv", items.Entries);
var result = CsvSerializer.TrySerialize(items.Entries);
```

## Guides

- [Data tables](Data-Tables)
- [Files, formats and loading](Files-Formats-And-Loading)
