# OSMDeserializer

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#936](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/936)

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Reads OpenStreetMap files into an [OpenStreetMap](Class-OpenStreetMap).

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Methods](#methods)<br>
4\. [Method Descriptions](#method-descriptions)<br>
&emsp;4.1\. [deserialize_from_file](#deserialize_from_file)<br>
&emsp;4.2\. [request_deserialize_from_file_into](#request_deserialize_from_file_into)<br>
&emsp;4.3\. [try_deserialize_from_file](#try_deserialize_from_file)<br>
5\. [Decisions](#decisions)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** reads `.osm` and `.osm.pbf` files, at once or in the background.
- **Does not:** load anything from the internet, import files of the project (that is [ResourceImporterOSM](Class-ResourceImporterOSM)), or hold the result (that is [OpenStreetMap](Class-OpenStreetMap)).
- **Used by:** [ResourceImporterOSM](Class-ResourceImporterOSM) and the user's scripts.
- **Data model:** no data of its own. It fills the one of [#1512](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1512), `OpenStreetMap`.

## Description

Use it for files that arrive while the game runs, for example one that the player has chosen. Files in the project are imported, so `load()` is enough for them.

- **Where files come from:** the export button of [openstreetmap.org](https://www.openstreetmap.org/export) saves a small part as `.osm`. [Geofabrik](https://download.geofabrik.de/) has countries and cities as `.osm.pbf`.
- **A part of the file:** set a center and a size in [OSMOptions](Class-OSMOptions). The rest of the file is read past and never kept.
- **The edge:** a street or house with at least one point in this square is there as a whole. A very large forest that only surrounds the square is missing.
- **Closed lines:** a house, a lake or a park is an area. A street or a wall stays a line, also if it ends where it began.
- **Which one to take:** `.osm.pbf` is more than ten times smaller than `.osm`, and much faster.

All methods are static. The direct calls can run on any thread. Without threads, as on the web, a request works in small steps between the frames. It works the same on all platforms.

On invalid input, all three calls give the same errors:

| Case | Error |
|---|---|
| File missing | `ERR_FILE_NOT_FOUND` |
| No map file, or map tiles with the same ending `.pbf` | `ERR_FILE_UNRECOGNIZED` |
| Damaged file, or a block larger than the format allows | `ERR_FILE_CORRUPT` |
| Packed with LZMA or LZ4, or needs something that is not supported, such as old versions of the map | `ERR_UNAVAILABLE` |
| Nothing at the chosen center. The text names the part of the world that is in the file. | `ERR_DOES_NOT_EXIST` |
| More points than `max_points`. The text says to set `size`. | `ERR_OUT_OF_MEMORY` |
| Wrong options, such as a latitude of 200 | `ERR_INVALID_PARAMETER` |

Parts that are missing in the file are no error. Every file cuts through a border or a river somewhere. The rest loads, with one warning that counts the missing parts. Points beyond 85 degrees north or south are left out and counted too.

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `OpenStreetMap` | [deserialize_from_file](#deserialize_from_file)(path: `String`, options: `OSMOptions` = `null`) static |
| 0.4.0 | `LoadRequest` | [request_deserialize_from_file_into](#request_deserialize_from_file_into)(path: `String`, target: `OpenStreetMap`, options: `OSMOptions` = `null`) static |
| 0.4.0 | `DataResult` | [try_deserialize_from_file](#try_deserialize_from_file)(path: `String`, options: `OSMOptions` = `null`) static |

## Method Descriptions

### deserialize_from_file
`OpenStreetMap` **deserialize_from_file**(path: `String`, options: `OSMOptions` = `null`) static

Reads a file and returns the map. The game waits until it is done. Without `options`, the whole file is read. On invalid input: prints the error and returns `null`.

A file that would cost far more memory or time than a real map is refused too, by all three calls:

- Too many tags or parts for [max_points](Class-OSMOptions#max_points): `ERR_OUT_OF_MEMORY`.
- A tag longer than 1 MB, more than 100 elements inside each other, more than 1,048,576 texts or groups in one block, or an area with far too many borders and holes: `ERR_FILE_CORRUPT`.

### request_deserialize_from_file_into
`LoadRequest` **request_deserialize_from_file_into**(path: `String`, target: `OpenStreetMap`, options: `OSMOptions` = `null`) static

Reads a file in the background and returns a running [LoadRequest](Class-LoadRequest#planned-changes), with progress and `cancel()`. `target` is filled in the last step, then `finished` comes. An [OpenStreetMap2D](Class-OpenStreetMap2D) that shows `target` changes by itself. On invalid input: the request fails, `get_result()` has the reason, and `target` stays as it was. Without a `target`, it fails with `ERR_INVALID_PARAMETER`.

### try_deserialize_from_file
`DataResult` **try_deserialize_from_file**(path: `String`, options: `OSMOptions` = `null`) static

Like [deserialize_from_file](#deserialize_from_file), but returns a [DataResult](Class-DataResult) with the map or the error, and the warnings. On invalid input: prints nothing, the result has the error.

## Decisions

| Question | Decision | Example |
|---|---|---|
| Why such long names? | They are the names that all other formats of this engine use. Only the calls a map needs are there. (decided by the agent, 2026-12-20) | `OSMDeserializer.try_deserialize_from_file(path)` |
| Why no download? | The free servers are not made for games, see [City maps](City-Maps#the-rules-of-the-data). A game that needs it uses `HTTPRequest` with a server of its own. (decided by the agent, 2026-12-20) | `http.download_file = "user://town.osm.pbf"` |
| Why is a missing part no error? | In the file of Monaco, 33,902 parts are missing. That is normal. (decided by the agent, 2026-12-20) | `result.get_warnings()` |

## Example

**GDScript**
```gdscript
var options := OSMOptions.new()
options.center_latitude = 47.1392
options.center_longitude = 9.5215
options.size = Vector2(2000, 2000)
var city := OSMDeserializer.deserialize_from_file("user://liechtenstein.osm.pbf", options)
if city:
	$City.map = city
```

**C#**
```csharp
var options = new OsmOptions
{
    CenterLatitude = 47.1392,
    CenterLongitude = 9.5215,
    Size = new Vector2(x: 2000, y: 2000),
};
OpenStreetMap city = OsmDeserializer.DeserializeFromFile(path: "user://liechtenstein.osm.pbf", options: options);
if (city != null)
{
    GetNode<OpenStreetMap2D>(path: "City").Map = city;
}
```

## Guides

- [City maps](City-Maps)
