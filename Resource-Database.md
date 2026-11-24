# Resource database

`ResourceCache` only keeps raw pointers, and `ResourcePreloader` is a node that disappears with its scene. `ResourceDatabase` is a singleton that loads resources once, holds strong references and finds them again by path, key, type or pattern. A `PreloadList` resource names what to load: direct references, paths and [file manifests](File-Manifests), plus optional keys. While a resource is stored, `ResourceLoader.load()` of its path returns the stored instance.

<!-- toc -->
**Contents**

1\. [Quick start](#quick-start)<br>
2\. [Reference](#reference)<br>
3\. [Platforms](#platforms)<br>
4\. [Limitations](#limitations)
<!-- /toc -->

## Quick start

`preload_list(list, use_threads = true)` loads everything the list names. With threads, loading runs on its own thread and the call returns at once; `preload_finished(list, error)` is emitted on the main thread either way.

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

var sword: Item = ResourceDatabase.get_resource("hero_sword")
var swords := ResourceDatabase.select("%sword%", "Item")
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

var sword = ResourceDatabase.GetResource("hero_sword");
var swords = ResourceDatabase.Select("%sword%", "Item");
string[] keys = ResourceDatabase.SelectKeys("items/%");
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

Ref<Resource> sword = ResourceDatabase::get_singleton()->get_resource("hero_sword");
TypedArray<Resource> swords = ResourceDatabase::get_singleton()->select("%sword%", "Item");
```

## Reference

| Method | Purpose |
|---|---|
| `preload_list(list, use_threads = true)` / `preload_path(path, key = "")` | Load a list or one path now. |
| `get_resource(key_or_path)` / `has_resource(key_or_path)` | Find by path (also `uid://`) or key. Keys that are not paths are case-sensitive. |
| `select(pattern = "", type = "")` / `select_keys(pattern = "", type = "")` | Resources, or their paths or keys. |
| `insert(key, resource)` | Store or replace. |
| `insert_if_absent(key, resource)` | Store only if the key is free; atomic, so several threads can create a resource once. |
| `remove(pattern)` / `clear()` | Remove entries (`remove()` returns the count). |
| `get_memory_usage()` | Estimated bytes of stored properties; video memory is not counted. |

- Patterns are case-insensitive, `%` matches any run of characters: `items/sword` (exact), `items/%` (prefix), `%.tres` (suffix), `%sword%` (contains). A pattern matches the path or any key of an entry.
- The type is a native class or a script `class_name` (C#: `[GlobalClass]`); inherited classes match.
- A key that is not a path (`hero_sword`) is only known to the database: `ResourceDatabase.get_resource()` finds it, `ResourceLoader.load()` does not.

```gdscript
if ResourceDatabase.insert_if_absent("player/stats", Stats.new()):
	print("stored")
ResourceDatabase.remove("res://levels/level1/%")
```
```csharp
if (ResourceDatabase.InsertIfAbsent("player/stats", new Stats()))
    GD.Print("stored");
ResourceDatabase.Remove("res://levels/level1/%");
```
```cpp
Ref<Resource> stats;
stats.instantiate();
ResourceDatabase::get_singleton()->insert("player/stats", stats);
ResourceDatabase::get_singleton()->remove("res://levels/level1/%");
```

**Preload at startup:** save a `PreloadList` and add its path to the project setting `filesystem/resources/preload_lists`. The lists are preloaded synchronously at game start, before the autoloads are created (not in the editor). The database is emptied at shutdown before scripts and servers stop.

**Memory:** everything stored stays until `remove()` or `clear()`, so preload small or frequently used resources. `ResourceLoader.CACHE_MODE_REPLACE` reloads a stored resource in place; `CACHE_MODE_IGNORE` returns a new instance and leaves the database unchanged.

## Platforms

| Platform | Works | Notes |
|---|---|---|
| Windows, Linux, macOS | ✔ | Threaded preload on its own thread. |
| Android, iOS | ✔ | Everything stored stays resident: keep lists small. |
| Web (default, single-threaded) | ✔ | `use_threads` falls back to synchronous loading (the call blocks). Files only from the PCK and `user://`. Memory is tight. |
| Web (threaded export) | ✔ | Threaded preload like desktop. |

## Limitations

- The database is not saved to disk; resources are saved by their own paths.
- Patterns use `%` only, no SQL.
- All methods can be called from any thread; `preload_finished` is emitted on the main thread.

Classes: [ResourceDatabase](Class-ResourceDatabase), [PreloadList](Class-PreloadList), [FilesManifest](Class-FilesManifest).
Issue: #9
