# ResourceImporterOSM

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#936](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/936)

**Inherits:** [ResourceImporter](https://docs.godotengine.org/en/stable/classes/class_resourceimporter.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Imports an OpenStreetMap file of the project as an [OpenStreetMap](Class-OpenStreetMap).

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [center_latitude](#center_latitude)<br>
&emsp;4.2\. [center_longitude](#center_longitude)<br>
&emsp;4.3\. [max_points](#max_points)<br>
&emsp;4.4\. [size](#size)<br>
5\. [Decisions](#decisions)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** turns `.osm` and `.osm.pbf` files of the project into a ready map.
- **Does not:** read files of the player (that is [OSMDeserializer](Class-OSMDeserializer)).
- **Used by:** the editor, when a map file is in the project.
- **Data model:** the options of [#1512](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1512), `OSMOptions`.

## Description

Put the file into the project and use it like a picture. After a change in the import dock, click Reimport.

The exported game only has the finished map, not the file. So a file of 96 MB with a size of 2 km costs about 1 MB in the game.

Every file that ends in `.osm` or `.pbf` is taken. Map tiles also end in `.pbf`, but have another content. They give an error in the Output. Choose "Keep File (No Import)" for them.

On invalid input, the import fails with the errors of [OSMDeserializer](Class-OSMDeserializer#description), and the file has a red cross in the FileSystem dock. The import runs in the editor on every platform that has one.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `float` | [center_latitude](#center_latitude) = `0.0` |
| 0.4.0 | `float` | [center_longitude](#center_longitude) = `0.0` |
| 0.4.0 | `int` | [max_points](#max_points) = `2000000` |
| 0.4.0 | `Vector2` | [size](#size) = `Vector2(0, 0)` |

## Property Descriptions

### center_latitude
`float` **center_latitude** = `0.0`

North or south, in degrees from -85 to 85. If latitude and longitude are both 0, the middle of the file is used. On invalid input: another number stops the import with an error.

### center_longitude
`float` **center_longitude** = `0.0`

East or west, in degrees from -180 to 180. On invalid input: as for [center_latitude](#center_latitude).

### max_points
`int` **max_points** = `2000000`

Reading stops with an error when the map gets more points than this. 2,000,000 points need about 34 MB. Raise it only if you know the memory of your players. Tags and parts are limited with it, see [OSMOptions.max_points](Class-OSMOptions#max_points). On invalid input: a number below 1 stops the import with an error.

### size
`Vector2` **size** = `Vector2(0, 0)`

Width and height in meters. `Vector2(0, 0)` reads the whole file. On invalid input: a negative number, or only one of the two at 0, stops the import with an error.

## Decisions

| Question | Decision | Example |
|---|---|---|
| Why an import and not a button? | Pictures, sounds and models work the same way. (decided by the agent, 2026-12-20) | `load("res://maps/liechtenstein.osm.pbf")` |
| Why are the options here again? | The import dock shows the options of an importer. They have the names of `OSMOptions`. (decided by the agent, 2026-12-20) | `config.set_value("params", "size", Vector2(2000, 2000))` |

## Example

**GDScript**
```gdscript
var config := ConfigFile.new()
config.load("res://maps/liechtenstein.osm.pbf.import")
config.set_value("params", "size", Vector2(2000, 2000))
config.save("res://maps/liechtenstein.osm.pbf.import")
EditorInterface.get_resource_filesystem().reimport_files(["res://maps/liechtenstein.osm.pbf"])
```

**C#**
```csharp
var config = new ConfigFile();
config.Load(path: "res://maps/liechtenstein.osm.pbf.import");
config.SetValue(section: "params", key: "size", value: new Vector2(x: 2000, y: 2000));
config.Save(path: "res://maps/liechtenstein.osm.pbf.import");
EditorInterface.Singleton.GetResourceFilesystem().ReimportFiles(files: ["res://maps/liechtenstein.osm.pbf"]);
```

## Guides

- [City maps](City-Maps)
