# PaintBrush

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURES:** [#940](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/940)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

The settings of a brush: size, hardness, opacity and shape.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [hardness](#hardness)<br>
&emsp;4.2\. [opacity](#opacity)<br>
&emsp;4.3\. [size](#size)<br>
&emsp;4.4\. [spacing](#spacing)<br>
&emsp;4.5\. [tip](#tip)<br>
5\. [Decisions](#decisions)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** describes a brush.
- **Does not:** paint (that is [PaintLayer](Class-PaintLayer)), or know a color (that is an argument of [PaintLayer](Class-PaintLayer) and a property of [PaintCanvas](Class-PaintCanvas)).
- **Used by:** [PaintLayer](Class-PaintLayer), [PaintCanvas](Class-PaintCanvas), [PaintToolbar](Class-PaintToolbar), the user's scripts.
- **Data model:** [#1284](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1284), model `PaintBrush`

## Description

Create a brush once and use it for many strokes, or save it as a `.tres` file and offer several brushes in a game.

- **Round brush:** without a [tip](#tip), the brush is a circle. [hardness](#hardness) makes its edge soft.
- **Own shape:** with a [tip](#tip), the transparency of that picture is the shape.
- **One coat:** [opacity](#opacity) is for a whole stroke. Where a stroke crosses itself, it does not get darker.
- **Pixel art:** a size of 1 and a hardness of 1 change exactly one pixel per dab.

A brush is only data. It works without graphics, on all platforms and on the web.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `float` | [hardness](#hardness) = `1.0` |
| 0.4.0 | `float` | [opacity](#opacity) = `1.0` |
| 0.4.0 | `int` | [size](#size) = `8` |
| 0.4.0 | `float` | [spacing](#spacing) = `0.25` |
| 0.4.0 | `Texture2D` | [tip](#tip) = `null` |

## Property Descriptions

### hardness
`float` **hardness** = `1.0`
- `void set_hardness(value: float)`
- `float get_hardness()`

1 is a sharp edge, 0 fades from the middle. Ignored with a `tip`. On invalid input: a number outside 0 to 1, or `NAN`, gives an error in the console and changes nothing.

### opacity
`float` **opacity** = `1.0`
- `void set_opacity(value: float)`
- `float get_opacity()`

How much a stroke covers: 1 covers all, 0.5 half. For the eraser: how much it takes away. On invalid input: a number outside 0 to 1, or `NAN`, gives an error in the console and changes nothing.

### size
`int` **size** = `8`
- `void set_size(value: int)`
- `int get_size()`

Width of the brush in pixels of the picture, from 1 to 512. On invalid input: a number outside gives an error in the console and changes nothing.

### spacing
`float` **spacing** = `0.25`
- `void set_spacing(value: float)`
- `float get_spacing()`

Distance between two dabs as a part of the size, from 0.05 to 10. More than 1 gives a dotted line. On invalid input: a number outside, or `NAN`, gives an error in the console and changes nothing.

### tip
`Texture2D` **tip** = `null`
- `void set_tip(value: Texture2D)`
- `Texture2D get_tip()`

Picture whose transparency is the shape of the brush. It is scaled to `size` and keeps its proportions. Its colors are ignored. On invalid input: a texture without readable pixels gives an error in the console and changes nothing.

## Decisions

| Question | Decision | Example |
|---|---|---|
| Does a tip keep its own colors? | No, only its shape counts. Stamps in full color may come later. (decided by the agent, 2026-12-20) | `brush.tip = preload("res://grass_tip.png")` |
| Is the color part of the brush? | No. A player changes the color often and keeps the brush. (decided by the agent, 2026-12-20) | `canvas.color = Color.RED` |
| Is the eraser a kind of brush? | No, it is a tool and uses the same brush. (decided by the agent, 2026-12-20) | `layer.erase_stroke(points, brush)` |

## Example

**GDScript**
```gdscript
var brush := PaintBrush.new()
brush.size = 12
brush.hardness = 0.8
brush.opacity = 0.75
layer.draw_stroke([Vector2(20, 60), Vector2(80, 40)], Color.RED, brush)
```

**C#**
```csharp
var brush = new PaintBrush();
brush.Size = 12;
brush.Hardness = 0.8f;
brush.Opacity = 0.75f;
layer.DrawStroke(points: new[] { new Vector2(x: 20, y: 60), new Vector2(x: 80, y: 40) }, color: Colors.Red, brush: brush);
```

## Guides

- [Paint-On-Textures](Paint-On-Textures)
