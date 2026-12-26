# OpenStreetMapStyleRule

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#936](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/936)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Color and width of one kind of street or area.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [color](#color)<br>
&emsp;4.2\. [min_pixels_per_meter](#min_pixels_per_meter)<br>
&emsp;4.3\. [outline_color](#outline_color)<br>
&emsp;4.4\. [outline_width](#outline_width)<br>
&emsp;4.5\. [tag_key](#tag_key)<br>
&emsp;4.6\. [tag_values](#tag_values)<br>
&emsp;4.7\. [width](#width)<br>
5\. [Decisions](#decisions)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** says which features it means and how they look.
- **Does not:** hold the order of the rules (that is [OpenStreetMapStyle](Class-OpenStreetMapStyle)).
- **Used by:** [OpenStreetMapStyle](Class-OpenStreetMapStyle).
- **Data model:** [#1512](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1512), `OpenStreetMapStyleRule`.

## Description

A rule looks at one tag. `tag_key` = `highway` with `tag_values` = `primary`, `secondary` means all larger streets. Areas are filled, lines are drawn with their width. Places are not drawn. Use [find_features](Class-OpenStreetMap#find_features) and put your own scenes there.

- **Widths are meters,** so a street fits the cars at every zoom.
- **Hide something:** remove its rule, or give an exception the color `Color.TRANSPARENT` and no outline.

Change it from the main thread only. It works the same on all platforms and on the web.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `Color` | [color](#color) = `Color(0.7, 0.7, 0.7, 1)` |
| 0.4.0 | `float` | [min_pixels_per_meter](#min_pixels_per_meter) = `0.0` |
| 0.4.0 | `Color` | [outline_color](#outline_color) = `Color(0.4, 0.4, 0.4, 1)` |
| 0.4.0 | `float` | [outline_width](#outline_width) = `0.0` |
| 0.4.0 | `String` | [tag_key](#tag_key) = `""` |
| 0.4.0 | `PackedStringArray` | [tag_values](#tag_values) = `PackedStringArray()` |
| 0.4.0 | `float` | [width](#width) = `4.0` |

## Property Descriptions

### color
`Color` **color** = `Color(0.7, 0.7, 0.7, 1)`

Fills the area or the line. A [color override](Class-OpenStreetMap2D#description) at a node wins over it, if the tag has a category. Every color is allowed.

### min_pixels_per_meter
`float` **min_pixels_per_meter** = `0.0`

The rule counts only if a meter is at least this many pixels long on the screen, with all scales and the zoom of the camera. 0 means always. On invalid input: a negative or not finite number gives an error and changes nothing.

### outline_color
`Color` **outline_color** = `Color(0.4, 0.4, 0.4, 1)`

The color of the edge on both sides of a line, or around an area. Every color is allowed.

### outline_width
`float` **outline_width** = `0.0`

The width of the edge in meters. 0 means no edge. It lies outside of a line, so the street gets wider. On invalid input: as for [min_pixels_per_meter](#min_pixels_per_meter).

### tag_key
`String` **tag_key** = `""`

The key of the tag, such as `highway`, `building`, `landuse` or `natural`. The [list of all tags](https://wiki.openstreetmap.org/wiki/Map_features) is in the OpenStreetMap wiki. On invalid input: an empty or unknown key fits nothing.

### tag_values
`PackedStringArray` **tag_values** = `PackedStringArray()`

The values that count. An empty list means every value, such as all kinds of `building`. On invalid input: an unknown value fits nothing.

### width
`float` **width** = `4.0`

The width of a line in meters, without its edge. Areas do not use it. On invalid input: as for [min_pixels_per_meter](#min_pixels_per_meter).

## Decisions

| Question | Decision | Example |
|---|---|---|
| Why meters and not pixels? | Cars, houses and streets keep their proportions. A map that is seen from far away can use a second style with wider streets. (decided by the agent, 2026-12-20) | `rule.width = 9.0` |
| Why texts for the kinds and no enum? | There are thousands of values, and they change. The list belongs to OpenStreetMap. (decided by the agent, 2026-12-20) | `rule.tag_values = ["residential"]` |

## Example

**GDScript**
```gdscript
var footway := OpenStreetMapStyleRule.new()
footway.tag_key = "highway"
footway.tag_values = ["footway", "path", "steps"]
footway.color = Color.SANDY_BROWN
footway.width = 1.5
footway.min_pixels_per_meter = 1.0
```

**C#**
```csharp
var footway = new OpenStreetMapStyleRule
{
    TagKey = "highway",
    TagValues = ["footway", "path", "steps"],
    Color = Colors.SandyBrown,
    Width = 1.5f,
    MinPixelsPerMeter = 1.0f,
};
```

## Guides

- [City maps](City-Maps)
