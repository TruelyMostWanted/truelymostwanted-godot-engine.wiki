# INIOptions

> [!IMPORTANT]
> **CREATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **LAST UPDATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#810](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/810)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

How an INI file is written and read.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [blank_line](#blank_line)<br>
&emsp;4.2\. [build_on_worker](#build_on_worker)<br>
&emsp;4.3\. [layout](#layout)<br>
&emsp;4.4\. [mapping](#mapping)<br>
&emsp;4.5\. [name](#name)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [create_from_project_settings](#create_from_project_settings)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Description

[INIOptions](Class-INIOptions) holds the settings of one INI call: the list [name](#name), the blank line between sections, the [layout](#layout) that types plain text and the [mapping](#mapping) of objects to values. `INIOptions.new()` has the defaults of the engine, the same in every project. [create_from_project_settings](#create_from_project_settings) gives the values of the Project Settings `data_files/ini/...` and `data_files/mapping/...`; a call without options uses these.
The file holds no type. A record of a list is a numbered section, a record alone is the keys without a section, a nested object is a section path and a value with parts has dotted keys:
[codeblock lang=text]
[0]
id=first_blood
tags=melee,metal
position.x=4
position.y=2

[0/reward]
gold=50

[1]
id=survivor
[/codeblock]

See [INI](INI).

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.3.3 | `bool` | [blank_line](#blank_line) | `true` |
| 0.3.3 | `bool` | [build_on_worker](#build_on_worker) | `false` |
| 0.3.3 | `DataLayout` | [layout](#layout) |  |
| 0.3.3 | `DataMapperOptions` | [mapping](#mapping) | `null` |
| 0.3.3 | `String` | [name](#name) | `""` |

## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.3 | `INIOptions` | [create_from_project_settings](#create_from_project_settings)() static |

## Property Descriptions

### blank_line
If `true`, an empty line is written before every section except the first. Reading ignores empty lines either way.

### build_on_worker
If `true`, a `request_` call also builds the objects on the worker thread. [code skip-lint]Node[/code] targets are always built on the main thread. Ignored without threads (Web).

### layout
The names and types that type the text of a read without a type. A layout file next to the data file is used before it. `null`: all values stay text.

### mapping
How objects become plain values. Setting `null` gives a new [DataMapperOptions](Class-DataMapperOptions) with the defaults.

### name
The name of the list in the file. Empty: the records are `[0]`, `[1]`; one record alone is the keys without a section. `items`: `[items/0]`, `[items/0/reward]`. A read takes exactly the sections below this name or fails with `@GlobalScope.ERR_DOES_NOT_EXIST`. A write replaces only that block and copies the other sections of the file as they are.

## Method Descriptions

### create_from_project_settings
Returns options with the values of the Project Settings under [code skip-lint]data_files/ini/[/code] and [code skip-lint]data_files/mapping/[/code].

## Example

**GDScript**
```gdscript
var options = INIOptions.new()
options.name = "items"
INISerializer.serialize_to_file("user://items.ini", items, options)
```

**C#**
```csharp
var options = new IniOptions();
options.Name = "items";
IniSerializer.SerializeToFile("user://items.ini", items, options);
```

## Guides

- No guide yet.
