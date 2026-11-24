# Cached resource paths

See which resources are loaded right now: for a debug overlay, a check that a level's textures were preloaded, or a memory report. `ResourceLoader` lists the paths of all cached resources and filters them by type, extension or folder.

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Count the loaded resources](#count-the-loaded-resources)<br>
3\. [List the loaded textures of a level](#list-the-loaded-textures-of-a-level)<br>
4\. [Reference](#reference)<br>
5\. [Platforms](#platforms)<br>
6\. [Limitations](#limitations)
<!-- /toc -->

## How it works

Godot keeps a loaded resource in its cache as long as something references it. `get_cached_paths()` returns a snapshot of the cache's paths. The filter methods `get_cached_paths_for_type()`, `get_cached_paths_with_extension()` and `get_cached_paths_in_directory()` run in C++ and copy only the matches, which is much faster than filtering the full list in a script. Built-in sub-resources are listed too (`res://level.tscn::StyleBoxFlat_abc12`).

Full API: [ResourceLoader](Class-ResourceLoader).

## Count the loaded resources

**GDScript**
```gdscript
var files := ResourceLoader.get_cached_paths().filter(func(p: String) -> bool: return not p.contains("::"))
$Overlay.text = "%d resources loaded, %d scenes" % [files.size(), ResourceLoader.get_cached_paths_with_extension("tscn").size()]
```

**C#**
```csharp
using System.Linq;

int files = ResourceLoader.GetCachedPaths().Count(p => !p.Contains("::"));
int scenes = ResourceLoader.GetCachedPathsWithExtension("tscn").Length;
GetNode<Label>("Overlay").Text = $"{files} resources loaded, {scenes} scenes";
```

**C++ (GDExtension)**
```cpp
ResourceLoader *loader = ResourceLoader::get_singleton();
int files = 0;
for (const String &path : loader->get_cached_paths()) {
	if (!path.contains("::")) {
		files++;
	}
}
int scenes = loader->get_cached_paths_with_extension("tscn").size();
overlay->set_text(vformat("%d resources loaded, %d scenes", files, scenes));
```

## List the loaded textures of a level

Start with the most selective filter in C++, then check the rest in your code.

**GDScript**
```gdscript
var textures := ResourceLoader.get_cached_paths_in_directory("res://levels/forest/").filter(
		func(p: String) -> bool: return ResourceLoader.get_cached_ref(p) is Texture2D)
```

**C#**
```csharp
var textures = ResourceLoader.GetCachedPathsInDirectory("res://levels/forest/")
    .Where(p => ResourceLoader.GetCachedRef(p) is Texture2D)
    .ToArray();
```

**C++ (GDExtension)**
```cpp
PackedStringArray textures;
for (const String &path : loader->get_cached_paths_in_directory("res://levels/forest/")) {
	if (Object::cast_to<Texture2D>(loader->get_cached_ref(path).ptr())) {
		textures.push_back(path);
	}
}
```

`get_cached_paths_for_type(&"Texture2D")` lists all textures of every folder. With `exact_type = true` it matches only the most derived class, for example your `class_name Widget` but not its base `Resource`.

## Reference

| Call | Does |
|---|---|
| `get_cached_paths()` | All cached paths. |
| `get_cached_paths_for_type(type, exact_type)` | Paths of a class; `exact_type` skips subclasses. |
| `get_cached_paths_with_extension(extension)` | Paths with an extension. |
| `get_cached_paths_in_directory(directory, recursive)` | Paths below a folder. |
| `get_cached_ref(path)` | The cached resource, or `null`. |

## Platforms

All platforms, including the single-threaded Web export. No file access is involved.

## Limitations

- The result is a snapshot; other threads may load or free resources right after the call.
- Don't call it every frame: with 10,000 cached resources, `get_cached_paths()` took about 0.5 ms from GDScript and 3 ms from C#. A filter with 100 matches took 0.08 to 0.4 ms.
- Resources without a path and resources loaded with `CACHE_MODE_IGNORE` are not in the cache.

Issues: #1, #37
