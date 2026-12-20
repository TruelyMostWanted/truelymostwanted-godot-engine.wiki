# SQLiteOptions

> [!IMPORTANT]
> **CREATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **LAST UPDATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#810](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/810)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

How typed values are written to and read from a table of an SQLite database.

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

[SQLiteOptions](Class-SQLiteOptions) holds the settings of one [SQLiteSerializer](Class-SQLiteSerializer) or [SQLiteDeserializer](Class-SQLiteDeserializer) call: the [key](#key) variable, where a request builds its objects and the [mapping](#mapping) of objects to values. The table is the argument of the call, so there is no name. `SQLiteOptions.new()` has the engine defaults; a call without options uses the Project Settings `data_files/mapping/...`. SQLite has no Project Settings of its own: a key names a variable of one class. See [SQLite](SQLite).

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.3.3 | `bool` | [build_on_worker](#build_on_worker) | `false` |
| 0.3.3 | `String` | [key](#key) | `""` |
| 0.3.3 | `DataMapperOptions` | [mapping](#mapping) | `null` |

## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.3 | `SQLiteOptions` | [create_from_project_settings](#create_from_project_settings)() static |

## Property Descriptions

### build_on_worker
`request_` calls only: if `true`, the objects are built on the worker thread instead of the main thread. Only for classes that are safe to create off the main thread. Ignored on the Web.

### key
The variable whose column is the primary key, such as `id`. An `int` key is declared `INTEGER int`, any other `TEXT`; the key is never the hidden row number, and the rows keep their order. Empty: no key; a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) of records then gets the generated primary key column `key`. A key that names no variable gives `ERR_INVALID_PARAMETER`; an existing table with another primary key gives `ERR_INVALID_DATA`.

### mapping
How objects become values: the form of enums and colors, the case of names and the selection of variables. Never `null`: setting `null` gives new default options.

## Method Descriptions

### create_from_project_settings
Returns new options whose [mapping](#mapping) has the values of the Project Settings `data_files/mapping/...`.

## Example

**GDScript**
```gdscript
var options := SQLiteOptions.new()
options.key = "id"
SQLiteSerializer.serialize_to_table(db, "items", items, options)
```

**C#**
```csharp
var options = new SQLiteOptions();
options.Key = "id";
SQLiteSerializer.SerializeToTable(db, "items", items, options);
```

## Guides

- [SQLite](SQLite)
