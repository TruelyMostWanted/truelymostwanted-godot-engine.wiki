# Preloads

> [!IMPORTANT]
> **CREATED IN:** [0.2.2](Whats-New-0.2.2)<br>
> **LAST UPDATED IN:** [0.2.2](Whats-New-0.2.2)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#9](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/9)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A resource that names resources to load once and keep in memory.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [keys](#keys)<br>
&emsp;4.2\. [manifests](#manifests)<br>
&emsp;4.3\. [paths](#paths)<br>
&emsp;4.4\. [resources](#resources)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [is_empty](#is_empty)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Description


A `Preloads` names resources for [ResourceDatabase](Class-ResourceDatabase): direct references (`resources`), paths (`paths`) and file manifests (`manifests`), plus optional keys (`keys`). Hand it to [`ResourceDatabase.preload_from()`](Class-ResourceDatabase#preload_from), or save it as a resource and add its path to `ProjectSettings.filesystem/resources/preloads` to preload it at startup.

Set up the startup list in the **Preloads** tab of the Project Settings: see [Startup Preloads](Startup-Preloads).

**Note:** This class was called `PreloadList` before 0.2.2. The old name is deprecated: saved resources with the old type still load as `Preloads`, but scripts must use the new name.

**C++ (GDExtension)**
```cpp
Ref<Preloads> list;
list.instantiate();
list->set_paths(PackedStringArray({ "res://items/sword.tres" }));
ResourceSaver::get_singleton()->save(list, "res://preload/items.tres");
```

## Properties


| Version | Type | Name | Default |
|---|---|---|---|
| 0.2.2 | `Dictionary[String, String]` | [keys](#keys) | `{}` |
| 0.2.2 | `FilesManifest[]` | [manifests](#manifests) | `[]` |
| 0.2.2 | `PackedStringArray` | [paths](#paths) | `PackedStringArray()` |
| 0.2.2 | `Resource[]` | [resources](#resources) | `[]` |

## Methods


| Version | Return | Signature |
|---|---|---|
| 0.2.2 | `bool` | [is_empty](#is_empty)() const |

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

Returns `true` if it names no resource, path or manifest.

## Example

**GDScript**
```gdscript
var preloads := Preloads.new()
preloads.paths = PackedStringArray(["res://items/sword.tres"])
preloads.keys = { "hero_sword": "res://items/sword.tres" }
ResourceSaver.save(preloads, "res://preload/items.tres")
```

**C#**
```csharp
var preloads = new Preloads();
preloads.Paths = ["res://items/sword.tres"];
preloads.Keys = new Godot.Collections.Dictionary<string, string> { { "hero_sword", "res://items/sword.tres" } };
ResourceSaver.Save(preloads, "res://preload/items.tres");
```

## Guides

- [Guide: Resource-Database](Resource-Database)
- [Load Requests](Load-Requests)
- [Scene Transitions](Scene-Transitions)
- [Startup preloads](Startup-Preloads)
