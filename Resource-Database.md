# Resource database

`ResourceCache` only keeps raw pointers, and `ResourcePreloader` is a node that disappears with its scene. `ResourceDatabase` is a singleton that loads resources once, holds strong references and finds them again by path, key, type or pattern. A `PreloadList` resource names what to load: direct references, paths and [file manifests](File-Manifests), plus optional keys. While a resource is stored, `ResourceLoader.load()` of its path returns the stored instance.

Full API: [ResourceDatabase](Class-ResourceDatabase), [PreloadList](Class-PreloadList), [FilesManifest](Class-FilesManifest).

<!-- toc -->
**Contents**

1\. [Find resources by key](#find-resources-by-key)<br>
2\. [Query with patterns](#query-with-patterns)<br>
3\. [Platforms](#platforms)<br>
4\. [Limitations](#limitations)
<!-- /toc -->

## Find resources by key

`preload_from_list(list, use_threads = true)` loads everything the list names. With threads, loading runs on its own thread and the call returns at once; `preload_finished(list, error)` is emitted on the main thread either way.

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
ResourceDatabase.preload_from_list(list)

var sword: Item = ResourceDatabase.get_resource("hero_sword")
var swords := ResourceDatabase.find_resources("%sword%", "Item")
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
ResourceDatabase.Singleton.PreloadFinished += (preloadList, error) => GD.Print("Preloaded: ", error);
ResourceDatabase.PreloadFromList(list);

var sword = ResourceDatabase.GetResource("hero_sword");
var swords = ResourceDatabase.FindResources("%sword%", "Item");
string[] keys = ResourceDatabase.FindKeys("items/%");
```

**C++ (GDExtension)**
```cpp
Ref<PreloadList> list;
list.instantiate();
list->set_paths(PackedStringArray({ "res://items/sword.tres", "res://items/shield.tres" }));
TypedDictionary<String, String> keys;
keys["hero_sword"] = "res://items/sword.tres";
list->set_keys(keys);
ResourceDatabase::get_singleton()->preload_from_list(list);

Ref<Resource> sword = ResourceDatabase::get_singleton()->get_resource("hero_sword");
TypedArray<Resource> swords = ResourceDatabase::get_singleton()->find_resources("%sword%", "Item");
```

## Query with patterns

- Patterns are case-insensitive, `%` matches any run of characters: `items/sword` (exact), `items/%` (prefix), `%.tres` (suffix), `%sword%` (contains). A pattern matches the path or any key of an entry.
- The type is a native class or a script `class_name` (C#: `[GlobalClass]`); inherited classes match.
- A key that is not a path (`hero_sword`) is only known to the database: `ResourceDatabase.get_resource()` finds it, `ResourceLoader.load()` does not.

```gdscript
if ResourceDatabase.add_resource_if_missing("player/stats", Stats.new()):
	print("stored")
ResourceDatabase.remove_matching("res://levels/level1/%")
```
```csharp
if (ResourceDatabase.AddResourceIfMissing("player/stats", new Stats()))
    GD.Print("stored");
ResourceDatabase.RemoveMatching("res://levels/level1/%");
```
```cpp
Ref<Resource> stats;
stats.instantiate();
ResourceDatabase::get_singleton()->add_resource("player/stats", stats);
ResourceDatabase::get_singleton()->remove_matching("res://levels/level1/%");
```

**Preload at startup:** save a `PreloadList` and add its path to the project setting `filesystem/resources/preload_lists`. The lists are preloaded synchronously at game start, before the autoloads are created (not in the editor). The database is emptied at shutdown before scripts and servers stop.

**Memory:** everything stored stays until `remove_matching()` or `clear()`, so preload small or frequently used resources. `ResourceLoader.CACHE_MODE_REPLACE` reloads a stored resource in place; `CACHE_MODE_IGNORE` returns a new instance and leaves the database unchanged.

## Platforms

- **Windows, Linux, macOS**: Threaded preload on its own thread.
- **Android, iOS**: Everything stored stays resident: keep lists small.
- **Web (default, single-threaded)**: `use_threads` falls back to synchronous loading (the call blocks). Files only from the PCK and `user://`. Memory is tight.
- **Web (threaded export)**: Threaded preload like desktop.

## Limitations

- The database is not saved to disk; resources are saved by their own paths.
- Patterns use `%` only, no SQL.
- All methods can be called from any thread; `preload_finished` is emitted on the main thread.

Issue: #9
