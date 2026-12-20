# PCKMountResult

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#638](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/638) [!763](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/763)

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

The files a pack added, replaced or removed when it was mounted or unmounted.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Property Descriptions](#property-descriptions)<br>
&emsp;3.1\. [added_files](#added_files)<br>
&emsp;3.2\. [file_count](#file_count)<br>
&emsp;3.3\. [offset](#offset)<br>
&emsp;3.4\. [path](#path)<br>
&emsp;3.5\. [removed_files](#removed_files)<br>
&emsp;3.6\. [replace_files](#replace_files)<br>
&emsp;3.7\. [replaced_files](#replaced_files)<br>
&emsp;3.8\. [restored_files](#restored_files)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description

Sent with [`PCKPackageServer.pack_mounted`](Class-PCKPackageServer#pack_mountedpath-string-result-pckmountresult) and [`PCKPackageServer.pack_unmounted`](Class-PCKPackageServer#pack_unmountedpath-string-result-pckmountresult). All paths start with `res://`. The lists are collected while the engine reads the pack, so there is no second scan of the pack. The result is read-only.

**C++ (GDExtension)**
```cpp
void MyNode::_on_pack_mounted(const String &p_path, const Ref<PCKMountResult> &p_result) {
	UtilityFunctions::print(p_path, ": ", p_result->get_file_count(), " files");
	UtilityFunctions::print("new: ", p_result->get_added_files());
}
```

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.3.0 | `PackedStringArray` | [added_files](#added_files) | `PackedStringArray()` |
| 0.3.0 | `int` | [file_count](#file_count) | `0` |
| 0.3.0 | `int` | [offset](#offset) | `0` |
| 0.3.0 | `String` | [path](#path) | `""` |
| 0.3.0 | `PackedStringArray` | [removed_files](#removed_files) | `PackedStringArray()` |
| 0.3.0 | `bool` | [replace_files](#replace_files) | `false` |
| 0.3.0 | `PackedStringArray` | [replaced_files](#replaced_files) | `PackedStringArray()` |
| 0.3.0 | `PackedStringArray` | [restored_files](#restored_files) | `PackedStringArray()` |

## Property Descriptions

### added_files
`PackedStringArray` **added_files** = `PackedStringArray()`
- `PackedStringArray get_added_files()`

Files that did not exist before the pack was mounted.

### file_count
`int` **file_count** = `0`
- `int get_file_count()`

The number of files the pack lists (mount) or provided (unmount). Files it lists but does not replace (`replace_files` is `false`) are counted too.

### offset
`int` **offset** = `0`
- `int get_offset()`

The position of the pack inside its file. Only set when mounting.

### path
`String` **path** = `""`
- `String get_path()`

The path of the pack as given to `PCKPackageServer.mount()` or `PCKPackageServer.unmount()`.

### removed_files
`PackedStringArray` **removed_files** = `PackedStringArray()`
- `PackedStringArray get_removed_files()`

On mount: files the pack removed with removal entries. On unmount: files that disappeared from `res://`.

### replace_files
`bool` **replace_files** = `false`
- `bool get_replace_files()`

The `replace_files` value used when mounting. Only set when mounting.

### replaced_files
`PackedStringArray` **replaced_files** = `PackedStringArray()`
- `PackedStringArray get_replaced_files()`

Files that existed before and now come from this pack. Only set when mounting.

### restored_files
`PackedStringArray` **restored_files** = `PackedStringArray()`
- `PackedStringArray get_restored_files()`

Only set when unmounting: files that are served again by an earlier pack, or that the unmounted pack had removed.

## Example

**GDScript**
```gdscript
PCKPackageServer.pack_mounted.connect(func(path, result):
    print(path, ": ", result.file_count, " files")
    print("new: ", result.added_files)
    print("replaced: ", result.replaced_files)
)
```

**C#**
```csharp
PckPackageServer.Singleton.PackMounted += (path, result) =>
{
    GD.Print(path, ": ", result.FileCount, " files");
    GD.Print("new: ", result.AddedFiles);
    GD.Print("replaced: ", result.ReplacedFiles);
};
```

## Guides

- [Guide: PCK-Packages](PCK-Packages#see-what-a-pack-brought)
