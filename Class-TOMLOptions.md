# TOMLOptions

> [!IMPORTANT]
> **VERSION:** [0.3.3](Whats-New-0.3.3)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#810](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/810) [!889](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/889)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

How a TOML file is written and read.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Property descriptions](#property-descriptions)<br>
&emsp;4.1\. [blank_line](#blank_line)<br>
&emsp;4.2\. [build_on_worker](#build_on_worker)<br>
&emsp;4.3\. [layout](#layout)<br>
&emsp;4.4\. [mapping](#mapping)<br>
&emsp;4.5\. [name](#name)<br>
5\. [Method descriptions](#method-descriptions)<br>
&emsp;5.1\. [create_from_project_settings](#create_from_project_settings)
<!-- /toc -->

## Description

[TOMLOptions](Class-TOMLOptions) holds the settings of one TOML call: the table [name](#name), the blank line between tables, the [layout](#layout) that types plain text and the [mapping](#mapping) of objects to values. `TOMLOptions.new()` has the engine defaults; a call without options uses the Project Settings. See [TOML](TOML).

## Properties

| Type | Name | Default |
|---|---|---|
| `bool` | [blank_line](#blank_line) | `true` |
| `bool` | [build_on_worker](#build_on_worker) | `false` |
| `DataLayout` | [layout](#layout) | |
| `DataMapperOptions` | [mapping](#mapping) | `null` |
| `String` | [name](#name) | `""` |

## Methods

| Return | Method |
|---|---|
| `TOMLOptions` | [create_from_project_settings](#create_from_project_settings)() static |

## Property descriptions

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

## Method descriptions

### create_from_project_settings
Returns an object filled with the Project Settings.
