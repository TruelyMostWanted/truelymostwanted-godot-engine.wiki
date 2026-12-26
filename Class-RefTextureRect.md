# RefTextureRect

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#3047](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3047)

**Inherits:** [TextureRect](https://docs.godotengine.org/en/stable/classes/class_texturerect.html) < [Control](https://docs.godotengine.org/en/stable/classes/class_control.html) < [CanvasItem](Class-CanvasItem) < [Node](Class-Node)

A `TextureRect` whose texture can also be set and read by its path.

**Not to be confused with:**
- [SpriteSheet.texture_path](Class-SpriteSheet#texture_path): the same name, but only a stored text. Setting it loads nothing and leaves `texture` as it is. Here, setting the path loads the texture, and reading it asks the texture.
- [TexturePath2D](Class-TexturePath2D) and [TexturePath3D](Class-TexturePath3D): draw a picture along a curve. Their "path" is no file path.
- [CompressedTexture2D.load_path](https://docs.godotengine.org/en/stable/classes/class_compressedtexture2d.html): belongs to a texture, not to a node, and takes only `.ctex` files.
- [ReferenceRect](https://docs.godotengine.org/en/stable/classes/class_referencerect.html): only draws a frame, no texture.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [What Applies When](#what-applies-when)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [texture_path](#texture_path)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** sets `texture` from a path, and tells the path of the texture it shows.
- **Does not:** load in the background (that is [ResourceLoader](Class-ResourceLoader)) or from the internet (that is [HTTPRequest](Class-HTTPRequest)).
- **Used by:** scenes and the user's scripts.
- **Data model:** [no new data](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3047#issuecomment-8085548465)

## Description

Use a `RefTextureRect` when you have the path of an image, for example from a save file, a table or a mod. For everything else it is a `TextureRect`.

- **One texture, two ways to it:** [texture_path](#texture_path) is no second value. It always belongs to what is in `texture`.
- **Shared:** the texture comes from the resource cache. Two nodes with the same path show the same resource.
- **At once:** the game waits while an image loads that is not in the cache yet.
- **Platforms:** the same everywhere, web too.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `String` | [texture_path](#texture_path) = `""` |

## What Applies When

| `texture_path` is set to | `texture` | `texture_path` then reads | Error |
|---|---|---|---|
| `"res://icons/sword.png"` | the sword | `"res://icons/sword.png"` | none |
| a known `uid://`, or `"icons/sword.png"` | the sword | `"res://icons/sword.png"` | none |
| `"user://mods/sword.png"`, a file of the player, never imported | the sword | `"user://mods/sword.png"` | none |
| the path it already has | stays | the same | none |
| `""`, and the texture has a path, also one inside a saved scene | `null` | `""` | none |
| `""`, and the texture has no path, such as a new gradient | **stays** | `""` | none |
| a missing file, or no `Texture2D` (a sound, a scene) | `null` | `""` | one, with the path |

## Property Descriptions

### texture_path
`String` **texture_path** = `""`
- `void set_texture_path(value: String)`
- `String get_texture_path()`

The path of the resource in `texture`. Setting it loads the `Texture2D` of this path and puts it into `texture`, in the same line of code. Reading it gives the `resource_path` of `texture`, also after `texture` was set directly. It is empty without a texture, and for a texture that has no path, such as a gradient made in code.

A gradient made in the inspector has no path only until the scene is saved. Then it has one, `res://hud.tscn::GradientTexture2D_<id>`: the field shows it, and an empty path removes the gradient like any other texture. Such a path loads only while that scene is loaded, so it does not belong in a save file.

**To clear:** an empty path removes only a texture that has a path. A texture without one reads as `""` already, so setting `""` changes nothing. `texture = null` clears both.

**When the file changes while the game runs:** setting the same path again keeps the cached image. `ResourceLoader.load(path, "", ResourceLoader.CACHE_MODE_REPLACE)` reads the file again and renews the image in every node that shows it.

**On invalid input:** a path that is missing or is no `Texture2D` sets `texture` to `null`. The old image never stays. The Output shows one error:

```text
Cannot set texture_path: "res://icons/swrd.png" does not exist or is not a Texture2D.
```

For an unknown `uid://` and for a broken file, the engine adds an error of its own.

**In the inspector:** a file field, also for a file dropped on it. It offers `png, jpg, jpeg, webp, svg, bmp, tga, exr, hdr, dds, ktx, ktx2, tres, res`; by code any ending works.
- The scene saves only `texture`, never `texture_path`.
- Undo brings back the old texture. With several nodes selected, only textures with a path come back.
- In an instanced scene, the revert arrow brings back the texture of that scene.

## Example

**GDScript**
```gdscript
@onready var icon: RefTextureRect = $Icon

func show_item(path: String) -> void:
	icon.texture_path = path
	if icon.texture == null: # wrong path
		icon.texture_path = "res://icons/unknown.png"
	print(icon.texture_path) # res://icons/sword.png

func clear_item() -> void:
	icon.texture = null # also clears a texture without a path
```

**C#**
```csharp
private RefTextureRect _icon;

public override void _Ready()
{
    _icon = GetNode<RefTextureRect>(path: "Icon");
}

public void ShowItem(string path)
{
    _icon.TexturePath = path;
    if (_icon.Texture == null) // wrong path
    {
        _icon.TexturePath = "res://icons/unknown.png";
    }
    GD.Print(_icon.TexturePath); // res://icons/sword.png
}

public void ClearItem()
{
    _icon.Texture = null; // also clears a texture without a path
}
```

## Guides

- [Images by path](Images-By-Path)
