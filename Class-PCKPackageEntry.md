# PCKPackageEntry

**Inherits:** `RefCounted`

One file entry of a [PCKPackage](Class-PCKPackage).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [delta](#delta)<br>
&emsp;4.2\. [encrypted](#encrypted)<br>
&emsp;4.3\. [md5](#md5)<br>
&emsp;4.4\. [offset](#offset)<br>
&emsp;4.5\. [path](#path)<br>
&emsp;4.6\. [pending](#pending)<br>
&emsp;4.7\. [removal](#removal)<br>
&emsp;4.8\. [size](#size)<br>
&emsp;4.9\. [source](#source)<br>
&emsp;4.10\. [source_type](#source_type)
<!-- /toc -->

## Description

Describes one entry of a [PCKPackage](Class-PCKPackage), as returned by `PCKPackage.get_entries()`: a file of the pack, a file that is added to it in memory or by a description, or a removal entry. All properties are read-only. An entry is a snapshot of the package at the time `get_entries()` was called.

**GDScript**
```gdscript
var package := PCKPackageServer.open("user://mods/level_pack.pck")
for entry in package.get_entries():
	if not entry.removal:
		print(entry.path, " ", entry.size, " bytes, MD5 ", entry.md5)
```

**C#**
```csharp
PCKPackage package = PCKPackageServer.Open("user://mods/level_pack.pck");
foreach (PCKPackageEntry entry in package.GetEntries())
{
    if (!entry.Removal)
    {
        GD.Print(entry.Path, " ", entry.Size, " bytes, MD5 ", entry.Md5);
    }
}
```

**C++ (GDExtension)**
```cpp
Ref<PCKPackage> package = PCKPackageServer::get_singleton()->open("user://mods/level_pack.pck");
TypedArray<PCKPackageEntry> entries = package->get_entries();
for (int i = 0; i < entries.size(); i++) {
	Ref<PCKPackageEntry> entry = entries[i];
	if (!entry->is_removal()) {
		UtilityFunctions::print(entry->get_path(), " ", entry->get_size(), " bytes, MD5 ", entry->get_md5());
	}
}
```

## Tutorials

- [Guide: PCK-Packages](PCK-Packages)

## Properties

| Type | Name | Default |
|---|---|---|
| `bool` | [delta](#delta) | `false` |
| `bool` | [encrypted](#encrypted) | `false` |
| `String` | [md5](#md5) | `""` |
| `int` | [offset](#offset) | `0` |
| `String` | [path](#path) | `""` |
| `bool` | [pending](#pending) | `false` |
| `bool` | [removal](#removal) | `false` |
| `int` | [size](#size) | `0` |
| `String` | [source](#source) | `""` |
| `PCKPackage.SourceType` | [source_type](#source_type) | `0` |

All properties are read-only.

## Property Descriptions

### delta

`bool` **delta** = `false` — getter: `is_delta()`

If `true`, the entry is a delta patch of a file in an earlier pack.

### encrypted

`bool` **encrypted** = `false` — getter: `is_encrypted()`

If `true`, the file data is encrypted.

### md5

`String` **md5** = `""` — getter: `get_md5()`

The MD5 sum of the file data as a hexadecimal `String`.

### offset

`int` **offset** = `0` — getter: `get_offset()`

The position of the data in the pack file at `PCKPackage.pack_path`, or `0` for pending entries.

### path

`String` **path** = `""` — getter: `get_path()`

The path of the file, with `res://`.

### pending

`bool` **pending** = `false` — getter: `is_pending()`

If `true`, the entry is not in the pack file at `PCKPackage.pack_path`: it was added in memory, or it is part of a pack description.

### removal

`bool` **removal** = `false` — getter: `is_removal()`

If `true`, the entry is a removal entry (see `PCKPackage.add_removal`): when the pack is mounted, `path` disappears from `res://`.

### size

`int` **size** = `0` — getter: `get_size()`

The size of the file data in bytes (before encryption), or `0` while it is not known.

### source

`String` **source** = `""` — getter: `get_source()`

Where the data comes from: the source file for `PCKPackage.SOURCE_FILE`, the path in the pack with `res://` for `PCKPackage.SOURCE_PACK`, or an empty `String` for data in memory and removal entries.

### source_type

`PCKPackage.SourceType` **source_type** = `0` — getter: `get_source_type()`

Where the data comes from, one of the `PCKPackage.SourceType` constants.
