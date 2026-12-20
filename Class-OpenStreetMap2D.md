# OpenStreetMap2D

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟡 Planned<br>
> **FEATURE:** [#936](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/936)

**Inherits:** [Node2D](https://docs.godotengine.org/en/stable/classes/class_node2d.html) < [CanvasItem](https://docs.godotengine.org/en/stable/classes/class_canvasitem.html) < [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Shows a map of a real place in a 2D scene.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Tutorials](#tutorials)<br>
4\. [Properties](#properties)<br>
5\. [Methods](#methods)<br>
6\. [Enumerations](#enumerations)<br>
&emsp;6.1\. [enum ColorCategory](#enum-colorcategory)<br>
7\. [Property Descriptions](#property-descriptions)<br>
&emsp;7.1\. [attribution_visible](#attribution_visible)<br>
&emsp;7.2\. [map](#map)<br>
&emsp;7.3\. [pixels_per_meter](#pixels_per_meter)<br>
&emsp;7.4\. [style](#style)<br>
8\. [Method Descriptions](#method-descriptions)<br>
&emsp;8.1\. [clear_color_override](#clear_color_override)<br>
&emsp;8.2\. [get_category_color](#get_category_color)<br>
&emsp;8.3\. [global_to_map](#global_to_map)<br>
&emsp;8.4\. [has_color_override](#has_color_override)<br>
&emsp;8.5\. [map_to_global](#map_to_global)<br>
&emsp;8.6\. [set_color_override](#set_color_override)<br>
9\. [Open Names](#open-names)<br>
10\. [Decisions](#decisions)
<!-- /toc -->

## Responsibility

- **Does:** draws an [OpenStreetMap](Class-OpenStreetMap) with an [OpenStreetMapStyle](Class-OpenStreetMapStyle), holds single colors that differ from it, shows its credit, and converts positions.
- **Does not:** read files (that is [OSMDeserializer](Class-OSMDeserializer)), decide what is drawn, in which order and how wide (that is [OpenStreetMapStyle](Class-OpenStreetMapStyle)), find ways (that is [PathGraph2D](Class-PathGraph2D)), or make houses solid.
- **Used by:** the user's scenes and scripts.
- **Data model:** [#1512](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1512), `OpenStreetMap2D`.

## Description

Add the node and drag a map file onto `map`. Use a [Camera2D](https://docs.godotengine.org/en/stable/classes/class_camera2d.html) to move and zoom. Inside a [Control](https://docs.godotengine.org/en/stable/classes/class_control.html) with `clip_contents` it becomes a minimap or a map screen.

- **The center** of the map is at the position of the node.
- **The look** has a clear order, like the theme of a control:
  1. Without a style, the built-in look counts. A [style](#style) of your own takes its place.
  2. A color override at this node wins over both.
- **Color overrides:** in the inspector, the group "Color Overrides" has one color for each [category](#enum-colorcategory), such as Water or Buildings. Off means that the style decides, and the color of the style is shown there. An override only changes a color. What is drawn, its order and its width stay with the style.
- **Which category?** The rule that draws a feature decides. If it looks at `highway`, then `highway` = `primary` counts as a main road. A rule for another tag, such as `amenity` or `bridge`, has no category and keeps its color. An exception inside a category, such as a rule only for `landuse` = `cemetery`, is recolored too as long as Grass is ticked.
- **Real theme overrides** exist only on `Control` and `Window`. A `Node2D` has no theme, so this node has its own group.
- **The credit:** the data is free, but its source must be named. So the node shows [attribution](Class-OpenStreetMap#attribution) in the lower right corner of the part that is visible. It keeps its size at every zoom. It lies above everything else in the window, also above other canvas layers. A hidden node shows no credit.
- **Speed:** only the visible part is prepared and drawn, in squares of 256 m. A square that comes into view for the first time may appear one or two frames later.

Set its properties from the main thread only. It works the same on all platforms and on the web, with every renderer. It never uses the internet.

**GDScript**
```gdscript
@onready var city: OpenStreetMap2D = $City

func _ready() -> void:
	city.map = load("res://maps/liechtenstein.osm.pbf")
	city.pixels_per_meter = 8.0
	city.set_color_override(OpenStreetMap2D.COLOR_CATEGORY_WATER, Color.TEAL)
	$Car.global_position = city.map_to_global(city.map.get_position(47.1407, 9.5219))
```

**C#**
```csharp
public override void _Ready()
{
    var city = GetNode<OpenStreetMap2D>(path: "City");
    city.Map = GD.Load<OpenStreetMap>(path: "res://maps/liechtenstein.osm.pbf");
    city.PixelsPerMeter = 8.0f;
    city.SetColorOverride(category: OpenStreetMap2D.ColorCategory.Water, color: Colors.Teal);
    Vector2 townHall = city.Map.GetPosition(latitude: 47.1407, longitude: 9.5219);
    GetNode<Node2D>(path: "Car").GlobalPosition = city.MapToGlobal(mapPosition: townHall);
}
```

The Scene dock shows a warning at the node in these cases:

| Warning | Why |
|---|---|
| No `map` | Nothing is drawn. |
| A map without features | Often the center is in a place the file does not have. |

## Tutorials

- [City maps](City-Maps)

## Properties

| Type | Name | Default |
|---|---|---|
| `bool` | [attribution_visible](#attribution_visible) | `true` |
| `OpenStreetMap` | [map](#map) | `null` |
| `float` | [pixels_per_meter](#pixels_per_meter) | `1.0` |
| `OpenStreetMapStyle` | [style](#style) | `null` |

## Methods

| Return | Signature |
|---|---|
| `void` | [clear_color_override](#clear_color_override)(category: `ColorCategory`) |
| `Color` | [get_category_color](#get_category_color)(category: `ColorCategory`) const |
| `Vector2` | [global_to_map](#global_to_map)(global_position: `Vector2`) const |
| `bool` | [has_color_override](#has_color_override)(category: `ColorCategory`) const |
| `Vector2` | [map_to_global](#map_to_global)(map_position: `Vector2`) const |
| `void` | [set_color_override](#set_color_override)(category: `ColorCategory`, color: `Color`) |

## Enumerations

### enum ColorCategory

The exact tag values are in the table of the [built-in look](Class-OpenStreetMapStyle#description).

| Constant | Value | Description |
|---|---|---|
| `COLOR_CATEGORY_BACKGROUND` | 0 | Everything where the map has nothing else. The `background_color` of the style. |
| `COLOR_CATEGORY_MAIN_ROADS` | 1 | `highway`: motorways and the larger streets between and through towns. |
| `COLOR_CATEGORY_SIDE_STREETS` | 2 | `highway`: streets where people live, service roads and pedestrian zones. |
| `COLOR_CATEGORY_PATHS` | 3 | `highway`: footpaths, steps, cycleways and tracks. |
| `COLOR_CATEGORY_ROAD_OUTLINES` | 4 | The edges of main roads, side streets and paths, if the style has some. |
| `COLOR_CATEGORY_BUILDINGS` | 5 | `building`: every house. |
| `COLOR_CATEGORY_BUILDING_OUTLINES` | 6 | The edges of buildings, if the style has some. |
| `COLOR_CATEGORY_RAILS` | 7 | `railway`: trains and trams. |
| `COLOR_CATEGORY_WATER` | 8 | `natural`, `landuse`: lakes, ponds and reservoirs. A wide river is an area in the file, so it belongs here too. |
| `COLOR_CATEGORY_RIVERS` | 9 | `waterway`: rivers, streams and canals that are lines. |
| `COLOR_CATEGORY_GRASS` | 10 | `landuse`, `natural`, `leisure`: meadows, parks, gardens, sports fields and cemeteries. |
| `COLOR_CATEGORY_FOREST` | 11 | `landuse`, `natural`: woods. |
| `COLOR_CATEGORY_FARMLAND` | 12 | `landuse`: fields, orchards and vineyards. |
| `COLOR_CATEGORY_SAND` | 13 | `natural`: beaches and sand. |
| `COLOR_CATEGORY_BUILT_UP_AREA` | 14 | `landuse`: the ground between the houses, also for shops and industry. |
| `COLOR_CATEGORY_MAX` | 15 | Number of categories |

## Property Descriptions

### attribution_visible
`bool` **attribution_visible** = `true`

Shows the credit of the map. Switch it off only if your game names the source in another place, such as a splash screen or the credits page. See [the rules of the data](City-Maps#the-rules-of-the-data).

### map
`OpenStreetMap` **map** = `null`

The map to show. A map that is loaded again is drawn again by itself. On invalid input: `null` is allowed, then nothing is drawn.

### pixels_per_meter
`float` **pixels_per_meter** = `1.0`

How long a meter is. With 8, a car of 4 m is 32 pixels long. Use it instead of `scale`, so child nodes and their pictures keep their size. On invalid input: 0, a negative or a not finite number gives an error and changes nothing.

### style
`OpenStreetMapStyle` **style** = `null`

The look. Color overrides of the node stay when you change it. `null` uses the built-in one. The button "Create Style" in the inspector makes a copy of it that you can change.

## Method Descriptions

### clear_color_override
`void` **clear_color_override**(category: `ColorCategory`)

Takes the override back. The style decides again. Without an override, nothing happens. On invalid input: a category that does not exist gives an error and changes nothing.

### get_category_color
`Color` **get_category_color**(category: `ColorCategory`) const

The color that is used now: the override, otherwise the one of the style. If several rules of the style belong to the category, the first one in the list counts, because general rules stand first. If none does, it is `Color.TRANSPARENT`. On invalid input: a category that does not exist gives an error and `Color.TRANSPARENT`.

### global_to_map
`Vector2` **global_to_map**(global_position: `Vector2`) const

The position on the map, in meters, of a place in the scene. With [get_latitude](Class-OpenStreetMap#get_latitude) and [get_longitude](Class-OpenStreetMap#get_longitude) it becomes a place on earth. On invalid input: a position that is not finite, or a node scaled to 0, gives an error and `Vector2(0, 0)`.

### has_color_override
`bool` **has_color_override**(category: `ColorCategory`) const

If `true`, this node has a color of its own for the category. On invalid input: a category that does not exist gives an error and `false`.

### map_to_global
`Vector2` **map_to_global**(map_position: `Vector2`) const

The place in the scene of a position on the map. It works without a map too. On invalid input: a position that is not finite gives an error and `Vector2(0, 0)`.

### set_color_override
`void` **set_color_override**(category: `ColorCategory`, color: `Color`)

Gives everything of this category one color, only at this node. It is seen at once and can be called every frame, for example for a sunset. Saved scenes keep it. In the inspector and for `set()` each category is a property, such as `color_overrides/water` or `color_overrides/main_roads`, with `null` for off.

An alpha of 0 hides the fill, but not the edge. To leave something out completely, remove its rule from the style. If the style does not draw the category, nothing is seen. On invalid input: a category that does not exist, or a color that is not finite, gives an error and changes nothing.

## Open Names

- `map_to_global` and `global_to_map`: like `map_to_local` of `TileMapLayer`, but with global positions, as in `PathGraph2D`.
- `attribution_visible`: the word of the license. One alternative: `credit_visible`.
- `set_color_override`, `has_color_override`, `clear_color_override`: like `set_color`, `has_color`, `clear_color` of [ColorTokens](Class-ColorTokens). Alternative: `add_` and `remove_`, as for theme overrides of `Control`.

## Decisions

| Question | Decision | Example |
|---|---|---|
| Why are the simple colors at the node and not in the style? | A control does the same: the theme is shared, an override is for one node. In the style, a simple color and a rule would contradict each other. (decided by the agent, 2026-12-20) | `city.set_color_override(OpenStreetMap2D.COLOR_CATEGORY_WATER, Color.TEAL)` |
| Why can a node not change widths? | Widths are the real ones in meters, so cars fit on the streets. Another width is another look, and that is a style. (decided by the agent, 2026-12-20) | `rule.width = 12.0` |
| Why is `cemetery` grass and `pedestrian` a side street? | Fifteen categories fit into one look at the inspector. Finer differences are rules of a style. They are seen as long as the category is not ticked. (decided by the agent, 2026-12-20) | `rule.tag_values = ["cemetery"]` |
| Why does no override name a color token? | An override is a plain color. Two lines of script follow the tokens, see [the guide](City-Maps#8-change-the-colors-at-night). (decided by the agent, 2026-12-20) | `ColorTokenServer.tokens_changed.connect(update_look)` |
| How does the credit stay visible? | The node has a canvas layer of its own above all others. The visible part is the viewport, cut by every parent `Control` with `clip_contents`. Two nodes with the same text in one viewport: the larger visible part shows it. (decided by the agent, 2026-12-20) | `city.attribution_visible` |
| Why is the credit on from the start? | A forgotten credit breaks the license of the data. Nobody should need to know that first. (decided by the agent, 2026-12-20) | `city.attribution_visible = false` |
| Why no control that the player moves and zooms? | It is a feature of its own. A `Control` with `clip_contents` and a few lines do the same for now. (decided by the agent, 2026-12-20) | `$Panel/City.position += event.relative` |
| Why are houses not solid? | Not every game needs it, and thousands of shapes cost time. The guide makes them where they are needed. (decided by the agent, 2026-12-20) | `polygon.polygon = city.map.get_feature_points(index)` |
