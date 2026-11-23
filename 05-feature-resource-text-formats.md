# Text formats for any Resource: JSON, INI and CSV

<!-- toc -->
**Contents**

1\. [Introduction](#introduction)<br>
2\. [References](#references)<br>
3\. [What is not covered](#what-is-not-covered)<br>
4\. [Saving and loading a file](#saving-and-loading-a-file)<br>
5\. [Tables as CSV](#tables-as-csv)<br>
6\. [Converting strings](#converting-strings)<br>
7\. [Project settings](#project-settings)<br>
8\. [Limitations](#limitations)
<!-- /toc -->

## Introduction

Any `Resource` can be saved and loaded as **JSON**, **INI** or **CSV**, based on its stored properties (`PROPERTY_USAGE_STORAGE`). The files are readable and editable by players and other tools, for example settings, save games, mod data or tables. `ResourceSaver` and `ResourceLoader` pick the format from the extension; `ResourceTextSerializer` does the same with strings. `XMLWriter` writes XML documents.

## References

- [Class-ResourceTextSerializer](Class-ResourceTextSerializer), [Class-XMLWriter](Class-XMLWriter)
- Issue: [#5](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/5), decisions in concept [#4](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/4)
- Checks: [`05-feature-resource-text-formats/`](https://github.com/TruelyMostWanted/godot-custom-build-project/tree/main/godot-project/05-feature-resource-text-formats) in godot-custom-build-project

## What is not covered

- TOML (module, [#36](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/36)), YAML (not planned), reading XML into resources.
- Registering a custom text format with one call ([#35](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/35)).

## Saving and loading a file

**GDScript**
```gdscript
var settings := AudioSettings.new() # class_name AudioSettings extends Resource
settings.master_volume = 0.8
ResourceSaver.save(settings, "user://audio.json")
ResourceSaver.save(settings, "user://audio.ini")
var loaded := ResourceLoader.load("user://audio.json") as AudioSettings
```

**C#**
```csharp
var settings = new AudioSettings(); // [GlobalClass] Resource
settings.MasterVolume = 0.8f;
ResourceSaver.Save(settings, "user://audio.json");
ResourceSaver.Save(settings, "user://audio.ini");
var loaded = ResourceLoader.Load<AudioSettings>("user://audio.json");
```

**C++ (GDExtension)**
```cpp
Ref<AudioSettings> settings;
settings.instantiate();
ResourceSaver::get_singleton()->save(settings, "user://audio.json");
Ref<AudioSettings> loaded = ResourceLoader::get_singleton()->load("user://audio.json");
```

JSON and INI files store a type marker, so they load without a type hint. Nested resources and typed arrays of resources are written inline. A plain `.json` file without the marker still loads as a `JSON` resource, as before.

## Tables as CSV

CSV fits a resource with one typed array of flat records (each record: only simple values). Check with `can_save_as_csv()`. A CSV file has no type marker: load it with a type hint.

**GDScript**
```gdscript
var list := BusList.new() # @export var entries: Array[AudioBus]
if ResourceTextSerializer.can_save_as_csv(list):
	ResourceSaver.save(list, "user://buses.csv")
var loaded := ResourceLoader.load("user://buses.csv", "BusList") as BusList
```

**C#**
```csharp
if (ResourceTextSerializer.CanSaveAsCsv(list))
    ResourceSaver.Save(list, "user://buses.csv");
var loaded = ResourceLoader.Load<BusList>("user://buses.csv", "BusList");
```

**C++ (GDExtension)**
```cpp
ResourceSaver::get_singleton()->save(list, "user://buses.csv");
Ref<Resource> loaded = ResourceLoader::get_singleton()->load("user://buses.csv", "BusList");
```

## Converting strings

**GDScript**
```gdscript
var text := ResourceTextSerializer.serialize(settings, &"json")
var copy := ResourceTextSerializer.deserialize(text, &"json")
var ini := ResourceTextSerializer.serialize(settings, &"ini")
```

**C#**
```csharp
string text = ResourceTextSerializer.Serialize(settings, "json");
Resource copy = ResourceTextSerializer.Deserialize(text, "json");
```

**C++ (GDExtension)**
```cpp
String text = ResourceTextSerializer::get_singleton()->serialize(settings, "json");
Ref<Resource> copy = ResourceTextSerializer::get_singleton()->deserialize(text, "json");
```

## Project settings

`filesystem/resources/text_formats/`: `json_indent`, `enums_as_names` (enums as names instead of numbers), `ini_plain_values` (plain INI values that other tools read, instead of Godot's Variant syntax), `csv_delimiter`.

## Limitations

| Platform | Works | Notes |
|---|---|---|
| Windows, Linux, macOS, Android, iOS | ✔ | |
| Web | ✔ | Files only in `user://` (IndexedDB) and the PCK. |

- CSV only for one typed array of flat records, and only with a type hint when loading.
- Properties without `PROPERTY_USAGE_STORAGE` are not written. External resources are written as paths.
