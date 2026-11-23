# ResourceDatabase

**Inherits:** `Object`

Keeps resources in memory and finds them by path, key, type or pattern.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Methods](#methods)<br>
4\. [Signals](#signals)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [clear](#clear)<br>
&emsp;5.2\. [count](#count)<br>
&emsp;5.3\. [get_memory_usage](#get_memory_usage)<br>
&emsp;5.4\. [get_resource](#get_resource)<br>
&emsp;5.5\. [has_resource](#has_resource)<br>
&emsp;5.6\. [insert](#insert)<br>
&emsp;5.7\. [insert_if_absent](#insert_if_absent)<br>
&emsp;5.8\. [is_preloading](#is_preloading)<br>
&emsp;5.9\. [preload_list](#preload_list)<br>
&emsp;5.10\. [preload_path](#preload_path)<br>
&emsp;5.11\. [remove](#remove)<br>
&emsp;5.12\. [select](#select)<br>
&emsp;5.13\. [select_keys](#select_keys)
<!-- /toc -->

## Description

`ResourceDatabase` loads resources once and holds strong references to them, so they stay in memory until they are removed, even when no scene uses them any more. Hand it a `PreloadList` with `preload_list`, or single paths with `preload_path`, or store resources you created yourself with `insert`.

Loaded resources are stored under their resource path. As long as they are stored, `ResourceLoader.load` of that path returns the stored instance without reading the disk again. A key that is not a path (for example `"hero_sword"`) is only known to the database: `get_resource` finds it, `ResourceLoader.load` does not.

`select` and `select_keys` find entries by pattern and type. Patterns are case-insensitive; `%` matches any run of characters: `"items/sword"` (exact), `"items/%"` (prefix), `"%.tres"` (suffix), `"%sword%"` (contains). A pattern matches an entry if it matches its path or one of its keys. The type is a native class or a script `class_name`; inherited classes match too.

The lists named in `ProjectSettings.filesystem/resources/preload_lists` are preloaded at startup, before the autoloads (not in the editor).

Every stored resource stays in memory until `remove` or `clear`. Preload small or frequently used resources; `get_memory_usage` gives an estimate. All methods can be called from any thread; `preload_finished` is emitted on the main thread.

**Note:** `ResourceLoader.CACHE_MODE_REPLACE` updates a stored resource in place. `ResourceLoader.CACHE_MODE_IGNORE` returns a new instance and leaves the database unchanged.

**Note:** Without thread support (the default Web export) or on a single-core device, `preload_list` always loads synchronously.

**GDScript**
```gdscript
var list := PreloadList.new()
list.paths = PackedStringArray(["res://items/sword.tres", "res://items/shield.tres"])
list.keys = { "hero_sword": "res://items/sword.tres" }
ResourceDatabase.preload_finished.connect(func(_list, error): print("Preloaded: ", error_string(error)))
ResourceDatabase.preload_list(list)

# Later, anywhere:
var sword: Item = ResourceDatabase.get_resource("hero_sword")
var swords := ResourceDatabase.select("%sword%", "Item")
```

**C#**
```csharp
var list = new PreloadList();
list.Paths = ["res://items/sword.tres", "res://items/shield.tres"];
list.Keys = new Godot.Collections.Dictionary<string, string> { { "hero_sword", "res://items/sword.tres" } };
ResourceDatabase.Singleton.PreloadFinished += (preloadList, error) => GD.Print("Preloaded: ", error);
ResourceDatabase.PreloadList(list);

// Later, anywhere:
var sword = ResourceDatabase.GetResource("hero_sword");
var swords = ResourceDatabase.Select("%sword%", "Item");
```

**C++ (GDExtension)**
```cpp
ResourceDatabase *db = ResourceDatabase::get_singleton();
db->preload_path("res://items/sword.tres", "hero_sword");
Ref<Resource> sword = db->get_resource("hero_sword");
TypedArray<Resource> swords = db->select("%sword%", "Item");
```

## Tutorials

- [Guide: 09-feature-resource-database](09-feature-resource-database)

## Methods

| Return | Signature |
|---|---|
| `void` | [clear](#clear)() |
| `int` | [count](#count)() const |
| `int` | [get_memory_usage](#get_memory_usage)() const |
| `Resource` | [get_resource](#get_resource)(key_or_path: `String`) const |
| `bool` | [has_resource](#has_resource)(key_or_path: `String`) const |
| `int` | [insert](#insert)(key: `String`, resource: `Resource`) |
| `bool` | [insert_if_absent](#insert_if_absent)(key: `String`, resource: `Resource`) |
| `bool` | [is_preloading](#is_preloading)() const |
| `int` | [preload_list](#preload_list)(list: `PreloadList`, use_threads: `bool` = true) |
| `int` | [preload_path](#preload_path)(path: `String`, key: `String` = "") |
| `int` | [remove](#remove)(pattern: `String`) |
| `Array[Resource]` | [select](#select)(pattern: `String` = "", type: `StringName` = &"") const |
| `PackedStringArray` | [select_keys](#select_keys)(pattern: `String` = "", type: `StringName` = &"") const |

## Signals

**preload_finished**(list: `PreloadList`, error: `int`)

Emitted on the main thread when `preload_list` has loaded `list`. `error` is the first `Error` found, or `OK`.

## Method Descriptions

### clear

`void` **clear**()

Removes every entry. Resources that nothing else references are freed.

### count

`int` **count**() const

Returns the number of stored entries. Keys added by `PreloadList.keys` or `preload_path` are other names for an entry and are not counted.

### get_memory_usage

`int` **get_memory_usage**() const

Returns an estimate in bytes of the memory used by the stored resources: the stored properties (strings, packed arrays, arrays, dictionaries and sub-resources, each resource counted once). Video memory (textures and meshes on the `RenderingServer`) and native data that is not a stored property are not counted.

### get_resource

`Resource` **get_resource**(key_or_path: `String`) const

Returns the resource stored under the path or key `key_or_path`, or `null`. Paths can be given as `uid://` paths too. Keys that are not paths are case-sensitive.

### has_resource

`bool` **has_resource**(key_or_path: `String`) const

Returns `true` if a resource is stored under the path or key `key_or_path`.

### insert

`int` **insert**(key: `String`, resource: `Resource`)

Stores `resource` under `key`, replacing an entry with the same key. If the resource has a path, it can also be found by that path. Returns `ERR_INVALID_PARAMETER` if `key` is empty or `resource` is `null`.

### insert_if_absent

`bool` **insert_if_absent**(key: `String`, resource: `Resource`)

Stores `resource` under `key` if nothing is stored under that key yet. Returns `true` if it was stored. The check and the insertion happen atomically, so several threads can use it to store a resource only once.

### is_preloading

`bool` **is_preloading**() const

Returns `true` while a preload started with `preload_list` on a worker thread has not finished (until its `preload_finished` is emitted).

### preload_list

`int` **preload_list**(list: `PreloadList`, use_threads: `bool` = true)

Loads everything `list` names and stores it: the resources of `PreloadList.resources` under their path (or their `Resource.resource_name` if they have no path), the files of `PreloadList.paths` and `PreloadList.manifests` under their resource path. Then the keys of `PreloadList.keys` are added. Resources that are already loaded are not loaded again.

If `use_threads` is `true` and threads are available, the files load on a worker thread and the method returns at once; otherwise it returns when everything is loaded. `preload_finished` is emitted on the main thread in both cases.

Returns the first error found (`OK` if there was none). Files that fail to load are skipped; the others are still loaded.

### preload_path

`int` **preload_path**(path: `String`, key: `String` = "")

Loads the resource at `path` now and stores it under its resource path. If `key` is not empty, the resource can also be found by that key.

### remove

`int` **remove**(pattern: `String`)

Removes every entry whose path or key matches `pattern` (see the description) and returns the number of removed entries. An empty pattern matches every entry. Resources that nothing else references are freed.

### select

`Array[Resource]` **select**(pattern: `String` = "", type: `StringName` = &"") const

Returns the stored resources whose path or key matches `pattern` and whose class is `type` or inherits from it. `type` can be a native class or a script `class_name`. An empty pattern or type matches everything.

### select_keys

`PackedStringArray` **select_keys**(pattern: `String` = "", type: `StringName` = &"") const

Like `select`, but returns the paths or keys under which the matching resources are stored.
