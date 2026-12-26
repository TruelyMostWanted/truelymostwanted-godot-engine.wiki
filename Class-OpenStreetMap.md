# OpenStreetMap

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#936](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/936)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

The streets, areas and places of a part of the world, in meters.

OpenStreetMap and OSM are trademarks of the OpenStreetMap Foundation, used here as its [trademark policy](https://osmfoundation.org/wiki/Trademark_Policy) allows. This engine and its classes are not endorsed by or affiliated with the OpenStreetMap Foundation.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Enumerations](#enumerations)<br>
&emsp;5.1\. [enum FeatureType](#enum-featuretype)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [attribution](#attribution)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [find_features](#find_features)<br>
&emsp;7.2\. [get_bounds](#get_bounds)<br>
&emsp;7.3\. [get_feature_center](#get_feature_center)<br>
&emsp;7.4\. [get_feature_count](#get_feature_count)<br>
&emsp;7.5\. [get_feature_holes](#get_feature_holes)<br>
&emsp;7.6\. [get_feature_id](#get_feature_id)<br>
&emsp;7.7\. [get_feature_points](#get_feature_points)<br>
&emsp;7.8\. [get_feature_tags](#get_feature_tags)<br>
&emsp;7.9\. [get_feature_type](#get_feature_type)<br>
&emsp;7.10\. [get_latitude](#get_latitude)<br>
&emsp;7.11\. [get_longitude](#get_longitude)<br>
&emsp;7.12\. [get_position](#get_position)<br>
8\. [Decisions](#decisions)<br>
9\. [Example](#example)<br>
10\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** holds what was read from a map file and answers questions about it.
- **Does not:** read files (that is [OSMDeserializer](Class-OSMDeserializer)), draw (that is [OpenStreetMap2D](Class-OpenStreetMap2D)) or hold colors (that is [OpenStreetMapStyle](Class-OpenStreetMapStyle)).
- **Used by:** [OpenStreetMap2D](Class-OpenStreetMap2D) and the user's scripts.
- **Data model:** [#1512](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1512), `OpenStreetMap`.

## Description

A map file in the project becomes an `OpenStreetMap` by itself. In the running game, [OSMDeserializer](Class-OSMDeserializer) makes one.

- **Features:** every street, house, forest or bus stop is one feature with a number from 0. It has a type, a shape and tags. The numbers change when the file is read again, so save [get_feature_id](#get_feature_id) instead.
- **Tags** are pairs of words from the file, such as `highway` = `residential` or `name` = `Landstrasse`. The [list of all tags](https://wiki.openstreetmap.org/wiki/Map_features) is in the OpenStreetMap wiki.
- **Positions** are meters from the center of the map. `x` points east and `y` points south, as everywhere in 2D.
- **Exact:** the projection is Mercator on the WGS84 ellipsoid, with the scale of the center. Within 20 km of it, distances are less than 1 % wrong, up to 70 degrees north or south.
- **Not included:** the sea. The file only has its coastline, a line with `natural` = `coastline`.

Emits `changed` when a file is loaded into it. The methods only read, so they can be called from several threads, as long as the map is not loaded again at the same time. It works the same on all platforms and on the web.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `String` | [attribution](#attribution) = `""` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `PackedInt32Array` | [find_features](#find_features)(tag_key: `String`, tag_value: `String` = `""`) const |
| 0.4.0 | `Rect2` | [get_bounds](#get_bounds)() const |
| 0.4.0 | `Vector2` | [get_feature_center](#get_feature_center)(index: `int`) const |
| 0.4.0 | `int` | [get_feature_count](#get_feature_count)() const |
| 0.4.0 | `Array[PackedVector2Array]` | [get_feature_holes](#get_feature_holes)(index: `int`) const |
| 0.4.0 | `String` | [get_feature_id](#get_feature_id)(index: `int`) const |
| 0.4.0 | `PackedVector2Array` | [get_feature_points](#get_feature_points)(index: `int`) const |
| 0.4.0 | `Dictionary` | [get_feature_tags](#get_feature_tags)(index: `int`) const |
| 0.4.0 | `FeatureType` | [get_feature_type](#get_feature_type)(index: `int`) const |
| 0.4.0 | `float` | [get_latitude](#get_latitude)(position: `Vector2`) const |
| 0.4.0 | `float` | [get_longitude](#get_longitude)(position: `Vector2`) const |
| 0.4.0 | `Vector2` | [get_position](#get_position)(latitude: `float`, longitude: `float`) const |

## Enumerations

### enum FeatureType

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.4.0 | `FEATURE_TYPE_POINT` | 0 | One place, such as a bus stop, a tree or a shop. |
| 0.4.0 | `FEATURE_TYPE_LINE` | 1 | A street, a river, a wall. |
| 0.4.0 | `FEATURE_TYPE_AREA` | 2 | A house, a lake, a forest. |

## Property Descriptions

### attribution
`String` **attribution** = `""`

The credit that has to be shown with the map. [OSMDeserializer](Class-OSMDeserializer) and the import write "© OpenStreetMap contributors, openstreetmap.org/copyright" here. [OpenStreetMap2D](Class-OpenStreetMap2D) shows it. Use it for your own credits page too.

Change it only to add to it, or for a map you have drawn yourself. On invalid input: every text is allowed. An empty one shows nothing.

## Method Descriptions

### find_features
`PackedInt32Array` **find_features**(tag_key: `String`, tag_value: `String` = `""`) const

The numbers of all features with this tag, in the order of the file. Without `tag_value`, every value counts: `find_features("building")` finds all houses. Upper and lower case matter. On invalid input: an unknown key or value gives an empty list. An empty key gives an error and an empty list.

### get_bounds
`Rect2` **get_bounds**() const

The part of the world that was read, in meters. Features at the edge are whole, so they can reach out of it. An empty map gives an empty rectangle. On invalid input: there is none, the call takes nothing.

### get_feature_center
`Vector2` **get_feature_center**(index: `int`) const

A position to put a marker or a name: the place itself, the middle of a line along its length, or a point inside an area. On invalid input: an index that does not exist gives an error and `Vector2(0, 0)`.

### get_feature_count
`int` **get_feature_count**() const

How many features the map has. An empty map has 0. On invalid input: there is none, the call takes nothing.

### get_feature_holes
`Array[PackedVector2Array]` **get_feature_holes**(index: `int`) const

The holes of an area, such as courtyards or islands. Lines, points and most areas have none. On invalid input: an index that does not exist gives an error and an empty list.

### get_feature_id
`String` **get_feature_id**(index: `int`) const

The name of the feature in OpenStreetMap, such as `way/28712183`. Behind `https://www.openstreetmap.org/` it is a link to it. Two features can have the same one, if an area has several parts. On invalid input: an index that does not exist gives an error and an empty text.

### get_feature_points
`PackedVector2Array` **get_feature_points**(index: `int`) const

The shape in meters: one position for a place, all points of a line, or the border of an area. The first point of a border is not repeated at the end. On invalid input: an index that does not exist gives an error and an empty list.

### get_feature_tags
`Dictionary` **get_feature_tags**(index: `int`) const

All tags, keys and values as `String`. It is a copy, so changes do not change the map. On invalid input: an index that does not exist gives an error and an empty `Dictionary`.

### get_feature_type
`FeatureType` **get_feature_type**(index: `int`) const

Place, line or area. On invalid input: an index that does not exist gives an error and `FEATURE_TYPE_POINT`.

### get_latitude
`float` **get_latitude**(position: `Vector2`) const

The latitude in degrees of a position in meters. `get_latitude(Vector2.ZERO)` is the center of the map. On invalid input: an empty map, or a position that is not a finite number, gives an error and 0.

### get_longitude
`float` **get_longitude**(position: `Vector2`) const

The longitude in degrees of a position in meters, from -180 to 180. On invalid input: as for [get_latitude](#get_latitude).

### get_position
`Vector2` **get_position**(latitude: `float`, longitude: `float`) const

The position in meters of a place on earth. It can be outside of the map. First north or south, then east or west, as in most map apps. On invalid input: an empty map, a latitude beyond 85 degrees, a longitude beyond 180 degrees, or a number that is not finite gives an error and `Vector2(0, 0)`.

## Decisions

| Question | Decision | Example |
|---|---|---|
| Why is the class named after the format? | As for JSON, CSV and INI, everybody knows at once what it reads. The foundation behind the map allows the name for software that works with its data. (decided by me, 2026-12-20) | `load("res://maps/liechtenstein.osm.pbf")` |
| Why two numbers and not one `Vector2` for degrees? | A `Vector2` would be up to 1.7 m wrong, and nobody remembers which of the two comes first. (decided by the agent, 2026-12-20) | `city.get_position(47.1407, 9.5219)` |
| Why are all tags texts? | They are texts in the file, and many are no clean numbers, such as `maxspeed` = `30 mph`. (decided by the agent, 2026-12-20) | `int(tags.get("building:levels", "1"))` |
| Why no calls to add a street? | A map comes from a file. For an invented town, draw it in a map editor such as [JOSM](https://josm.openstreetmap.de/) and save it as `.osm`. (decided by the agent, 2026-12-20) | `load("res://maps/my_island.osm")` |
| Why a center for every feature? | A school is sometimes a place and sometimes an area. A marker should not care. (decided by the agent, 2026-12-20) | `city.get_feature_center(index)` |

## Example

**GDScript**
```gdscript
var city: OpenStreetMap = load("res://maps/liechtenstein.osm.pbf")
for index in city.find_features("amenity", "school"):
	var tags := city.get_feature_tags(index)
	print(tags.get("name", "School"), " at ", city.get_feature_center(index))
```

**C#**
```csharp
var city = GD.Load<OpenStreetMap>(path: "res://maps/liechtenstein.osm.pbf");
foreach (int index in city.FindFeatures(tagKey: "amenity", tagValue: "school"))
{
    var tags = city.GetFeatureTags(index: index);
    string name = tags.TryGetValue(key: "name", value: out Variant value) ? value.AsString() : "School";
    GD.Print($"{name} at {city.GetFeatureCenter(index: index)}");
}
```

## Guides

- [City maps](City-Maps)
