# ParquetOptions

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#916](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/916)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

How a Parquet file is written and read.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Enumerations](#enumerations)<br>
&emsp;5.1\. [enum CompressionKind](#enum-compressionkind)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [build_on_worker](#build_on_worker)<br>
&emsp;6.2\. [columns](#columns)<br>
&emsp;6.3\. [compression](#compression)<br>
&emsp;6.4\. [key](#key)<br>
&emsp;6.5\. [layout](#layout)<br>
&emsp;6.6\. [mapping](#mapping)<br>
&emsp;6.7\. [records_per_group](#records_per_group)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [create_from_project_settings](#create_from_project_settings)<br>
8\. [Decisions](#decisions)<br>
&emsp;8.1\. [Why an own enum and not `FileAccess.CompressionMode`?](#why-an-own-enum-and-not-fileaccesscompressionmode)<br>
&emsp;8.2\. [Are there Project Settings for Parquet?](#are-there-project-settings-for-parquet)<br>
&emsp;8.3\. [Is 65536 the best group size?](#is-65536-the-best-group-size)<br>
9\. [Example](#example)<br>
10\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** holds the settings of one Parquet call: columns, compression, size of the groups, key and mapping.
- **Does not:** read or write (that is [ParquetSerializer](Class-ParquetSerializer), [ParquetDeserializer](Class-ParquetDeserializer), [ParquetWriter](Class-ParquetWriter) and [ParquetReader](Class-ParquetReader)).
- **Used by:** scripts, the dialogs Serialize As and Deserialize From.
- **Data model:** [#1105](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1105), ParquetOptions.

## Description

Most calls need no options. The defaults give a small file. Take options to read only some columns, to choose the compression, or to name the key of a `Dictionary`.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `bool` | [build_on_worker](#build_on_worker) = `false` |
| 0.4.0 | `PackedStringArray` | [columns](#columns) = `PackedStringArray()` |
| 0.4.0 | `CompressionKind` | [compression](#compression) = `COMPRESSION_ZSTD` |
| 0.4.0 | `String` | [key](#key) = `""` |
| 0.4.0 | `DataLayout` | [layout](#layout) = `null` |
| 0.4.0 | `DataMapperOptions` | [mapping](#mapping) = `null` |
| 0.4.0 | `int` | [records_per_group](#records_per_group) = `65536` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `ParquetOptions` | [create_from_project_settings](#create_from_project_settings)() static |

## Enumerations

### enum CompressionKind

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.4.0 | `COMPRESSION_NONE` | 0 | The values are stored as they are. |
| 0.4.0 | `COMPRESSION_ZSTD` | 1 | Small and fast. |
| 0.4.0 | `COMPRESSION_GZIP` | 2 | Can be a little smaller than zstd. |

## Property Descriptions

### build_on_worker
`bool` **build_on_worker** = `false`

If `true`, a `request_` call also builds the objects on the worker thread. Nodes and classes with an own converter are always built on the main thread. On the web it changes nothing.

### columns
`PackedStringArray` **columns** = `PackedStringArray()`

The columns to read. Empty: all. The others are not unpacked, so reading gets faster. Variables without a column keep the default of their class. Use it also to leave out a column the engine cannot read. Writing ignores it: choose the variables with `mapping.selection`. On invalid input: a name the file does not have fails the call with `ERR_DOES_NOT_EXIST`, the message names it.

### compression
`CompressionKind` **compression** = `COMPRESSION_ZSTD`

How the values are packed when writing. Reading finds it out by itself. On invalid input: a number that is no `CompressionKind` is an error and changes nothing.

### key
`String` **key** = `""`

The column that holds the keys of a `Dictionary` of records. Empty: a `Dictionary` gets a column `key`. On invalid input: a name that is no column fails the call with `ERR_INVALID_PARAMETER`. A key that appears twice fails reading with `ERR_DUPLICATE_SYMBOL`.

### layout
`DataLayout` **layout** = `null`

Names and types of the columns, for writing. You only need it with [ParquetWriter](Class-ParquetWriter), when the first records do not show every column or type. A variable without a column in the layout is left out, with a warning. Reading takes the types from the file.

### mapping
`DataMapperOptions` **mapping** = `null`

How objects become values: enum form, color form, name case and selection, see [DataMapperOptions](Class-DataMapperOptions). `null` gives the defaults.

### records_per_group
`int` **records_per_group** = `65536`

How many records the writer collects before it packs them and writes them. More records in a group need more memory while writing. On invalid input: a number below 1 or above 1048576 is an error and changes nothing.

The writer stores this number in the file, as the entry `truely.records_per_group` at its end. A file that the Tables dock saves again keeps it. Reading needs no setting: a reader takes groups of any size.

## Method Descriptions

### create_from_project_settings
`ParquetOptions` **create_from_project_settings**() static

Returns options with the mapping of the Project Settings `data_files/mapping/*`. A call without options does the same. Always gives an object, there is no invalid input.

## Decisions

### Why an own enum and not `FileAccess.CompressionMode`?

Godot's list holds FastLZ, Deflate and Brotli, which we do not write into Parquet, and it has no value for "not packed". (decided by the agent, 2026-12-19)

```gdscript
options.compression = ParquetOptions.COMPRESSION_GZIP
```

### Are there Project Settings for Parquet?

No. The defaults fit, and a file says itself how it is packed. (decided by the agent, 2026-12-19)

### Is 65536 the best group size?

It is the default for now. The sizes 500, 5,000 and 65,536 are measured on a small and a large table, see [Measurements](Compact-Table-Files#measurements). Then I decide the default again. (decided by me, 2026-12-23)

## Example

**GDScript**
```gdscript
var options := ParquetOptions.new()
options.columns = ["item_name", "price"]
var drops: Array[DroppedItem] = []
ParquetDeserializer.deserialize_from_file_into("user://drops.parquet", drops, options)
```

**C#**
```csharp
var options = new ParquetOptions { Columns = ["item_name", "price"] };
var drops = new Godot.Collections.Array<DroppedItem>();
ParquetDeserializer.DeserializeFromFileInto(path: "user://drops.parquet", target: Variant.From(from: drops), options: options);
```

## Guides

- [Compact table files](Compact-Table-Files)
