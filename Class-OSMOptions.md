# OSMOptions

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#936](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/936)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Which part of an OpenStreetMap file is read.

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

- **Does:** holds the center, the size and the limit for one map.
- **Does not:** read the file (that is [OSMDeserializer](Class-OSMDeserializer)) or choose colors (that is [OpenStreetMapStyle](Class-OpenStreetMapStyle)).
- **Used by:** [OSMDeserializer](Class-OSMDeserializer). The import dock has the same four options.
- **Data model:** [#1512](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1512), `OSMOptions`.

## Description

Files often hold a whole country. Set a center and a size, and only this square is kept. The center becomes position (0, 0) of the map.

On openstreetmap.org, a right click and "Show address" gives latitude and longitude of a place.

It only holds values. It works the same on all platforms and on the web.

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

North or south, in degrees from -85 to 85. If latitude and longitude are both 0, the middle of the file is used. On invalid input: another number is kept, and reading gives `ERR_INVALID_PARAMETER`.

### center_longitude
`float` **center_longitude** = `0.0`

East or west, in degrees from -180 to 180. On invalid input: as for [center_latitude](#center_latitude).

### max_points
`int` **max_points** = `2000000`

Reading stops with an error when the map gets more points than this. 2,000,000 points need about 34 MB. Raise it only if you know the memory of your players.

Tags and parts are limited with it, so a small harmful file cannot fill the memory. Tags, members of areas and, with a `size`, the places and lines inside the square may each be 2 x `max_points` + 40,000. The texts of the tags may have about four times as many characters. Above that, reading stops with `ERR_OUT_OF_MEMORY` too.

On invalid input: a number below 1 is kept, and reading gives `ERR_INVALID_PARAMETER`.

### size
`Vector2` **size** = `Vector2(0, 0)`

Width and height in meters. `Vector2(0, 0)` reads the whole file. On invalid input: a negative number, or only one of the two at 0, is kept, and reading gives `ERR_INVALID_PARAMETER`.

## Decisions

| Question | Decision | Example |
|---|---|---|
| Why a center and a size, and not four edges in degrees? | "2 km around the town hall" is what a game wants. Nobody thinks in four edges. (decided by the agent, 2026-12-20) | `options.size = Vector2(2000, 2000)` |
| Why is there a limit? | Berlin as a whole needs about 220 MB. An error is better than a crash on a phone. (decided by the agent, 2026-12-20) | `options.max_points = 5000000` |

## Example

**GDScript**
```gdscript
var options := OSMOptions.new()
options.center_latitude = 47.1392
options.center_longitude = 9.5215
options.size = Vector2(2000, 2000)
```

**C#**
```csharp
var options = new OsmOptions
{
    CenterLatitude = 47.1392,
    CenterLongitude = 9.5215,
    Size = new Vector2(x: 2000, y: 2000),
};
```

## Guides

- [City maps](City-Maps)
