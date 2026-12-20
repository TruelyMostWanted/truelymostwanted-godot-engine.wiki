# BinaryRecordOptions

> [!IMPORTANT]
> **CREATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **LAST UPDATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#810](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/810)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

How a binary layout file is written and read.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [build_on_worker](#build_on_worker)<br>
&emsp;4.2\. [key](#key)<br>
&emsp;4.3\. [mapping](#mapping)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [create_from_project_settings](#create_from_project_settings)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Description

[BinaryRecordOptions](Class-BinaryRecordOptions) holds the settings of one call of the binary layout classes: the `key` and the `mapping` of objects to values. The [BinaryLayout](Class-BinaryLayout) is not an option; every call takes it as its own argument. `BinaryRecordOptions.new()` has the defaults of the engine; a call without options uses `create_from_project_settings`.

A binary file always holds enum numbers and the four parts of a color, and it holds no names: `DataMapperOptions.enum_form`, `DataMapperOptions.color_form` and `DataMapperOptions.name_case` of `mapping` are ignored without a warning. `DataMapperOptions.selection` and the converters of `DataMapper` apply.

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.3.3 | `bool` | [build_on_worker](#build_on_worker) | `false` |
| 0.3.3 | `String` | [key](#key) | `""` |
| 0.3.3 | `DataMapperOptions` | [mapping](#mapping) | `null` |

## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.3 | `BinaryRecordOptions` | [create_from_project_settings](#create_from_project_settings)() static |

## Property Descriptions

### build_on_worker
If `true`, a `request_` call also builds the objects on the worker thread. `Node` targets are always built on the main thread. Ignored without threads (Web).

### key
The variable that names a record, for a `Dictionary` of records. It must be a field of the layout, else a call fails with `ERR_INVALID_PARAMETER`. Empty: a `Dictionary` gets a generated field `key`, which the layout has to hold. The key of a list that owns other lists is the `parent` of their records: give the `parent` field of their layout the kind of the key.

### mapping
How objects become plain values. Setting `null` gives a new `DataMapperOptions` with the defaults.

## Method Descriptions

### create_from_project_settings
Returns options with the values of the Project Settings under `data_files/mapping/`. There is no group of settings of its own: a setting for the size of a text would change the layout of the files that are already written.

## Example

**GDScript**
```gdscript
var layout = BinaryLayout.create_from_class(Statistic)
var options = BinaryRecordOptions.new()
options.key = "id"
BinaryRecordSerializer.serialize_to_file("user://statistics.bin", statistics, layout, options)
```

**C#**
```csharp
var layout = BinaryLayout.CreateFromClass("Statistic");
var options = new BinaryRecordOptions();
options.Key = "id";
BinaryRecordSerializer.SerializeToFile("user://statistics.bin", statistics, layout, options);
```

## Guides

- No guide yet.
