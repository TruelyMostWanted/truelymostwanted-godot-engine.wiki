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
&emsp;4.2\. [add_resource_format_loader](#add_resource_format_loader)<br>
&emsp;4.3\. [remove_resource_format_loader](#remove_resource_format_loader)
<!-- /toc -->

## Description

`ResourceLoader` loads resource files and keeps loaded resources in a cache. This engine adds `get_cached_paths()`, which lists the paths of all cached resources, and removes the limit of 64 registered format loaders (see [02-refactoring-resource-format-limits](02-refactoring-resource-format-limits)). It is available as `ResourceLoader` in GDScript, as the static class `ResourceLoader` in C# (instance type `ResourceLoaderInstance`) and through `ResourceLoader::get_singleton()` in GDExtension.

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

## Methods

| Return | Signature |
|---|---|
| `PackedStringArray` | [get_cached_paths](#get_cached_paths)() |
| `void` | [add_resource_format_loader](#add_resource_format_loader)(format_loader: `ResourceFormatLoader`, at_front: `bool` = false) *(changed: no limit)* |
| `void` | [remove_resource_format_loader](#remove_resource_format_loader)(format_loader: `ResourceFormatLoader`) *(changed: thread-safe)* |

## Method Descriptions

### get_cached_paths

`PackedStringArray` **get_cached_paths**()

Returns the paths of all resources that are currently in the resource cache, in no particular order. A resource stays in the cache as long as at least one reference to it exists. Each returned path can be passed to `get_cached_ref()` or `has_cached()`.

The result includes the paths of built-in sub-resources that were cached together with their owner, such as `res://level.tscn::StyleBoxFlat_abc12`. Resources without a path are never cached and are not included. Filter the result in your script if you only need some of the paths:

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

### add_resource_format_loader

`void` **add_resource_format_loader**(format_loader: `ResourceFormatLoader`, at_front: `bool` = false)

Registers a new `ResourceFormatLoader`. There is no upper bound on the number of loaders (upstream Godot allows 64). With `at_front = true` the loader is asked before all loaders registered earlier; otherwise the first matching loader wins.

**Note:** Thread-safe. A load that is already running keeps using the list of loaders it started with. See [02-refactoring-resource-format-limits](02-refactoring-resource-format-limits).

### remove_resource_format_loader

`void` **remove_resource_format_loader**(format_loader: `ResourceFormatLoader`)

Unregisters the given `ResourceFormatLoader`. Prints an error if it was not registered.

**Note:** Thread-safe. A load that is already running finishes with the list of loaders it started with.
