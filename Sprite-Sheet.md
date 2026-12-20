# Sprite sheet

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#50](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/50) [#51](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/51) [#211](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/211) [!69](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/69) [!112](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/112) [!113](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/113) and 1 more

`SpriteSheet` is a `Resource` that references one `Texture2D` (the sprite sheet) and maps sprite names to pixel rectangles of any size, instead of one `AtlasTexture` per sprite. `get_region_texture(name)` returns an `AtlasTexture` that stays linked to the atlas: a new texture, a moved region or a renamed region reaches every node that uses it. Sprite sheets are stored as `.tres`, read from and written to JSON, CSV and INI, and TexturePacker JSON sheets (Phaser, PixiJS) can be imported.

Full API: [SpriteSheet](Class-SpriteSheet).

To follow along, open the folder `sprite-sheet/` of the [test project](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/sprite-sheet): `scenes/example_gd.tscn` (and `example_cs.tscn`) runs the snippets of this page in order, and `resources/` holds the example data (`icons.atlas.json`, `icons_sheet.tres`, `sheet.png`, `texturepacker_array.json`, `texturepacker_hash.json`).

<!-- toc -->
**Contents**

1\. [Edit regions in the editor](#edit-regions-in-the-editor)<br>
&emsp;1.1\. [Edit one region](#edit-one-region)<br>
2\. [Cut a texture into named regions](#cut-a-texture-into-named-regions)<br>
3\. [Build animations from regions](#build-animations-from-regions)<br>
4\. [Load regions from JSON, CSV or INI](#load-regions-from-json-csv-or-ini)<br>
5\. [Import a TexturePacker sheet](#import-a-texturepacker-sheet)<br>
6\. [Slice a sheet automatically](#slice-a-sheet-automatically)<br>
7\. [Further](#further)<br>
&emsp;7.1\. [Platforms](#platforms)<br>
&emsp;7.2\. [Limitations](#limitations)
<!-- /toc -->

## Edit regions in the editor

Select a `SpriteSheet` in the FileSystem dock: the inspector lists the sprites (thumbnail, name, rectangle) with add, delete and filter, and a sprite can be dragged onto any `Texture2D` property. **Edit Regions** (or a double-click) opens the bottom dock **SpriteSheet**: the sheet with all regions, drawn, moved and resized with the mouse (8 handles, arrow keys, pixel or grid snap), **Auto Slice**, **Add from Grid...**, **Sort**, **Create SpriteFrames...**, **Assign to Selected Nodes**, and **Import...** / **Export...** of JSON, CSV, INI and TexturePacker JSON. Every change is undoable. The dock fits the whole sheet into view when it opens. **Auto Slice** and **Add from Grid...** need a texture: without one they show a warning instead of a dialog.

Here is the dock with `icons_sheet.tres` from the test project folder. The sheet is fitted into view, and the region list is on the right:

![SpriteSheet dock with icons_sheet.tres: toolbar with Auto Slice and Add from Grid, the sheet with the regions coin, sword and walk_0 to walk_2, and the region list](images/Sprite-Sheet/sprite-sheet-dock.png)

Typical workflow: import the sheet PNG, create a `SpriteSheet` resource, drag the PNG onto **Texture**, press **Edit Regions**, enter a name prefix and press **Auto Slice**, fix single regions and names, then save.

### Edit one region

Every row of the region list (in the inspector and in the **SpriteSheet** dock) has an **Edit Region** button next to its rectangle. The button, or a double-click on the thumbnail, opens Godot's own region editor, the same dialog as for `AtlasTexture` and `Sprite2D`: the whole sheet with this region selected, zoom and pan, **Pixel Snap**, **Grid Snap** and **Auto Slice**.

![Inspector of a SpriteSheet: region list with an Edit Region button in every row](images/Sprite-Sheet/sprite-sheet-edit-region-button.png)

Drag the rectangle or its handles, then press **OK**: the rectangle is written back in whole pixels, clamped to the texture, as one undo step (**Set Region Rectangle**). **Cancel**, Escape or closing the dialog leave the sheet unchanged. The region's margin is kept.

![Region editor dialog on the region "sword" with Grid Snap](images/Sprite-Sheet/sprite-sheet-edit-region-dialog.png)

Only one dialog exists for all regions, so lists with many regions stay fast. The button is disabled while the sheet has no texture.

## Cut a texture into named regions

A region must have a width and height greater than 0 and lie completely inside the texture; otherwise `set_region()` prints an error, returns `ERR_INVALID_PARAMETER` and changes nothing. Names are unique, not empty and contain no `/`, `:`, `"`, control characters or surrounding spaces. Regions keep their insertion order. Any `Texture2D` works as `texture`; no pixels are read.

**GDScript**
```gdscript
var atlas := SpriteSheet.new()
atlas.texture = load("res://ui/icons.png")
atlas.set_region("coin", Rect2i(0, 0, 16, 16))
atlas.set_region("sword", Rect2i(16, 0, 24, 48))
atlas.rename_region("coin", "gold")      # keeps the position and the AtlasTexture
ResourceSaver.save(atlas, "res://ui/icons.atlas.tres")

$Icon.texture = atlas.get_region_texture("gold")          # Sprite2D
$Panel/Sword.texture = atlas.get_region_texture("sword")  # TextureRect
atlas.set_region("gold", Rect2i(0, 16, 16, 16))    # both nodes update
```

**C#**
```csharp
var atlas = new SpriteSheet();
atlas.Texture = GD.Load<Texture2D>("res://ui/icons.png");
atlas.SetRegion("coin", new Rect2I(0, 0, 16, 16));
atlas.SetRegion("sword", new Rect2I(16, 0, 24, 48));
atlas.RenameRegion("coin", "gold");
ResourceSaver.Save(atlas, "res://ui/icons.atlas.tres");

GetNode<Sprite2D>("Icon").Texture = atlas.GetRegionTexture("gold");
GetNode<TextureRect>("Panel/Sword").Texture = atlas.GetRegionTexture("sword");
atlas.SetRegion("gold", new Rect2I(0, 16, 16, 16));
```

**C++ (GDExtension)**
```cpp
Ref<SpriteSheet> atlas;
atlas.instantiate();
atlas->set_texture(ResourceLoader::get_singleton()->load("res://ui/icons.png"));
atlas->set_region("coin", Rect2i(0, 0, 16, 16));
atlas->set_region("sword", Rect2i(16, 0, 24, 48));
atlas->rename_region("coin", "gold");
ResourceSaver::get_singleton()->save(atlas, "res://ui/icons.atlas.tres");

Object::cast_to<Sprite2D>(get_node_internal("Icon"))->set_texture(atlas->get_region_texture("gold"));
atlas->set_region("gold", Rect2i(0, 16, 16, 16));
```

`get_region_texture(name)` creates the `AtlasTexture` on first call and returns it again for the same name; `filter_clip` of the atlas applies to all of them. `set_region_margin()` gives a region a margin (used as `AtlasTexture.margin`: offset inside the original sprite, and how much larger the original is), which keeps trimmed sprites at their original size.

## Build animations from regions

`create_sprite_frames(prefix, fps)` builds a `SpriteFrames` from the regions whose names start with `prefix`. The animation name is the region name without trailing number and separator (`walk_0`, `walk_1`, `walk_10` → `walk`); frames are sorted numerically. The sheet needs regions named `walk_0`, `walk_1`, ... for the snippet to play something; with no matching region, `create_sprite_frames()` gives no animation and `play("walk")` does nothing. With an empty prefix every name group becomes an animation; regions without a number become one-frame animations.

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

## Load regions from JSON, CSV or INI

The layouts are fixed. `load_from_file()` and `save_to_file()` pick the layout by extension; `load_from_text()` and `to_text()` work on strings (with `ResourceTextSerializer.Format`: `FORMAT_JSON`, `FORMAT_CSV`, `FORMAT_INI`; `to_text()` takes optional `SerializerOptions`, of which only `indent` is used for JSON). Loading is all-or-nothing: on a parse error, missing texture, invalid name or region outside the texture the atlas is unchanged and the error names the sprite.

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
var atlas := SpriteSheet.new()
if atlas.load_from_file("mods://hero/hero.atlas.json") != OK:
	return
atlas.save_to_file("user://hero.atlas.csv")
var ini := atlas.to_text(ResourceTextSerializer.FORMAT_INI)
```

**C#**
```csharp
var atlas = new SpriteSheet();
if (atlas.LoadFromFile("mods://hero/hero.atlas.json") != Error.Ok)
{
    return;
}
atlas.SaveToFile("user://hero.atlas.csv");
string ini = atlas.ToText(ResourceTextSerializer.Format.Ini);
```

**C++ (GDExtension)**
```cpp
Ref<SpriteSheet> atlas;
atlas.instantiate();
if (atlas->load_from_file("mods://hero/hero.atlas.json") != OK) {
	return;
}
atlas->save_to_file("user://hero.atlas.csv");
String ini = atlas->to_text(ResourceTextSerializer::FORMAT_INI);
```

## Import a TexturePacker sheet

Hash (`"frames": {…}`) and Array (`"frames": […]`) layouts are imported with `import_texture_packer_json(text, base_dir)`, or by `load_from_file()` for `.json` files with a `frames` key. `meta.image` becomes the texture path, relative to the JSON file.

- File names become region names: `hero/walk_01.png` → `hero_walk_01` (extension removed; `/`, `\`, `:`, `"` become `_`).
- **Trimmed** frames keep their original size (`spriteSourceSize` and `sourceSize` become the margin).
- **Rotated** frames are rejected with an error naming the frame; export without rotation. Multi-texture files (`"textures": […]`) are not supported.

```gdscript
var atlas := SpriteSheet.new()
var err := atlas.load_from_file("res://web/sheet.json")     # meta.image = "sheet.png"
$Coin.texture = atlas.get_region_texture("items_coin")
```
```csharp
var atlas = new SpriteSheet();
Error err = atlas.LoadFromFile("res://web/sheet.json");
GetNode<Sprite2D>("Coin").Texture = atlas.GetRegionTexture("items_coin");
```
```cpp
Ref<SpriteSheet> atlas;
atlas.instantiate();
Error err = atlas->load_from_file("res://web/sheet.json");
```

## Slice a sheet automatically

The editor buttons use these functions of `SpriteSheet`. They work in exported games as well, for example for sheets of mods. `auto_slice()` reads the texture image (`Texture2D.get_image()`), so call it once, not every frame.

**GDScript**
```gdscript
var atlas := SpriteSheet.new()
atlas.texture = load("res://enemies.png")
var names := atlas.auto_slice("enemy_")            # one region per sprite
print(names.size(), " sprites: ", names)

# Rectangles only, without changing an atlas:
var rects := SpriteSheet.detect_sprite_rects(atlas.texture.get_image(), 0.1)

# A uniform grid: 32x32 cells, 2 px apart, starting at (1, 1).
var cells := SpriteSheet.make_grid_rects(Vector2i(atlas.texture.get_size()), Vector2i(32, 32), Vector2i(2, 2), Vector2i(1, 1))
atlas.add_regions(cells, "tile_")
print(atlas.make_unique_region_name("tile_"))      # the next free name
```

**C#**
```csharp
var atlas = new SpriteSheet { Texture = GD.Load<Texture2D>("res://enemies.png") };
string[] names = atlas.AutoSlice("enemy_");
GD.Print(names.Length, " sprites");

Godot.Collections.Array<Rect2I> rects = SpriteSheet.DetectSpriteRects(atlas.Texture.GetImage(), 0.1f);

Godot.Collections.Array<Rect2I> cells = SpriteSheet.MakeGridRects((Vector2I)atlas.Texture.GetSize(), new Vector2I(32, 32), new Vector2I(2, 2), new Vector2I(1, 1));
atlas.AddRegions(cells, "tile_");
GD.Print(atlas.MakeUniqueRegionName("tile_"));
```

**C++ (GDExtension)**
```cpp
Ref<SpriteSheet> atlas;
atlas.instantiate();
atlas->set_texture(ResourceLoader::get_singleton()->load("res://enemies.png"));
PackedStringArray names = atlas->auto_slice("enemy_");

TypedArray<Rect2i> rects = SpriteSheet::detect_sprite_rects(atlas->get_sheet_texture()->get_image(), 0.1);

TypedArray<Rect2i> cells = SpriteSheet::make_grid_rects(Vector2i(atlas->get_sheet_texture()->get_size()), Vector2i(32, 32), Vector2i(2, 2), Vector2i(1, 1));
atlas->add_regions(cells, "tile_");
UtilityFunctions::print(atlas->make_unique_region_name("tile_"));
```

**How sprites are found:** a pixel is opaque if its alpha is greater than the threshold (0.1 by default). Opaque pixels that touch, also diagonally, form one sprite. Boxes that overlap or touch afterwards are merged (a shadow next to a character becomes part of it). Sprites need at least one transparent pixel between their boxes. The result is sorted in rows: top to bottom, left to right within a row; sprites of different heights whose tops lie above the bottom edge of the first sprite of a row belong to that row.

## Further

### Platforms

Works on Windows, Linux, macOS, Android, iOS.

- **Web**: All data is CPU-side and small; no threads; `auto_slice()` reads the image on the CPU. `save_to_file()` only to `user://` (IndexedDB); `res://` is read-only.

### Limitations

- Packing images into one sheet is `ResourceImporterTextureAtlas`.
- Regions are axis-aligned rectangles; sprites closer than one transparent pixel are found as one sprite by `auto_slice()`.
- Rotated regions are not supported (`AtlasTexture` draws axis-aligned regions). Animation timing is one `fps` per call.
- Lookups are O(1); `AtlasTexture`s are created only for names that are used. A removed region drops its `AtlasTexture`; textures handed out before keep their last values.
- Like other resources, a `SpriteSheet` is not thread-safe.
- `to_text()` and `save_to_file()` indent JSON with the project setting for text formats (two spaces by default) unless `JSON.indent` says otherwise; the other serializer options do not apply to the fixed layouts.
- `.json`, `.csv` and `.ini` files in `res://` must be in the export (`.json` is exported by default; add `*.csv`, `*.ini` to the non-resource filter; `.csv` files are imported as translations unless set to "Keep File").

Issues: #50, #51
