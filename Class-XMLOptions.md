# XMLOptions

> [!IMPORTANT]
> **CREATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **LAST UPDATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#810](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/810)

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Settings of one XML call.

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
&emsp;4.6\. [record_name](#record_name)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [create_from_project_settings](#create_from_project_settings)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Description

[XMLOptions](Class-XMLOptions) holds the settings of one XML call: the `indent`, the name of the top element (`name`) and of the entries (`record_name`), the `layout` that types plain text and the `mapping` of objects to values. `XMLOptions.new()` has the defaults of the engine, the same in every project. [create_from_project_settings](#create_from_project_settings) gives the values of the Project Settings `data_files/xml/...` and `data_files/mapping/...`; a call without options uses these. See [XML](XML).

## Properties

| Version | Type | Property | Default |
|---|---|---|---|
| 0.3.3 | `bool` | [build_on_worker](#build_on_worker) | `false` |
| 0.3.3 | `String` | [indent](#indent) | `""` |
| 0.3.3 | `DataLayout` | [layout](#layout) | |
| 0.3.3 | `DataMapperOptions` | [mapping](#mapping) | `null` |
| 0.3.3 | `String` | [name](#name) | `""` |
| 0.3.3 | `String` | [record_name](#record_name) | `"record"` |

## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.3 | `XMLOptions` | [create_from_project_settings](#create_from_project_settings)() static |

## Property Descriptions

### build_on_worker
If `true`, a `request_` call also builds the objects on the worker thread. `Node` targets are always built on the main thread. Ignored without threads (Web).

### indent
The indent of one level: tabs or spaces only, other characters print an error and are refused. Empty: the elements are written on one line.

### layout
The names and types that type the text of a read without a type. A layout file next to the data file is used before it. `null`: all values stay text.

### mapping
How objects become plain values. Setting `null` gives a new [DataMapperOptions](Data-Mapper) with the defaults.

### name
The name of the top element. Empty: the file name when it is an XML name, else `records` (text calls: `records`). A read with a name takes only a top element of that name, else it fails with `ERR_DOES_NOT_EXIST`. A name that is no XML name prints an error.

### record_name
The name of every list entry element, at the top and nested. Empty or no XML name: an error is printed and the value is refused. A read ignores the names of the entries.

## Method Descriptions

### create_from_project_settings
Returns options with the values of the Project Settings under `data_files/xml/` and `data_files/mapping/`.

## Example

**GDScript**
```gdscript
var options = XMLOptions.new()
options.name = "items"
XMLSerializer.serialize_to_file("user://items.xml", items, options)
```

**C#**
```csharp
var options = new XmlOptions();
options.Name = "items";
XmlSerializer.SerializeToFile("user://items.xml", items, options);
```

## Guides

- No guide yet.
