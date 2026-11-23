# Listing cached resource paths

<!-- toc -->
**Contents**

1\. [Introduction](#introduction)<br>
2\. [References](#references)<br>
3\. [What is not covered](#what-is-not-covered)<br>
4\. [Listing all cached paths](#listing-all-cached-paths)<br>
5\. [Filtering the result](#filtering-the-result)<br>
6\. [Getting the resource for a path](#getting-the-resource-for-a-path)<br>
7\. [Limitations](#limitations)
<!-- /toc -->

## Introduction

Godot keeps every loaded resource in a cache (`ResourceCache`) as long as something references it. Later calls to `load()` with the same path return the cached instance instead of reading the file again. Until now, scripts could only ask about a single path (`ResourceLoader.has_cached()`, `ResourceLoader.get_cached_ref()`), but not which resources are cached at all.

`ResourceLoader.get_cached_paths()` returns the paths of all resources that are currently in the cache. Tools, debug overlays, preload checks and memory diagnostics can use it to see what is loaded. The method only returns paths; filtering (by extension, folder or type) happens in your script.

## References

- [Class-ResourceLoader](Class-ResourceLoader)
- Issue: [#1](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1)
- Checks: [`01-feature-resource-paths-retrieval/`](https://github.com/TruelyMostWanted/godot-custom-build-project/tree/main/godot-project/01-feature-resource-paths-retrieval) in godot-custom-build-project

## What is not covered

- No filter functions (by type, prefix or extension). Filter the returned array in your script.
- No list of resources: the method returns paths only. Use `get_cached_ref()` to get a resource for a path.

## Listing all cached paths

Call `get_cached_paths()` at any time. The result is a snapshot of the cache, in no particular order.

**GDScript**
```gdscript
var paths: PackedStringArray = ResourceLoader.get_cached_paths()
print("%d resources are cached" % paths.size())
for path in paths:
	print(path)
```

**C#**
```csharp
string[] paths = ResourceLoader.GetCachedPaths();
GD.Print($"{paths.Length} resources are cached");
foreach (string path in paths)
{
    GD.Print(path);
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/resource_loader.hpp>
#include <godot_cpp/variant/utility_functions.hpp>

using namespace godot;

PackedStringArray paths = ResourceLoader::get_singleton()->get_cached_paths();
UtilityFunctions::print(vformat("%d resources are cached", paths.size()));
for (const String &path : paths) {
	UtilityFunctions::print(path);
}
```

## Filtering the result

The result also contains built-in sub-resources that were cached together with their owner. Their paths have the form `res://level.tscn::StyleBoxFlat_abc12`. Skip them if you only want files.

**GDScript**
```gdscript
var paths := ResourceLoader.get_cached_paths()
var textures := paths.filter(func(p): return p.ends_with(".png"))
var files := paths.filter(func(p): return not p.contains("::"))
```

**C#**
```csharp
using System.Linq;

string[] paths = ResourceLoader.GetCachedPaths();
var textures = paths.Where(p => p.EndsWith(".png"));
var files = paths.Where(p => !p.Contains("::"));
```

**C++ (GDExtension)**
```cpp
PackedStringArray paths = ResourceLoader::get_singleton()->get_cached_paths();
PackedStringArray textures;
for (const String &path : paths) {
	if (path.ends_with(".png")) {
		textures.push_back(path);
	}
}
```

## Getting the resource for a path

A path in the result stays valid only while the resource is referenced somewhere. Use `get_cached_ref()` to get the resource; it returns `null` if the resource was freed in the meantime.

**GDScript**
```gdscript
for path in ResourceLoader.get_cached_paths():
	var res := ResourceLoader.get_cached_ref(path)
	if res:
		print(path, " -> ", res.get_class())
```

**C#**
```csharp
foreach (string path in ResourceLoader.GetCachedPaths())
{
    Resource res = ResourceLoader.GetCachedRef(path);
    if (res != null)
    {
        GD.Print($"{path} -> {res.GetClass()}");
    }
}
```

**C++ (GDExtension)**
```cpp
ResourceLoader *loader = ResourceLoader::get_singleton();
for (const String &path : loader->get_cached_paths()) {
	Ref<Resource> res = loader->get_cached_ref(path);
	if (res.is_valid()) {
		UtilityFunctions::print(path, " -> ", res->get_class());
	}
}
```

## Limitations

| Platform | Works | Notes |
|---|---|---|
| Windows | ✔ | |
| Linux | ✔ | |
| macOS | ✔ | |
| Android | ✔ | |
| iOS | ✔ | |
| Web | ✔ | Works in the single-threaded export as well; no file access is involved. |

- The result is a snapshot. Threads that load or free resources can change the cache right after the call returns.
- The paths are copied while the cache is locked. With 10,000 cached resources one call took about 0.5 ms from GDScript and about 3 ms from C# (which also converts to `string[]`) on a desktop PC in the checks. The cache lock is held only for the copy of the paths, so other threads that load resources wait less than that. Do not call it every frame in a hot loop.
- Resources without a path (created with `new()` and never saved or given a path with `take_over_path()`) are not in the cache and therefore not listed.
- Resources loaded with `CACHE_MODE_IGNORE` are not in the cache and are not listed.
