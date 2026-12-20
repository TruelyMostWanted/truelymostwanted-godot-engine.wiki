# GeoMap2D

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
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [attribution_visible](#attribution_visible)<br>
&emsp;6.2\. [map](#map)<br>
&emsp;6.3\. [pixels_per_meter](#pixels_per_meter)<br>
&emsp;6.4\. [style](#style)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [global_to_map](#global_to_map)<br>
&emsp;7.2\. [map_to_global](#map_to_global)<br>
8\. [Open Names](#open-names)<br>
9\. [Decisions](#decisions)
<!-- /toc -->

## Responsibility

- **Does:** draws a [GeoMap](Class-GeoMap) with a [GeoMapStyle](Class-GeoMapStyle), shows its credit, and converts positions.
- **Does not:** read files (that is [OSMDeserializer](Class-OSMDeserializer)), find ways (that is [PathGraph2D](Class-PathGraph2D)), or make houses solid.
- **Used by:** the user's scenes and scripts.
- **Data model:** [#1512](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1512), `GeoMap2D`.

## Description

Add the node and drag a map file onto `map`. Use a [Camera2D](https://docs.godotengine.org/en/stable/classes/class_camera2d.html) to move and zoom. Inside a [Control](https://docs.godotengine.org/en/stable/classes/class_control.html) with `clip_contents` it becomes a minimap or a map screen.

- **The center** of the map is at the position of the node.
- **The credit:** the data is free, but its source must be named. So the node shows [attribution](Class-GeoMap#attribution) in the lower right corner of the part that is visible. It keeps its size at every zoom. It lies above everything else in the window, also above other canvas layers. A hidden node shows no credit.
- **Speed:** only the visible part is prepared and drawn, in squares of 256 m. A square that comes into view for the first time may appear one or two frames later.

Set its properties from the main thread only. It works the same on all platforms and on the web, with every renderer. It never uses the internet.

**GDScript**
```gdscript
@onready var city: GeoMap2D = $City

func _ready() -> void:
	city.map = load("res://maps/liechtenstein.osm.pbf")
	city.pixels_per_meter = 8.0
	$Car.global_position = city.map_to_global(city.map.get_position(47.1407, 9.5219))
```

**C#**
```csharp
public override void _Ready()
{
    var city = GetNode<GeoMap2D>(path: "City");
    city.Map = GD.Load<GeoMap>(path: "res://maps/liechtenstein.osm.pbf");
    city.PixelsPerMeter = 8.0f;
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
| `GeoMap` | [map](#map) | `null` |
| `float` | [pixels_per_meter](#pixels_per_meter) | `1.0` |
| `GeoMapStyle` | [style](#style) | `null` |

## Methods

| Return | Signature |
|---|---|
| `Vector2` | [global_to_map](#global_to_map)(global_position: `Vector2`) const |
| `Vector2` | [map_to_global](#map_to_global)(map_position: `Vector2`) const |

## Property Descriptions

### attribution_visible
`bool` **attribution_visible** = `true`

Shows the credit of the map. Switch it off only if your game names the source in another place, such as a splash screen or the credits page. See [the rules of the data](City-Maps#the-rules-of-the-data).

### map
`GeoMap` **map** = `null`

The map to show. A map that is loaded again is drawn again by itself. On invalid input: `null` is allowed, then nothing is drawn.

### pixels_per_meter
`float` **pixels_per_meter** = `1.0`

How long a meter is. With 8, a car of 4 m is 32 pixels long. Use it instead of `scale`, so child nodes and their pictures keep their size. On invalid input: 0, a negative or a not finite number gives an error and changes nothing.

### style
`GeoMapStyle` **style** = `null`

The look. `null` uses the built-in one. The button "Create Style" in the inspector makes a copy of it that you can change.

## Method Descriptions

### global_to_map
`Vector2` **global_to_map**(global_position: `Vector2`) const

The position on the map, in meters, of a place in the scene. With [get_latitude](Class-GeoMap#get_latitude) and [get_longitude](Class-GeoMap#get_longitude) it becomes a place on earth. On invalid input: a position that is not finite, or a node scaled to 0, gives an error and `Vector2(0, 0)`.

### map_to_global
`Vector2` **map_to_global**(map_position: `Vector2`) const

The place in the scene of a position on the map. It works without a map too. On invalid input: a position that is not finite gives an error and `Vector2(0, 0)`.

## Open Names

- `map_to_global` and `global_to_map`: like `map_to_local` of `TileMapLayer`, but with global positions, as in `PathGraph2D`.
- `attribution_visible`: the word of the license. One alternative: `credit_visible`.

## Decisions

| Question | Decision | Example |
|---|---|---|
| How does the credit stay visible? | The node has a canvas layer of its own above all others. The visible part is the viewport, cut by every parent `Control` with `clip_contents`. Two nodes with the same text in one viewport: the larger visible part shows it. (decided by the agent, 2026-12-20) | `city.attribution_visible` |
| Why is the credit on from the start? | A forgotten credit breaks the license of the data. Nobody should need to know that first. (decided by the agent, 2026-12-20) | `city.attribution_visible = false` |
| Why no control that the player moves and zooms? | It is a feature of its own. A `Control` with `clip_contents` and a few lines do the same for now. (decided by the agent, 2026-12-20) | `$Panel/City.position += event.relative` |
| Why are houses not solid? | Not every game needs it, and thousands of shapes cost time. The guide makes them where they are needed. (decided by the agent, 2026-12-20) | `polygon.polygon = city.map.get_feature_points(index)` |
