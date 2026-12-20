# JSONSerializer

> [!IMPORTANT]
> **CREATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **LAST UPDATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#810](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/810)

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Writes objects, typed arrays and values as JSON.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Method Descriptions](#method-descriptions)<br>
&emsp;3.1\. [get_layout_path](#get_layout_path)<br>
&emsp;3.2\. [request_serialize_to_file](#request_serialize_to_file)<br>
&emsp;3.3\. [save_layout](#save_layout)<br>
&emsp;3.4\. [serialize](#serialize)<br>
&emsp;3.5\. [serialize_to_file](#serialize_to_file)<br>
&emsp;3.6\. [try_save_layout](#try_save_layout)<br>
&emsp;3.7\. [try_serialize](#try_serialize)<br>
&emsp;3.8\. [try_serialize_to_file](#try_serialize_to_file)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description

[JSONSerializer](Class-JSONSerializer) maps a value to plain values with [DataMapper](Class-DataMapper) and writes them with [JSONWriter](Class-JSONWriter). No type marker is written: the caller names the type when reading. Keys keep the order of the variables of the class.

The `try_` forms return a [DataResult](Class-DataResult) with line and variable of an error instead of printing it. The `request_` form returns a started [LoadRequest](Class-LoadRequest) that works in slices of the frame on the main thread; its `LoadRequest.get_result` holds the [DataResult](Class-DataResult).




See [JSON](JSON).

## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.3 | `String` | [get_layout_path](#get_layout_path)(data_path: String, table: String = "") static |
| 0.3.3 | `LoadRequest` | [request_serialize_to_file](#request_serialize_to_file)(path: String, value: Variant, options: JSONOptions = null) static |
| 0.3.3 | `int` | [save_layout](#save_layout)(data_path: String, layout: DataLayout, table: String = "") static |
| 0.3.3 | `String` | [serialize](#serialize)(value: Variant, options: JSONOptions = null) static |
| 0.3.3 | `int` | [serialize_to_file](#serialize_to_file)(path: String, value: Variant, options: JSONOptions = null) static |
| 0.3.3 | `DataResult` | [try_save_layout](#try_save_layout)(data_path: String, layout: DataLayout, table: String = "") static |
| 0.3.3 | `DataResult` | [try_serialize](#try_serialize)(value: Variant, options: JSONOptions = null) static |
| 0.3.3 | `DataResult` | [try_serialize_to_file](#try_serialize_to_file)(path: String, value: Variant, options: JSONOptions = null) static |

## Method Descriptions

### get_layout_path
Returns the path of the layout file of a data file: `items.json` gives `items_data_layout.json`; with a table `items.objectives_data_layout.json`.

### request_serialize_to_file
Writes `value` to `path` in slices of the frame. The options are copied before the request starts.

### save_layout
Writes the columns of `layout` to the layout file of `data_path`: five fields per column (`name`, `type`, `kind`, `enum_names`, `object_class`).

### serialize
Returns `value` as JSON text, or an empty string on an error (printed).

### serialize_to_file
Writes `value` to `path`.

### try_save_layout
Like [save_layout](#save_layout), returns a [DataResult](Class-DataResult).

### try_serialize
Like [serialize](#serialize); the value of the result is the text.

### try_serialize_to_file
Like [serialize_to_file](#serialize_to_file), returns a [DataResult](Class-DataResult).

## Example
**GDScript**

```gdscript
var text := JSONSerializer.serialize(statistics)
JSONSerializer.serialize_to_file("user://statistics.json", statistics)
```

**C#**

```csharp
string text = JsonSerializer.Serialize(statistics);
JsonSerializer.SerializeToFile("user://statistics.json", statistics);
```

## Guides

- [Data tables](Data-Tables)
- [Files, formats and loading](Files-Formats-And-Loading)

