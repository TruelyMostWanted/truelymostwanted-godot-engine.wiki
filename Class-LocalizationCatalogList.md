# LocalizationCatalogList

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A list of localization catalog files with priorities.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [entry_count](#entry_count)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [add_entry](#add_entry)<br>
&emsp;6.2\. [clear](#clear)<br>
&emsp;6.3\. [get_catalog_paths](#get_catalog_paths)<br>
&emsp;6.4\. [get_entry_path](#get_entry_path)<br>
&emsp;6.5\. [get_entry_priority](#get_entry_priority)<br>
&emsp;6.6\. [remove_entry](#remove_entry)<br>
&emsp;6.7\. [set_entry_path](#set_entry_path)<br>
&emsp;6.8\. [set_entry_priority](#set_entry_priority)
<!-- /toc -->

## Description

A `LocalizationCatalogList` names the catalog files of a project, a DLC or a mod, each with a priority. The file name of a path may contain the wildcards `*` and `?` (for example `exec://mods/*.lcat`); [`get_catalog_paths()`](#get_catalog_paths) expands them and sorts all paths by priority. When two catalogs have the same key, the later one (higher priority) wins.

Entries are edited in the inspector as an array (path and priority) or with the methods below.

**GDScript**
```gdscript
var list = LocalizationCatalogList.new()
list.add_entry("res://translations/game.lcat")
list.add_entry("exec://mods/*.json", 10)
for path in list.get_catalog_paths():
	var catalog = TextLocalizationCatalog.new()
	catalog.load_from_file(path)
```

**C#**
```csharp
var list = new LocalizationCatalogList();
list.AddEntry("res://translations/game.lcat");
list.AddEntry("exec://mods/*.json", 10);
foreach (string path in list.GetCatalogPaths())
{
	var catalog = new TextLocalizationCatalog();
	catalog.LoadFromFile(path);
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/localization_catalog_list.hpp>
#include <godot_cpp/classes/text_localization_catalog.hpp>

Ref<LocalizationCatalogList> list;
list.instantiate();
list->add_entry("res://translations/game.lcat");
list->add_entry("exec://mods/*.json", 10);
PackedStringArray paths = list->get_catalog_paths();
for (int i = 0; i < paths.size(); i++) {
	Ref<TextLocalizationCatalog> catalog;
	catalog.instantiate();
	catalog->load_from_file(paths[i]);
}
```

## Tutorials

- [Guide: 341-feature-localization-catalog](341-feature-localization-catalog)

## Properties

| Type | Name | Default |
|---|---|---|
| `int` | [entry_count](#entry_count) | `0` |

## Methods

| Return | Signature |
|---|---|
| `void` | [add_entry](#add_entry)(path: `String`, priority: `int` = `0`) |
| `void` | [clear](#clear)() |
| `PackedStringArray` | [get_catalog_paths](#get_catalog_paths)() const |
| `String` | [get_entry_path](#get_entry_path)(index: `int`) const |
| `int` | [get_entry_priority](#get_entry_priority)(index: `int`) const |
| `void` | [remove_entry](#remove_entry)(index: `int`) |
| `void` | [set_entry_path](#set_entry_path)(index: `int`, path: `String`) |
| `void` | [set_entry_priority](#set_entry_priority)(index: `int`, priority: `int`) |

## Property Descriptions

### entry_count
`int` **entry_count** = `0`
- `void set_entry_count(value: int)`
- `int get_entry_count()`

The number of entries. Raising it appends empty entries.

## Method Descriptions

### add_entry
`void` **add_entry**(path: `String`, priority: `int` = `0`)

Appends an entry with `path` (a file, or a file name with wildcards) and `priority`.

### clear
`void` **clear**()

Removes all entries.

### get_catalog_paths
`PackedStringArray` **get_catalog_paths**() const

Returns the catalog files of all entries, sorted by priority (lowest first; entries with the same priority keep their order). A path with wildcards expands to the matching files of its folder in alphabetical order, only files with a catalog extension (`lcat`, `csv`, `json`, `yaml`, `yml`, `toml`, `ini`, `xml`); a missing folder gives no files. Paths without wildcards are returned as they are, even if the file does not exist.

### get_entry_path
`String` **get_entry_path**(index: `int`) const

Returns the path of the entry at `index`.

### get_entry_priority
`int` **get_entry_priority**(index: `int`) const

Returns the priority of the entry at `index`.

### remove_entry
`void` **remove_entry**(index: `int`)

Removes the entry at `index`.

### set_entry_path
`void` **set_entry_path**(index: `int`, path: `String`)

Sets the path of the entry at `index`.

### set_entry_priority
`void` **set_entry_priority**(index: `int`, priority: `int`)

Sets the priority of the entry at `index`. Higher priorities come later and win over lower ones.
