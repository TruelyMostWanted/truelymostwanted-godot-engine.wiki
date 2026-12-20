# Resource database

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#9](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/9) [!62](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/62)

Load items, enemies or level data once and find them later by a short key, a type or a pattern, without keeping them alive in a scene. `ResourceDatabase` is a singleton that holds strong references to the resources it loaded; a `Preloads` resource names what to load.

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Preload the items of the game](#preload-the-items-of-the-game)<br>
3\. [Preload at startup](#preload-at-startup)<br>
4\. [Find resources by pattern and type](#find-resources-by-pattern-and-type)<br>
5\. [Free the resources of a level](#free-the-resources-of-a-level)<br>
6\. [Further](#further)<br>
&emsp;6.1\. [Platforms](#platforms)<br>
&emsp;6.2\. [Limitations](#limitations)<br>
&emsp;6.3\. [Related](#related)
<!-- /toc -->

## How it works

Godot's resource cache forgets a resource as soon as nothing references it, and `ResourcePreloader` is a node that goes away with its scene. The database keeps what it loaded until you remove it. A `Preloads` lists direct references, paths and [file manifests](File-Manifests), plus keys such as `hero_sword` for paths. While a resource is stored, `load()` of its path returns the stored instance. Patterns are case-insensitive, and `%` stands for any text: `items/%`, `%.tres`, `%sword%`.

Full API: [ResourceDatabase](Class-ResourceDatabase), [Preloads](Class-Preloads).

## Preload the items of the game

A `Preloads` can be saved as a `.tres` and edited in the Inspector: resources, paths, manifests and keys.

![Inspector of a Preloads with two paths](images/Resource-Database/insp-preload-list.png)

`preload_from()` loads on its own thread by default and emits `preload_finished` on the main thread.

**GDScript**
```gdscript
func _ready() -> void:
	var armor := FilesManifest.new()
	armor.folder_paths = PackedStringArray(["res://resource-database/resources/armor"])
	armor.extensions = PackedStringArray(["tres"])

	var list := Preloads.new()
	list.paths = PackedStringArray(["res://resource-database/resources/items/sword.tres", "res://resource-database/resources/items/shield.tres"])
	list.manifests = [armor]
	list.keys = { "hero_sword": "res://resource-database/resources/items/sword.tres" }

	ResourceDatabase.preload_finished.connect(_on_preload_finished)
	ResourceDatabase.preload_from(list)

func _on_preload_finished(_list: Preloads, error: Error) -> void:
	var sword := ResourceDatabase.get_resource("hero_sword") as Item
```

**C#**
```csharp
public override void _Ready()
{
    var armor = new FilesManifest { FolderPaths = ["res://resource-database/resources/armor"], Extensions = ["tres"] };
    var list = new Preloads
    {
        Paths = ["res://resource-database/resources/items/sword.tres", "res://resource-database/resources/items/shield.tres"],
        Manifests = [armor],
        Keys = new Godot.Collections.Dictionary<string, string> { { "hero_sword", "res://resource-database/resources/items/sword.tres" } },
    };
    ResourceDatabase.Singleton.PreloadFinished += (preloadList, error) =>
    {
        var sword = (Item)ResourceDatabase.GetResource("hero_sword");
    };
    ResourceDatabase.PreloadFrom(list);
}
```

**C++ (GDExtension)**
```cpp
void Game::_ready() {
	Ref<Preloads> list;
	list.instantiate();
	list->set_paths(PackedStringArray({ "res://resource-database/resources/items/sword.tres", "res://resource-database/resources/items/shield.tres" }));
	TypedDictionary<String, String> keys;
	keys["hero_sword"] = "res://resource-database/resources/items/sword.tres";
	list->set_keys(keys);

	ResourceDatabase *database = ResourceDatabase::get_singleton();
	database->connect("preload_finished", callable_mp(this, &Game::on_preload_finished));
	database->preload_from(list);
}
```

A key that is not a path, such as `hero_sword`, is known only to the database: `get_resource()` finds it, `load()` doesn't.

## Preload at startup

Save the `Preloads` as `.tres` and add its path to the project setting `filesystem/resources/preloads`. These lists load before the autoloads are created, so every script can call `get_resource()` right away. The editor doesn't preload them.

## Find resources by pattern and type

The type may be a native class or a `class_name`; subclasses match.

**GDScript**
```gdscript
var swords := ResourceDatabase.find_resources("%sword%", "Item")
var item_keys := ResourceDatabase.find_keys("%items/%")
if ResourceDatabase.add_resource_if_missing("player/stats", Stats.new()):
	print("stored")
```

**C#**
```csharp
var swords = ResourceDatabase.FindResources("%sword%", "Item");
string[] itemKeys = ResourceDatabase.FindKeys("%items/%");
if (ResourceDatabase.AddResourceIfMissing("player/stats", new Stats()))
{
    GD.Print("stored");
}
```

**C++ (GDExtension)**
```cpp
ResourceDatabase *database = ResourceDatabase::get_singleton();
TypedArray<Resource> swords = database->find_resources("%sword%", "Item");
PackedStringArray item_keys = database->find_keys("%items/%");
```

## Free the resources of a level

Everything stored stays in memory until you remove it.

**GDScript**
```gdscript
ResourceDatabase.remove_matching("res://levels/level1/%")
```

**C#**
```csharp
ResourceDatabase.RemoveMatching("res://levels/level1/%");
```

**C++ (GDExtension)**
```cpp
ResourceDatabase::get_singleton()->remove_matching("res://levels/level1/%");
```

`clear()` removes everything. `load(path, "", ResourceLoader.CACHE_MODE_REPLACE)` reloads a stored resource in place.

## Further

### Platforms

All platforms. In the default single-threaded Web export, `preload_from()` loads synchronously and blocks; files come from the PCK and `user://`. On Android, iOS and the Web, keep the lists small: everything stored stays in memory.

### Limitations

- The database is not saved; resources are saved by their own paths.
- Patterns know only `%`.

### Related

- [File Manifests](File-Manifests), [Load Results](Load-Results).
- Test project: [`resource-database`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/resource-database)

Issue: #9
