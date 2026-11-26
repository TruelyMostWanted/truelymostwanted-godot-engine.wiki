# PreloadList

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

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

A `PreloadList` names resources for [ResourceDatabase](Class-ResourceDatabase): direct references (`resources`), paths (`paths`) and file manifests (`manifests`), plus optional keys (`keys`). Hand it to [`ResourceDatabase.preload_from_list()`](Class-ResourceDatabase#preload_from_list), or save it as a resource and add its path to `ProjectSettings.filesystem/resources/preload_lists` to preload it at startup.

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

- [Guide: Resource-Database](Resource-Database)

## Properties

| Type | Name | Default |
|---|---|---|
| `Dictionary[String, String]` | [keys](#keys) | `{}` |
| `FilesManifest[]` | [manifests](#manifests) | `[]` |
| `PackedStringArray` | [paths](#paths) | `PackedStringArray()` |
| `Resource[]` | [resources](#resources) | `[]` |

## Methods

| Return | Signature |
|---|---|
| `bool` | [is_empty](#is_empty)() const |

## Property Descriptions

### keys
`Dictionary[String, String]` **keys** = `{}`
- `void set_keys(value: Dictionary[String, String])`
- `Dictionary[String, String] get_keys()`

Extra names for the preloaded resources: keys as keys, paths as values. A key can be used instead of the path in [`ResourceDatabase.get_resource()`](Class-ResourceDatabase#get_resource) and matches patterns in [`ResourceDatabase.find_resources()`](Class-ResourceDatabase#find_resources). Keys that are not paths are only known to [ResourceDatabase](Class-ResourceDatabase), not to [`ResourceLoader.load()`](Class-ResourceLoader#load).

### manifests
`FilesManifest[]` **manifests** = `[]`
- `void set_manifests(value: FilesManifest[])`
- `FilesManifest[] get_manifests()`

File manifests whose files are preloaded. Their [`FilesManifest.type_hint`](Class-FilesManifest#type_hint) is used as the type hint when it is a native class.

### paths
`PackedStringArray` **paths** = `PackedStringArray()`
- `void set_paths(value: PackedStringArray)`
- `PackedStringArray get_paths()`

Paths of resources to preload. `uid://` paths and the prefixes of [PathPrefixServer](Class-PathPrefixServer) can be used.

### resources
`Resource[]` **resources** = `[]`
- `void set_resources(value: Resource[])`
- `Resource[] get_resources()`

Resources to store directly, under their resource path, or under their `Resource.resource_name` if they have no path.

## Method Descriptions

### is_empty
`bool` **is_empty**() const

Returns `true` if the list names no resource, path or manifest.
