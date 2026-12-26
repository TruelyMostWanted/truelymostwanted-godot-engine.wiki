# OpenStreetMapStyle

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#936](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/936)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

The look of a map: one background and a list of rules.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [What Applies When](#what-applies-when)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [background_color](#background_color)<br>
&emsp;6.2\. [rules](#rules)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [create_default](#create_default)<br>
8\. [Decisions](#decisions)<br>
9\. [Example](#example)<br>
10\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** holds the background color and the rules, from bottom to top.
- **Does not:** say how one kind of street looks (that is [OpenStreetMapStyleRule](Class-OpenStreetMapStyleRule)) or draw (that is [OpenStreetMap2D](Class-OpenStreetMap2D)).
- **Used by:** [OpenStreetMap2D](Class-OpenStreetMap2D) and the inspector.
- **Data model:** [#1512](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1512), `OpenStreetMapStyle`.

## Description

An [OpenStreetMap2D](Class-OpenStreetMap2D) without a style uses a built-in look. To change it, click "Create Style" in the inspector of the node. You get a copy of the built-in look with all its rules.

- **Order:** rules further down in the list are drawn on top.
- **One feature, one rule:** if several rules fit, the last one counts. So a general rule stands first, and an exception after it.
- **No rule:** a feature without a rule is not drawn.
- **Shared:** several maps can use one style. A change is seen at once, also while the game runs.
- **Threads and platforms:** change it from the main thread only. It works the same on all platforms and on the web.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `Color` | [background_color](#background_color) = `Color(0.94, 0.93, 0.89, 1)` |
| 0.4.0 | `Array[OpenStreetMapStyleRule]` | [rules](#rules) = `[]` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `OpenStreetMapStyle` | [create_default](#create_default)() static |

## What Applies When

| When | What applies or shows |
|---|---|
| Only one map needs another color | Use [set_color_override](Class-OpenStreetMap2D#set_color_override) at the node. The style stays as it is. |
| The look changes with day and night | That is two styles. Your game swaps them, see [the guide](City-Maps#8-change-the-colors-at-night). |

## Property Descriptions

### background_color
`Color` **background_color** = `Color(0.94, 0.93, 0.89, 1)`

Fills the bounds of the map below everything else. Take a color without alpha to see what lies behind the map. Every color is allowed.

### rules
`Array[OpenStreetMapStyleRule]` **rules** = `[]`

The rules, from bottom to top. With an empty list, only the background is drawn. On invalid input: an empty entry is skipped.

## Method Descriptions

### create_default
`OpenStreetMapStyle` **create_default**() static

A new style with the rules of the built-in look. The button "Create Style" does the same. On invalid input: there is none, the call takes nothing.

The built-in look has these 18 rules, from bottom to top. The colors can still get better in the playtest, the order and widths stay.

| Color category | tag_key | tag_values | color | width | outline | min_pixels_per_meter |
|---|---|---|---|---|---|---|
| Built-Up Area | `landuse` | residential, commercial, retail, industrial, construction | `#e6e1d5` |  |  | 0 |
| Grass | `landuse` | meadow, grass, village_green, recreation_ground, cemetery, allotments, greenfield | `#cfe0b0` |  |  | 0 |
| Grass | `natural` | grassland, scrub, heath | `#cfe0b0` |  |  | 0 |
| Grass | `leisure` | park, garden, pitch, playground | `#b9d998` |  |  | 0 |
| Farmland | `landuse` | farmland | `#e6dfb4` |  |  | 0 |
| Farmland | `landuse` | orchard, vineyard | `#c5d49a` |  |  | 0 |
| Forest | `landuse` | forest | `#9cc487` |  |  | 0 |
| Forest | `natural` | wood | `#9cc487` |  |  | 0 |
| Sand | `natural` | beach, sand | `#f3e2ab` |  |  | 0 |
| Water | `natural` | water | `#8fbfe0` |  |  | 0 |
| Water | `landuse` | reservoir, basin | `#8fbfe0` |  |  | 0 |
| Rivers | `waterway` | river, stream, canal, drain, ditch | `#8fbfe0` | 3 |  | 0 |
| Rails | `railway` | rail, light_rail, narrow_gauge, tram | `#b9b1a3` | 2 |  | 0 |
| Paths | `highway` | footway, path, steps, track, cycleway | `#c9a27a` | 1.6 |  | 0.6 |
| Side Streets | `highway` | residential, living_street, unclassified, service | `#ffffff` | 5 | `#b9b1a3`, 0.8 | 0 |
| Side Streets | `highway` | pedestrian | `#f3e3cf` | 6 | `#b9b1a3`, 0.8 | 0 |
| Main Roads | `highway` | motorway, trunk, primary, secondary, tertiary, each also with `_link` | `#fad473` | 9 | `#b88c33`, 1 | 0 |
| Buildings | `building` | all | `#c9b7a6` |  | `#93806f`, 0.8 | 0 |

The first column names the [ColorCategory](Class-OpenStreetMap2D#enum-colorcategory) of these tags, also in a style of your own. A node can change the color of such a category without changing the style.

## Decisions

| Question | Decision | Example |
|---|---|---|
| Why is a new style empty? | An empty list that fills itself could never be saved as empty. (decided by the agent, 2026-12-20) | `OpenStreetMapStyle.create_default()` |
| Why does the last rule win? | It is also the one on top. One order for both. (decided by the agent, 2026-12-20) | `rules.append(exception)` |
| Why does a style have no simple colors next to its rules? | Then two places of one style would name the color of water. The simple colors are at the node, as `Theme` and theme overrides are two places with a clear order. (decided by the agent, 2026-12-20) | `city.set_color_override(OpenStreetMap2D.COLOR_CATEGORY_WATER, Color.TEAL)` |

## Example

**GDScript**
```gdscript
var water := OpenStreetMapStyleRule.new()
water.tag_key = "natural"
water.tag_values = ["water"]
water.color = Color.STEEL_BLUE
var blueprint := OpenStreetMapStyle.new()
blueprint.background_color = Color.MIDNIGHT_BLUE
blueprint.rules = [water]
$City.style = blueprint
```

**C#**
```csharp
var water = new OpenStreetMapStyleRule
{
    TagKey = "natural",
    TagValues = ["water"],
    Color = Colors.SteelBlue,
};
var blueprint = new OpenStreetMapStyle
{
    BackgroundColor = Colors.MidnightBlue,
    Rules = [water],
};
GetNode<OpenStreetMap2D>(path: "City").Style = blueprint;
```

## Guides

- [City maps](City-Maps)
