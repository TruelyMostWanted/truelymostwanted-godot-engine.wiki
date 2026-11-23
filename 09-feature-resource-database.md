# Keeping resources in memory with ResourceDatabase

<!-- toc -->
**Contents**

1\. [Introduction](#introduction)<br>
2\. [References](#references)<br>
3\. [What is not covered](#what-is-not-covered)<br>
4\. [Preloading a list](#preloading-a-list)<br>
5\. [Finding resources](#finding-resources)<br>
6\. [Storing your own resources](#storing-your-own-resources)<br>
7\. [Preloading at startup](#preloading-at-startup)<br>
8\. [Memory and removal](#memory-and-removal)<br>
9\. [Limitations](#limitations)
<!-- /toc -->

## Introduction

`ResourceCache` only keeps raw pointers: a resource leaves it as soon as nothing references it, and `ResourcePreloader` is a node that disappears with its scene. `ResourceDatabase` is a singleton that loads resources once, holds strong references to them and finds them again by path, by key, by type or by a pattern. A `PreloadList` resource names what to load: direct references, paths and [file manifests](07-feature-files-manifest), plus optional keys.

While a resource is stored, `ResourceLoader.load()` of its path returns the stored instance without reading the disk again.

## References

- [Class-ResourceDatabase](Class-ResourceDatabase), [Class-PreloadList](Class-PreloadList), [Class-FilesManifest](Class-FilesManifest)
- Issue: [#9](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/9)
- Checks: [`09-feature-resource-database/`](https://github.com/TruelyMostWanted/godot-custom-build-project/tree/main/godot-project/09-feature-resource-database) in godot-custom-build-project

## What is not covered

- Saving the database to disk: resources are saved by their own paths.
- SQL or other query languages: patterns with `%` only.

## Preloading a list

`preload_list(list, use_threads = true)` loads everything the list names. With threads, the files load on their own thread and the call returns at once; `preload_finished(list, error)` is emitted on the main thread in both cases.

**GDScript**
```gdscript
var manifest := FilesManifest.new()
manifest.folder_paths = PackedStringArray(["res://items/armor"])
manifest.extensions = PackedStringArray(["tres"])

var list := PreloadList.new()
list.paths = PackedStringArray(["res://items/sword.tres", "res://items/shield.tres"])
list.manifests = [manifest]
list.keys = { "hero_sword": "res://items/sword.tres" }

ResourceDatabase.preload_finished.connect(func(_list, error): print("Preloaded: ", error_string(error)))
ResourceDatabase.preload_list(list)
```

**C#**
```csharp
var manifest = new FilesManifest
{
    FolderPaths = ["res://items/armor"],
    Extensions = ["tres"],
};
var list = new PreloadList
{
    Paths = ["res://items/sword.tres", "res://items/shield.tres"],
    Manifests = [manifest],
    Keys = new Godot.Collections.Dictionary<string, string> { { "hero_sword", "res://items/sword.tres" } },
};
ResourceDatabase.Singleton.PreloadFinished += (preloadList, error) => GD.Print("Preloaded: ", (Error)error);
ResourceDatabase.PreloadList(list);
```

**C++ (GDExtension)**
```cpp
Ref<PreloadList> list;
list.instantiate();
list->set_paths(PackedStringArray({ "res://items/sword.tres", "res://items/shield.tres" }));
TypedDictionary<String, String> keys;
keys["hero_sword"] = "res://items/sword.tres";
list->set_keys(keys);
ResourceDatabase::get_singleton()->preload_list(list);
```

Single files: `preload_path(path, key = "")` loads one path now.

## Finding resources

- `get_resource(key_or_path)` and `has_resource(key_or_path)`: by path (also `uid://`) or key. Keys that are not paths are case-sensitive.
- `select(pattern = "", type = "")` returns resources, `select_keys(pattern = "", type = "")` their paths or keys.
- Patterns are case-insensitive, `%` matches any run of characters: `items/sword` (exact), `items/%` (prefix), `%.tres` (suffix), `%sword%` (contains). A pattern matches the path or any key of an entry.
- The type is a native class or a script `class_name` (GDScript or C# `[GlobalClass]`); inherited classes match too.

**GDScript**
```gdscript
var sword: Item = ResourceDatabase.get_resource("hero_sword")
var swords := ResourceDatabase.select("%sword%", "Item")
var same := ResourceLoader.load("res://items/sword.tres") # the stored instance
```

**C#**
```csharp
var sword = ResourceDatabase.GetResource("hero_sword");
var swords = ResourceDatabase.Select("%sword%", "Item");
string[] keys = ResourceDatabase.SelectKeys("items/%");
```

**C++ (GDExtension)**
```cpp
Ref<Resource> sword = ResourceDatabase::get_singleton()->get_resource("hero_sword");
TypedArray<Resource> swords = ResourceDatabase::get_singleton()->select("%sword%", "Item");
```

A key that is not a path (`hero_sword`) is only known to the database: `ResourceDatabase.get_resource()` finds it, `ResourceLoader.load()` does not.

## Storing your own resources

`insert(key, resource)` stores or replaces; `insert_if_absent(key, resource)` stores only if the key is free and is atomic, so several threads can use it to create a resource only once.

**GDScript**
```gdscript
var stats := Stats.new()
if ResourceDatabase.insert_if_absent("player/stats", stats):
	print("stored")
```

**C#**
```csharp
if (ResourceDatabase.InsertIfAbsent("player/stats", new Stats()))
    GD.Print("stored");
```

**C++ (GDExtension)**
```cpp
Ref<Resource> stats;
stats.instantiate();
ResourceDatabase::get_singleton()->insert("player/stats", stats);
```

## Preloading at startup

Save a `PreloadList` as a resource and add its path to the project setting `filesystem/resources/preload_lists`. The lists are preloaded synchronously when the game starts, before the autoloads are created (not in the editor). At shutdown the database is emptied before scripts and servers stop.

## Memory and removal

Everything stored stays in memory until `remove(pattern)` (returns the number of removed entries) or `clear()`. Preload small or frequently used resources. `get_memory_usage()` estimates the bytes of the stored properties; video memory (textures, meshes) is not counted.

**GDScript**
```gdscript
print(ResourceDatabase.get_memory_usage())
ResourceDatabase.remove("res://levels/level1/%")
```

**C#**
```csharp
GD.Print(ResourceDatabase.GetMemoryUsage());
ResourceDatabase.Remove("res://levels/level1/%");
```

**C++ (GDExtension)**
```cpp
ResourceDatabase::get_singleton()->remove("res://levels/level1/%");
```

`ResourceLoader.CACHE_MODE_REPLACE` reloads a stored resource in place (the database sees the new data). `CACHE_MODE_IGNORE` returns a new instance and leaves the database unchanged.

## Limitations

| Platform | Works | Notes |
|---|---|---|
| Windows, Linux, macOS | ✔ | Threaded preload on its own thread. |
| Android, iOS | ✔ | Threaded preload. Everything stored stays resident: keep lists small. |
| Web (default, single-threaded) | ✔ | `use_threads` falls back to synchronous loading (the call blocks). Files only from the PCK and `user://`. Memory is tight. |
| Web (threaded export) | ✔ | Threaded preload like desktop. |

- All methods can be called from any thread; `preload_finished` is emitted on the main thread.
- `get_memory_usage()` is an estimate.
