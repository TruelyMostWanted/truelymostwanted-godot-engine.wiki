# DrawableTexture2D

> [!IMPORTANT]
> **CREATED IN:** Godot<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURES:** [#940](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/940)

**Inherits:** [Texture2D](https://docs.godotengine.org/en/stable/classes/class_texture2d.html)

A texture that can be drawn on. The released class is described in the [Godot documentation](https://docs.godotengine.org/en/stable/classes/class_drawabletexture2d.html). This page lists only what changes in this engine.

<!-- toc -->
**Contents**

1\. [Guides](#guides)<br>
2\. [Planned Changes](#planned-changes)<br>
&emsp;2.1\. [Version 0.4.0](#version-040)
<!-- /toc -->

## Guides

- No guide yet.

## Planned Changes

### Version 0.4.0

Features: [#940](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/940) (Frozen). When a feature is released, its rows and texts move into the sections above.

#### Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `PaintPicture` | [picture](#picture) = `null` |

#### Property Descriptions

##### picture

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#940](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/940)

`PaintPicture` **picture** = `null`
- `void set_picture(value: PaintPicture)`
- `PaintPicture get_picture()`

The picture that the texture shows and saves.

- Setting it gives the texture the size of the picture and the format RGBA8. An RGBA8_SRGB texture looks the same after it, because the colors of a picture are sRGB already.
- Mipmaps stay on if they were on. They are saved with the picture and calculated again after each change.
- Every change of the picture arrives in the texture before the next frame is drawn. Only the changed part is sent.
- In another thread, `get_image()` may not have the changes of the current frame yet; `picture.get_image()` has them. While a texture shows a picture, paint on it only in the main thread, because the texture reads it before each frame. (decided by me, 2026-12-22)
- `null` ends the link. The pixels stay visible, but they are not saved any more.
- On invalid input: if the texture has a float format, or the picture has no layer, it gives an error in the console and changes nothing.

#### Feature #940

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#940](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/940)

The texture can show and save a [PaintPicture](Class-PaintPicture). Today a saved `DrawableTexture2D` is empty after loading.

Members: [picture](#picture).

- **Does:** shows the flat image of a picture, and saves the picture with itself.
- **Does not:** paint with brushes (that is [PaintLayer](Class-PaintLayer)), or save what code has drawn with `blit_rect()`.
- **Used by:** sprites, materials, decals, the "Edit" button of the inspector.
- **Data model:** [#1284](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1284), model `DrawableTexture2D`

**GDScript**
```gdscript
var texture := DrawableTexture2D.new()
texture.picture = PaintPicture.create(Vector2i(512, 512), Color.STEEL_BLUE)
$Shield.texture = texture
texture.picture.get_layer(0).draw_stroke([Vector2(100, 100), Vector2(400, 300)], Color.RED, PaintBrush.new())
```

**C#**
```csharp
var texture = new DrawableTexture2D();
texture.Picture = PaintPicture.Create(size: new Vector2I(x: 512, y: 512), backgroundColor: Colors.SteelBlue);
GetNode<Sprite2D>(path: "Shield").Texture = texture;
var points = new[] { new Vector2(x: 100, y: 100), new Vector2(x: 400, y: 300) };
texture.Picture.GetLayer(index: 0).DrawStroke(points: points, color: Colors.Red, brush: new PaintBrush());
```

##### Changed behaviour
| Call | What changes |
|---|---|
| `setup()` | Ends the link to a picture, so `picture` is `null` after it. Without a picture, nothing changes. |
| `blit_rect()`, `blit_rect_multi()` | Draw over the picture. This is visible until the picture changes in the same place, and it is not saved. |
| `get_image()` | In the editor, it returns the current pixels after a blit. Today it can return old ones. |
| Saving | With a picture, its layers and the mipmap setting are saved. Without one, the file stays empty as today, so no video frame ends up in a scene. |

##### In the editor
"Edit" in the inspector opens the paint window. The texture gets its `picture` with the first finished step, and one undo takes back both.

- A texture without pixels: the window asks for width, height and background first.
- A texture that code has drawn on: the window starts with these pixels.
- A float format: a message, and nothing changes.
- A drawn texture larger than 4096 px per side: a message with the reason, and nothing changes.
- A read-only file: the button is grey.

##### Platforms
Works in Compatibility, Mobile and Forward+, on all platforms and on the web. With `--headless`, the texture shows nothing, but `picture.get_image()` works.

##### Decisions
| Question | Decision | Example |
|---|---|---|
| Why a `picture` and not a saved image? | The layers are the only truth, and only painted textures are saved. (decided by the agent, 2026-12-20) | `texture.picture = null` gives the old behaviour. |
| Is RGBA8_SRGB kept? | No, a painted texture is always RGBA8. One format looks the same everywhere, also after loading. (decided by the agent, 2026-12-20) | `get_format()` gives `Image.FORMAT_RGBA8`. |
| Are float formats possible? | No. The web reads back only 8 bits per color. (decided by the agent, 2026-12-20) | `DRAWABLE_FORMAT_RGBAH` gives an error. |
| How do I save the pixels of an effect? | Make a picture from them. (decided by the agent, 2026-12-20) | `texture.picture = PaintPicture.create_from_image(texture.get_image())` |
