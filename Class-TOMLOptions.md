# TOMLOptions

> [!IMPORTANT]
> **CREATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **LAST UPDATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#810](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/810)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

How a TOML file is written and read.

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
6\. [Guides](#guides)
<!-- /toc -->

## Description

[TOMLOptions](Class-TOMLOptions) holds the settings of one TOML call: the table [name](#name), the blank line between tables, the [layout](#layout) that types plain text and the [mapping](#mapping) of objects to values. `TOMLOptions.new()` has the engine defaults; a call without options uses the Project Settings. See [TOML](TOML).


## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.3.3 | `bool` | [blank_line](#blank_line) | `true` |
| 0.3.3 | `bool` | [build_on_worker](#build_on_worker) | `false` |
| 0.3.3 | `DataLayout` | [layout](#layout) | |
| 0.3.3 | `DataMapperOptions` | [mapping](#mapping) | `null` |
| 0.3.3 | `String` | [name](#name) | `""` |


## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.3 | `TOMLOptions` | [create_from_project_settings](#create_from_project_settings)() static |


## Property Descriptions

### blank_line
Empty line before every table except the first. Project Setting: `data_files/toml/blank_line`.

### build_on_worker
`request_` calls build the objects on the worker thread.

### layout
Names and types for a read without a type.

### mapping
Mapping of objects to values (enum names, color form, name case). Shared with the other formats (`data_files/mapping/*`).

### name
Table name: `[[items]]`. A read takes exactly that entry; a write replaces only that block and copies the other entries.


## Method Descriptions

### create_from_project_settings
Returns an object filled with the Project Settings.


## Guides

- No guide yet.

