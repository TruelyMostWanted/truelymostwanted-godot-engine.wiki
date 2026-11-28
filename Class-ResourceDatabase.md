# ResourceDatabase

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Keeps resources in memory and finds them by path, key, type or pattern.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Methods](#methods)<br>
4\. [Signals](#signals)<br>
&emsp;4.1\. [preload_finished(preloads: `Preloads`, error: `Error`)](#preload_finishedpreloads-preloads-error-error)<br>
&emsp;4.2\. [preload_progress(preloads: `Preloads`, progress: `LoadProgress`)](#preload_progresspreloads-preloads-progress-loadprogress)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [add_resource](#add_resource)<br>
&emsp;5.2\. [add_resource_if_missing](#add_resource_if_missing)<br>
&emsp;5.3\. [clear](#clear)<br>
&emsp;5.4\. [find_keys](#find_keys)<br>
&emsp;5.5\. [find_resources](#find_resources)<br>
&emsp;5.6\. [get_entry_count](#get_entry_count)<br>
&emsp;5.7\. [get_memory_usage](#get_memory_usage)<br>
&emsp;5.8\. [get_resource](#get_resource)<br>
&emsp;5.9\. [get_preload_progress](#get_preload_progress)<br>
&emsp;5.10\. [has_resource](#has_resource)<br>
&emsp;5.11\. [is_preloading](#is_preloading)<br>
&emsp;5.12\. [preload_from](#preload_from)<br>
&emsp;5.13\. [preload_from_list](#preload_from_list)<br>
&emsp;5.14\. [preload_resource](#preload_resource)<br>
&emsp;5.15\. [remove_matching](#remove_matching)
<!-- /toc -->

## Description

`ResourceDatabase` loads resources once and holds strong references to them, so they stay in memory until they are removed, even when no scene uses them any more. Hand it a [Preloads](https://docs.godotengine.org/en/stable/classes/class_preloads.html) with `preload_from()`, or single paths with `preload_resource()`, or store resources you created yourself with `add_resource()`.

Loaded resources are stored under their resource path. As long as they are stored, [`ResourceLoader.load()`](Class-ResourceLoader#load) of that path returns the stored instance without reading the disk again. A key that is not a path (for example `"hero_sword"`) is only known to the database: `get_resource()` finds it, [`ResourceLoader.load()`](Class-ResourceLoader#load) does not.

`find_resources()` and `find_keys()` find entries by pattern and type. Patterns are case-insensitive; `%` matches any run of characters: `"items/sword"` (exact), `"items/%"` (prefix), `"%.tres"` (suffix), `"%sword%"` (contains). A pattern matches an entry if it matches its path or one of its keys. The type is a native class or a script `class_name`; inherited classes match too.

The [Preloads](https://docs.godotengine.org/en/stable/classes/class_preloads.html) named in `ProjectSettings.filesystem/resources/preloads` are preloaded at startup, before the autoloads (not in the editor).

Every stored resource stays in memory until `remove_matching()` or `clear()`. Preload small or frequently used resources; `get_memory_usage()` gives an estimate. All methods can be called from any thread; `preload_finished` is emitted on the main thread.

**Note:** `ResourceLoader.CACHE_MODE_REPLACE` updates a stored resource in place. `ResourceLoader.CACHE_MODE_IGNORE` returns a new instance and leaves the database unchanged.

**Note:** Without thread support (the default Web export) or on a single-core device, `preload_from()` always loads synchronously.

**GDScript**
```gdscript
var preloads := Preloads.new()
preloads.paths = PackedStringArray(["res://items/sword.tres", "res://items/shield.tres"])
preloads.keys = { "hero_sword": "res://items/sword.tres" }
ResourceDatabase.preload_finished.connect(func(_preloads, error): print("Preloaded: ", error_string(error)))
ResourceDatabase.preload_from(preloads)

# Later, anywhere:
var sword: Item = ResourceDatabase.get_resource("hero_sword")
var swords := ResourceDatabase.find_resources("%sword%", "Item")
```

**C#**
```csharp
var preloads = new Preloads();
preloads.Paths = ["res://items/sword.tres", "res://items/shield.tres"];
preloads.Keys = new Godot.Collections.Dictionary<string, string> { { "hero_sword", "res://items/sword.tres" } };
ResourceDatabase.Singleton.PreloadFinished += (loaded, error) => GD.Print("Preloaded: ", error);
ResourceDatabase.PreloadFrom(preloads);

// Later, anywhere:
var sword = ResourceDatabase.GetResource("hero_sword");
var swords = ResourceDatabase.FindResources("%sword%", "Item");
```

**C++ (GDExtension)**
```cpp
ResourceDatabase *db = ResourceDatabase::get_singleton();
db->preload_resource("res://items/sword.tres", "hero_sword");
Ref<Resource> sword = db->get_resource("hero_sword");
TypedArray<Resource> swords = db->find_resources("%sword%", "Item");
```

## Tutorials

- [Guide: Resource-Database](Resource-Database)

## Methods

| Return | Signature |
|---|---|
| `Error` | [add_resource](#add_resource)(key: `String`, resource: `Resource`) |
| `bool` | [add_resource_if_missing](#add_resource_if_missing)(key: `String`, resource: `Resource`) |
| `void` | [clear](#clear)() |
| `PackedStringArray` | [find_keys](#find_keys)(pattern: `String` = `""`, type: `StringName` = `&""`) const |
| `Resource[]` | [find_resources](#find_resources)(pattern: `String` = `""`, type: `StringName` = `&""`) const |
| `int` | [get_entry_count](#get_entry_count)() const |
| `int` | [get_memory_usage](#get_memory_usage)() const |
| `LoadProgress` | [get_preload_progress](#get_preload_progress)() const |
| `Resource` | [get_resource](#get_resource)(key_or_path: `String`) const |
| `bool` | [has_resource](#has_resource)(key_or_path: `String`) const |
| `bool` | [is_preloading](#is_preloading)() const |
| `Error` | [preload_from](#preload_from)(preloads: `Preloads`, use_threads: `bool` = `true`) |
| `Error` | [preload_from_list](#preload_from_list)(preloads: `Preloads`, use_threads: `bool` = `true`) |
| `Error` | [preload_resource](#preload_resource)(path: `String`, key: `String` = `""`) |
| `int` | [remove_matching](#remove_matching)(pattern: `String`) |

## Signals

### preload_finished(preloads: `Preloads`, error: `Error`)

Emitted on the main thread when `preload_from()` has loaded `preloads`. `error` is the first `Error` found, or `OK`.

### preload_progress(preloads: `Preloads`, progress: `LoadProgress`)

Emitted on the main thread after each loaded file (the files of manifests count too). The last emission is complete and comes before `preload_finished`. Without threads the signals follow on the next frame at once.

## Method Descriptions

### add_resource
`Error` **add_resource**(key: `String`, resource: `Resource`)

Stores `resource` under `key`, replacing an entry with the same key. If the resource has a path, it can also be found by that path. Returns `ERR_INVALID_PARAMETER` if `key` is empty or `resource` is `null`.

### add_resource_if_missing
`bool` **add_resource_if_missing**(key: `String`, resource: `Resource`)

Stores `resource` under `key` if nothing is stored under that key yet. Returns `true` if it was stored. The check and the insertion happen atomically, so several threads can use it to store a resource only once.

### clear
`void` **clear**()

Removes every entry. Resources that nothing else references are freed.

### find_keys
`PackedStringArray` **find_keys**(pattern: `String` = `""`, type: `StringName` = `&""`) const

Like `find_resources()`, but returns the paths or keys under which the matching resources are stored.

### find_resources
`Resource[]` **find_resources**(pattern: `String` = `""`, type: `StringName` = `&""`) const

Returns the stored resources whose path or key matches `pattern` and whose class is `type` or inherits from it. `type` can be a native class or a script `class_name`. An empty pattern or type matches everything.

### get_entry_count
`int` **get_entry_count**() const

Returns the number of stored entries. Keys added by `Preloads.keys` or `preload_resource()` are other names for an entry and are not counted.

### get_memory_usage
`int` **get_memory_usage**() const

Returns an estimate in bytes of the memory used by the stored resources: the stored properties (strings, packed arrays, arrays, dictionaries and sub-resources, each resource counted once). Video memory (textures and meshes on the [RenderingServer](https://docs.godotengine.org/en/stable/classes/class_renderingserver.html)) and native data that is not a stored property are not counted.

### get_resource
`Resource` **get_resource**(key_or_path: `String`) const

Returns the resource stored under the path or key `key_or_path`, or `null`. Paths can be given as `uid://` paths too. Keys that are not paths are case-sensitive.

### get_preload_progress
`LoadProgress` **get_preload_progress**() const

Returns the files loaded by the preloads that run on a worker thread, as a [LoadProgress](Class-LoadProgress). It is finished if nothing preloads.

### has_resource
`bool` **has_resource**(key_or_path: `String`) const

Returns `true` if a resource is stored under the path or key `key_or_path`.

### is_preloading
`bool` **is_preloading**() const

Returns `true` while a preload started with `preload_from()` on a worker thread has not finished (until its `preload_finished` is emitted).

### preload_from
`Error` **preload_from**(preloads: `Preloads`, use_threads: `bool` = `true`)

Loads everything `preloads` names and stores it: the resources of `Preloads.resources` under their path (or their `Resource.resource_name` if they have no path), the files of `Preloads.paths` and `Preloads.manifests` under their resource path. Then the keys of `Preloads.keys` are added. Resources that are already loaded are not loaded again.

If `use_threads` is `true` and threads are available, the files load on a worker thread and the method returns at once; otherwise it returns when everything is loaded. `preload_finished` is emitted on the main thread in both cases.

Returns the first error found (`OK` if there was none). Files that fail to load are skipped; the others are still loaded.

### preload_from_list
`Error` **preload_from_list**(preloads: `Preloads`, use_threads: `bool` = `true`)

**Deprecated:** Use [method preload_from] instead..

Deprecated alias of `preload_from()`.

### preload_resource
`Error` **preload_resource**(path: `String`, key: `String` = `""`)

Loads the resource at `path` now and stores it under its resource path. If `key` is not empty, the resource can also be found by that key.

### remove_matching
`int` **remove_matching**(pattern: `String`)

Removes every entry whose path or key matches `pattern` (see the class description) and returns the number of removed entries. An empty pattern matches every entry. Resources that nothing else references are freed.
