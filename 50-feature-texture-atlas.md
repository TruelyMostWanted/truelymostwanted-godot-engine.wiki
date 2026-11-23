# Texture atlases: one sprite sheet with named regions

<!-- toc -->
**Contents**

1\. [Introduction](#introduction)<br>
2\. [References](#references)<br>
3\. [What is not covered](#what-is-not-covered)<br>
4\. [Creating an atlas](#creating-an-atlas)<br>
5\. [Using sprites in nodes](#using-sprites-in-nodes)<br>
6\. [Animations from regions](#animations-from-regions)<br>
7\. [Reading and writing JSON, CSV and INI](#reading-and-writing-json-csv-and-ini)<br>
8\. [Importing TexturePacker JSON](#importing-texturepacker-json)<br>
9\. [Limitations](#limitations)
<!-- /toc -->

## Introduction

An `AtlasTexture` describes **one** region of a texture. A sprite sheet with 200 sprites needs 200 of them, with no list, no names and no lookup. `TextureAtlas` is a `Resource` that references **one** `Texture2D` (the sprite sheet) and maps sprite names to rectangles of any size in pixels.

Every sprite is available by name as an `AtlasTexture` through `get_texture(name)`. These textures always reference the atlas texture and are updated when the atlas changes: a new texture, a moved region or a renamed region reach every node that uses them.

Atlases are stored as `.tres` like every resource, and read from and written to three fixed text layouts (JSON, CSV, INI). Sprite sheets of web tools (TexturePacker JSON, as used by Phaser and PixiJS) can be imported.

## References

- [Class-TextureAtlas](Class-TextureAtlas)
- Issue: [#50](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/50)
- Checks: [`50-feature-texture-atlas/`](https://github.com/TruelyMostWanted/godot-custom-build-project/tree/main/godot-project/50-feature-texture-atlas) in godot-custom-build-project

## What is not covered

- The editor for marking regions with the mouse ([#51](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/51)) and a sprite list in the inspector (thumbnails, drag & drop). Until then, `regions` is edited as a typed dictionary in the inspector.
- Packing several images into one sheet: this exists as `ResourceImporterTextureAtlas`.
- Rotated TexturePacker frames (see [Limitations](#limitations)).
- Animation timing beyond one `fps` value per call.

## Creating an atlas

Set the texture, then add regions. A region must have a width and height greater than 0 and lie completely inside the texture; otherwise `set_region()` prints an error, returns `ERR_INVALID_PARAMETER` and changes nothing. Names are unique, not empty and contain no `/`, `:`, `"`, control characters or surrounding spaces. Regions keep their insertion order.

**GDScript**
```gdscript
var atlas := TextureAtlas.new()
atlas.texture = load("res://ui/icons.png")
atlas.set_region("coin", Rect2i(0, 0, 16, 16))
atlas.set_region("sword", Rect2i(16, 0, 24, 48))
atlas.rename_region("coin", "gold")      # keeps the position and the AtlasTexture
ResourceSaver.save(atlas, "res://ui/icons.atlas.tres")
```

**C#**
```csharp
var atlas = new TextureAtlas();
atlas.Texture = GD.Load<Texture2D>("res://ui/icons.png");
atlas.SetRegion("coin", new Rect2I(0, 0, 16, 16));
atlas.SetRegion("sword", new Rect2I(16, 0, 24, 48));
atlas.RenameRegion("coin", "gold");
ResourceSaver.Save(atlas, "res://ui/icons.atlas.tres");
```

**C++ (GDExtension)**
```cpp
Ref<TextureAtlas> atlas;
atlas.instantiate();
atlas->set_texture(ResourceLoader::get_singleton()->load("res://ui/icons.png"));
atlas->set_region("coin", Rect2i(0, 0, 16, 16));
atlas->set_region("sword", Rect2i(16, 0, 24, 48));
atlas->rename_region("coin", "gold");
ResourceSaver::get_singleton()->save(atlas, "res://ui/icons.atlas.tres");
```

Any `Texture2D` works as `texture`: `CompressedTexture2D` (an imported PNG), `ImageTexture`, `GradientTexture2D`, `NoiseTexture2D`, another `AtlasTexture`, … The size comes from `get_size()`; no pixels are read.

## Using sprites in nodes

`get_texture(name)` returns an `AtlasTexture`. It is created on the first call and returned again for the same name, so a `Sprite2D`, a `TextureRect` or a `Button` can share it. `filter_clip` of the atlas is applied to every one of them.

**GDScript**
```gdscript
var atlas: TextureAtlas = load("res://ui/icons.atlas.tres")
$Icon.texture = atlas.get_texture("gold")          # Sprite2D
$Panel/Sword.texture = atlas.get_texture("sword")  # TextureRect
atlas.set_region("gold", Rect2i(0, 16, 16, 16))    # both nodes update
```

**C#**
```csharp
var atlas = GD.Load<TextureAtlas>("res://ui/icons.atlas.tres");
GetNode<Sprite2D>("Icon").Texture = atlas.GetTexture("gold");
GetNode<TextureRect>("Panel/Sword").Texture = atlas.GetTexture("sword");
atlas.SetRegion("gold", new Rect2I(0, 16, 16, 16));
```

**C++ (GDExtension)**
```cpp
Ref<TextureAtlas> atlas = ResourceLoader::get_singleton()->load("res://ui/icons.atlas.tres");
Object::cast_to<Sprite2D>(get_node_internal("Icon"))->set_texture(atlas->get_texture("gold"));
atlas->set_region("gold", Rect2i(0, 16, 16, 16));
```

A region can also have a margin (`set_region_margin()`), used as `AtlasTexture.margin`: the position is the offset inside the original sprite, the size is how much larger the original sprite is. This keeps trimmed sprites at their original size.

## Animations from regions

`create_sprite_frames(prefix, fps)` builds a `SpriteFrames` resource from the regions whose names start with `prefix`. The animation name is the region name without its trailing number and separator (`walk_0`, `walk_1`, `walk_10` → `walk`); frames are sorted numerically (`walk_2` before `walk_10`). The frames are the atlas textures, so they stay linked to the atlas.

**GDScript**
```gdscript
$Hero.sprite_frames = atlas.create_sprite_frames("walk_", 12.0)
$Hero.play("walk")
```

**C#**
```csharp
var hero = GetNode<AnimatedSprite2D>("Hero");
hero.SpriteFrames = atlas.CreateSpriteFrames("walk_", 12.0);
hero.Play("walk");
```

**C++ (GDExtension)**
```cpp
AnimatedSprite2D *hero = Object::cast_to<AnimatedSprite2D>(get_node_internal("Hero"));
hero->set_sprite_frames(atlas->create_sprite_frames("walk_", 12.0));
hero->play("walk");
```

With an empty prefix, every name group becomes its own animation (`idle`, `walk`, `jump`); regions without a number become one-frame animations.

## Reading and writing JSON, CSV and INI

The layouts are fixed. `load_from_file()` and `save_to_file()` pick the layout by extension; `load_from_*()` and `save_as_*()` work on strings.

**JSON** (unknown keys are ignored):
```json
{
	"TexturePath": "res://ui/icons.png",
	"AtlasImages": {
		"My_Sprite": { "X": 0, "Y": 0, "Width": 100, "Height": 100 },
		"Coin": { "X": 100, "Y": 0, "Width": 32, "Height": 32 }
	}
}
```

**CSV**:
```csv
TexturePath,res://ui/icons.png
Name,X,Y,Width,Height
My_Sprite,0,0,100,100
Coin,100,0,32,32
```

**INI**:
```ini
[Atlas]
TexturePath=res://ui/icons.png

[My_Sprite]
X=0
Y=0
Width=100
Height=100
```

Regions with a margin get the extra keys (or columns) `MarginX`, `MarginY`, `SourceWidth` and `SourceHeight`. CSV rows and INI sections follow the rules of the text formats of [#5](05-feature-resource-text-formats) (quoting, comments, byte order mark).

**TexturePath.** The path read from a file is kept in `texture_path` and written back unchanged, so `uid://` paths and path prefixes of [#3](03-feature-path-prefix-server) (`mods://…`) round-trip. If the path equals the current texture, nothing is loaded; otherwise the texture is loaded with `ResourceLoader.load()`. Without `texture_path`, the `uid://` path of the texture is written if it has one, else its resource path.

**Loading is all-or-nothing:** on a parse error, a missing texture, an invalid name or a region outside the texture, the atlas is unchanged and the error names the sprite.

**GDScript**
```gdscript
var atlas := TextureAtlas.new()
if atlas.load_from_file("mods://hero/hero.atlas.json") != OK:
	return
atlas.save_to_file("user://hero.atlas.csv")
var ini := atlas.save_as_ini()
```

**C#**
```csharp
var atlas = new TextureAtlas();
if (atlas.LoadFromFile("mods://hero/hero.atlas.json") != Error.Ok)
{
    return;
}
atlas.SaveToFile("user://hero.atlas.csv");
string ini = atlas.SaveAsIni();
```

**C++ (GDExtension)**
```cpp
Ref<TextureAtlas> atlas;
atlas.instantiate();
if (atlas->load_from_file("mods://hero/hero.atlas.json") != OK) {
	return;
}
atlas->save_to_file("user://hero.atlas.csv");
String ini = atlas->save_as_ini();
```

## Importing TexturePacker JSON

TexturePacker JSON files in the Hash (`"frames": {…}`) and Array (`"frames": […]`) layout are imported with `import_texture_packer_json(text, base_dir)`, or with `load_from_file()` for `.json` files that have a `frames` key. `meta.image` becomes the texture path, relative to the folder of the JSON file.

- File names become region names: `hero/walk_01.png` → `hero_walk_01` (image extension removed; `/`, `\`, `:` and `"` become `_`).
- **Trimmed** frames keep their original size: `spriteSourceSize` and `sourceSize` become the margin of the region.
- **Rotated** frames are rejected: the import fails with an error that names the frame. Export the sheet without rotation.
- Multi-texture files (`"textures": […]`) are not supported.

**GDScript**
```gdscript
var atlas := TextureAtlas.new()
var err := atlas.load_from_file("res://web/sheet.json")     # meta.image = "sheet.png"
$Coin.texture = atlas.get_texture("items_coin")
```

**C#**
```csharp
var atlas = new TextureAtlas();
Error err = atlas.LoadFromFile("res://web/sheet.json");
GetNode<Sprite2D>("Coin").Texture = atlas.GetTexture("items_coin");
```

**C++ (GDExtension)**
```cpp
Ref<TextureAtlas> atlas;
atlas.instantiate();
Error err = atlas->load_from_file("res://web/sheet.json");
```

## Limitations

| Platform | Works | Notes |
|---|---|---|
| Windows | ✔ | |
| Linux | ✔ | |
| macOS | ✔ | |
| Android | ✔ | |
| iOS | ✔ | |
| Web | ✔ | All data is CPU-side and small; no threads. `save_to_file()` only to `user://` (IndexedDB); `res://` (PCK) is read-only. |

- Rotated regions are not supported, because `AtlasTexture` draws axis-aligned regions only.
- Many regions are cheap: lookups are O(1), and `AtlasTexture`s are created only for the names that are used.
- A removed region drops its `AtlasTexture` from the atlas; textures handed out before keep their last values.
- Like other resources, a `TextureAtlas` is not thread-safe.
- `.json`, `.csv` and `.ini` files in `res://` must be included in the export (`.json` is exported by default; add `*.csv`, `*.ini` to the non-resource export filter, and note that `.csv` files are imported as translations unless the import is set to "Keep File").
