# PathInfo

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#3](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3)

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

All forms and facts of one path, as resolved by [PathPrefixServer](Class-PathPrefixServer).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [available](#available)<br>
&emsp;4.2\. [base_dir](#base_dir)<br>
&emsp;4.3\. [error](#error)<br>
&emsp;4.4\. [error_message](#error_message)<br>
&emsp;4.5\. [extension](#extension)<br>
&emsp;4.6\. [file_name](#file_name)<br>
&emsp;4.7\. [global_path](#global_path)<br>
&emsp;4.8\. [local_path](#local_path)<br>
&emsp;4.9\. [locked](#locked)<br>
&emsp;4.10\. [prefix](#prefix)<br>
&emsp;4.11\. [read_only](#read_only)<br>
&emsp;4.12\. [relative_path](#relative_path)<br>
&emsp;4.13\. [source_path](#source_path)<br>
&emsp;4.14\. [valid](#valid)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [exists](#exists)<br>
&emsp;5.2\. [is_dir](#is_dir)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Description

A `PathInfo` is returned by [`PathPrefixServer.resolve()`](Class-PathPrefixServer#resolve) and [`PathPrefixServer.resolve_safe()`](Class-PathPrefixServer#resolve_safe). It holds the path as given, its canonical prefixed form, its OS path and the facts of its prefix, so that callers do not have to compute them one by one. It is read-only after creation.


**C++ (GDExtension)**
```cpp
Ref<PathInfo> info = PathPrefixServer::get_singleton()->resolve("USER://saves\\a.json");
if (info->is_valid()) {
	UtilityFunctions::print(info->get_local_path());
} else {
	UtilityFunctions::push_error(info->get_error_message());
}
```

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `bool` | [available](#available) | `false` |
| 0.1.0 | `String` | [base_dir](#base_dir) | `""` |
| 0.1.0 | `Error` | [error](#error) | `3` |
| 0.1.0 | `String` | [error_message](#error_message) | `""` |
| 0.1.0 | `String` | [extension](#extension) | `""` |
| 0.1.0 | `String` | [file_name](#file_name) | `""` |
| 0.1.0 | `String` | [global_path](#global_path) | `""` |
| 0.1.0 | `String` | [local_path](#local_path) | `""` |
| 0.1.0 | `bool` | [locked](#locked) | `false` |
| 0.1.0 | `String` | [prefix](#prefix) | `""` |
| 0.1.0 | `bool` | [read_only](#read_only) | `false` |
| 0.1.0 | `String` | [relative_path](#relative_path) | `""` |
| 0.1.0 | `String` | [source_path](#source_path) | `""` |
| 0.1.0 | `bool` | [valid](#valid) | `false` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `bool` | [exists](#exists)() const |
| 0.1.0 | `bool` | [is_dir](#is_dir)() const |

## Property Descriptions

### available
`bool` **available** = `false`
- `bool is_available()`

`true` if the prefix of the path works on this platform and in this build.

### base_dir
`String` **base_dir** = `""`
- `String get_base_dir()`

The folder of the path in its local form, for example `user://saves` for `user://saves/a.json`. Directly below a prefix this is the prefix itself.

### error
`Error` **error** = `3`
- `Error get_error()`

`OK` if the path is `valid`, otherwise the reason: `ERR_FILE_BAD_PATH` for unknown prefixes, `..` segments that leave the root, absolute paths in [`PathPrefixServer.resolve_safe()`](Class-PathPrefixServer#resolve_safe) and paths outside the allowed roots; `ERR_UNAVAILABLE` for prefixes that do not work on this platform; `ERR_FILE_NO_PERMISSION` for read-only paths that were requested for writing; `ERR_INVALID_PARAMETER` for an empty path.

### error_message
`String` **error_message** = `""`
- `String get_error_message()`

A readable description of `error`. Empty if the path is `valid`.

### extension
`String` **extension** = `""`
- `String get_extension()`

The extension of `file_name` without the dot, for example `json`.

### file_name
`String` **file_name** = `""`
- `String get_file_name()`

The last segment of the path, for example `a.json`.

### global_path
`String` **global_path** = `""`
- `String get_global_path()`

The path in the file system of the OS, with `/` as separator. Empty where there is no such path, for example for `res://` files inside a PCK.

**Note:** On the Web, `user://` maps to the in-browser file system (`/userfs/...`), which is not a path on the user's disk.

### local_path
`String` **local_path** = `""`
- `String get_local_path()`

The canonical prefixed form: the prefix in lowercase, `/` as separator, `.` and `..` resolved. Use it to compare paths and as a cache key. Empty for a global path that is not below any prefix.

### locked
`bool` **locked** = `false`
- `bool is_locked()`

`true` if the prefix is one of the engine prefixes (`res://`, `user://`, `uid://`, `pipe://`, `exec://`), which cannot be changed.

### prefix
`String` **prefix** = `""`
- `String get_prefix()`

The canonical prefix, for example `user://`. Empty for a global path that is not below any prefix.

### read_only
`bool` **read_only** = `false`
- `bool is_read_only()`

`true` if the prefix cannot be written to, for example `res://` in an exported project.

### relative_path
`String` **relative_path** = `""`
- `String get_relative_path()`

The part after the prefix, for example `saves/a.json`.

### source_path
`String` **source_path** = `""`
- `String get_source_path()`

The path exactly as it was given.

### valid
`bool` **valid** = `false`
- `bool is_valid()`

`true` if the path was resolved. If `false`, see `error` and `error_message`.

## Method Descriptions

### exists
`bool` **exists**() const

Returns `true` if a file or a folder exists at this path. This touches the file system. Returns `false` if the path is not `valid`.

### is_dir
`bool` **is_dir**() const

Returns `true` if a folder exists at this path. This touches the file system. Returns `false` if the path is not `valid`.

## Example

**GDScript**
```gdscript
var info := PathPrefixServer.resolve("USER://saves\\a.json")
if info.valid:
	print(info.local_path)  # user://saves/a.json
	print(info.global_path) # The OS path inside the user data folder.
else:
	push_error(info.error_message)
```

**C#**
```csharp
PathInfo info = PathPrefixServer.Resolve("USER://saves\\a.json");
if (info.Valid)
{
    GD.Print(info.LocalPath); // user://saves/a.json
    GD.Print(info.GlobalPath); // The OS path inside the user data folder.
}
else
{
    GD.PushError(info.ErrorMessage);
}
```

## Guides

- [Guide: Path-Prefixes](Path-Prefixes)
