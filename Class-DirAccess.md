# DirAccess

> [!IMPORTANT]
> **CREATED IN:** Godot<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#39](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/39)

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) **<** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Provides methods for managing directories and their content.

> This page lists only what this engine adds to `DirAccess`. Everything else is described in the official [DirAccess](https://docs.godotengine.org/en/stable/classes/class_diraccess.html) class reference.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Method Descriptions](#method-descriptions)<br>
&emsp;3.1\. [get_directory_paths](#get_directory_paths)<br>
&emsp;3.2\. [get_directory_paths_at](#get_directory_paths_at)<br>
&emsp;3.3\. [get_file_extensions](#get_file_extensions)<br>
&emsp;3.4\. [get_file_extensions_at](#get_file_extensions_at)<br>
&emsp;3.5\. [get_file_paths](#get_file_paths)<br>
&emsp;3.6\. [get_file_paths_at](#get_file_paths_at)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description

The existing `get_files()`, `get_files_at()`, `get_directories()` and `get_directories_at()` return only the **names** in **one** folder. This engine adds methods that return **full paths**, optionally **recursively** through all subfolders, can **filter files by extension**, and can list **which file extensions** exist below a folder. The whole walk runs in C++, so a script makes one call instead of one call per folder.

Every method exists twice: as an instance method that lists the folder the `DirAccess` is currently in (and respects `include_hidden`), and as a static `*_at()` method that takes a path (and skips hidden entries, like `get_files_at()`).

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `PackedStringArray` | [get_directory_paths](#get_directory_paths)(recursive: `bool` = false) |
| 0.1.0 | `PackedStringArray` | [get_directory_paths_at](#get_directory_paths_at)(path: `String`, recursive: `bool` = false) *static* |
| 0.1.0 | `PackedStringArray` | [get_file_extensions](#get_file_extensions)(recursive: `bool` = false) |
| 0.1.0 | `PackedStringArray` | [get_file_extensions_at](#get_file_extensions_at)(path: `String`, recursive: `bool` = false) *static* |
| 0.1.0 | `PackedStringArray` | [get_file_paths](#get_file_paths)(recursive: `bool` = false, extensions: `PackedStringArray` = []) |
| 0.1.0 | `PackedStringArray` | [get_file_paths_at](#get_file_paths_at)(path: `String`, recursive: `bool` = false, extensions: `PackedStringArray` = []) *static* |

## Method Descriptions

### get_directory_paths

`PackedStringArray` **get_directory_paths**(recursive: `bool` = false)

Returns the full paths of the folders in the current folder, built from `get_current_dir()`. If `recursive` is `true`, the folders of all subfolders are included. The result is sorted by path. `.` and `..` are never returned, even with `include_navigational`. Hidden folders are returned and entered only if `include_hidden` is `true`. A symbolic link to a folder is returned, but not entered. A subfolder that can't be read is skipped with a warning.

### get_directory_paths_at

`PackedStringArray` **get_directory_paths_at**(path: `String`, recursive: `bool` = false) *static*

Like [get_directory_paths](#get_directory_paths), for the folder at `path`. The returned paths start with `path` as given, so they keep its prefix (`res://`, `user://` or an absolute path). Hidden folders are skipped. Returns an empty array and prints an error if `path` can't be opened.

### get_file_extensions

`PackedStringArray` **get_file_extensions**(recursive: `bool` = false)

Returns the distinct extensions of the files in the current folder (and all subfolders, if `recursive` is `true`), without the dot, in lower case and sorted. Files without an extension are ignored. Hidden files count only if `include_hidden` is `true`.

### get_file_extensions_at

`PackedStringArray` **get_file_extensions_at**(path: `String`, recursive: `bool` = false) *static*

Like [get_file_extensions](#get_file_extensions), for the folder at `path`. Hidden entries are skipped.

### get_file_paths

`PackedStringArray` **get_file_paths**(recursive: `bool` = false, extensions: `PackedStringArray` = [])

Returns the full paths of the files in the current folder, built from `get_current_dir()`. If `recursive` is `true`, the files of all subfolders are included. The result is sorted by path.

If `extensions` is not empty, only files with one of these extensions are returned. The comparison ignores case, and a leading dot is allowed (`"png"`, `"PNG"` and `".png"` are the same). Files without an extension never match a filter.

Hidden files and folders are included only if `include_hidden` is `true`. Symbolic links to folders are not followed, so a link can't cause an endless loop. A subfolder that can't be read is skipped with a warning; the rest is still returned.

**Note:** For `res://` in an exported project, this returns the raw entries of the PCK, like `get_files()`: imported resources appear as `*.import` and converted resources as `*.remap` files, not under their original names. Use `ResourceLoader.list_directory()` to get loadable resource paths of one folder.

### get_file_paths_at

`PackedStringArray` **get_file_paths_at**(path: `String`, recursive: `bool` = false, extensions: `PackedStringArray` = []) *static*

Like [get_file_paths](#get_file_paths), for the folder at `path`. The returned paths start with `path` as given, so they keep its prefix. Hidden entries are skipped. Returns an empty array and prints an error if `path` can't be opened.

## Example

**GDScript**
```gdscript
var images := DirAccess.get_file_paths_at("res://textures", true, ["png", "webp"])
var folders := DirAccess.get_directory_paths_at("user://saves", true)
var kinds := DirAccess.get_file_extensions_at("user://mods/my_mod", true)  # ["json", "png", "tres"]
```

**C#**
```csharp
string[] images = DirAccess.GetFilePathsAt("res://textures", true, ["png", "webp"]);
string[] folders = DirAccess.GetDirectoryPathsAt("user://saves", true);
string[] kinds = DirAccess.GetFileExtensionsAt("user://mods/my_mod", true);
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/dir_access.hpp>

using namespace godot;

PackedStringArray images = DirAccess::get_file_paths_at("res://textures", true, PackedStringArray({ "png", "webp" }));
PackedStringArray folders = DirAccess::get_directory_paths_at("user://saves", true);
PackedStringArray kinds = DirAccess::get_file_extensions_at("user://mods/my_mod", true);
```

## Guides

- [Guide: Recursive-Directory-Listing](Recursive-Directory-Listing)
