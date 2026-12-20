# PCKPackage

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#99](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/99)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A `.pck` file as a resource: an opened pack, or a pack description that can be built.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Enumerations](#enumerations)<br>
&emsp;4.1\. [enum SourceType](#enum-sourcetype)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [alignment](#alignment)<br>
&emsp;5.2\. [base_pack](#base_pack)<br>
&emsp;5.3\. [encrypted_directory](#encrypted_directory)<br>
&emsp;5.4\. [engine_version](#engine_version)<br>
&emsp;5.5\. [format_version](#format_version)<br>
&emsp;5.6\. [pack_path](#pack_path)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [add_file](#add_file)<br>
&emsp;6.2\. [add_file_from_buffer](#add_file_from_buffer)<br>
&emsp;6.3\. [add_removal](#add_removal)<br>
&emsp;6.4\. [get_entries](#get_entries)<br>
&emsp;6.5\. [get_file_count](#get_file_count)<br>
&emsp;6.6\. [get_file_paths](#get_file_paths)<br>
&emsp;6.7\. [has_file](#has_file)<br>
&emsp;6.8\. [is_description](#is_description)<br>
&emsp;6.9\. [remove_file](#remove_file)<br>
&emsp;6.10\. [rename_file](#rename_file)<br>
&emsp;6.11\. [set_from_data_table](#set_from_data_table)<br>
&emsp;6.12\. [set_key](#set_key)<br>
&emsp;6.13\. [to_data_table](#to_data_table)<br>
7\. [Example](#example)<br>
8\. [Guides](#guides)
<!-- /toc -->

## Description

A `PCKPackage` holds the file list of a pack. It has two forms:

- An **opened pack** is read from a `.pck` file by [`PCKPackageServer.open()`](Class-PCKPackageServer#open) or by `load("res://dlc.pck")`. Only the header and the directory are read, and the pack is never mounted (see [`PCKPackageServer.mount()`](Class-PCKPackageServer#mount)). `pack_path` is the pack file.
- A **pack description** is created with `PCKPackage.new()` or loaded from a `.tres` or `.res` file. It maps destination paths to sources: files on disk (`add_file()`), data in memory (`add_file_from_buffer()`) or files of the `base_pack`. Saved as `.tres`, it is plain text that can be versioned. `is_description()` returns `true`.

Files can be added, removed and renamed in memory in both forms. [`PCKPackageServer.build()`](Class-PCKPackageServer#build) writes the result as a new pack, and so does `ResourceSaver.save(package, "user://patch.pck")`. Reading file data and verifying go through [PCKPackageServer](Class-PCKPackageServer).

A description stores `base_pack`, `alignment`, `encrypted_directory` and two storage-only properties: `files`, an [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) of [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) with the keys `destination_path` and one of `source` (a file path), `data` (a [PackedByteArray](https://docs.godotengine.org/en/stable/classes/class_packedbytearray.html)) or `from_pack` (a path in `base_pack`), plus `encrypt` if the file is encrypted; and `removals`, a [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) of removal entries. An opened pack saved as `.tres` becomes a description whose files come from the pack. The key set with `set_key()` is never stored.

Paths inside a package can be given with or without `res://`; they are always listed with `res://`.

**C++ (GDExtension)**
```cpp
// Open a pack, edit it and build a new one.
Ref<PCKPackage> package = ResourceLoader::get_singleton()->load("res://dlc/level_pack.pck");
package->add_file_from_buffer("res://levels/extra.txt", String("Hello").to_utf8_buffer());
package->remove_file("res://levels/old.tscn");
ResourceSaver::get_singleton()->save(package, "user://mods/level_pack_v2.pck");

// Describe a pack as text and build it later.
Ref<PCKPackage> description;
description.instantiate();
description->add_file("res://textures/a.png", "res://art/a.png");
ResourceSaver::get_singleton()->save(description, "res://packs/textures.tres");
ResourceSaver::get_singleton()->save(description, "user://textures.pck");
```

**Note:** Loaded packs are cached by path like every resource: a second `load()` returns the same object. Use [`PCKPackageServer.open()`](Class-PCKPackageServer#open) for a fresh object, or `ResourceLoader.CACHE_MODE_REPLACE` to read a changed pack into the cached object.

**Note:** A `PCKPackage` is not thread-safe. Use one package from one thread at a time.

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `int` | [alignment](#alignment) | `32` |
| 0.1.0 | `String` | [base_pack](#base_pack) | `""` |
| 0.1.0 | `bool` | [encrypted_directory](#encrypted_directory) | `false` |
| 0.1.0 | `String` | [engine_version](#engine_version) | `""` |
| 0.1.0 | `int` | [format_version](#format_version) | `0` |
| 0.1.0 | `String` | [pack_path](#pack_path) | `""` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `Error` | [add_file](#add_file)(destination_path: `String`, source_path: `String`, encrypt: `bool` = `false`) |
| 0.1.0 | `Error` | [add_file_from_buffer](#add_file_from_buffer)(destination_path: `String`, data: `PackedByteArray`, encrypt: `bool` = `false`) |
| 0.1.0 | `Error` | [add_removal](#add_removal)(path: `String`) |
| 0.1.0 | `PCKPackageEntry[]` | [get_entries](#get_entries)() const |
| 0.1.0 | `int` | [get_file_count](#get_file_count)() const |
| 0.1.0 | `PackedStringArray` | [get_file_paths](#get_file_paths)() const |
| 0.1.0 | `bool` | [has_file](#has_file)(path: `String`) const |
| 0.1.0 | `bool` | [is_description](#is_description)() const |
| 0.1.0 | `Error` | [remove_file](#remove_file)(path: `String`) |
| 0.1.0 | `Error` | [rename_file](#rename_file)(from: `String`, to: `String`) |
| 0.1.0 | `Error` | [set_from_data_table](#set_from_data_table)(table: `DataTable`) |
| 0.1.0 | `Error` | [set_key](#set_key)(key: `String`) |
| 0.1.0 | `DataTable` | [to_data_table](#to_data_table)() const |

## Enumerations

### enum SourceType

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.1.0 | `SOURCE_PACK` | 0 | The data is a file of a pack: of `pack_path` if the entry was read from it, otherwise of `base_pack`. |
| 0.1.0 | `SOURCE_FILE` | 1 | The data is read from a source file when the pack is built (see `add_file()`). |
| 0.1.0 | `SOURCE_DATA` | 2 | The data is held in memory (see `add_file_from_buffer()`). |

## Property Descriptions

### alignment
`int` **alignment** = `32`
- `void set_alignment(value: int)`
- `int get_alignment()`

The alignment of file data in bytes, used by [`PCKPackageServer.build()`](Class-PCKPackageServer#build). The pack format does not store it: [`PCKPackageServer.open()`](Class-PCKPackageServer#open) detects it from the file offsets (the largest power of two up to 4096 that divides all of them).

### base_pack
`String` **base_pack** = `""`
- `void set_base_pack(value: String)`
- `String get_base_pack()`

The pack that the files with the source type `SOURCE_PACK` are read from. Reading a pack sets it to `pack_path`. When it is changed, all such files are read from the new base pack by their path.

### encrypted_directory
`bool` **encrypted_directory** = `false`
- `void set_encrypted_directory(value: bool)`
- `bool is_encrypted_directory()`

If `true`, the file list of the pack is encrypted. Read from the pack by [`PCKPackageServer.open()`](Class-PCKPackageServer#open), and used by [`PCKPackageServer.build()`](Class-PCKPackageServer#build).

### engine_version
`String` **engine_version** = `""`
- `String get_engine_version()`

The engine version that wrote the pack, for example `"4.8.0"`. Empty for a package that was not read from a pack.

### format_version
`int` **format_version** = `0`
- `int get_format_version()`

The version of the pack format: `2`, `3` or `4`. `0` for a package that was not read from a pack. [`PCKPackageServer.build()`](Class-PCKPackageServer#build) always writes the current format.

### pack_path
`String` **pack_path** = `""`
- `String get_pack_path()`

The path of the pack file the package was read from. Empty for a pack description. Not stored when the package is saved.

**Note:** `Resource.resource_path` is the path of the resource file, which is the same for a loaded `.pck`, but differs for a pack opened with [`PCKPackageServer.open()`](Class-PCKPackageServer#open) (empty) and for a description (the `.tres` file).

## Method Descriptions

### add_file
`Error` **add_file**(destination_path: `String`, source_path: `String`, encrypt: `bool` = `false`)

Adds the file `source_path` to the package as `destination_path`, or replaces the entry with that path. Only the source path is recorded: the file does not need to exist yet, and its data is read when the pack is built. [`PCKPackageServer.build()`](Class-PCKPackageServer#build) fails with `ERR_FILE_NOT_FOUND` and lists all sources that are missing then. The size and MD5 sum of the entry stay `0` until the pack is built. If `encrypt` is `true`, the file is encrypted with the key used by [`PCKPackageServer.build()`](Class-PCKPackageServer#build).

Returns `ERR_INVALID_PARAMETER` if `destination_path` is empty or a folder, or if `source_path` is empty.

### add_file_from_buffer
`Error` **add_file_from_buffer**(destination_path: `String`, data: `PackedByteArray`, encrypt: `bool` = `false`)

Adds `data` to the package as the file `destination_path`, or replaces the entry with that path. If `encrypt` is `true`, the file is encrypted with the key used by [`PCKPackageServer.build()`](Class-PCKPackageServer#build). A description saved as `.tres` stores the data in the file.

### add_removal
`Error` **add_removal**(path: `String`)

Adds a removal entry for `path`, or replaces the entry with that path. When the built pack is mounted, `path` disappears from `res://`, even if an earlier pack provides it. Use it for patch packs that delete files.

### get_entries
`PCKPackageEntry[]` **get_entries**() const

Returns one [PCKPackageEntry](Class-PCKPackageEntry) per entry, in pack order, including removal entries (see `add_removal()`). Each entry is a snapshot: it does not change when the package is edited afterwards.

### get_file_count
`int` **get_file_count**() const

Returns the number of entries, including removal entries.

### get_file_paths
`PackedStringArray` **get_file_paths**() const

Returns the paths of all files in pack order, with `res://`. Removal entries are not included.

### has_file
`bool` **has_file**(path: `String`) const

Returns `true` if the package has an entry for `path`, including a removal entry.

### is_description
`bool` **is_description**() const

Returns `true` if the package is a pack description, that is, if it was not read from a `.pck` file and `pack_path` is empty.

### remove_file
`Error` **remove_file**(path: `String`)

Removes the entry for `path` from the package. The built pack will not contain the file. Returns `ERR_DOES_NOT_EXIST` if there is no such entry.

### rename_file
`Error` **rename_file**(from: `String`, to: `String`)

Moves the entry `from` to the path `to`. The renamed entry moves to the end of the pack order. Returns `ERR_DOES_NOT_EXIST` if `from` is not in the package, and `ERR_ALREADY_EXISTS` if `to` is.

### set_from_data_table
`Error` **set_from_data_table**(table: `DataTable`)

Replaces the files of the package with the rows of `table`, in its order: the inverse of [`to_data_table()`](#to_data_table). Columns are found by name; `destination_path` is required, `source_path` and `encrypted` are optional, `size` is ignored.

A row with the `destination_path` and `source_path` of an existing file keeps that file (also data in memory and files of the pack). A `source_path` that is the source of a file of the `base_pack` (`res://` and the path in that pack) reads that file under the new destination path. Any other `source_path` is a file on disk, read when the pack is built. A row without `source_path` keeps the data in memory of the file with the same destination path, or of the file in the same row of `to_data_table()` if its destination path is not in the table any more (a renamed file). A row without `destination_path`, or that finds no data this way, is skipped with a warning. Removal entries are kept, unless a row has the same path.

Emits `changed`. Returns `ERR_INVALID_PARAMETER` if `table` is `null` and `ERR_INVALID_DATA` if it has no `destination_path` column or the same path in two rows. In both cases the package is not changed.

### set_key
`Error` **set_key**(key: `String`)

Sets the key used to read encrypted files of the pack and of the `base_pack`, and to build when [`PCKPackageServer.build()`](Class-PCKPackageServer#build) gets no key: 64 hexadecimal characters, or an empty [String](https://docs.godotengine.org/en/stable/classes/class_string.html) for the script encryption key compiled into the engine. Returns `ERR_INVALID_PARAMETER` for an invalid key.

The key is only kept in memory. It is never saved with the resource, and there is no getter.

### to_data_table
`DataTable` **to_data_table**() const

Returns a new [DataTable](Class-DataTable) with one row per file in pack order, without removal entries, and the columns `source_path` (String; the source file, or `res://` and the path in the `base_pack`; absent for data in memory), `size` (int, in bytes; of a source file as it is now), `destination_path` (String, with `res://`) and `encrypted` (bool). The row number is the order in the pack. The table is a copy: changing it does not change the package until [`set_from_data_table()`](#set_from_data_table) is called.

**GDScript**
```gdscript
var table = package.to_data_table()
table.set_cell(0, table.find_column("destination_path"), "res://dlc/a.tscn")
package.set_from_data_table(table)
```

**C#**
```csharp
DataTable table = package.ToDataTable();
table.SetCell(0, table.FindColumn("destination_path"), "res://dlc/a.tscn");
package.SetFromDataTable(table);
```

**C++ (GDExtension)**
```cpp
Ref<DataTable> table = package->to_data_table();
table->set_cell(0, table->find_column("destination_path"), "res://dlc/a.tscn");
package->set_from_data_table(table);
```

## Example

**GDScript**
```gdscript
# Open a pack, edit it and build a new one.
var package: PCKPackage = load("res://dlc/level_pack.pck")
package.add_file_from_buffer("res://levels/extra.txt", "Hello".to_utf8_buffer())
package.remove_file("res://levels/old.tscn")
ResourceSaver.save(package, "user://mods/level_pack_v2.pck")

# Describe a pack as text and build it later.
var description := PCKPackage.new()
description.add_file("res://textures/a.png", "res://art/a.png")
ResourceSaver.save(description, "res://packs/textures.tres")
ResourceSaver.save(description, "user://textures.pck")
```

**C#**
```csharp
// Open a pack, edit it and build a new one.
var package = GD.Load<PckPackage>("res://dlc/level_pack.pck");
package.AddFileFromBuffer("res://levels/extra.txt", "Hello".ToUtf8Buffer());
package.RemoveFile("res://levels/old.tscn");
ResourceSaver.Save(package, "user://mods/level_pack_v2.pck");

// Describe a pack as text and build it later.
var description = new PckPackage();
description.AddFile("res://textures/a.png", "res://art/a.png");
ResourceSaver.Save(description, "res://packs/textures.tres");
ResourceSaver.Save(description, "user://textures.pck");
```

## Guides

- [Guide: PCK-Packages](PCK-Packages)
