# PaintPicture

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURES:** [#940](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/940)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

A picture made of layers.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Methods](#methods)<br>
4\. [Signals](#signals)<br>
&emsp;4.1\. [layers_changed()](#layers_changed)<br>
&emsp;4.2\. [region_changed(region: `Rect2i`)](#region_changedregion-rect2i)<br>
5\. [Constants](#constants)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [add_layer](#add_layer)<br>
&emsp;6.2\. [create](#create)<br>
&emsp;6.3\. [create_from_image](#create_from_image)<br>
&emsp;6.4\. [get_image](#get_image)<br>
&emsp;6.5\. [get_layer](#get_layer)<br>
&emsp;6.6\. [get_layer_count](#get_layer_count)<br>
&emsp;6.7\. [get_size](#get_size)<br>
&emsp;6.8\. [merge_all_layers](#merge_all_layers)<br>
&emsp;6.9\. [merge_layer_down](#merge_layer_down)<br>
&emsp;6.10\. [move_layer](#move_layer)<br>
&emsp;6.11\. [remove_layer](#remove_layer)<br>
7\. [Decisions](#decisions)<br>
8\. [Example](#example)<br>
9\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** keeps the layers in their order and combines them into one image.
- **Does not:** change pixels (that is [PaintLayer](Class-PaintLayer)), or show itself (that is [PaintCanvas](Class-PaintCanvas) or [DrawableTexture2D](Class-DrawableTexture2D)).
- **Used by:** [DrawableTexture2D](Class-DrawableTexture2D), [PaintCanvas](Class-PaintCanvas), [PaintLayerPanel](Class-PaintLayerPanel), the user's scripts.
- **Data model:** [#1284](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1284), model `PaintPicture`

## Description

Create a picture, give it to a [DrawableTexture2D](Class-DrawableTexture2D) or to a [PaintCanvas](Class-PaintCanvas), and save it when the player is done.

- **Order:** layer 0 is at the bottom, the last one covers the others.
- **Size:** it is set once by [create](#create) or [create_from_image](#create_from_image). Every layer is as large as the picture.
- **Memory:** width x height x 4 bytes per layer. 1024 x 1024 with 4 layers need 16 MiB. Stay below that on the web and on phones.
- **Copy:** `duplicate(true)` copies the pixels of all layers, also of layers saved in own files. Use it so that the player can cancel.
- **File:** `ResourceSaver` saves it with its layers. `.res` is much smaller than `.tres`. The layers are in the hidden property `_layers`, as in `ImageTextureLayered`. Scripts use the methods below.
- **Damaged file:** a layer without pixels, of another size than the lowest one, or beyond the 16th is left out, with an error in the console.

It works without graphics, on all platforms and on the web. Change a picture from one thread at a time.

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `PaintLayer` | [add_layer](#add_layer)(layer: `PaintLayer` = null, index: `int` = -1) |
| 0.4.0 | `PaintPicture` | [create](#create)(size: `Vector2i`, background_color: `Color` = Color(0, 0, 0, 0)) static |
| 0.4.0 | `PaintPicture` | [create_from_image](#create_from_image)(image: `Image`) static |
| 0.4.0 | `Image` | [get_image](#get_image)() const |
| 0.4.0 | `PaintLayer` | [get_layer](#get_layer)(index: `int`) const |
| 0.4.0 | `int` | [get_layer_count](#get_layer_count)() const |
| 0.4.0 | `Vector2i` | [get_size](#get_size)() const |
| 0.4.0 | `void` | [merge_all_layers](#merge_all_layers)() |
| 0.4.0 | `void` | [merge_layer_down](#merge_layer_down)(index: `int`) |
| 0.4.0 | `void` | [move_layer](#move_layer)(from_index: `int`, to_index: `int`) |
| 0.4.0 | `void` | [remove_layer](#remove_layer)(index: `int`) |

## Signals

### layers_changed()

Emitted when a layer was added, removed, moved or merged, or when its name, visibility or opacity changed.

### region_changed(region: `Rect2i`)

Emitted when the picture looks different in this rectangle. Textures and canvases listen to it.

## Constants

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.4.0 | `MAX_SIZE` | 4096 | Largest width and height in pixels. |
| 0.4.0 | `MAX_LAYERS` | 16 | Most layers of one picture. |

## Method Descriptions

### add_layer
`PaintLayer` **add_layer**(layer: `PaintLayer` = null, index: `int` = -1)

Adds a layer and returns it. Without one, it creates an empty layer. `-1` puts it on top. On invalid input: a full picture, a layer of another size, a layer that is already in the picture, or a wrong index gives an error in the console, changes nothing and returns `null`.

### create
`PaintPicture` **create**(size: `Vector2i`, background_color: `Color` = Color(0, 0, 0, 0)) static

Creates a picture with one layer, filled with the color. Without a color, it is transparent. On invalid input: a side below 1 or above `MAX_SIZE` gives an error in the console and `null`.

### create_from_image
`PaintPicture` **create_from_image**(image: `Image`) static

Creates a picture as large as the image, with the image as its only layer. Compressed images are unpacked, float colors are cut to 8 bits. On invalid input: an empty image, or one larger than `MAX_SIZE`, gives an error in the console and `null`.

### get_image
`Image` **get_image**() const

Returns the flat image in RGBA8, a new copy each time. It works with `--headless`. A picture made with `new()` gives an empty image. On invalid input: it takes none.

### get_layer
`PaintLayer` **get_layer**(index: `int`) const

Returns a layer. On invalid input: a wrong index gives an error in the console and `null`.

### get_layer_count
`int` **get_layer_count**() const

Returns the number of layers. On invalid input: it takes none.

### get_size
`Vector2i` **get_size**() const

Returns width and height in pixels. `(0, 0)` for a picture made with `new()`, which has no layer. On invalid input: it takes none.

### merge_all_layers
`void` **merge_all_layers**()

Combines all layers into one, as the picture looks now. The new layer has the name of the lowest one. (decided by me, 2026-12-22) Hidden layers are gone after it. With one layer, nothing changes. On invalid input: it takes none.

### merge_layer_down
`void` **merge_layer_down**(index: `int`)

Combines a layer with the one below it, as they look now. The name of the lower one stays. On invalid input: a wrong index, or 0, gives an error in the console and changes nothing.

### move_layer
`void` **move_layer**(from_index: `int`, to_index: `int`)

Moves a layer to another place. On invalid input: a wrong index gives an error in the console and changes nothing.

### remove_layer
`void` **remove_layer**(index: `int`)

Removes a layer. On invalid input: a wrong index, or the last layer that is left, gives an error in the console and changes nothing.

## Decisions

| Question | Decision | Example |
|---|---|---|
| Why does `new()` not give a usable picture? | A picture needs a size. `create()` asks for it. (decided by the agent, 2026-12-20) | `PaintPicture.create(Vector2i(64, 64))` |
| Can the size change later? | Not in this version. Make a new picture from a resized image. (decided by the agent, 2026-12-20) | `PaintPicture.create_from_image(resized_image)` |
| Which layer is number 0? | The lowest one. Nodes in a scene are drawn in that order too. (decided by the agent, 2026-12-20) | `picture.get_layer(0)` is the background. |

## Example

**GDScript**
```gdscript
var picture := PaintPicture.create(Vector2i(512, 512), Color.STEEL_BLUE)
var scratches := picture.add_layer()
scratches.resource_name = "Scratches"
picture.get_image().save_png("user://shield.png")
```

**C#**
```csharp
var picture = PaintPicture.Create(size: new Vector2I(x: 512, y: 512), backgroundColor: Colors.SteelBlue);
PaintLayer scratches = picture.AddLayer();
scratches.ResourceName = "Scratches";
picture.GetImage().SavePng(path: "user://shield.png");
```

## Guides

- [Paint-On-Textures](Paint-On-Textures)
