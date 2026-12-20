# ResourceLoader

> [!IMPORTANT]
> **CREATED IN:** Godot<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#1](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1) [#37](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/37) [#7](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/7)

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A singleton for loading resource files.

> This page lists only what this engine adds to `ResourceLoader`. Everything else is described in the official [ResourceLoader](https://docs.godotengine.org/en/stable/classes/class_resourceloader.html) class reference.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Enumerations](#enumerations)<br>
&emsp;3.1\. [enum CachedResourceKind (bitfield)](#enum-cachedresourcekind-bitfield)<br>
4\. [Method Descriptions](#method-descriptions)<br>
&emsp;4.1\. [add_resource_format_loader](#add_resource_format_loader)<br>
&emsp;4.2\. [get_cached_count](#get_cached_count)<br>
&emsp;4.3\. [get_cached_count_for_type](#get_cached_count_for_type)<br>
&emsp;4.4\. [get_cached_count_in_directory](#get_cached_count_in_directory)<br>
&emsp;4.5\. [get_cached_count_with_extension](#get_cached_count_with_extension)<br>
&emsp;4.6\. [get_cached_paths](#get_cached_paths)<br>
&emsp;4.7\. [get_cached_paths_for_type](#get_cached_paths_for_type)<br>
&emsp;4.8\. [get_cached_paths_in_directory](#get_cached_paths_in_directory)<br>
&emsp;4.9\. [get_cached_paths_with_extension](#get_cached_paths_with_extension)<br>
&emsp;4.10\. [get_cached_resources_for_type](#get_cached_resources_for_type)<br>
&emsp;4.11\. [get_cached_type_counts](#get_cached_type_counts)<br>
&emsp;4.12\. [get_manifest_paths](#get_manifest_paths)<br>
&emsp;4.13\. [get_resource_type](#get_resource_type)<br>
&emsp;4.14\. [has_extension_loader](#has_extension_loader)<br>
&emsp;4.15\. [load](#load)<br>
&emsp;4.16\. [load_manifest](#load_manifest)<br>
&emsp;4.17\. [load_result](#load_result)<br>
&emsp;4.18\. [load_threaded_get_manifest](#load_threaded_get_manifest)<br>
&emsp;4.19\. [load_threaded_get_result](#load_threaded_get_result)<br>
&emsp;4.20\. [load_threaded_get_status](#load_threaded_get_status)<br>
&emsp;4.21\. [load_threaded_request](#load_threaded_request)<br>
&emsp;4.22\. [load_threaded_request_manifest](#load_threaded_request_manifest)<br>
&emsp;4.23\. [rebuild_extension_index](#rebuild_extension_index)<br>
&emsp;4.24\. [register_extension_loader](#register_extension_loader)<br>
&emsp;4.25\. [remove_resource_format_loader](#remove_resource_format_loader)<br>
&emsp;4.26\. [set_abort_on_missing_resources](#set_abort_on_missing_resources)<br>
&emsp;4.27\. [unregister_extension_loader](#unregister_extension_loader)<br>
5\. [C# additions](#c-additions)<br>
&emsp;5.1\. [TryLoad&lt;T&gt;](#tryloadlttgt)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Description

`ResourceLoader` loads resource files and keeps loaded resources in a cache. This engine adds `get_cached_paths()`, which lists the paths of all cached resources, three filters on the cache (`get_cached_paths_for_type()`, `get_cached_paths_with_extension()`, `get_cached_paths_in_directory()`, see [Cached-Resource-Paths](Cached-Resource-Paths)), removes the limit of 64 registered format loaders (see [Resource-Format-Limits](Resource-Format-Limits)) finds loaders through an index by extension (see [Loader-Index](Loader-Index); script, C#, GDExtension and binary loaders are indexed too and `rebuild_extension_index()` reads changed lists again, see [Loader-Index](Loader-Index)), registers simple formats with one call (`register_extension_loader()`, `unregister_extension_loader()`, `has_extension_loader()`, see [Simple-Resource-Formats](Simple-Resource-Formats)), loads the files of a `FilesManifest` (`get_manifest_paths()`, `load_manifest()`, `load_threaded_request_manifest()`, see [File-Manifests](File-Manifests)) and reports why a load failed (`load_result()`, `load_threaded_get_result()`, C# `TryLoad<T>()`, see [Load-Results](Load-Results)). It also loads image, audio, video and scene files without import (see [Loader-Index](Loader-Index#load-runtime-files-next-to-imported-ones)). It is available as `ResourceLoader` in GDScript, as the static class `ResourceLoader` in C# (instance type `ResourceLoaderInstance`) and through `ResourceLoader::get_singleton()` in GDExtension.

## Methods

| Version | Return | Signature |
|---|---|---|
| Godot | `void` | [add_resource_format_loader](#add_resource_format_loader)(format_loader: `ResourceFormatLoader`, at_front: `bool` = false) *(changed: no limit)* |
| 0.1.0 | `int` | [get_cached_count](#get_cached_count)(kinds: `CachedResourceKind` = `7`) |
| 0.1.0 | `int` | [get_cached_count_for_type](#get_cached_count_for_type)(type: `StringName`, exact_type: `bool` = `false`, kinds: `CachedResourceKind` = `7`) |
| 0.1.0 | `int` | [get_cached_count_in_directory](#get_cached_count_in_directory)(directory: `String`, recursive: `bool` = `true`, kinds: `CachedResourceKind` = `7`) |
| 0.1.0 | `int` | [get_cached_count_with_extension](#get_cached_count_with_extension)(extension: `String`, kinds: `CachedResourceKind` = `7`) |
| 0.1.0 | `PackedStringArray` | [get_cached_paths](#get_cached_paths)(kinds: `CachedResourceKind` = `7`) |
| 0.1.0 | `PackedStringArray` | [get_cached_paths_for_type](#get_cached_paths_for_type)(type: `StringName`, exact_type: `bool` = `false`, kinds: `CachedResourceKind` = `7`) |
| 0.1.0 | `PackedStringArray` | [get_cached_paths_in_directory](#get_cached_paths_in_directory)(directory: `String`, recursive: `bool` = `true`, kinds: `CachedResourceKind` = `7`) |
| 0.1.0 | `PackedStringArray` | [get_cached_paths_with_extension](#get_cached_paths_with_extension)(extension: `String`, kinds: `CachedResourceKind` = `7`) |
| 0.1.0 | `Resource[]` | [get_cached_resources_for_type](#get_cached_resources_for_type)(type: `StringName`, exact_type: `bool` = `false`, kinds: `CachedResourceKind` = `7`) |
| 0.1.0 | `Dictionary` | [get_cached_type_counts](#get_cached_type_counts)(kinds: `CachedResourceKind` = `7`) |
| 0.1.0 | `PackedStringArray` | [get_manifest_paths](#get_manifest_paths)(manifest: `FilesManifest`) |
| Godot | `String` | [get_resource_type](#get_resource_type)(path: `String`) *(changed: asks only the loaders that may recognize the path)* |
| 0.1.0 | `bool` | [has_extension_loader](#has_extension_loader)(extension: `String`) |
| Godot | `Resource` | [load](#load)(path: `String`, type_hint: `String` = `""`, cache_mode: `CacheMode` = `1`) |
| 0.1.0 | `Dictionary` | [load_manifest](#load_manifest)(manifest: `FilesManifest`, cache_mode: `CacheMode` = 1) |
| 0.1.0 | `ResourceLoadResult` | [load_result](#load_result)(path: `String`, type_hint: `String` = "", cache_mode: `CacheMode` = 1) |
| 0.1.0 | `Dictionary` | [load_threaded_get_manifest](#load_threaded_get_manifest)(manifest: `FilesManifest`) |
| 0.1.0 | `ResourceLoadResult` | [load_threaded_get_result](#load_threaded_get_result)(path: `String`) |
| Godot | `ThreadLoadStatus` | [load_threaded_get_status](#load_threaded_get_status)(path: `String`, progress: `Array` = `[]`) |
| Godot | `Error` | [load_threaded_request](#load_threaded_request)(path: `String`, type_hint: `String` = `""`, use_sub_threads: `bool` = `false`, cache_mode: `CacheMode` = `1`) |
| 0.1.0 | `Error` | [load_threaded_request_manifest](#load_threaded_request_manifest)(manifest: `FilesManifest`, use_sub_threads: `bool` = false, cache_mode: `CacheMode` = 1) |
| 0.1.0 | `void` | [rebuild_extension_index](#rebuild_extension_index)() |
| 0.1.0 | `Error` | [register_extension_loader](#register_extension_loader)(extension: `String`, load: `Callable`, type: `StringName` = &"Resource", at_front: `bool` = false) |
| Godot | `void` | [remove_resource_format_loader](#remove_resource_format_loader)(format_loader: `ResourceFormatLoader`) *(changed: thread-safe)* |
| Godot | `void` | [set_abort_on_missing_resources](#set_abort_on_missing_resources)(abort: `bool`) |
| 0.1.0 | `Error` | [unregister_extension_loader](#unregister_extension_loader)(extension: `String`) |

## Enumerations

### enum CachedResourceKind (bitfield)

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.1.0 | `CACHED_RESOURCE_KIND_FILE` | 1 | Resources saved in their own file and not imported, such as `.tres`, `.tscn` and `.res` files. |
| 0.1.0 | `CACHED_RESOURCE_KIND_IMPORTED` | 2 | Resources loaded through an importer, such as textures, sounds and fonts (`Resource.resource_path` is the source file, for example `res://icon.svg`). |
| 0.1.0 | `CACHED_RESOURCE_KIND_BUILT_IN` | 4 | Built-in sub-resources that were cached with their owner, such as `res://level.tscn::StyleBoxFlat_abc12`. |
| 0.1.0 | `CACHED_RESOURCE_KIND_ALL` | 7 | All of the above. |

## Method Descriptions

### add_resource_format_loader

`void` **add_resource_format_loader**(format_loader: `ResourceFormatLoader`, at_front: `bool` = false)

Registers a new `ResourceFormatLoader`. There is no upper bound on the number of loaders (upstream Godot allows 64). With `at_front = true` the loader is asked before all loaders registered earlier; otherwise the first matching loader wins.

**Note:** Thread-safe. A load that is already running keeps using the list of loaders it started with. See [Resource-Format-Limits](Resource-Format-Limits).

### get_cached_count
`int` **get_cached_count**(kinds: `CachedResourceKind` = `7`)

Returns the number of resources in the resource cache of the `kinds`, without building an array of paths. Equal to the size of `get_cached_paths()` with the same `kinds`.

**GDScript**
```gdscript
print("Imported: ", ResourceLoader.get_cached_count(ResourceLoader.CACHED_RESOURCE_KIND_IMPORTED))
print("Own files: ", ResourceLoader.get_cached_count(ResourceLoader.CACHED_RESOURCE_KIND_FILE))
```

**C#**
```csharp
GD.Print("Imported: ", ResourceLoader.GetCachedCount(ResourceLoader.CachedResourceKind.Imported));
GD.Print("Own files: ", ResourceLoader.GetCachedCount(ResourceLoader.CachedResourceKind.File));
```

### get_cached_count_for_type
`int` **get_cached_count_for_type**(type: `StringName`, exact_type: `bool` = `false`, kinds: `CachedResourceKind` = `7`)

Returns the number of cached resources of `type`, like the size of `get_cached_paths_for_type()` with the same arguments, without building an array.

### get_cached_count_in_directory
`int` **get_cached_count_in_directory**(directory: `String`, recursive: `bool` = `true`, kinds: `CachedResourceKind` = `7`)

Returns the number of cached resources inside `directory`, like the size of `get_cached_paths_in_directory()` with the same arguments, without building an array.

### get_cached_count_with_extension
`int` **get_cached_count_with_extension**(extension: `String`, kinds: `CachedResourceKind` = `7`)

Returns the number of cached resources with the file extension `extension`, like the size of `get_cached_paths_with_extension()` with the same arguments, without building an array.

### get_cached_paths

`PackedStringArray` **get_cached_paths**(kinds: `CachedResourceKind` = `7`)

Returns the paths of all resources that are currently in the resource cache, in no particular order. A resource stays in the cache as long as at least one reference to it exists. Each returned path can be passed to `get_cached_ref()` or `has_cached()`.

The result includes the paths of built-in sub-resources that were cached together with their owner, such as `res://level.tscn::StyleBoxFlat_abc12`. Resources without a path are never cached and are not included. To get only some of the paths, prefer the three filters below, which filter in C++ and copy only the matching paths. Other filters can be applied in your script:

**GDScript**
```gdscript
var textures = ResourceLoader.get_cached_paths().filter(func(path): return path.ends_with(".png"))
```

**C#**
```csharp
var textures = ResourceLoader.GetCachedPaths().Where(path => path.EndsWith(".png"));
```

**C++ (GDExtension)**
```cpp
PackedStringArray textures;
for (const String &path : ResourceLoader::get_singleton()->get_cached_paths()) {
	if (path.ends_with(".png")) {
		textures.push_back(path);
	}
}
```

**Note:** The result is a snapshot. It is safe to call this method while other threads load resources, but those threads may add or remove paths right after it returns. Works on all platforms, including the single-threaded Web export.

`kinds` limits the result to some kinds of resources, for example `CACHED_RESOURCE_KIND_FILE | CACHED_RESOURCE_KIND_BUILT_IN` to leave out imported textures and sounds (see `CachedResourceKind`).

### get_cached_paths_for_type

`PackedStringArray` **get_cached_paths_for_type**(type: `StringName`, exact_type: `bool` = `false`, kinds: `CachedResourceKind` = `7`)

Returns the paths of the cached resources whose class is `type` or inherits from it, in no particular order. `type` can be a native class (including GDExtension classes) or a global script class (`class_name` in GDScript, `[GlobalClass]` in C#); a resource matches a script class if its script or one of its base scripts has that name.

If `exact_type` is `true`, only resources whose most derived named class is `type` match: the first global class name found on the resource's script and its base scripts, otherwise its native class. A resource with a `class_name` script therefore does not match its native base class exactly.

An unknown class name returns an empty array. The result includes built-in sub-resources and is a snapshot that is safe to take while other threads load resources.

**GDScript**
```gdscript
var textures = ResourceLoader.get_cached_paths_for_type(&"Texture2D")
var only_curves = ResourceLoader.get_cached_paths_for_type(&"Curve", true)
```

**C#**
```csharp
string[] textures = ResourceLoader.GetCachedPathsForType("Texture2D");
string[] onlyCurves = ResourceLoader.GetCachedPathsForType("Curve", true);
```

**C++ (GDExtension)**
```cpp
PackedStringArray textures = ResourceLoader::get_singleton()->get_cached_paths_for_type("Texture2D");
PackedStringArray only_curves = ResourceLoader::get_singleton()->get_cached_paths_for_type("Curve", true);
```

`kinds` limits the result to some kinds of resources, for example `CACHED_RESOURCE_KIND_FILE | CACHED_RESOURCE_KIND_BUILT_IN` to leave out imported textures and sounds (see `CachedResourceKind`).

### get_cached_paths_in_directory

`PackedStringArray` **get_cached_paths_in_directory**(directory: `String`, recursive: `bool` = `true`, kinds: `CachedResourceKind` = `7`)

Returns the paths of the cached resources inside `directory`, in no particular order. A missing trailing slash is added, so `"res://levels"` matches `res://levels/a.tres` but not `res://levels2/a.tres`. The comparison is a case-sensitive string prefix and works with any path prefix, such as `res://` or `user://`.

If `recursive` is `false`, only resources directly in `directory` are returned, not those in its subdirectories. Built-in sub-resources (such as `res://levels/a.tscn::Gradient_x1y2z`) belong to the directory of their file.

**GDScript**
```gdscript
var level = ResourceLoader.get_cached_paths_in_directory("res://levels/")
var top_level_only = ResourceLoader.get_cached_paths_in_directory("res://levels/", false)
```

**C#**
```csharp
string[] level = ResourceLoader.GetCachedPathsInDirectory("res://levels/");
string[] topLevelOnly = ResourceLoader.GetCachedPathsInDirectory("res://levels/", false);
```

**C++ (GDExtension)**
```cpp
PackedStringArray level = ResourceLoader::get_singleton()->get_cached_paths_in_directory("res://levels/");
PackedStringArray top_level_only = ResourceLoader::get_singleton()->get_cached_paths_in_directory("res://levels/", false);
```

`kinds` limits the result to some kinds of resources, for example `CACHED_RESOURCE_KIND_FILE | CACHED_RESOURCE_KIND_BUILT_IN` to leave out imported textures and sounds (see `CachedResourceKind`).

### get_cached_paths_with_extension

`PackedStringArray` **get_cached_paths_with_extension**(extension: `String`, kinds: `CachedResourceKind` = `7`)

Returns the paths of the cached resources whose file has the extension `extension`, in no particular order. The extension is compared case-insensitively and may be given with or without a leading dot (`"tscn"` or `".tscn"`). Built-in sub-resources count as the extension of their file. An empty `extension` returns the paths without an extension.

**GDScript**
```gdscript
var scenes = ResourceLoader.get_cached_paths_with_extension("tscn")
```

**C#**
```csharp
string[] scenes = ResourceLoader.GetCachedPathsWithExtension("tscn");
```

**C++ (GDExtension)**
```cpp
PackedStringArray scenes = ResourceLoader::get_singleton()->get_cached_paths_with_extension("tscn");
```

`kinds` limits the result to some kinds of resources, for example `CACHED_RESOURCE_KIND_FILE | CACHED_RESOURCE_KIND_BUILT_IN` to leave out imported textures and sounds (see `CachedResourceKind`).

### get_cached_resources_for_type
`Resource[]` **get_cached_resources_for_type**(type: `StringName`, exact_type: `bool` = `false`, kinds: `CachedResourceKind` = `7`)

Returns the cached resources of `type` themselves, not their paths, in no particular order. The same filter as `get_cached_paths_for_type()`; `kinds` limits the result to some kinds of resources, for example `CACHED_RESOURCE_KIND_FILE | CACHED_RESOURCE_KIND_BUILT_IN` to leave out imported textures and sounds (see `CachedResourceKind`). Holding the returned array keeps the resources in the cache.

### get_cached_type_counts
`Dictionary` **get_cached_type_counts**(kinds: `CachedResourceKind` = `7`)

Returns how many cached resources there are per class: a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) with the class name ([StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html)) as key and the count as value. The class name is the most derived named class of the resource: its global script class (`class_name`) if it has one, otherwise its native class. Useful to see what fills the memory.

**GDScript**
```gdscript
var counts = ResourceLoader.get_cached_type_counts()
for type in counts:
    print(type, ": ", counts[type])
```

**C#**
```csharp
foreach (var (type, count) in ResourceLoader.GetCachedTypeCounts())
{
    GD.Print(type, ": ", count);
}
```

### get_manifest_paths

`PackedStringArray` **get_manifest_paths**(manifest: `FilesManifest`)

Returns all paths described by `manifest`: the files in its `folder_paths` that match `extensions` and `type_hint` (sorted per folder, files of a folder before its subfolders), then its `file_paths`, without duplicates. The paths are in their canonical form (see `PathPrefixServer.resolve()`); use them as keys for `load_threaded_get_status()` and `load_threaded_get()`.

Folders are listed with `list_directory()`, so imported files are returned by their original names and the result is the same in the editor and in exported projects. Missing folders and files print an error and are skipped; missing folders are created if `create_missing_folders` is `true` and the folder is writable. A `null` manifest prints an error and returns an empty array.

**GDScript**
```gdscript
var paths := ResourceLoader.get_manifest_paths(load("res://data/items.tres"))
```

**C#**
```csharp
string[] paths = ResourceLoader.GetManifestPaths(GD.Load<FilesManifest>("res://data/items.tres"));
```

**C++ (GDExtension)**
```cpp
Ref<FilesManifest> manifest = ResourceLoader::get_singleton()->load("res://data/items.tres");
PackedStringArray paths = ResourceLoader::get_singleton()->get_manifest_paths(manifest);
```

### get_resource_type

`String` **get_resource_type**(path: `String`)

Returns the resource type associated with a given resource path.

Only the loaders that may recognize the path are asked: those whose `_get_recognized_extensions()` contain the path's extension, and those that recognize paths in another way (for example by implementing `_recognize_path()`, or by an `.import` file).

**GDScript**
```gdscript
print(ResourceLoader.get_resource_type("res://icon.svg")) # CompressedTexture2D
```

**C#**
```csharp
GD.Print(ResourceLoader.GetResourceType("res://icon.svg")); // CompressedTexture2D
```

**C++ (GDExtension)**
```cpp
String type = ResourceLoader::get_singleton()->get_resource_type("res://icon.svg");
```

### has_extension_loader

`bool` **has_extension_loader**(extension: `String`)

Returns `true` if a load `Callable` is registered for `extension` with `register_extension_loader()`. The extension is compared without the leading dot and case-insensitively.

**GDScript**
```gdscript
if not ResourceLoader.has_extension_loader("quiz"):
    ResourceLoader.register_extension_loader("quiz", _load_quiz, &"QuizSet")
```

**C#**
```csharp
if (!ResourceLoader.HasExtensionLoader("quiz"))
{
    ResourceLoader.RegisterExtensionLoader("quiz", Callable.From<string, Variant>(LoadQuiz), "QuizSet");
}
```

**C++ (GDExtension)**
```cpp
if (!ResourceLoader::get_singleton()->has_extension_loader("quiz")) {
    ResourceLoader::get_singleton()->register_extension_loader("quiz", callable_mp_static(&load_quiz), "QuizSet");
}
```

### load
`Resource` **load**(path: `String`, type_hint: `String` = `""`, cache_mode: `CacheMode` = `1`)

Loads a resource at the given `path`, caching the result for further access.

The registered [ResourceFormatLoader](Class-ResourceFormatLoader)s are queried sequentially to find the first one which can handle the file's extension, and then attempt loading. If loading fails, the remaining ResourceFormatLoaders are also attempted.

An optional `type_hint` can be used to further specify the [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) type that should be handled by the [ResourceFormatLoader](Class-ResourceFormatLoader). Anything that inherits from [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) can be used as a type hint, for example [Image](https://docs.godotengine.org/en/stable/classes/class_image.html).

The `cache_mode` property defines whether and how the cache should be used or updated when loading the resource.

Returns an empty resource if no [ResourceFormatLoader](Class-ResourceFormatLoader) could handle the file, and prints an error if no file is found at the specified path. Use `load_result()` to get the `Error` code and the loader's message as well.

GDScript has a simplified `load()` built-in method which can be used in most situations, leaving the use of `ResourceLoader` for more advanced scenarios.

**Note:** If `ProjectSettings.editor/export/convert_text_resources_to_binary` is `true`, `load()` will not be able to read converted files in an exported project. If you rely on run-time loading of files present within the PCK, set `ProjectSettings.editor/export/convert_text_resources_to_binary` to `false`.

**Note:** Relative paths will be prefixed with `"res://"` before loading, to avoid unexpected results make sure your paths are absolute.

### load_manifest

`Dictionary` **load_manifest**(manifest: `FilesManifest`, cache_mode: `CacheMode` = 1)

Loads all resources described by `manifest` (see `get_manifest_paths()`) on the calling thread and returns a `Dictionary` that maps each path to its `Resource`. Paths that fail to load print an error and are left out. If `type_hint` is a built-in class, it is passed to the loaders as type hint. `cache_mode` works like in `load()`.

**GDScript**
```gdscript
var manifest: FilesManifest = load("res://data/items.tres")
var items := ResourceLoader.load_manifest(manifest)
for path in items:
	print(path, ": ", items[path])
```

**C#**
```csharp
var manifest = GD.Load<FilesManifest>("res://data/items.tres");
Godot.Collections.Dictionary items = ResourceLoader.LoadManifest(manifest);
foreach (var (path, resource) in items)
{
    GD.Print(path, ": ", resource);
}
```

**C++ (GDExtension)**
```cpp
Dictionary items = ResourceLoader::get_singleton()->load_manifest(manifest);
```

### load_result

`ResourceLoadResult` **load_result**(path: `String`, type_hint: `String` = "", cache_mode: `CacheMode` = 1)

Loads a resource like `load()` and reports why it failed: the returned [ResourceLoadResult](Class-ResourceLoadResult) holds the resource, or the `Error` code and the message the loader printed. The resource is the same (cached) instance that `load()` returns.

`error` is `ERR_FILE_NOT_FOUND` if there is no file at `path` (whatever code the loader returned), `ERR_INVALID_DATA` if the loaded resource is not a `type_hint` (a native class or a global script class), otherwise the code of the loader. `error_message` holds the errors printed while the resource and its dependencies were loaded, also on worker threads; if nothing was printed, the name of the error code and the path. The errors are still printed as with `load()`.

**GDScript**
```gdscript
var result := ResourceLoader.load_result("res://data/items.tres")
if not result.ok:
    push_error(result.error_message)
    return
var items: Resource = result.resource
```

**C#**
```csharp
ResourceLoadResult result = ResourceLoader.LoadResult("res://data/items.tres");
if (!result.Ok)
{
    GD.PushError(result.ErrorMessage);
    return;
}
Resource items = result.Resource;
```

**C++ (GDExtension)**
```cpp
Ref<ResourceLoadResult> result = ResourceLoader::get_singleton()->load_result("res://data/items.tres");
if (!result->is_ok()) {
	UtilityFunctions::push_error(result->get_error_message());
	return;
}
Ref<Resource> items = result->get_resource();
```

**Note:** Thread-safe, like `load()`.

### load_threaded_get_manifest
`Dictionary` **load_threaded_get_manifest**(manifest: `FilesManifest`)

Returns the loaded files of a manifest as a Dictionary of path to resource. Failed paths are left out. After this call the status reports no loaded files and starts nothing.

### load_threaded_get_result

`ResourceLoadResult` **load_threaded_get_result**(path: `String`)

Returns the result of a load started with `load_threaded_request()`, like `load_threaded_get()`, but as a [ResourceLoadResult](Class-ResourceLoadResult) with the `Error` code and the message the loader printed on its worker thread. Blocks like `load_threaded_get()` if the load is not finished yet. If no threaded load was requested for `path`, or its result was already collected, `error` is `ERR_INVALID_PARAMETER`.

**GDScript**
```gdscript
ResourceLoader.load_threaded_request("res://levels/level_2.tscn")
# Later, when load_threaded_get_status() is no longer THREAD_LOAD_IN_PROGRESS:
var result := ResourceLoader.load_threaded_get_result("res://levels/level_2.tscn")
if not result.ok:
    push_error(result.error_message)
```

**C#**
```csharp
ResourceLoadResult result = ResourceLoader.LoadThreadedGetResult("res://levels/level_2.tscn");
if (!result.Ok)
{
    GD.PushError(result.ErrorMessage);
}
```

**C++ (GDExtension)**
```cpp
Ref<ResourceLoadResult> result = ResourceLoader::get_singleton()->load_threaded_get_result("res://levels/level_2.tscn");
if (!result->is_ok()) {
	UtilityFunctions::push_error(result->get_error_message());
}
```

### load_threaded_get_status
`ThreadLoadStatus` **load_threaded_get_status**(path: `String`, progress: `Array` = `[]`)

Returns the status of a threaded loading operation started with `load_threaded_request()` for the resource at `path`.

An array variable can optionally be passed via `progress`, and will return a one-element array containing the ratio of completion of the threaded loading (between `0.0` and `1.0`).

**Note:** The recommended way of using this method is to call it during different frames (e.g., in [`Node._process()`](https://docs.godotengine.org/en/latest/classes/class_node.html#class-node-private-method-process), instead of a loop).

**Note:** See also [LoadRequest](Class-LoadRequest), which reports the progress of several loads with signals instead of polling.

### load_threaded_request
`Error` **load_threaded_request**(path: `String`, type_hint: `String` = `""`, use_sub_threads: `bool` = `false`, cache_mode: `CacheMode` = `1`)

Loads the resource using threads. If `use_sub_threads` is `true`, multiple threads will be used to load the resource, which makes loading faster, but may affect the main thread (and thus cause game slowdowns).

The `cache_mode` parameter defines whether and how the cache should be used or updated when loading the resource.

**Note:** See also [`LoadRequest.add_resource()`](Class-LoadRequest#add_resource), which loads a resource with its dependencies and emits a signal each time a file or a load step completes.

### load_threaded_request_manifest

`Error` **load_threaded_request_manifest**(manifest: `FilesManifest`, use_sub_threads: `bool` = false, cache_mode: `CacheMode` = 1)

Starts a threaded load (see `load_threaded_request()`) for every path described by `manifest`. Query the progress of each path with `load_threaded_get_status()` and get the resources with `load_threaded_get()`, using the paths returned by `get_manifest_paths()`. Returns `OK` if all requests were started, otherwise the first error (for example `ERR_FILE_NOT_FOUND` for a missing folder); the other paths are still requested. A `null` manifest returns `ERR_INVALID_PARAMETER`.

**GDScript**
```gdscript
var paths := ResourceLoader.get_manifest_paths(manifest)
ResourceLoader.load_threaded_request_manifest(manifest)
# Later, for example in _process():
for path in paths:
	if ResourceLoader.load_threaded_get_status(path) == ResourceLoader.THREAD_LOAD_LOADED:
		var resource := ResourceLoader.load_threaded_get(path)
```

**C#**
```csharp
string[] paths = ResourceLoader.GetManifestPaths(manifest);
ResourceLoader.LoadThreadedRequestManifest(manifest);
// Later, for example in _Process():
foreach (string path in paths)
{
    if (ResourceLoader.LoadThreadedGetStatus(path) == ResourceLoader.ThreadLoadStatus.Loaded)
    {
        Resource resource = ResourceLoader.LoadThreadedGet(path);
    }
}
```

**C++ (GDExtension)**
```cpp
PackedStringArray paths = ResourceLoader::get_singleton()->get_manifest_paths(manifest);
ResourceLoader::get_singleton()->load_threaded_request_manifest(manifest);
```

**Note:** In builds without threads (the default Web export), the worker thread pool runs each request on the calling thread, so this method blocks until all resources are loaded, like `load_manifest()`.

### rebuild_extension_index

`void` **rebuild_extension_index**()

Reads the recognized extensions of every registered `ResourceFormatLoader` again and rebuilds the index that finds loaders by the extension of a path.

The list of a loader is read when it is added with `add_resource_format_loader()`. Call this method after a loader implemented in a script, in C# or in a GDExtension changes the list returned by `_get_recognized_extensions()`, or after its script changed. Until then, paths with a newly added extension do not reach the loader. Removing and adding the loader again has the same effect.

Loaders implemented in C++ do not need this: their lists are read again automatically when new resource classes register their extensions.

**GDScript**
```gdscript
my_loader.extensions = PackedStringArray(["mydata"])
ResourceLoader.rebuild_extension_index()
print(ResourceLoader.exists("res://level.mydata")) # Asks my_loader.
```

**C#**
```csharp
myLoader.Extensions = ["mydata"];
ResourceLoader.RebuildExtensionIndex();
GD.Print(ResourceLoader.Exists("res://level.mydata")); // Asks myLoader.
```

**C++ (GDExtension)**
```cpp
my_loader->extensions.push_back("mydata");
ResourceLoader::get_singleton()->rebuild_extension_index();
```

**Note:** Thread-safe. The lists are read without holding a lock, so script code in `_get_recognized_extensions()` may call `ResourceLoader`. See [Loader-Index](Loader-Index).

### register_extension_loader

`Error` **register_extension_loader**(extension: `String`, load: `Callable`, type: `StringName` = &"Resource", at_front: `bool` = false)

Registers a simple resource format with one call: files whose name ends with `extension` are loaded by calling `load`, without writing a `ResourceFormatLoader`. Use `ResourceSaver.register_extension_saver()` to save files of the same format.

- `extension` is given without the leading dot and is compared case-insensitively; it may contain dots, for example `"quiz.json"`.
- `load` receives the path of the file, `func(path: String)`, and returns the loaded `Resource`, or an `Error` code if loading fails. `ERR_FILE_UNRECOGNIZED` hands the file to the next loader that recognizes it, without an error message.
- `type` is the class of the loaded resources: a `Resource` class or a global script class (`class_name`) that extends `Resource`. A load with a type hint only uses this format if `type` is the hint or inherits it; `get_resource_type()` reports `type` (the native base class for a script class).
- With `at_front = true` the format is asked before all other loaders, so it can take over extensions of other formats.

Registering an extension again replaces the previous `Callable`. Returns `OK`, or `ERR_INVALID_PARAMETER` if the extension, the callable or the type is not valid. The format behaves like any other `ResourceFormatLoader`: loaded resources are cached as with `load()`, and `load_threaded_request()` works as well. No `.uid` files are used for these files.

**Why `load` returns a `Variant`:** for the same reason as `ResourceFormatLoader._load()`: script functions have no out parameters, and the binding layer cannot return a C++ struct, so "a `Resource` or an `Error` code" is a `Variant`. Callers that need the code and the message use `load_result()` (see [Load-Results](Load-Results#give-callers-a-message-from-your-own-loader)).

**GDScript**
```gdscript
func _ready():
    ResourceLoader.register_extension_loader("quiz", _load_quiz, &"QuizSet")
    var quiz: QuizSet = load("res://questions.quiz")

static func _load_quiz(path: String) -> Variant:
    var file := FileAccess.open(path, FileAccess.READ)
    if file == null:
        return FileAccess.get_open_error()
    var quiz := QuizSet.new()
    quiz.questions = file.get_as_text().split("\n", false)
    return quiz
```

**C#**
```csharp
public override void _Ready()
{
    ResourceLoader.RegisterExtensionLoader("quiz", Callable.From<string, Variant>(LoadQuiz), "QuizSet");
    var quiz = GD.Load<QuizSet>("res://questions.quiz");
}

private static Variant LoadQuiz(string path)
{
    using var file = FileAccess.Open(path, FileAccess.ModeFlags.Read);
    if (file == null)
    {
        return (int)FileAccess.GetOpenError();
    }
    var quiz = new QuizSet();
    quiz.Questions = file.GetAsText().Split('\n', System.StringSplitOptions.RemoveEmptyEntries);
    return quiz;
}
```

**C++ (GDExtension)**
```cpp
static Variant load_quiz(const String &p_path) {
    Ref<FileAccess> file = FileAccess::open(p_path, FileAccess::READ);
    if (file.is_null()) {
        return FileAccess::get_open_error();
    }
    Ref<QuizSet> quiz;
    quiz.instantiate();
    quiz->set_questions(file->get_as_text().split("\n", false));
    return quiz;
}

// For example in the initialize function of the extension (MODULE_INITIALIZATION_LEVEL_SCENE):
ResourceLoader::get_singleton()->register_extension_loader("quiz", callable_mp_static(&load_quiz), "QuizSet");
```

**Note:** `load` is called on the thread that loads the file. With `load_threaded_request()` this is a worker thread, so `load` must be safe to call from other threads; a static function that only reads the file is. No engine lock is held while `load` runs. In the single-threaded Web export it always runs on the main thread.

**Note:** If the object that `load` is bound to is freed, loading fails with an error. Call `unregister_extension_loader()` before freeing it. All registrations are removed when the engine shuts down.

### remove_resource_format_loader

`void` **remove_resource_format_loader**(format_loader: `ResourceFormatLoader`)

Unregisters the given `ResourceFormatLoader`. Prints an error if it was not registered.

**Note:** Thread-safe. A load that is already running finishes with the list of loaders it started with.

### set_abort_on_missing_resources
`void` **set_abort_on_missing_resources**(abort: `bool`)

Changes the behavior on missing sub-resources. The default behavior is to abort loading.

### unregister_extension_loader

`Error` **unregister_extension_loader**(extension: `String`)

Removes the format registered for `extension` with `register_extension_loader()`. Loading such a file afterwards fails with the usual `No loader found for resource` error, unless another loader takes the extension. Returns `OK`, or `ERR_DOES_NOT_EXIST` if no load `Callable` is registered for `extension`.

**GDScript**
```gdscript
ResourceLoader.unregister_extension_loader("quiz")
```

**C#**
```csharp
ResourceLoader.UnregisterExtensionLoader("quiz");
```

**C++ (GDExtension)**
```cpp
ResourceLoader::get_singleton()->unregister_extension_loader("quiz");
```

## C# additions

Hand-written C# methods (not generated) on the static class `ResourceLoader`, next to `Load<T>()`.

### TryLoad&lt;T&gt;

`bool` **TryLoad&lt;T&gt;**(path: `string`, out resource: `T?`) where `T : class`<br>
`bool` **TryLoad&lt;T&gt;**(path: `string`, out resource: `T?`, out error: `Error`) where `T : class`

Loads like `Load<T>()`, but returns `false` instead of throwing or returning `null` when the file is missing, cannot be loaded, or is not a `T`. `error` is `Error.FileNotFound`, `Error.InvalidData` (not a `T`) or the code of the loader. `resource` is annotated with `[NotNullWhen(true)]`. No type hint is passed to the loaders; use `LoadResult(path, typeHint)` if a loader needs one.

```csharp
if (ResourceLoader.TryLoad<Texture2D>("res://icon.svg", out Texture2D? icon, out Error error))
{
    GD.Print(icon.GetSize());
}
else
{
    GD.PushError($"No icon: {error}");
}
```

## Example

**GDScript**
```gdscript
var paths: PackedStringArray = ResourceLoader.get_cached_paths()
```

**C#**
```csharp
string[] paths = ResourceLoader.GetCachedPaths();
```

**C++ (GDExtension)**
```cpp
PackedStringArray paths = ResourceLoader::get_singleton()->get_cached_paths();
```

## Guides

- [Guide: Image-Files](Image-Files), [Audio-Files](Audio-Files), [Video-Files](Video-Files), [Scene-Formats](Scene-Formats): runtime loaders for image, audio, video and glTF/GLB/FBX files
- [Guide: Cached-Resource-Paths](Cached-Resource-Paths)
- [Guide: Resource-Format-Limits](Resource-Format-Limits)
- [Guide: File-Manifests](File-Manifests)
- [Guide: Loader-Index](Loader-Index)
- [Guide: Simple-Resource-Formats](Simple-Resource-Formats)
- [Guide: Load-Results](Load-Results)
- [Files, formats and loading](Files-Formats-And-Loading)
- [Font files](Font-Files)
- [Load Requests](Load-Requests)
- [Resource paths](Resource-Paths)
- [Scene Transitions](Scene-Transitions)
