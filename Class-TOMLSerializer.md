# TOMLSerializer

> [!IMPORTANT]
> **CREATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **LAST UPDATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#810](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/810)

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Writes objects and values as TOML text or files.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Method Descriptions](#method-descriptions)<br>
&emsp;3.1\. [request_serialize_to_file](#request_serialize_to_file)<br>
&emsp;3.2\. [serialize](#serialize)<br>
&emsp;3.3\. [serialize_to_file](#serialize_to_file)<br>
&emsp;3.4\. [try_serialize](#try_serialize)<br>
&emsp;3.5\. [try_serialize_to_file](#try_serialize_to_file)<br>
4\. [Guides](#guides)
<!-- /toc -->

## Description

[TOMLSerializer](Class-TOMLSerializer) writes objects, typed arrays, dictionaries and values as TOML. It is static; the type is never in the file. An array is a list of `[[name]]` tables, one object or dictionary alone is the values at the top of the file. `null` leaves the name out; a `null` element of a list fails with `@GlobalScope.ERR_INVALID_DATA`. A resource is written as its path.
[serialize_to_file](#serialize_to_file) also writes the layout file `<name>_data_layout.toml` next to the data when the value holds typed objects or `TOMLOptions.layout` is set. The layout file holds one record per column with `name`, `type`, `kind`, `enum_names` and `object_class`.
The `try_` calls return a [DataResult](Class-DataResult) and print nothing. The `request_` call runs on a worker thread (in slices of the main thread on the Web) and returns a [LoadRequest](Class-LoadRequest); `LoadRequest.get_result` returns the [DataResult](Class-DataResult) when the request is finished, and `LoadRequest.get_error` the error of a failure.


**GDScript**
```gdscript
var text = TOMLSerializer.serialize(items)
TOMLSerializer.serialize_to_file("user://items.toml", items)
```

**C#**
```csharp
var text = TomlSerializer.Serialize(items);
TomlSerializer.SerializeToFile("user://items.toml", items);
```

See [TOML](TOML).


## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.3 | `LoadRequest` | [request_serialize_to_file](#request_serialize_to_file)(path: String, value: Variant, options: TOMLOptions = null) static |
| 0.3.3 | `String` | [serialize](#serialize)(value: Variant, options: TOMLOptions = null) static |
| 0.3.3 | `int` | [serialize_to_file](#serialize_to_file)(path: String, value: Variant, options: TOMLOptions = null) static |
| 0.3.3 | `DataResult` | [try_serialize](#try_serialize)(value: Variant, options: TOMLOptions = null) static |
| 0.3.3 | `DataResult` | [try_serialize_to_file](#try_serialize_to_file)(path: String, value: Variant, options: TOMLOptions = null) static |


## Method Descriptions

### request_serialize_to_file
Writes the file on a worker thread. Objects are mapped on the main thread before the request starts.

### serialize
Returns `value` as TOML text. Prints the error and returns an empty text on failure.

### serialize_to_file
Writes `value` to `path` and returns the error.

### try_serialize
Like [serialize](#serialize); the value of the result is the text.

### try_serialize_to_file
Like [serialize_to_file](#serialize_to_file), with the error and its details in the result.


## Guides

- [Data tables](Data-Tables)

