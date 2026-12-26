# TextureRect

> [!IMPORTANT]
> **CREATED IN:** Godot<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** -

**Inherits:** [Control](https://docs.godotengine.org/en/stable/classes/class_control.html) < [CanvasItem](Class-CanvasItem) < [Node](Class-Node)

A control that displays a texture.

**Not to be confused with:**
- [RefTextureRect](Class-RefTextureRect): a `TextureRect` whose texture can also be set and read by its path. Setting the path loads the image when it is not in memory.

> This page lists only what this engine adds to `TextureRect`. Everything else is described in the official [TextureRect](https://docs.godotengine.org/en/stable/classes/class_texturerect.html) class reference.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Guides](#guides)<br>
4\. [Planned Changes](#planned-changes)<br>
&emsp;4.1\. [Version 0.4.0](#version-040)
<!-- /toc -->

## Responsibility

- **Does:** shows one texture in the user interface.
- **Does not:** load a texture (that is [ResourceLoader](Class-ResourceLoader)).
- **Used by:** scenes and the user's scripts.
- **Data model:** none of this engine.

## Description

A control that displays a texture, for example an icon inside a GUI.

## Guides

- No guide yet.

## Planned Changes

### Version 0.4.0

Features: [#3123](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3123) (Released). When a feature is released, its rows and texts move into the sections above.

#### Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `bool` | [set_cached_texture](#set_cached_texture)(path: `String`) |

#### Method Descriptions

##### set_cached_texture

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#3123](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3123)

`bool` **set_cached_texture**(path: `String`)

Sets `texture` to the image at `path`, but only when it is in memory already. Returns `true` when it was set. Else it returns `false` and changes nothing. It never loads, so the game never waits.

On invalid input: every other path gives `false`, without an error. That is a file that is not loaded, a missing one, an empty path, an unknown `uid://`, or a resource that is no `Texture2D`. To clear the node, set `texture` to `null`.

- **Loaded:** the file counts while something still holds it: a node, a variable, a preloaded list. While its load runs in the background it does not count. Once the load is complete it does, also before `load_threaded_get()`.
- **Path:** as for `load()`: `res://`, a `uid://`, `icons/sword.png`, or an own prefix. Upper and lower case count, on Windows too.
- **[RefTextureRect](Class-RefTextureRect)** has the method too. After a hit, `texture_path` reads the path of the image.
- **Not to be confused with:** [`RefTextureRect.texture_path`](Class-RefTextureRect#texture_path) and `load()`, which read the file when it is not in memory, and [`ResourceLoader.get_cached_ref()`](https://docs.godotengine.org/en/stable/classes/class_resourceloader.html#class-resourceloader-method-get-cached-ref), which gives the resource without setting it.

**GDScript**
```gdscript
# "icon_path" comes from the save file. The inventory opens without a stop.
func show_item(icon_path: String) -> void:
	if not $Icon.set_cached_texture(icon_path):
		$Icon.texture = preload("res://icons/placeholder.png")
```

**C#**
```csharp
[Export] public Texture2D Placeholder { get; set; }

public void ShowItem(string iconPath)
{
    var icon = GetNode<TextureRect>(path: "Icon");
    if (!icon.SetCachedTexture(path: iconPath))
    {
        icon.Texture = Placeholder;
    }
}
```
