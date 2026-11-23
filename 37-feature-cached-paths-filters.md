# Filtering cached resource paths

<!-- toc -->
**Contents**

1\. [Introduction](#introduction)<br>
2\. [References](#references)<br>
3\. [What is not covered](#what-is-not-covered)<br>
4\. [Filtering by type](#filtering-by-type)<br>
5\. [Filtering by extension](#filtering-by-extension)<br>
6\. [Filtering by directory](#filtering-by-directory)<br>
7\. [Combining a filter with a script filter](#combining-a-filter-with-a-script-filter)<br>
8\. [Limitations](#limitations)
<!-- /toc -->

## Introduction

[`ResourceLoader.get_cached_paths()`](01-feature-resource-paths-retrieval) returns the paths of every cached resource. A script that needs only some of them pays for all of them: every path is copied, and in C# every path is converted to a `string`. A filter by class is not possible in the script at all without fetching every resource with `get_cached_ref()`.

Three methods filter the cache in C++ instead and copy only the matching paths:

- `get_cached_paths_for_type(type, exact = false)`: by class, native or script class.
- `get_cached_paths_with_extension(extension)`: by file extension.
- `get_cached_paths_in_directory(directory, recursive = true)`: by directory.

Each takes the cache lock once, walks the cache once and skips resources that are being freed, like `get_cached_paths()`.

## References

- [Class-ResourceLoader](Class-ResourceLoader)
- Issue: [#37](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/37)
- Checks: [`37-feature-cached-paths-filters/`](https://github.com/TruelyMostWanted/godot-custom-build-project/tree/main/godot-project/37-feature-cached-paths-filters) in godot-custom-build-project

## What is not covered

- No combined filters in one call (for example type *and* directory). Call one filter and filter its (much smaller) result further in your script.
- No sorting. The order is unspecified, like `get_cached_paths()`.
- Paths only. Use `get_cached_ref()` to get a resource for a path.

## Filtering by type

`get_cached_paths_for_type()` returns the resources whose class is `type` or inherits from it. `type` can be a native class (including GDExtension classes) or a global script class (`class_name` in GDScript, `[GlobalClass]` in C#). A resource matches a script class if its script or one of its base scripts has that name.

With `exact = true`, only the most derived named class matches: the first global class name on the resource's script chain, otherwise the native class. A `class_name Widget extends Resource` resource matches `Widget` exactly, but not `Resource` exactly.

**GDScript**
```gdscript
# Every Texture2D, including GradientTexture1D, ImageTexture, ...
var textures := ResourceLoader.get_cached_paths_for_type(&"Texture2D")
# Only resources that are exactly a StyleBoxFlat.
var flat := ResourceLoader.get_cached_paths_for_type(&"StyleBoxFlat", true)
# A script class (class_name Widget).
var widgets := ResourceLoader.get_cached_paths_for_type(&"Widget")
```

**C#**
```csharp
string[] textures = ResourceLoader.GetCachedPathsForType("Texture2D");
string[] flat = ResourceLoader.GetCachedPathsForType("StyleBoxFlat", true);
string[] widgets = ResourceLoader.GetCachedPathsForType("Widget");
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/resource_loader.hpp>

using namespace godot;

ResourceLoader *loader = ResourceLoader::get_singleton();
PackedStringArray textures = loader->get_cached_paths_for_type("Texture2D");
PackedStringArray flat = loader->get_cached_paths_for_type("StyleBoxFlat", true);
```

An unknown class name returns an empty array without an error.

## Filtering by extension

`get_cached_paths_with_extension()` compares the extension case-insensitively; a leading dot is optional (`"tscn"` or `".tscn"`). Built-in sub-resources such as `res://level.tscn::StyleBoxFlat_abc12` count as the extension of their file. An empty extension returns the paths without an extension.

**GDScript**
```gdscript
var scenes := ResourceLoader.get_cached_paths_with_extension("tscn")
```

**C#**
```csharp
string[] scenes = ResourceLoader.GetCachedPathsWithExtension("tscn");
```

**C++ (GDExtension)**
```cpp
PackedStringArray scenes = ResourceLoader::get_singleton()->get_cached_paths_with_extension("tscn");
```

## Filtering by directory

`get_cached_paths_in_directory()` returns the resources below `directory`. A missing trailing slash is added, so `"res://levels"` matches `res://levels/a.tres` but not `res://levels2/a.tres`. The match is a case-sensitive string prefix and works with any path prefix (`res://`, `user://` or a prefix of the [PathPrefixServer](03-feature-path-prefix-server)).

With `recursive = false`, only resources directly in the directory are returned. Built-in sub-resources belong to the directory of their file.

**GDScript**
```gdscript
var level := ResourceLoader.get_cached_paths_in_directory("res://levels/")
var top_only := ResourceLoader.get_cached_paths_in_directory("res://levels/", false)
```

**C#**
```csharp
string[] level = ResourceLoader.GetCachedPathsInDirectory("res://levels/");
string[] topOnly = ResourceLoader.GetCachedPathsInDirectory("res://levels/", false);
```

**C++ (GDExtension)**
```cpp
ResourceLoader *loader = ResourceLoader::get_singleton();
PackedStringArray level = loader->get_cached_paths_in_directory("res://levels/");
PackedStringArray top_only = loader->get_cached_paths_in_directory("res://levels/", false);
```

## Combining a filter with a script filter

Use the most selective filter first, then filter its result in the script.

**GDScript**
```gdscript
var level_textures := ResourceLoader.get_cached_paths_in_directory("res://levels/forest/").filter(
		func(p): return ResourceLoader.get_cached_ref(p) is Texture2D)
```

**C#**
```csharp
using System.Linq;

var levelTextures = ResourceLoader.GetCachedPathsInDirectory("res://levels/forest/")
    .Where(p => ResourceLoader.GetCachedRef(p) is Texture2D);
```

**C++ (GDExtension)**
```cpp
ResourceLoader *loader = ResourceLoader::get_singleton();
PackedStringArray level_textures;
for (const String &path : loader->get_cached_paths_in_directory("res://levels/forest/")) {
	if (Object::cast_to<Texture2D>(loader->get_cached_ref(path).ptr())) {
		level_textures.push_back(path);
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
- Each call still walks every cached entry under the cache lock; only the copy is limited to the matches. Measured with 10,000 cached paths and 100 matches on a desktop PC (one call, editor build):

  | Filter | GDScript | `get_cached_paths()` + GDScript filter | C# | `GetCachedPaths()` + C# filter |
  |---|---|---|---|---|
  | type | 0.16 ms | 12.3 ms (with `get_cached_ref()`) | 0.31 ms | 24.1 ms (with `GetCachedRef()`) |
  | extension | 0.39 ms | 3.1 ms | 0.54 ms | 5.8 ms |
  | directory | 0.08 ms | 1.9 ms | 0.20 ms | 3.6 ms |

  Other threads that load resources wait at most for one walk of the cache.
- The class check reads data the script has already cached (global class name, base script); no script code runs during the call.
- Resources without a path and resources loaded with `CACHE_MODE_IGNORE` are not in the cache and are never returned.
