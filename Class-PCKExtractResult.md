# PCKExtractResult

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#99](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/99)

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

The result of [`PCKPackageServer.extract()`](Class-PCKPackageServer#extract).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [dropped_uids](#dropped_uids)<br>
&emsp;4.2\. [error](#error)<br>
&emsp;4.3\. [errors](#errors)<br>
&emsp;4.4\. [not_editable](#not_editable)<br>
&emsp;4.5\. [renamed](#renamed)<br>
&emsp;4.6\. [skipped](#skipped)<br>
&emsp;4.7\. [written](#written)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [is_ok](#is_ok)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Description

Lists what [`PCKPackageServer.extract()`](Class-PCKPackageServer#extract) did with each selected file of a pack: written (in `written`, under a new name also in `renamed`), skipped (`skipped`) or left out because it can't be edited as a source (`not_editable`). `dropped_uids` lists UIDs that were already used by other files, and `errors` the files that could not be read or written. The result is read-only.

**C++ (GDExtension)**
```cpp
Ref<PCKExtractResult> result = PCKPackageServer::get_singleton()->extract(PCKPackageServer::get_singleton()->open("user://mod.pck"), "user://mods/mod");
for (const String &path : result->get_written()) {
	UtilityFunctions::print("written: ", path);
}
Dictionary renamed = result->get_renamed();
if (!result->is_ok()) {
	UtilityFunctions::push_error(UtilityFunctions::error_string(result->get_error()));
}
```

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `PackedStringArray` | [dropped_uids](#dropped_uids) | `PackedStringArray()` |
| 0.1.0 | `Error` | [error](#error) | `0` |
| 0.1.0 | `PackedStringArray` | [errors](#errors) | `PackedStringArray()` |
| 0.1.0 | `PackedStringArray` | [not_editable](#not_editable) | `PackedStringArray()` |
| 0.1.0 | `Dictionary` | [renamed](#renamed) | `{}` |
| 0.1.0 | `PackedStringArray` | [skipped](#skipped) | `PackedStringArray()` |
| 0.1.0 | `PackedStringArray` | [written](#written) | `PackedStringArray()` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `bool` | [is_ok](#is_ok)() const |

## Property Descriptions

### dropped_uids
`PackedStringArray` **dropped_uids** = `PackedStringArray()`
- `PackedStringArray get_dropped_uids()`

The UIDs (`uid://…`) of extracted files that already belonged to other files. They were dropped: the `.uid` file was not written, or the UID was removed from the file. The editor assigns new UIDs on the next scan.

### error
`Error` **error** = `0`
- `Error get_error()`

The first error that occurred, or `OK`. All errors are listed in `errors`.

### errors
`PackedStringArray` **errors** = `PackedStringArray()`
- `PackedStringArray get_errors()`

One message per file that could not be read from the pack or written to the target folder.

### not_editable
`PackedStringArray` **not_editable** = `PackedStringArray()`
- `PackedStringArray get_not_editable()`

Paths (`res://…`) of files that were left out because they can't be edited as sources: resources converted on export (listed by their original path, for example `res://level.tscn` for `res://level.tscn.remap`), `res://project.binary` and delta patches.

### renamed
`Dictionary` **renamed** = `{}`
- `Dictionary get_renamed()`

For each file that was written under a new name: its path in the pack (`res://…`) as key, the written path as value. These files are also listed in `written`.

### skipped
`PackedStringArray` **skipped** = `PackedStringArray()`
- `PackedStringArray get_skipped()`

Paths (`res://…`) of selected files that were not written: files that already exist (with `PCKPackageServer.EXTRACT_SKIP`), engine files below `.godot/`, `.import` and `.uid` files without their source, removal entries, and `.uid` files whose UID was dropped.

### written
`PackedStringArray` **written** = `PackedStringArray()`
- `PackedStringArray get_written()`

The paths of the written files in the target folder, in pack order. Its size is the number of extracted files.

## Method Descriptions

### is_ok
`bool` **is_ok**() const

Returns `true` if no error occurred, the same as `error == OK`. Skipped, not editable files and dropped UIDs are not errors.

## Example

**GDScript**
```gdscript
var result := PCKPackageServer.extract(PCKPackageServer.open("user://mod.pck"), "user://mods/mod")
for path in result.written:
    print("written: ", path)
for path in result.renamed:
    print(path, " was written as ", result.renamed[path])
if not result.is_ok():
    push_error(error_string(result.error))
```

**C#**
```csharp
PckExtractResult result = PckPackageServer.Extract(PckPackageServer.Open("user://mod.pck"), "user://mods/mod");
foreach (string path in result.Written)
{
    GD.Print("written: ", path);
}
foreach (var (path, target) in result.Renamed)
{
    GD.Print(path, " was written as ", target);
}
if (!result.IsOk())
{
    GD.PushError(OS.GetErrorString(result.Error));
}
```

## Guides

- [Guide: PCK-Packages](PCK-Packages#unpack-a-mod-into-user)
