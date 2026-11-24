# Texture atlas

`TextureAtlas` is a `Resource` that references one `Texture2D` (the sprite sheet) and maps sprite names to pixel rectangles of any size, instead of one `AtlasTexture` per sprite. `get_texture(name)` returns an `AtlasTexture` that stays linked to the atlas: a new texture, a moved region or a renamed region reaches every node that uses it. Atlases are stored as `.tres`, read from and written to JSON, CSV and INI, and TexturePacker JSON sheets (Phaser, PixiJS) can be imported.

<!-- toc -->
**Contents**

1\. [Quick start](#quick-start)<br>
2\. [Animations from regions](#animations-from-regions)<br>
3\. [JSON, CSV and INI](#json-csv-and-ini)<br>
4\. [TexturePacker JSON](#texturepacker-json)<br>
5\. [Platforms](#platforms)<br>
6\. [Limitations](#limitations)
<!-- /toc -->

## Quick start

A region must have a width and height greater than 0 and lie completely inside the texture; otherwise `set_region()` prints an error, returns `ERR_INVALID_PARAMETER` and changes nothing. Names are unique, not empty and contain no `/`, `:`, `"`, control characters or surrounding spaces. Regions keep their insertion order. Any `Texture2D` works as `texture`; no pixels are read.

**GDScript**
```gdscript
var atlas := TextureAtlas.new()
atlas.texture = load("res://ui/icons.png")
atlas.set_region("coin", Rect2i(0, 0, 16, 16))
atlas.set_region("sword", Rect2i(16, 0, 24, 48))
atlas.rename_region("coin", "gold")      # keeps the position and the AtlasTexture
ResourceSaver.save(atlas, "res://ui/icons.atlas.tres")

$Icon.texture = atlas.get_texture("gold")          # Sprite2D
$Panel/Sword.texture = atlas.get_texture("sword")  # TextureRect
atlas.set_region("gold", Rect2i(0, 16, 16, 16))    # both nodes update
```

**C#**
```csharp
var atlas = new TextureAtlas();
atlas.Texture = GD.Load<Texture2D>("res://ui/icons.png");
atlas.SetRegion("coin", new Rect2I(0, 0, 16, 16));
atlas.SetRegion("sword", new Rect2I(16, 0, 24, 48));
atlas.RenameRegion("coin", "gold");
ResourceSaver.Save(atlas, "res://ui/icons.atlas.tres");

GetNode<Sprite2D>("Icon").Texture = atlas.GetTexture("gold");
GetNode<TextureRect>("Panel/Sword").Texture = atlas.GetTexture("sword");
atlas.SetRegion("gold", new Rect2I(0, 16, 16, 16));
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

Object::cast_to<Sprite2D>(get_node_internal("Icon"))->set_texture(atlas->get_texture("gold"));
atlas->set_region("gold", Rect2i(0, 16, 16, 16));
```

`get_texture(name)` creates the `AtlasTexture` on first call and returns it again for the same name; `filter_clip` of the atlas applies to all of them. `set_region_margin()` gives a region a margin (used as `AtlasTexture.margin`: offset inside the original sprite, and how much larger the original is), which keeps trimmed sprites at their original size.

## Animations from regions

`create_sprite_frames(prefix, fps)` builds a `SpriteFrames` from the regions whose names start with `prefix`. The animation name is the region name without trailing number and separator (`walk_0`, `walk_1`, `walk_10` → `walk`); frames are sorted numerically. With an empty prefix every name group becomes an animation; regions without a number become one-frame animations.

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

## JSON, CSV and INI

The layouts are fixed. `load_from_file()` and `save_to_file()` pick the layout by extension; `load_from_*()` and `save_as_*()` work on strings. Loading is all-or-nothing: on a parse error, missing texture, invalid name or region outside the texture the atlas is unchanged and the error names the sprite.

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

Regions with a margin get the extra keys (or columns) `MarginX`, `MarginY`, `SourceWidth` and `SourceHeight`. The path read from a file is kept in `texture_path` and written back unchanged, so `uid://` paths and [path prefixes](Path-Prefixes) (`mods://…`) round-trip. If it equals the current texture nothing is loaded; otherwise the texture is loaded with `ResourceLoader.load()`.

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

## TexturePacker JSON

Hash (`"frames": {…}`) and Array (`"frames": […]`) layouts are imported with `import_texture_packer_json(text, base_dir)`, or by `load_from_file()` for `.json` files with a `frames` key. `meta.image` becomes the texture path, relative to the JSON file.

- File names become region names: `hero/walk_01.png` → `hero_walk_01` (extension removed; `/`, `\`, `:`, `"` become `_`).
- **Trimmed** frames keep their original size (`spriteSourceSize` and `sourceSize` become the margin).
- **Rotated** frames are rejected with an error naming the frame; export without rotation. Multi-texture files (`"textures": […]`) are not supported.

```gdscript
var atlas := TextureAtlas.new()
var err := atlas.load_from_file("res://web/sheet.json")     # meta.image = "sheet.png"
$Coin.texture = atlas.get_texture("items_coin")
```
```csharp
var atlas = new TextureAtlas();
Error err = atlas.LoadFromFile("res://web/sheet.json");
GetNode<Sprite2D>("Coin").Texture = atlas.GetTexture("items_coin");
```
```cpp
Ref<TextureAtlas> atlas;
atlas.instantiate();
Error err = atlas->load_from_file("res://web/sheet.json");
```

## Platforms

| Platform | Works | Notes |
|---|---|---|
| Windows, Linux, macOS, Android, iOS | ✔ | |
| Web | ✔ | All data is CPU-side and small; no threads. `save_to_file()` only to `user://` (IndexedDB); `res://` is read-only. |

## Limitations

- No mouse-based region editor and no sprite list in the inspector yet (#51); `regions` is a typed dictionary there. Packing images into one sheet is `ResourceImporterTextureAtlas`.
- Rotated regions are not supported (`AtlasTexture` draws axis-aligned regions). Animation timing is one `fps` per call.
- Lookups are O(1); `AtlasTexture`s are created only for names that are used. A removed region drops its `AtlasTexture`; textures handed out before keep their last values.
- Like other resources, a `TextureAtlas` is not thread-safe.
- `.json`, `.csv` and `.ini` files in `res://` must be in the export (`.json` is exported by default; add `*.csv`, `*.ini` to the non-resource filter; `.csv` files are imported as translations unless set to "Keep File").

Classes: [TextureAtlas](Class-TextureAtlas).
Issue: #50
