# PreloadList

**Inherits:** `Resource` < `RefCounted` < `Object`

A resource that names resources to load once and keep in memory.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [keys](#keys)<br>
&emsp;5.2\. [manifests](#manifests)<br>
&emsp;5.3\. [paths](#paths)<br>
&emsp;5.4\. [resources](#resources)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [is_empty](#is_empty)
<!-- /toc -->

## Description

A `PreloadList` names resources for `ResourceDatabase`: direct references (`resources`), paths (`paths`) and file manifests (`manifests`), plus optional keys (`keys`). Hand it to `ResourceDatabase.preload_list`, or save it as a resource and add its path to `ProjectSettings.filesystem/resources/preload_lists` to preload it at startup.

**GDScript**
```gdscript
var list := PreloadList.new()
list.paths = PackedStringArray(["res://items/sword.tres"])
list.keys = { "hero_sword": "res://items/sword.tres" }
ResourceSaver.save(list, "res://preload/items.tres")
```

**C#**
```csharp
var list = new PreloadList();
list.Paths = ["res://items/sword.tres"];
list.Keys = new Godot.Collections.Dictionary<string, string> { { "hero_sword", "res://items/sword.tres" } };
ResourceSaver.Save(list, "res://preload/items.tres");
```

**C++ (GDExtension)**
```cpp
Ref<PreloadList> list;
list.instantiate();
list->set_paths(PackedStringArray({ "res://items/sword.tres" }));
ResourceSaver::get_singleton()->save(list, "res://preload/items.tres");
```

## Tutorials

- [Guide: 09-feature-resource-database](09-feature-resource-database)

## Properties

| Type | Name | Default |
|---|---|---|
| `Dictionary[String, String]` | [keys](#keys) | `{}` |
| `Array[FilesManifest]` | [manifests](#manifests) | `[]` |
| `PackedStringArray` | [paths](#paths) | `PackedStringArray()` |
| `Array[Resource]` | [resources](#resources) | `[]` |

## Methods

| Return | Signature |
|---|---|
| `bool` | [is_empty](#is_empty)() const |

## Property Descriptions

### keys

`Dictionary[String, String]` **keys** = `{}`

Extra names for the preloaded resources: keys as keys, paths as values. A key can be used instead of the path in `ResourceDatabase.get_resource` and matches patterns in `ResourceDatabase.select`. Keys that are not paths are only known to `ResourceDatabase`, not to `ResourceLoader.load`.

### manifests

`Array[FilesManifest]` **manifests** = `[]`

File manifests whose files are preloaded. Their `FilesManifest.type_hint` is used as the type hint when it is a native class.

### paths

`PackedStringArray` **paths** = `PackedStringArray()`

Paths of resources to preload. `uid://` paths and the prefixes of `PathPrefixServer` can be used.

### resources

`Array[Resource]` **resources** = `[]`

Resources to store directly, under their resource path, or under their `Resource.resource_name` if they have no path.

## Method Descriptions

### is_empty

`bool` **is_empty**() const

Returns `true` if the list names no resource, path or manifest.
