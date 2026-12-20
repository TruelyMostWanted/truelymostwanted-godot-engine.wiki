# GeoMapStyle

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟡 Planned<br>
> **FEATURE:** [#936](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/936)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

The look of a map: one background and a list of rules.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Tutorials](#tutorials)<br>
4\. [Properties](#properties)<br>
5\. [Methods](#methods)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [background_color](#background_color)<br>
&emsp;6.2\. [rules](#rules)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [create_default](#create_default)<br>
8\. [Decisions](#decisions)
<!-- /toc -->

## Responsibility

- **Does:** holds the background color and the rules, from bottom to top.
- **Does not:** say how one kind of street looks (that is [GeoMapStyleRule](Class-GeoMapStyleRule)) or draw (that is [GeoMap2D](Class-GeoMap2D)).
- **Used by:** [GeoMap2D](Class-GeoMap2D) and the inspector.
- **Data model:** [#1512](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1512), `GeoMapStyle`.

## Description

A [GeoMap2D](Class-GeoMap2D) without a style uses a built-in look. To change it, click "Create Style" in the inspector of the node. You get a copy of the built-in look with all its rules.

- **Order:** rules further down in the list are drawn on top.
- **One feature, one rule:** if several rules fit, the last one counts. So a general rule stands first, and an exception after it.
- **No rule:** a feature without a rule is not drawn.
- **Shared:** several maps can use one style. A change is seen at once, also while the game runs.

A style that changes with light and dark is two styles. Swap them when [ColorTokenServer](Class-ColorTokenServer) emits `tokens_changed`.

Change it from the main thread only. It works the same on all platforms and on the web.

**GDScript**
```gdscript
var water := GeoMapStyleRule.new()
water.tag_key = "natural"
water.tag_values = ["water"]
water.color = Color.STEEL_BLUE
var blueprint := GeoMapStyle.new()
blueprint.background_color = Color.MIDNIGHT_BLUE
blueprint.rules = [water]
$City.style = blueprint
```

**C#**
```csharp
var water = new GeoMapStyleRule
{
    TagKey = "natural",
    TagValues = ["water"],
    Color = Colors.SteelBlue,
};
var blueprint = new GeoMapStyle
{
    BackgroundColor = Colors.MidnightBlue,
    Rules = [water],
};
GetNode<GeoMap2D>(path: "City").Style = blueprint;
```

The built-in look has these rules, from bottom to top. The colors can still get better in the playtest, the order and widths stay.

| tag_key | tag_values | color | width | outline | min_pixels_per_meter |
|---|---|---|---|---|---|
| `landuse` | residential, commercial, retail, industrial, construction | `#e6e1d5` | | | 0 |
| `landuse` | meadow, grass, farmland, village_green, recreation_ground, orchard, cemetery, allotments, greenfield | `#cfe0b0` | | | 0 |
| `natural` | grassland, scrub, heath | `#cfe0b0` | | | 0 |
| `leisure` | park, garden, pitch, playground | `#b9d998` | | | 0 |
| `landuse` | vineyard | `#c5d49a` | | | 0 |
| `landuse` | forest | `#9cc487` | | | 0 |
| `natural` | wood | `#9cc487` | | | 0 |
| `natural` | water | `#8fbfe0` | | | 0 |
| `waterway` | river, stream, canal, drain, ditch | `#8fbfe0` | 3 | | 0 |
| `railway` | rail, light_rail, narrow_gauge, tram | `#b9b1a3` | 2 | | 0 |
| `highway` | footway, path, steps, track, cycleway | `#c9a27a` | 1.6 | | 0.6 |
| `highway` | residential, living_street, unclassified, service | `#ffffff` | 5 | `#b9b1a3`, 0.8 | 0 |
| `highway` | pedestrian | `#f3e3cf` | 6 | `#b9b1a3`, 0.8 | 0 |
| `highway` | motorway, trunk, primary, secondary, tertiary, each also with `_link` | `#fad473` | 9 | `#b88c33`, 1 | 0 |
| `building` | all | `#c9b7a6` | | `#93806f`, 0.8 | 0 |

## Tutorials

- [City maps](City-Maps)

## Properties

| Type | Name | Default |
|---|---|---|
| `Color` | [background_color](#background_color) | `Color(0.94, 0.93, 0.89, 1)` |
| `Array[GeoMapStyleRule]` | [rules](#rules) | `[]` |

## Methods

| Return | Signature |
|---|---|
| `GeoMapStyle` | [create_default](#create_default)() static |

## Property Descriptions

### background_color
`Color` **background_color** = `Color(0.94, 0.93, 0.89, 1)`

Fills the bounds of the map below everything else. Take a color without alpha to see what lies behind the map. Every color is allowed.

### rules
`Array[GeoMapStyleRule]` **rules** = `[]`

The rules, from bottom to top. With an empty list, only the background is drawn. On invalid input: an empty entry is skipped.

## Method Descriptions

### create_default
`GeoMapStyle` **create_default**() static

A new style with the rules of the built-in look. The button "Create Style" does the same. On invalid input: there is none, the call takes nothing.

## Decisions

| Question | Decision | Example |
|---|---|---|
| Why is a new style empty? | An empty list that fills itself could never be saved as empty. (decided by the agent, 2026-12-20) | `GeoMapStyle.create_default()` |
| Why does the last rule win? | It is also the one on top. One order for both. (decided by the agent, 2026-12-20) | `rules.append(exception)` |
