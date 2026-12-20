# JSONOptions

> [!IMPORTANT]
> **CREATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **LAST UPDATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#810](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/810)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

How a JSON file is written and read: indent, entry name, layout, mapping.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [build_on_worker](#build_on_worker)<br>
&emsp;4.2\. [indent](#indent)<br>
&emsp;4.3\. [layout](#layout)<br>
&emsp;4.4\. [mapping](#mapping)<br>
&emsp;4.5\. [name](#name)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [create_from_project_settings](#create_from_project_settings)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Description

[JSONOptions](Class-JSONOptions) holds what the JSON calls need beyond the value: the [indent](#indent), the entry [name](#name), a [layout](#layout) that types plain values, and the [mapping](#mapping) of objects to values. `JSONOptions.new()` has the engine defaults. A call without options uses the Project Settings `data_files/json/*` and `data_files/mapping/*`; [create_from_project_settings](#create_from_project_settings) fills a new object with them.




See [JSON](JSON).

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.3.3 | `bool` | [build_on_worker](#build_on_worker) | `false` |
| 0.3.3 | `String` | [indent](#indent) | `" "` |
| 0.3.3 | `DataLayout` | [layout](#layout) |  |
| 0.3.3 | `DataMapperOptions` | [mapping](#mapping) | `null` |
| 0.3.3 | `String` | [name](#name) | `""` |

## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.3 | `JSONOptions` | [create_from_project_settings](#create_from_project_settings)() static |

## Property Descriptions

### build_on_worker
Reserved for `request_` calls that build resources of classes without a converter on a worker thread. Ignored without threads (Web).

### indent
The indent of one level: tabs or spaces only. An empty string writes the whole file on one line without spaces. Other characters are refused with an error.

### layout
Types plain values when a call names no type (enum names, colors, `vector2i`). A layout file next to the data wins over it.

### mapping
How objects become plain values: enum form, color form, name case, selection. Setting `null` gives a fresh default.

### name
The entry of the top object that holds the list. Empty: the top of the file is the list `[ ... ]`. With `items`: `{ "items": [ ... ] }`. The reader takes exactly that entry or fails with `ERR_DOES_NOT_EXIST`; the writer replaces it and copies the other entries.

## Method Descriptions

### create_from_project_settings
Returns new options filled from the Project Settings `data_files/json/indent` and `data_files/mapping/*`.

## Example
**GDScript**

```gdscript
var options := JSONOptions.new()
options.name = "items"
JSONSerializer.serialize_to_file("user://items.json", items, options)
```

**C#**

```csharp
var options = new JsonOptions { Name = "items" };
JsonSerializer.SerializeToFile("user://items.json", items, options);
```

## Guides

- No guide yet.

