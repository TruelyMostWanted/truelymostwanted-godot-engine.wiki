# FilesManifest

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) **<** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) **<** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A resource that describes a set of files to load together.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [create_non_existing_folders](#create_non_existing_folders)<br>
&emsp;5.2\. [extensions](#extensions)<br>
&emsp;5.3\. [file_paths](#file_paths)<br>
&emsp;5.4\. [folder_paths](#folder_paths)<br>
&emsp;5.5\. [recursive](#recursive)<br>
&emsp;5.6\. [type_hint](#type_hint)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [matches_extension](#matches_extension)<br>
&emsp;6.2\. [normalize_extension](#normalize_extension)
<!-- /toc -->

## Description

A `FilesManifest` describes a set of files as data instead of code: folders (optionally with their subfolders), the extensions and the type of the files to take from them, and single files. Create it in the Inspector or in code, save it as a resource, and load everything it describes with [`ResourceLoader.load_manifest()`](Class-ResourceLoader#load_manifest) or [`ResourceLoader.load_threaded_request_manifest()`](Class-ResourceLoader#load_threaded_request_manifest). [`ResourceLoader.get_manifest_paths()`](Class-ResourceLoader#get_manifest_paths) returns the paths without loading them.

Paths may use any prefix of the [PathPrefixServer](Class-PathPrefixServer), for example `res://`, `user://`, `exec://` or `appdata://`. Relative paths are relative to `res://`. Folders are listed with `ResourceLoader.list_directory()`, so imported files are found by their original names in the editor and in exported projects (files inside the PCK).

All properties are stored (`PROPERTY_USAGE_STORAGE`); their names are the keys in every resource format.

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

## Tutorials

- [Guide: 07-feature-files-manifest](07-feature-files-manifest)

## Properties

| Type | Name | Default |
|---|---|---|
| `bool` | [create_non_existing_folders](#create_non_existing_folders) | `false` |
| `PackedStringArray` | [extensions](#extensions) | `PackedStringArray()` |
| `PackedStringArray` | [file_paths](#file_paths) | `PackedStringArray()` |
| `PackedStringArray` | [folder_paths](#folder_paths) | `PackedStringArray()` |
| `bool` | [recursive](#recursive) | `true` |
| `StringName` | [type_hint](#type_hint) | `&""` |

## Methods

| Return | Signature |
|---|---|
| `bool` | [matches_extension](#matches_extension)(path: `String`) const |
| `String` | [normalize_extension](#normalize_extension)(extension: `String`) static |

## Property Descriptions

### create_non_existing_folders

`bool` **create_non_existing_folders** = `false`
- `void set_create_non_existing_folders(value: bool)`
- `bool is_create_non_existing_folders()`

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

Single files that belong to the manifest. They are always included, regardless of `extensions` and `type_hint`. Files that do not exist report an error and are skipped.

### folder_paths

`PackedStringArray` **folder_paths** = `PackedStringArray()`
- `void set_folder_paths(value: PackedStringArray)`
- `PackedStringArray get_folder_paths()`

The folders to take files from. Folders that do not exist report an error, unless `create_non_existing_folders` is `true`.

### recursive

`bool` **recursive** = `true`
- `void set_recursive(value: bool)`
- `bool is_recursive()`

If `true`, the subfolders of `folder_paths` are searched too (up to 64 levels). Hidden folders are skipped.

### type_hint

`StringName` **type_hint** = `&""`
- `void set_type_hint(value: StringName)`
- `StringName get_type_hint()`

The class of the resources, for example `Texture2D`. If it is a built-in or GDExtension class, files in `folder_paths` whose resource type is known and does not inherit from it are skipped, and the hint is passed to the loaders. Class names of scripts do not filter and are not passed to the loaders. If empty, files of all types are taken.

## Method Descriptions

### matches_extension

`bool` **matches_extension**(path: `String`) const

Returns `true` if the file name of `path` ends with one of the `extensions` (case-insensitive), or if `extensions` is empty.

**GDScript**
```gdscript
manifest.extensions = PackedStringArray(["png"])
print(manifest.matches_extension("res://a/B.PNG")) # true
```

**C#**
```csharp
manifest.Extensions = ["png"];
GD.Print(manifest.MatchesExtension("res://a/B.PNG")); // True
```

**C++ (GDExtension)**
```cpp
manifest->set_extensions(PackedStringArray({ "png" }));
bool matches = manifest->matches_extension("res://a/B.PNG"); // true
```

### normalize_extension

`String` **normalize_extension**(extension: `String`) static

Returns `extension` in the form used by `extensions`: lowercase with a leading dot. `"png"`, `"*.PNG"` and `".png"` all become `".png"`. Returns an empty string for an empty extension.

**GDScript**
```gdscript
print(FilesManifest.normalize_extension("*.PNG")) # .png
```

**C#**
```csharp
GD.Print(FilesManifest.NormalizeExtension("*.PNG")); // .png
```

**C++ (GDExtension)**
```cpp
String ext = FilesManifest::normalize_extension("*.PNG"); // ".png"
```
