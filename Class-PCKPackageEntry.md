# PCKPackageEntry

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#99](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/99)

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

One file entry of a [PCKPackage](Class-PCKPackage).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Property Descriptions](#property-descriptions)<br>
&emsp;3.1\. [delta](#delta)<br>
&emsp;3.2\. [destination_path](#destination_path)<br>
&emsp;3.3\. [encrypted](#encrypted)<br>
&emsp;3.4\. [md5](#md5)<br>
&emsp;3.5\. [offset](#offset)<br>
&emsp;3.6\. [pending](#pending)<br>
&emsp;3.7\. [removal](#removal)<br>
&emsp;3.8\. [size](#size)<br>
&emsp;3.9\. [source](#source)<br>
&emsp;3.10\. [source_type](#source_type)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description

Describes one entry of a [PCKPackage](Class-PCKPackage), as returned by [`PCKPackage.get_entries()`](Class-PCKPackage#get_entries): a file of the pack, a file that is added to it in memory or by a description, or a removal entry. All properties are read-only. An entry is a snapshot of the package at the time [`PCKPackage.get_entries()`](Class-PCKPackage#get_entries) was called.

**C++ (GDExtension)**
```cpp
Ref<PCKPackage> package = PCKPackageServer::get_singleton()->open("user://mods/level_pack.pck");
TypedArray<PCKPackageEntry> entries = package->get_entries();
for (int i = 0; i < entries.size(); i++) {
	Ref<PCKPackageEntry> entry = entries[i];
	if (!entry->is_removal()) {
		UtilityFunctions::print(entry->get_destination_path(), " ", entry->get_size(), " bytes, MD5 ", entry->get_md5());
	}
}
```

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `bool` | [delta](#delta) | `false` |
| 0.1.0 | `String` | [destination_path](#destination_path) | `""` |
| 0.1.0 | `bool` | [encrypted](#encrypted) | `false` |
| 0.1.0 | `String` | [md5](#md5) | `""` |
| 0.1.0 | `int` | [offset](#offset) | `0` |
| 0.1.0 | `bool` | [pending](#pending) | `false` |
| 0.1.0 | `bool` | [removal](#removal) | `false` |
| 0.1.0 | `int` | [size](#size) | `0` |
| 0.1.0 | `String` | [source](#source) | `""` |
| 0.1.0 | `PCKPackage.SourceType` | [source_type](#source_type) | `0` |

## Property Descriptions

### delta
`bool` **delta** = `false`
- `bool is_delta()`

If `true`, the entry is a delta patch of a file in an earlier pack.

### destination_path
`String` **destination_path** = `""`
- `String get_destination_path()`

The path of the file in the pack, with `res://`.

### encrypted
`bool` **encrypted** = `false`
- `bool is_encrypted()`

If `true`, the file data is encrypted.

### md5
`String` **md5** = `""`
- `String get_md5()`

The MD5 sum of the file data as a hexadecimal [String](https://docs.godotengine.org/en/stable/classes/class_string.html).

### offset
`int` **offset** = `0`
- `int get_offset()`

The position of the data in the pack file at [`PCKPackage.pack_path`](Class-PCKPackage#pack_path), or `0` for pending entries.

### pending
`bool` **pending** = `false`
- `bool is_pending()`

If `true`, the entry is not in the pack file at [`PCKPackage.pack_path`](Class-PCKPackage#pack_path): it was added in memory, or it is part of a pack description.

### removal
`bool` **removal** = `false`
- `bool is_removal()`

If `true`, the entry is a removal entry (see [`PCKPackage.add_removal()`](Class-PCKPackage#add_removal)): when the pack is mounted, `destination_path` disappears from `res://`.

### size
`int` **size** = `0`
- `int get_size()`

The size of the file data in bytes (before encryption), or `0` while it is not known.

### source
`String` **source** = `""`
- `String get_source()`

Where the data comes from: the source file for `PCKPackage.SOURCE_FILE`, the path in the pack with `res://` for `PCKPackage.SOURCE_PACK`, or an empty [String](https://docs.godotengine.org/en/stable/classes/class_string.html) for data in memory and removal entries.

### source_type
`PCKPackage.SourceType` **source_type** = `0`
- `PCKPackage.SourceType get_source_type()`

Where the data comes from, one of the `PCKPackage.SourceType` constants.

## Example

**GDScript**
```gdscript
var package := PCKPackageServer.open("user://mods/level_pack.pck")
for entry in package.get_entries():
	if not entry.removal:
		print(entry.destination_path, " ", entry.size, " bytes, MD5 ", entry.md5)
```

**C#**
```csharp
PckPackage package = PckPackageServer.Open("user://mods/level_pack.pck");
foreach (PckPackageEntry entry in package.GetEntries())
{
    if (!entry.Removal)
    {
        GD.Print(entry.DestinationPath, " ", entry.Size, " bytes, MD5 ", entry.Md5);
    }
}
```

## Guides

- [Guide: PCK-Packages](PCK-Packages)
