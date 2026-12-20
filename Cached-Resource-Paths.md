# Cached resource paths

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#1](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1) [#37](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/37) [#235](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/235) [!41](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/41) [!52](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/52) [!236](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/236) and 2 more

See which resources are loaded right now: for a debug overlay, a check that a level's textures were preloaded, or a memory report. `ResourceLoader` lists the paths of all cached resources and filters them by type, extension or folder.

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Count the loaded resources](#count-the-loaded-resources)<br>
3\. [List the loaded textures of a level](#list-the-loaded-textures-of-a-level)<br>
4\. [Count and filter by kind](#count-and-filter-by-kind)<br>
5\. [Further](#further)<br>
&emsp;5.1\. [Reference](#reference)<br>
&emsp;5.2\. [Platforms](#platforms)<br>
&emsp;5.3\. [Limitations](#limitations)
<!-- /toc -->

## How it works

Godot keeps a loaded resource in its cache as long as something references it. `get_cached_paths()` returns a snapshot of the cache's paths. The filter methods `get_cached_paths_for_type()`, `get_cached_paths_with_extension()` and `get_cached_paths_in_directory()` run in C++ and copy only the matches, which is much faster than filtering the full list in a script. Built-in sub-resources are listed too (`res://level.tscn::StyleBoxFlat_abc12`).

Full API: [ResourceLoader](Class-ResourceLoader).

## Count the loaded resources

**GDScript**
```gdscript
var files := Array(ResourceLoader.get_cached_paths()).filter(func(p: String) -> bool: return not p.contains("::"))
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

![Editor Output panel: 8 resources and 1 scene loaded, the two forest textures, imported and own-file counts, per-class counts](images/Cached-Resource-Paths/cached-counts.png)

## List the loaded textures of a level

Start with the most selective filter in C++, then check the rest in your code.

**GDScript**
```gdscript
var textures := Array(ResourceLoader.get_cached_paths_in_directory("res://levels/forest/")).filter(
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

## Count and filter by kind

Every list has a count that builds no array: `get_cached_count()`, `get_cached_count_for_type()`, `get_cached_count_with_extension()` and `get_cached_count_in_directory()`. All lists and counts take `kinds`, bit flags of `ResourceLoader.CachedResourceKind`:

| Kind | Resources |
|---|---|
| `CACHED_RESOURCE_KIND_FILE` | in their own file, not imported (`.tres`, `.tscn`, `.res`, …) |
| `CACHED_RESOURCE_KIND_IMPORTED` | loaded through an importer (textures, sounds, fonts) |
| `CACHED_RESOURCE_KIND_BUILT_IN` | built-in sub-resources (`res://level.tscn::StyleBoxFlat_abc12`) |
| `CACHED_RESOURCE_KIND_ALL` | all of them (the default) |

`get_cached_resources_for_type()` returns the resources themselves instead of their paths, and `get_cached_type_counts()` counts the cached resources per class (the `class_name` of a script, otherwise the native class).

**GDScript**
```gdscript
var imported := ResourceLoader.get_cached_count(ResourceLoader.CACHED_RESOURCE_KIND_IMPORTED)
var own_files := ResourceLoader.get_cached_count(ResourceLoader.CACHED_RESOURCE_KIND_FILE)
print("Imported: %d, own files: %d" % [imported, own_files])

# Scenes and resources of the level, without the imported textures:
var level := ResourceLoader.get_cached_paths_in_directory("res://levels/forest/", true,
		ResourceLoader.CACHED_RESOURCE_KIND_FILE | ResourceLoader.CACHED_RESOURCE_KIND_BUILT_IN)

for type in ResourceLoader.get_cached_type_counts():
	print(type, ": ", ResourceLoader.get_cached_type_counts()[type])
```

**C#**
```csharp
int imported = ResourceLoader.GetCachedCount(ResourceLoader.CachedResourceKind.Imported);
int ownFiles = ResourceLoader.GetCachedCount(ResourceLoader.CachedResourceKind.File);
GD.Print($"Imported: {imported}, own files: {ownFiles}");

string[] level = ResourceLoader.GetCachedPathsInDirectory("res://levels/forest/", true,
    ResourceLoader.CachedResourceKind.File | ResourceLoader.CachedResourceKind.BuiltIn);

foreach (var (type, count) in ResourceLoader.GetCachedTypeCounts())
{
    GD.Print(type, ": ", count);
}
```

**C++ (GDExtension)**
```cpp
ResourceLoader *loader = ResourceLoader::get_singleton();
int64_t imported = loader->get_cached_count(ResourceLoader::CACHED_RESOURCE_KIND_IMPORTED);
PackedStringArray level = loader->get_cached_paths_in_directory("res://levels/forest/", true,
        BitField<ResourceLoader::CachedResourceKind>(ResourceLoader::CACHED_RESOURCE_KIND_FILE | ResourceLoader::CACHED_RESOURCE_KIND_BUILT_IN));
Dictionary counts = loader->get_cached_type_counts();
```

In C#, an array from `GetCachedResourcesForType()` keeps its resources in the cache while it exists; call `Clear()` on it when done. Don't `Dispose()` the resources: the C# wrappers are shared with the rest of your code.

## Further

### Reference

| Call | Does |
|---|---|
| `get_cached_paths()` | All cached paths. |
| `get_cached_paths_for_type(type, exact_type)` | Paths of a class; `exact_type` skips subclasses. |
| `get_cached_paths_with_extension(extension)` | Paths with an extension. |
| `get_cached_paths_in_directory(directory, recursive)` | Paths below a folder. |
| `get_cached_ref(path)` | The cached resource, or `null`. |

### Platforms

All platforms, including the single-threaded Web export. No file access is involved, with one exception: in an exported project, a filter by kind that has to tell imported resources from own files checks whether the resource's `.import` file exists (the editor knows it without a check).

### Limitations

- The result is a snapshot; other threads may load or free resources right after the call.
- Don't call it every frame: with 10,000 cached resources, `get_cached_paths()` took about 0.5 ms from GDScript and 3 ms from C#. A filter with 100 matches took 0.08 to 0.4 ms.
- Resources without a path and resources loaded with `CACHE_MODE_IGNORE` are not in the cache.

Issues: #1, #37
