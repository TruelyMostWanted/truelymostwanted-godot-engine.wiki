# Resource paths

> [!IMPORTANT]
> **VERSION:** [0.2.0](Whats-New-0.2.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#367](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/367) [!371](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/371) [!373](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/373)

Every loaded resource knows the file it came from in `resource_path`, and the resource cache maps each path to at most one resource. Which instance you get back from `load()`, whether it keeps its path, and what happens when two resources want the same path depends on the cache mode, on `take_over_path()` and on the saver flags. This page shows the rules in one place. A custom loader and saver follow the same rules; their `_load()` and `_save()` keep Godot's integer arguments.

<!-- toc -->
**Contents**

1\. [Where you see the path](#where-you-see-the-path)<br>
2\. [Try it](#try-it)<br>
3\. [How it works](#how-it-works)<br>
4\. [Reload a resource that is already in use](#reload-a-resource-that-is-already-in-use)<br>
5\. [Load a private copy](#load-a-private-copy)<br>
6\. [Save to a new path and keep using it](#save-to-a-new-path-and-keep-using-it)<br>
7\. [Write a loader and a saver](#write-a-loader-and-a-saver)<br>
8\. [Reference](#reference)<br>
9\. [Further](#further)<br>
&emsp;9.1\. [Platforms](#platforms)<br>
&emsp;9.2\. [Limitations](#limitations)<br>
&emsp;9.3\. [Related](#related)
<!-- /toc -->

## Where you see the path

Every resource knows its file. Click a resource file in the FileSystem dock and open **Resource** at the bottom of the Inspector: **Path** is its `resource_path`. A resource that was never saved, or only lives inside a scene, has an empty path.

![Inspector filtered by path: music.tres, Resource group, Path res://editor_shots/audio2/music.tres](images/Resource-Paths/insp-resource-path.png)

## Try it

Create a scene with a single `Node`, attach the script below and run the scene (`F6`). It saves a resource, loads it in the three cache modes and prints what the path and the instance do.

1. **Scene > New Scene**, **Other Node > Node**, save it as `resource_paths_demo.tscn`.
2. Attach a new script `resource_paths_demo.gd` to the node and paste:

**GDScript**
```gdscript
extends Node

func _ready() -> void:
	# A resource file to play with.
	var stats := Resource.new()
	stats.resource_name = "stats"
	ResourceSaver.save(stats, "user://stats.tres")

	var a: Resource = load("user://stats.tres")
	var b: Resource = load("user://stats.tres")
	print("load twice:   same instance = ", a == b, ", path = ", a.resource_path)

	var copy: Resource = ResourceLoader.load("user://stats.tres", "", ResourceLoader.CACHE_MODE_IGNORE)
	print("IGNORE:       same instance = ", copy == a, ", path = ", copy.resource_path)
	print("              load() still returns the first: ", load("user://stats.tres") == a)

	var again: Resource = ResourceLoader.load("user://stats.tres", "", ResourceLoader.CACHE_MODE_REPLACE)
	print("REPLACE:      same instance = ", again == a)

	var profile := Resource.new()
	ResourceSaver.save(profile, "user://profile.tres")
	print("save:         path = '", profile.resource_path, "'")
	ResourceSaver.save(profile, "user://profile.tres", ResourceSaver.FLAG_CHANGE_PATH)
	print("CHANGE_PATH:  path = '", profile.resource_path, "'")
	profile.take_over_path("user://profile.tres")
	print("take over:    path = '", profile.resource_path, "', load() returns it: ", load("user://profile.tres") == profile)

	var other := Resource.new()
	other.take_over_path("user://profile.tres")
	print("another takes it: first path = '", profile.resource_path, "', other path = '", other.resource_path, "'")
```

**C#**
```csharp
using Godot;

public partial class ResourcePathsDemo : Node
{
    public override void _Ready()
    {
        var stats = new Resource { ResourceName = "stats" };
        ResourceSaver.Save(stats, "user://stats.tres");

        Resource a = GD.Load("user://stats.tres");
        Resource b = GD.Load("user://stats.tres");
        GD.Print("load twice:   same instance = ", a == b, ", path = ", a.ResourcePath);

        Resource copy = ResourceLoader.Load("user://stats.tres", "", ResourceLoader.CacheMode.Ignore);
        GD.Print("IGNORE:       same instance = ", copy == a, ", path = ", copy.ResourcePath);
        GD.Print("              load() still returns the first: ", GD.Load("user://stats.tres") == a);

        Resource again = ResourceLoader.Load("user://stats.tres", "", ResourceLoader.CacheMode.Replace);
        GD.Print("REPLACE:      same instance = ", again == a);

        var profile = new Resource();
        ResourceSaver.Save(profile, "user://profile.tres");
        GD.Print("save:         path = '", profile.ResourcePath, "'");
        ResourceSaver.Save(profile, "user://profile.tres", ResourceSaver.SaverFlags.ChangePath);
        GD.Print("CHANGE_PATH:  path = '", profile.ResourcePath, "'");
        profile.TakeOverPath("user://profile.tres");
        GD.Print("take over:    path = '", profile.ResourcePath, "', load() returns it: ", GD.Load("user://profile.tres") == profile);

        var other = new Resource();
        other.TakeOverPath("user://profile.tres");
        GD.Print("another takes it: first path = '", profile.ResourcePath, "', other path = '", other.ResourcePath, "'");
    }
}
```

Expected output (GDScript; C# prints `True` and `False` with a capital letter):

```text
load twice:   same instance = true, path = user://stats.tres
IGNORE:       same instance = false, path = user://stats.tres
              load() still returns the first: true
REPLACE:      same instance = true
save:         path = ''
CHANGE_PATH:  path = ''
take over:    path = 'user://profile.tres', load() returns it: true
another takes it: first path = '', other path = 'user://profile.tres'
```

Read the output against the [table below](#how-it-works): a plain `save()` leaves the path empty, `FLAG_CHANGE_PATH` only uses it while writing, and `take_over_path()` is what binds the resource to the file, taking it away from the previous holder.

## How it works

| Call | Returned instance | `resource_path` | In the cache |
|---|---|---|---|
| `load(path)` (`CACHE_MODE_REUSE`) | the cached one if the path is cached, otherwise a new one | set to the path | yes, the same instance is returned next time |
| `load(path, "", CACHE_MODE_REPLACE)` | the cached one, updated in place from the file; a new one if nothing is cached | kept / set | yes |
| `load(path, "", CACHE_MODE_IGNORE)` | always a new one | set to the path (only reported, `set_path_cache()`) | no, a cached instance for the path stays cached |
| `ResourceSaver.save(res, path)` | – | not changed | not changed |
| `ResourceSaver.save(res, path, FLAG_CHANGE_PATH)` | – | set to the path while the saver writes, then the previous path is restored | not changed after the save |
| `res.resource_path = path` | – | set, or an error if another resource holds the path (the resource then has no path) | yes |
| `res.take_over_path(path)` | – | set; the previous holder loses its path | yes |

Methods that read a file into an existing object, such as `TextDataFile.load()`, `LocalizationCatalog.load_from_file()` or `ConfigFile.load()`, never touch `resource_path` or the cache.

Full API: [ResourceLoader](Class-ResourceLoader), [ResourceFormatLoader](Class-ResourceFormatLoader), [ResourceSaver](Class-ResourceSaver).

## Reload a resource that is already in use

`CACHE_MODE_REPLACE` copies the file's data into the instance that is already loaded, so every node that uses it sees the change. Useful after a mod or a downloaded update rewrote the file.

**GDScript**
```gdscript
var stats: Resource = load("user://balance/stats.tres")
# ... the file is rewritten ...
var same: Resource = ResourceLoader.load("user://balance/stats.tres", "", ResourceLoader.CACHE_MODE_REPLACE)
assert(same == stats) # Same instance, new values.
```

**C#**
```csharp
Resource stats = GD.Load("user://balance/stats.tres");
// ... the file is rewritten ...
Resource same = ResourceLoader.Load("user://balance/stats.tres", "", ResourceLoader.CacheMode.Replace);
// same == stats: same instance, new values.
```

**C++ (GDExtension)**
```cpp
Ref<Resource> stats = ResourceLoader::get_singleton()->load("user://balance/stats.tres");
// ... the file is rewritten ...
Ref<Resource> same = ResourceLoader::get_singleton()->load("user://balance/stats.tres", "", ResourceLoader::CACHE_MODE_REPLACE);
// same == stats: same instance, new values.
```

## Load a private copy

`CACHE_MODE_IGNORE` gives you a fresh instance to change freely, for example a level editor that edits a copy without touching the level that is running. The copy reports the path, but the cache keeps pointing at the first instance.

**GDScript**
```gdscript
var running: Resource = load("user://levels/level_1.tres")
var copy: Resource = ResourceLoader.load("user://levels/level_1.tres", "", ResourceLoader.CACHE_MODE_IGNORE)
assert(copy != running)
assert(copy.resource_path == running.resource_path)
```

**C#**
```csharp
Resource running = GD.Load("user://levels/level_1.tres");
Resource copy = ResourceLoader.Load("user://levels/level_1.tres", "", ResourceLoader.CacheMode.Ignore);
// copy != running, both report the same ResourcePath.
```

**C++ (GDExtension)**
```cpp
Ref<Resource> running = ResourceLoader::get_singleton()->load("user://levels/level_1.tres");
Ref<Resource> copy = ResourceLoader::get_singleton()->load("user://levels/level_1.tres", "", ResourceLoader::CACHE_MODE_IGNORE);
```

To save the copy back and make it the instance that `load()` returns, save it and call `take_over_path()`; the old instance loses its path.

## Save to a new path and keep using it

`ResourceSaver.save()` does not change `resource_path`. `FLAG_CHANGE_PATH` sets the path only while the saver writes the file (so references to the resource itself are stored relative to the new location) and restores the previous path afterwards. To make the resource belong to the new file, take the path over after saving.

**GDScript**
```gdscript
var profile := PlayerProfile.new()
if ResourceSaver.save(profile, "user://profile.tres") == OK:
	profile.take_over_path("user://profile.tres")
	# load("user://profile.tres") now returns this instance.
```

**C#**
```csharp
var profile = new PlayerProfile();
if (ResourceSaver.Save(profile, "user://profile.tres") == Error.Ok)
{
    profile.TakeOverPath("user://profile.tres");
}
```

**C++ (GDExtension)**
```cpp
Ref<PlayerProfile> profile;
profile.instantiate();
if (ResourceSaver::get_singleton()->save(profile, "user://profile.tres") == OK) {
	profile->take_over_path("user://profile.tres");
}
```

Setting `resource_path` instead of `take_over_path()` fails with an error when another loaded resource holds the path, and leaves the resource without a path.

## Write a loader and a saver

`_load()` gets the cache mode and `_save()` the saver flags as integers; compare them with the enum constants. The loader does not set `resource_path`; `ResourceLoader` does that for the returned resource and applies the cache mode itself.

**GDScript**
```gdscript
class_name NoteLoader
extends ResourceFormatLoader

func _get_recognized_extensions() -> PackedStringArray:
	return PackedStringArray(["note"])

func _handles_type(type: StringName) -> bool:
	return type == &"Resource"

func _get_resource_type(path: String) -> String:
	return "Resource" if path.get_extension() == "note" else ""

func _load(path: String, original_path: String, use_sub_threads: bool, cache_mode: int) -> Variant:
	var text := FileAccess.get_file_as_string(path)
	if text.is_empty():
		return FileAccess.get_open_error()
	var note := Resource.new()
	note.resource_name = text
	return note
```

```gdscript
class_name NoteSaver
extends ResourceFormatSaver

func _recognize(resource: Resource) -> bool:
	return true

func _get_recognized_extensions(resource: Resource) -> PackedStringArray:
	return PackedStringArray(["note"])

func _save(resource: Resource, path: String, flags: int) -> Error:
	var file := FileAccess.open(path, FileAccess.WRITE)
	if file == null:
		return FileAccess.get_open_error()
	file.store_string(resource.resource_name)
	return OK
```

`cache_mode == ResourceFormatLoader.CACHE_MODE_IGNORE` tells a loader that the result is not cached; `flags & ResourceSaver.FLAG_COMPRESS` tests a saver flag.

**C#**
```csharp
public partial class NoteLoader : ResourceFormatLoader
{
    public override string[] _GetRecognizedExtensions() => new[] { "note" };
    public override bool _HandlesType(StringName type) => type == "Resource";
    public override string _GetResourceType(string path) => path.GetExtension() == "note" ? "Resource" : "";

    public override Variant _Load(string path, string originalPath, bool useSubThreads, int cacheMode)
    {
        string text = FileAccess.GetFileAsString(path);
        if (text.Length == 0)
        {
            return (long)FileAccess.GetOpenError();
        }
        return new Resource { ResourceName = text };
    }
}

public partial class NoteSaver : ResourceFormatSaver
{
    public override bool _Recognize(Resource resource) => true;
    public override string[] _GetRecognizedExtensions(Resource resource) => new[] { "note" };

    public override Error _Save(Resource resource, string path, uint flags)
    {
        using FileAccess file = FileAccess.Open(path, FileAccess.ModeFlags.Write);
        if (file == null)
        {
            return FileAccess.GetOpenError();
        }
        file.StoreString(resource.ResourceName);
        return Error.Ok;
    }
}
```

In C#, cast to the enum when you want to compare by name: `(ResourceFormatLoader.CacheMode)cacheMode`, `((ResourceSaver.SaverFlags)flags).HasFlag(ResourceSaver.SaverFlags.Compress)`.

**C++ (GDExtension)**
```cpp
Variant NoteLoader::_load(const String &p_path, const String &p_original_path, bool p_use_sub_threads, int32_t p_cache_mode) const {
	String text = FileAccess::get_file_as_string(p_path);
	if (text.is_empty()) {
		return FileAccess::get_open_error();
	}
	Ref<Resource> note;
	note.instantiate();
	note->set_name(text);
	return note;
}

Error NoteSaver::_save(const Ref<Resource> &p_resource, const String &p_path, uint32_t p_flags) {
	Ref<FileAccess> file = FileAccess::open(p_path, FileAccess::WRITE);
	if (file.is_null()) {
		return FileAccess::get_open_error();
	}
	file->store_string(p_resource->get_name());
	return OK;
}
```

## Reference

| Member | Behaviour |
|---|---|
| `ResourceFormatLoader._load(path, original_path, use_sub_threads, cache_mode: int)` | `cache_mode` is a `ResourceFormatLoader.CacheMode` value passed as `int`. |
| `ResourceFormatSaver._save(resource, path, flags: int)` | `flags` is a bitmask of `ResourceSaver.SaverFlags`. |
| `ResourceLoader.CACHE_MODE_REUSE` | Path set, instance cached and returned on the next load. |
| `ResourceLoader.CACHE_MODE_REPLACE` | Cached instance updated in place and returned, path kept. |
| `ResourceLoader.CACHE_MODE_IGNORE` | New instance, path reported, not cached. |
| `Resource.take_over_path(path)` | Moves the path to this resource; the previous holder loses it. |
| `ResourceSaver.FLAG_CHANGE_PATH` | Path set only while saving, then restored; if another loaded resource holds the new path, it is not taken over. |

## Further

### Platforms

Windows, Linux, macOS, Android, iOS and Web: identical, the rules are the same everywhere. On the Web, write files only to `user://`.

### Limitations

- `FLAG_CHANGE_PATH` sets the path only for the duration of the save; to make the resource belong to the new file, call `take_over_path()` afterwards.
- `take_over_path()` removes the path from the previous holder, which may still be in use elsewhere.

### Related

[Load Results](Load-Results), [Simple Resource Formats](Simple-Resource-Formats), [Cached Resource Paths](Cached-Resource-Paths), [Loader Index](Loader-Index).
