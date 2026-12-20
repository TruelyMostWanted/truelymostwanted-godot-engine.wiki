# FilesManifest

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#7](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/7)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A resource that describes a set of files to load together.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [create_missing_folders](#create_missing_folders)<br>
&emsp;4.2\. [extensions](#extensions)<br>
&emsp;4.3\. [file_paths](#file_paths)<br>
&emsp;4.4\. [folder_paths](#folder_paths)<br>
&emsp;4.5\. [recursive](#recursive)<br>
&emsp;4.6\. [type_hint](#type_hint)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [matches_extension](#matches_extension)<br>
&emsp;5.2\. [normalize_extension](#normalize_extension)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Description

A `FilesManifest` describes a set of files as data instead of code: folders (optionally with their subfolders), the extensions and the type of the files to take from them, and single files. Create it in the Inspector or in code, save it as a resource, and load everything it describes with [`ResourceLoader.load_manifest()`](Class-ResourceLoader#load_manifest) or [`ResourceLoader.load_threaded_request_manifest()`](Class-ResourceLoader#load_threaded_request_manifest). [`ResourceLoader.get_manifest_paths()`](Class-ResourceLoader#get_manifest_paths) returns the paths without loading them.

Named manifests (`filesystem/manifests/autoload`) are set up in the **Preloads** tab of the Project Settings; see [Startup Preloads](Startup-Preloads).

Paths may use any prefix of [PathPrefixServer](Class-PathPrefixServer), for example `res://`, `user://`, `exec://` or `appdata://`. Relative paths are relative to `res://`.

**Load order:** the paths are returned and loaded in a defined order, so that consumers that layer data (later files override earlier ones) can rely on it:
- First the folders, in the order of `folder_paths`. The files of one folder (with its subfolders if `recursive` is `true`) are sorted by path. A wildcard folder adds its matches in the order of their names.
- Then the single files, in the order of `file_paths`.
- A path that appears again keeps its first position.

In the Inspector, both lists can be reordered with the up and down buttons, and the "Preview" section lists the resolved files in this order.

**Note:** Folders are listed with [`ResourceLoader.list_directory()`](https://docs.godotengine.org/en/latest/classes/class_resourceloader.html#class-resourceloader-method-list-directory), so imported files are found by their original names in the editor and in exported projects (files inside the PCK).

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `bool` | [create_missing_folders](#create_missing_folders) | `false` |
| 0.1.0 | `PackedStringArray` | [extensions](#extensions) | `PackedStringArray()` |
| 0.1.0 | `PackedStringArray` | [file_paths](#file_paths) | `PackedStringArray()` |
| 0.1.0 | `PackedStringArray` | [folder_paths](#folder_paths) | `PackedStringArray()` |
| 0.1.0 | `bool` | [recursive](#recursive) | `true` |
| 0.1.0 | `StringName` | [type_hint](#type_hint) | `&""` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `bool` | [matches_extension](#matches_extension)(path: `String`) const |
| 0.1.0 | `String` | [normalize_extension](#normalize_extension)(extension: `String`) static |

## Property Descriptions

### create_missing_folders
`bool` **create_missing_folders** = `false`
- `void set_create_missing_folders(value: bool)`
- `bool is_create_missing_folders()`

If `true`, folders of `folder_paths` that do not exist are created (with their parent folders) instead of reporting an error. Folders on read-only paths, such as `res://` in an exported project, cannot be created and still report an error.

### extensions
`PackedStringArray` **extensions** = `PackedStringArray()`
- `void set_extensions(value: PackedStringArray)`
- `PackedStringArray get_extensions()`

The extensions of the files to take from `folder_paths`. They are normalized with `normalize_extension()` and duplicates are removed. Multi-part extensions such as `.tres.json` are supported. If empty, all files that a resource loader recognizes are taken.

### file_paths
`PackedStringArray` **file_paths** = `PackedStringArray()`
- `void set_file_paths(value: PackedStringArray)`
- `PackedStringArray get_file_paths()`

Single files that belong to the manifest, in load order after the files of `folder_paths`. They are always included, regardless of `extensions` and `type_hint`. Files that do not exist report an error and are skipped.

### folder_paths
`PackedStringArray` **folder_paths** = `PackedStringArray()`
- `void set_folder_paths(value: PackedStringArray)`
- `PackedStringArray get_folder_paths()`

The folders to take files from, in load order. Folders that do not exist report an error, unless `create_missing_folders` is `true`.

A path segment with `*` or `?` matches one folder level, for example `user://mods/*/translations` takes the `translations` folder of every mod, in the order of the mod folder names. Patterns inside a segment, such as `mod_*`, work too. The part before the first wildcard must exist (or is created with `create_missing_folders`); matches without the rest of the path are skipped, and no match at all is not an error. Wildcards work wherever folders can be listed: on desktop and mobile file systems, in `user://` on the Web, and in `res://` inside an exported PCK.

### recursive
`bool` **recursive** = `true`
- `void set_recursive(value: bool)`
- `bool is_recursive()`

If `true`, the subfolders of `folder_paths` are searched too. Hidden folders are skipped.

### type_hint
`StringName` **type_hint** = `&""`
- `void set_type_hint(value: StringName)`
- `StringName get_type_hint()`

The class of the resources, for example [Texture2D](https://docs.godotengine.org/en/stable/classes/class_texture2d.html). If it is a built-in class, files in `folder_paths` whose resource type is known and does not inherit from it are skipped, and the hint is passed to the loaders. Class names of scripts do not filter and are not passed to the loaders. If empty, files of all types are taken.

## Method Descriptions

### matches_extension
`bool` **matches_extension**(path: `String`) const

Returns `true` if the file name of `path` ends with one of the `extensions` (case-insensitive), or if `extensions` is empty.

### normalize_extension
`String` **normalize_extension**(extension: `String`) static

Returns `extension` in the form used by `extensions`: lowercase with a leading dot. `"png"`, `"*.PNG"` and `".png"` all become `".png"`. Returns an empty string for an empty extension.

## Example

**GDScript**
```gdscript
var manifest := FilesManifest.new()
manifest.type_hint = &"Texture2D"
manifest.extensions = PackedStringArray(["png", "webp"])
manifest.folder_paths = PackedStringArray(["res://art/icons", "res://art/portraits"])
var textures := ResourceLoader.load_manifest(manifest)
print(textures.size(), " textures loaded")
```

**C#**
```csharp
var manifest = new FilesManifest
{
    TypeHint = "Texture2D",
    Extensions = ["png", "webp"],
    FolderPaths = ["res://art/icons", "res://art/portraits"],
};
Godot.Collections.Dictionary textures = ResourceLoader.LoadManifest(manifest);
GD.Print(textures.Count, " textures loaded");
```

**C++ (GDExtension)**
```cpp
Ref<FilesManifest> manifest;
manifest.instantiate();
manifest->set_type_hint("Texture2D");
manifest->set_extensions(PackedStringArray({ "png", "webp" }));
manifest->set_folder_paths(PackedStringArray({ "res://art/icons", "res://art/portraits" }));
Dictionary textures = ResourceLoader::get_singleton()->load_manifest(manifest);
UtilityFunctions::print(textures.size(), " textures loaded");
```

## Guides

- [Guide: File-Manifests](File-Manifests)
- [Load Requests](Load-Requests)
- [Localization Catalogs](Localization-Catalogs)
- [Startup preloads](Startup-Preloads)
- [Text Localization](Text-Localization)
