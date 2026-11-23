# ResourceLoader

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A singleton for loading resource files.

> This page lists only what this engine adds to `ResourceLoader`. Everything else is described in the official [ResourceLoader](https://docs.godotengine.org/en/stable/classes/class_resourceloader.html) class reference.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Methods](#methods)<br>
4\. [Method Descriptions](#method-descriptions)<br>
&emsp;4.1\. [get_cached_paths](#get_cached_paths)<br>
&emsp;4.2\. [get_cached_paths_for_type](#get_cached_paths_for_type)<br>
&emsp;4.3\. [get_cached_paths_in_directory](#get_cached_paths_in_directory)<br>
&emsp;4.4\. [get_cached_paths_with_extension](#get_cached_paths_with_extension)<br>
&emsp;4.5\. [add_resource_format_loader](#add_resource_format_loader)<br>
&emsp;4.6\. [remove_resource_format_loader](#remove_resource_format_loader)
<!-- /toc -->

## Description

`ResourceLoader` loads resource files and keeps loaded resources in a cache. This engine adds `get_cached_paths()`, which lists the paths of all cached resources, three filters on the cache (`get_cached_paths_for_type()`, `get_cached_paths_with_extension()`, `get_cached_paths_in_directory()`, see [37-feature-cached-paths-filters](37-feature-cached-paths-filters)), removes the limit of 64 registered format loaders (see [02-refactoring-resource-format-limits](02-refactoring-resource-format-limits)) and finds loaders through an index by extension (see [34-feature-loader-extension-index](34-feature-loader-extension-index)). It is available as `ResourceLoader` in GDScript, as the static class `ResourceLoader` in C# (instance type `ResourceLoaderInstance`) and through `ResourceLoader::get_singleton()` in GDExtension.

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

## Tutorials

- [Guide: 01-feature-resource-paths-retrieval](01-feature-resource-paths-retrieval)
- [Guide: 02-refactoring-resource-format-limits](02-refactoring-resource-format-limits)
- [Guide: 34-feature-loader-extension-index](34-feature-loader-extension-index)
- [Guide: 37-feature-cached-paths-filters](37-feature-cached-paths-filters)

## Methods

| Return | Signature |
|---|---|
| `PackedStringArray` | [get_cached_paths](#get_cached_paths)() |
| `PackedStringArray` | [get_cached_paths_for_type](#get_cached_paths_for_type)(type: `StringName`, exact: `bool` = false) |
| `PackedStringArray` | [get_cached_paths_in_directory](#get_cached_paths_in_directory)(directory: `String`, recursive: `bool` = true) |
| `PackedStringArray` | [get_cached_paths_with_extension](#get_cached_paths_with_extension)(extension: `String`) |
| `void` | [add_resource_format_loader](#add_resource_format_loader)(format_loader: `ResourceFormatLoader`, at_front: `bool` = false) *(changed: no limit)* |
| `void` | [remove_resource_format_loader](#remove_resource_format_loader)(format_loader: `ResourceFormatLoader`) *(changed: thread-safe)* |

## Method Descriptions

### get_cached_paths

`PackedStringArray` **get_cached_paths**()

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

### get_cached_paths_for_type

`PackedStringArray` **get_cached_paths_for_type**(type: `StringName`, exact: `bool` = false)

Returns the paths of the cached resources whose class is `type` or inherits from it, in no particular order. `type` can be a native class (including GDExtension classes) or a global script class (`class_name` in GDScript, `[GlobalClass]` in C#); a resource matches a script class if its script or one of its base scripts has that name.

If `exact` is `true`, only resources whose most derived named class is `type` match: the first global class name found on the resource's script and its base scripts, otherwise its native class. A resource with a `class_name` script therefore does not match its native base class exactly.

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

### get_cached_paths_in_directory

`PackedStringArray` **get_cached_paths_in_directory**(directory: `String`, recursive: `bool` = true)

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

### get_cached_paths_with_extension

`PackedStringArray` **get_cached_paths_with_extension**(extension: `String`)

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

### add_resource_format_loader

`void` **add_resource_format_loader**(format_loader: `ResourceFormatLoader`, at_front: `bool` = false)

Registers a new `ResourceFormatLoader`. There is no upper bound on the number of loaders (upstream Godot allows 64). With `at_front = true` the loader is asked before all loaders registered earlier; otherwise the first matching loader wins.

**Note:** Thread-safe. A load that is already running keeps using the list of loaders it started with. See [02-refactoring-resource-format-limits](02-refactoring-resource-format-limits).

### remove_resource_format_loader

`void` **remove_resource_format_loader**(format_loader: `ResourceFormatLoader`)

Unregisters the given `ResourceFormatLoader`. Prints an error if it was not registered.

**Note:** Thread-safe. A load that is already running finishes with the list of loaders it started with.
