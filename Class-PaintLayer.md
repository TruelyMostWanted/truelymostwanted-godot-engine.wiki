# PaintLayer

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURES:** [#940](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/940)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

One layer of a picture: its pixels, its opacity and whether it is shown.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Signals](#signals)<br>
&emsp;5.1\. [region_changed(region: `Rect2i`)](#region_changedregion-rect2i)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [image](#image)<br>
&emsp;6.2\. [opacity](#opacity)<br>
&emsp;6.3\. [visible](#visible)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [draw_ellipse](#draw_ellipse)<br>
&emsp;7.2\. [draw_rectangle](#draw_rectangle)<br>
&emsp;7.3\. [draw_stroke](#draw_stroke)<br>
&emsp;7.4\. [erase_stroke](#erase_stroke)<br>
&emsp;7.5\. [fill_area](#fill_area)<br>
&emsp;7.6\. [fill_ellipse](#fill_ellipse)<br>
&emsp;7.7\. [fill_rectangle](#fill_rectangle)<br>
8\. [Decisions](#decisions)<br>
9\. [Example](#example)<br>
10\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** keeps the pixels of one layer and changes them: strokes, eraser, shapes, fill.
- **Does not:** know the other layers (that is [PaintPicture](Class-PaintPicture)), read input (that is [PaintCanvas](Class-PaintCanvas)), or take a change back (that is [PaintStep](Class-PaintStep)).
- **Used by:** [PaintPicture](Class-PaintPicture), [PaintCanvas](Class-PaintCanvas), [PaintLayerPanel](Class-PaintLayerPanel), the user's scripts.
- **Data model:** [#1284](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1284), model `PaintLayer`

## Description

Get a layer from a [PaintPicture](Class-PaintPicture) and paint on it by script, for example a scratch when a shield is hit. The canvas uses the same methods for the player.

- **Coordinates** are pixels of the picture. `(0, 0)` is the top left corner. What lies outside is cut off, without an error.
- **Name:** use `resource_name`, which every resource has.
- **Every change** emits `region_changed`, so each texture that shows the picture follows.
- **No undo:** a change by a script is not a step of the player.

It works without graphics, for example on a server with `--headless`, on all platforms and on the web. Change a layer from one thread at a time.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `Image` | [image](#image) = `null` |
| 0.4.0 | `float` | [opacity](#opacity) = `1.0` |
| 0.4.0 | `bool` | [visible](#visible) = `true` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `void` | [draw_ellipse](#draw_ellipse)(rect: `Rect2i`, color: `Color`, brush: `PaintBrush`) |
| 0.4.0 | `void` | [draw_rectangle](#draw_rectangle)(rect: `Rect2i`, color: `Color`, brush: `PaintBrush`) |
| 0.4.0 | `void` | [draw_stroke](#draw_stroke)(points: `PackedVector2Array`, color: `Color`, brush: `PaintBrush`) |
| 0.4.0 | `void` | [erase_stroke](#erase_stroke)(points: `PackedVector2Array`, brush: `PaintBrush`) |
| 0.4.0 | `void` | [fill_area](#fill_area)(position: `Vector2i`, color: `Color`, tolerance: `float` = 0.0) |
| 0.4.0 | `void` | [fill_ellipse](#fill_ellipse)(rect: `Rect2i`, color: `Color`) |
| 0.4.0 | `void` | [fill_rectangle](#fill_rectangle)(rect: `Rect2i`, color: `Color`) |

## Signals

### region_changed(region: `Rect2i`)

Emitted after pixels changed, also by a script. `region` is the smallest rectangle with all changes. `visible`, `opacity` and the name emit `changed` of `Resource`.

## Property Descriptions

### image
`Image` **image** = `null`
- `void set_image(value: Image)`
- `Image get_image()`

The pixels as RGBA8. Reading and writing copies them, so a change of the copy does not change the layer. Another format is converted. On invalid input: an empty image, or another size than the picture, gives an error in the console and changes nothing.

### opacity
`float` **opacity** = `1.0`
- `void set_opacity(value: float)`
- `float get_opacity()`

How much the layer covers those below, from 0 to 1. The pixels do not change. On invalid input: a number outside, or `NAN`, gives an error in the console and changes nothing.

### visible
`bool` **visible** = `true`
- `void set_visible(value: bool)`
- `bool is_visible()`

If `false`, the layer is missing in the flat image. A script can still paint on it. No input is invalid.

## Method Descriptions

### draw_ellipse
`void` **draw_ellipse**(rect: `Rect2i`, color: `Color`, brush: `PaintBrush`)

Paints the outline of the ellipse that fits into `rect`. On invalid input: as in `draw_rectangle`.

### draw_rectangle
`void` **draw_rectangle**(rect: `Rect2i`, color: `Color`, brush: `PaintBrush`)

Paints the outline of a rectangle as one stroke. On invalid input: without a brush it gives an error in the console and changes nothing. A negative size is turned around.

### draw_stroke
`void` **draw_stroke**(points: `PackedVector2Array`, color: `Color`, brush: `PaintBrush`)

Paints one stroke through all points. One point gives one dab. The transparency of `color` counts together with the opacity of the brush. On invalid input: without a brush it gives an error in the console and changes nothing. An empty list does nothing. Points with `NAN` are skipped with an error.

### erase_stroke
`void` **erase_stroke**(points: `PackedVector2Array`, brush: `PaintBrush`)

Makes the pixels of a stroke transparent. On invalid input: as in `draw_stroke`.

### fill_area
`void` **fill_area**(position: `Vector2i`, color: `Color`, tolerance: `float` = 0.0)

Replaces the color at `position` and every similar color that is connected to it. `tolerance` goes from 0, only the same color, to 1, every color. It looks only at this layer. On invalid input: a position outside the picture, or a tolerance outside 0 to 1, gives an error in the console and changes nothing.

### fill_ellipse
`void` **fill_ellipse**(rect: `Rect2i`, color: `Color`)

Fills the ellipse that fits into `rect`. On invalid input: as in `fill_rectangle`.

### fill_rectangle
`void` **fill_rectangle**(rect: `Rect2i`, color: `Color`)

Fills a rectangle. A half transparent color mixes with the pixels below it. On invalid input: a negative size is turned around, a size of 0 does nothing.

## Decisions

| Question | Decision | Example |
|---|---|---|
| Where is the line? | A stroke with two points. (decided by the agent, 2026-12-20) | `layer.draw_stroke([a, b], Color.RED, brush)` |
| Why `fill_rectangle` and `draw_rectangle`? | One fills, the other needs a brush. A `true` at the end of a call would say nothing. (decided by the agent, 2026-12-20) | `layer.fill_ellipse(rect, Color.GOLD)` |
| Does fill look at the other layers? | No, only at its own. (decided by the agent, 2026-12-20) | A star on its own layer does not stop the fill of the shield. |

## Example

**GDScript**
```gdscript
var layer := picture.get_layer(0)
layer.fill_rectangle(Rect2i(0, 0, 512, 512), Color.STEEL_BLUE)
layer.draw_ellipse(Rect2i(156, 156, 200, 200), Color.GOLD, brush)
layer.fill_area(Vector2i(256, 256), Color.GOLD, 0.1)
```

**C#**
```csharp
PaintLayer layer = picture.GetLayer(index: 0);
layer.FillRectangle(rect: new Rect2I(x: 0, y: 0, width: 512, height: 512), color: Colors.SteelBlue);
layer.DrawEllipse(rect: new Rect2I(x: 156, y: 156, width: 200, height: 200), color: Colors.Gold, brush: brush);
layer.FillArea(position: new Vector2I(x: 256, y: 256), color: Colors.Gold, tolerance: 0.1f);
```

## Guides

- [Paint-On-Textures](Paint-On-Textures)
