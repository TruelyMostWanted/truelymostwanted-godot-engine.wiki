# PckPackage

**Inherits:** `RefCounted`

The directory of one `.pck` file, with edits in memory.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [alignment](#alignment)<br>
&emsp;5.2\. [encrypted_directory](#encrypted_directory)<br>
&emsp;5.3\. [engine_version](#engine_version)<br>
&emsp;5.4\. [format_version](#format_version)<br>
&emsp;5.5\. [path](#path)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [add_file](#add_file)<br>
&emsp;6.2\. [add_file_from_buffer](#add_file_from_buffer)<br>
&emsp;6.3\. [get_entries](#get_entries)<br>
&emsp;6.4\. [get_file_count](#get_file_count)<br>
&emsp;6.5\. [get_paths](#get_paths)<br>
&emsp;6.6\. [has_file](#has_file)<br>
&emsp;6.7\. [mark_removal](#mark_removal)<br>
&emsp;6.8\. [remove_file](#remove_file)<br>
&emsp;6.9\. [rename_file](#rename_file)
<!-- /toc -->

## Description

A `PckPackage` holds the file list of a pack. `PckPackageServer.open` reads it from a `.pck` file without mounting the pack; `PckPackage.new()` creates an empty pack. Files can be added, removed and renamed in memory, and `PckPackageServer.build` writes the result as a new pack. Reading file data, verifying and building go through `PckPackageServer`.

Paths inside a package can be given with or without `res://`; they are always listed with `res://`.

**Note:** A `PckPackage` is not thread-safe. Use one package from one thread at a time.

**GDScript**
```gdscript
var package := PckPackageServer.open("user://mods/level_pack.pck")
if package:
	package.add_file_from_buffer("res://levels/extra.txt", "Hello".to_utf8_buffer())
	package.remove_file("res://levels/old.tscn")
	PckPackageServer.build(package, "user://mods/level_pack_v2.pck")
```

**C#**
```csharp
PckPackage package = PckPackageServer.Open("user://mods/level_pack.pck");
if (package != null)
{
    package.AddFileFromBuffer("res://levels/extra.txt", "Hello".ToUtf8Buffer());
    package.RemoveFile("res://levels/old.tscn");
    PckPackageServer.Build(package, "user://mods/level_pack_v2.pck");
}
```

**C++ (GDExtension)**
```cpp
Ref<PckPackage> package = PckPackageServer::get_singleton()->open("user://mods/level_pack.pck");
if (package.is_valid()) {
	package->add_file_from_buffer("res://levels/extra.txt", String("Hello").to_utf8_buffer());
	package->remove_file("res://levels/old.tscn");
	PckPackageServer::get_singleton()->build(package, "user://mods/level_pack_v2.pck");
}
```

## Tutorials

- [Guide: 10-feature-pck-package-server](10-feature-pck-package-server)

## Properties

| Type | Name | Default |
|---|---|---|
| `int` | [alignment](#alignment) | `32` |
| `bool` | [encrypted_directory](#encrypted_directory) | `false` |
| `String` | [engine_version](#engine_version) | `""` |
| `int` | [format_version](#format_version) | `0` |
| `String` | [path](#path) | `""` |

## Methods

| Return | Signature |
|---|---|
| `int` | [add_file](#add_file)(target_path: `String`, source_path: `String`, encrypt: `bool` = false) |
| `int` | [add_file_from_buffer](#add_file_from_buffer)(target_path: `String`, data: `PackedByteArray`, encrypt: `bool` = false) |
| `Array[Dictionary]` | [get_entries](#get_entries)() const |
| `int` | [get_file_count](#get_file_count)() const |
| `PackedStringArray` | [get_paths](#get_paths)() const |
| `bool` | [has_file](#has_file)(path: `String`) const |
| `int` | [mark_removal](#mark_removal)(path: `String`) |
| `int` | [remove_file](#remove_file)(path: `String`) |
| `int` | [rename_file](#rename_file)(from: `String`, to: `String`) |

## Property Descriptions

### alignment

`int` **alignment** = `32`

The alignment of file data in bytes, used by `PckPackageServer.build`. The pack format does not store it: `PckPackageServer.open` detects it from the file offsets (the largest power of two up to 4096 that divides all of them).

### encrypted_directory

`bool` **encrypted_directory** = `false`

If `true`, the file list of the pack is encrypted. Read from the pack by `PckPackageServer.open`, and used by `PckPackageServer.build`.

### engine_version

`String` **engine_version** = `""` (read-only)

The engine version that wrote the pack, for example `"4.8.0"`. Empty for a package that was not read from a pack.

### format_version

`int` **format_version** = `0` (read-only)

The version of the pack format: `2`, `3` or `4`. `0` for a package that was not read from a pack. `PckPackageServer.build` always writes the current format.

### path

`String` **path** = `""` (read-only)

The path of the pack file the package was read from. Empty for a new package.

## Method Descriptions

### add_file

`int` **add_file**(target_path: `String`, source_path: `String`, encrypt: `bool` = false)

Adds the file `source_path` to the package as `target_path`, or replaces the entry with that path. The data is read from `source_path` when the pack is built, so the file must still exist then. If `encrypt` is `true`, the file is encrypted with the key given to `PckPackageServer.build`.

Returns `ERR_FILE_NOT_FOUND` if `source_path` can't be opened, and `ERR_INVALID_PARAMETER` if `target_path` is empty or a folder.

### add_file_from_buffer

`int` **add_file_from_buffer**(target_path: `String`, data: `PackedByteArray`, encrypt: `bool` = false)

Adds `data` to the package as the file `target_path`, or replaces the entry with that path. If `encrypt` is `true`, the file is encrypted with the key given to `PckPackageServer.build`.

### get_entries

`Array[Dictionary]` **get_entries**() const

Returns one `Dictionary` per entry, in pack order, with these keys:

- `path`: the path of the file, with `res://`.
- `size`: the size of the file data in bytes (before encryption).
- `offset`: the position of the data in the pack file, or `0` for pending entries.
- `md5`: the MD5 sum of the file data as a hexadecimal `String`.
- `encrypted`: `true` if the file data is encrypted.
- `removal`: `true` for a removal entry (see `mark_removal`).
- `delta`: `true` if the entry is a delta patch of a file in an earlier pack.
- `pending`: `true` if the entry was added in memory and is not in a pack file yet.

### get_file_count

`int` **get_file_count**() const

Returns the number of entries, including removal entries.

### get_paths

`PackedStringArray` **get_paths**() const

Returns the paths of all files in pack order, with `res://`. Removal entries are not included.

### has_file

`bool` **has_file**(path: `String`) const

Returns `true` if the package has an entry for `path`, including a removal entry.

### mark_removal

`int` **mark_removal**(path: `String`)

Adds a removal entry for `path`, or replaces the entry with that path. When the built pack is mounted, `path` disappears from `res://`, even if an earlier pack provides it. Use it for patch packs that delete files.

### remove_file

`int` **remove_file**(path: `String`)

Removes the entry for `path` from the package. The built pack will not contain the file. Returns `ERR_DOES_NOT_EXIST` if there is no such entry.

### rename_file

`int` **rename_file**(from: `String`, to: `String`)

Moves the entry `from` to the path `to`. The renamed entry moves to the end of the pack order. Returns `ERR_DOES_NOT_EXIST` if `from` is not in the package, and `ERR_ALREADY_EXISTS` if `to` is.
