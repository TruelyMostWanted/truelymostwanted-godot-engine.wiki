# Cached resource paths

Godot keeps every loaded resource in a cache as long as something references it. `ResourceLoader.get_cached_paths()` returns the paths of all cached resources, for tools, debug overlays, preload checks and memory diagnostics. Three filter methods work in C++ and copy only the matching paths, which is cheaper than filtering in a script (especially in C#, where every path is converted to a `string`).

<!-- toc -->
**Contents**

1\. [Quick start](#quick-start)<br>
2\. [Reference](#reference)<br>
3\. [Platforms](#platforms)<br>
4\. [Limitations](#limitations)
<!-- /toc -->

## Quick start

**GDScript**
```gdscript
var paths: PackedStringArray = ResourceLoader.get_cached_paths()
print("%d resources are cached" % paths.size())

var textures := ResourceLoader.get_cached_paths_for_type(&"Texture2D")
var scenes := ResourceLoader.get_cached_paths_with_extension("tscn")
var level := ResourceLoader.get_cached_paths_in_directory("res://levels/")
```

**C#**
```csharp
string[] paths = ResourceLoader.GetCachedPaths();
GD.Print($"{paths.Length} resources are cached");

string[] textures = ResourceLoader.GetCachedPathsForType("Texture2D");
string[] scenes = ResourceLoader.GetCachedPathsWithExtension("tscn");
string[] level = ResourceLoader.GetCachedPathsInDirectory("res://levels/");
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/resource_loader.hpp>
using namespace godot;

ResourceLoader *loader = ResourceLoader::get_singleton();
PackedStringArray paths = loader->get_cached_paths();
PackedStringArray textures = loader->get_cached_paths_for_type("Texture2D");
PackedStringArray scenes = loader->get_cached_paths_with_extension("tscn");
PackedStringArray level = loader->get_cached_paths_in_directory("res://levels/");
```

## Reference

| Method | Returns |
|---|---|
| `get_cached_paths()` | All cached paths, in no particular order (a snapshot). |
| `get_cached_paths_for_type(type, exact_type = false)` | Resources whose class is `type` or inherits it; a native class (also GDExtension) or a global script class. |
| `get_cached_paths_with_extension(extension)` | Case-insensitive; a leading dot is optional. An empty extension returns paths without an extension. |
| `get_cached_paths_in_directory(directory, recursive = true)` | Resources below `directory` (a trailing slash is added; case-sensitive prefix match; works with any path prefix). |
| `get_cached_ref(path)` | The resource for a path, or `null` if it was freed. |

- `exact_type = true`: only the most derived named class matches (the first global class name on the script chain, otherwise the native class). `class_name Widget extends Resource` matches `Widget` exactly, but not `Resource`.
- An unknown class name returns an empty array without an error.
- Built-in sub-resources (`res://level.tscn::StyleBoxFlat_abc12`) are also returned; they count as the extension and directory of their file. Skip them with `p.contains("::")`.
- Combine filters in your script: use the most selective one first.

```gdscript
var files := ResourceLoader.get_cached_paths().filter(func(p): return not p.contains("::"))
var level_textures := ResourceLoader.get_cached_paths_in_directory("res://levels/forest/").filter(
		func(p): return ResourceLoader.get_cached_ref(p) is Texture2D)
```

```csharp
using System.Linq;
var levelTextures = ResourceLoader.GetCachedPathsInDirectory("res://levels/forest/")
    .Where(p => ResourceLoader.GetCachedRef(p) is Texture2D);
```

```cpp
for (const String &path : loader->get_cached_paths_in_directory("res://levels/forest/")) {
	if (Object::cast_to<Texture2D>(loader->get_cached_ref(path).ptr())) {
		level_textures.push_back(path);
	}
}
```

## Platforms

| Platform | Works | Notes |
|---|---|---|
| Windows, Linux, macOS, Android, iOS | ✔ | |
| Web | ✔ | Works in the single-threaded export; no file access is involved. |

## Limitations

- The result is a snapshot; threads that load or free resources can change the cache right after the call.
- Paths are copied while the cache is locked. With 10,000 cached resources, `get_cached_paths()` took about 0.5 ms from GDScript and 3 ms from C#. Do not call it every frame. Each filter still walks every entry; only the copy is limited to the matches. Measured with 10,000 cached paths and 100 matches (one call, editor build):

  | Filter | GDScript | `get_cached_paths()` + GDScript filter | C# | `GetCachedPaths()` + C# filter |
  |---|---|---|---|---|
  | type | 0.16 ms | 12.3 ms (with `get_cached_ref()`) | 0.31 ms | 24.1 ms (with `GetCachedRef()`) |
  | extension | 0.39 ms | 3.1 ms | 0.54 ms | 5.8 ms |
  | directory | 0.08 ms | 1.9 ms | 0.20 ms | 3.6 ms |

- Resources without a path and resources loaded with `CACHE_MODE_IGNORE` are not in the cache.
- No combined filters in one call, no sorting, paths only.

Classes: [ResourceLoader](Class-ResourceLoader). Path prefixes: [Path-Prefixes](Path-Prefixes).
Issue: #1, #37
