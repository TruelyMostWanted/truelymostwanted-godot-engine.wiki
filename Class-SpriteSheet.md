# SpriteSheet

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#99](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/99)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A sprite sheet with named regions of any size.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Enumerations](#enumerations)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [filter_clip](#filter_clip)<br>
&emsp;5.2\. [margins](#margins)<br>
&emsp;5.3\. [region_order](#region_order)<br>
&emsp;5.4\. [regions](#regions)<br>
&emsp;5.5\. [texture](#texture)<br>
&emsp;5.6\. [texture_path](#texture_path)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [add_regions](#add_regions)<br>
&emsp;6.2\. [auto_slice](#auto_slice)<br>
&emsp;6.3\. [clear_regions](#clear_regions)<br>
&emsp;6.4\. [create_sprite_frames](#create_sprite_frames)<br>
&emsp;6.5\. [detect_sprite_rects](#detect_sprite_rects)<br>
&emsp;6.6\. [get_region](#get_region)<br>
&emsp;6.7\. [get_region_count](#get_region_count)<br>
&emsp;6.8\. [get_region_margin](#get_region_margin)<br>
&emsp;6.9\. [get_region_names](#get_region_names)<br>
&emsp;6.10\. [get_region_texture](#get_region_texture)<br>
&emsp;6.11\. [has_region](#has_region)<br>
&emsp;6.12\. [import_texture_packer_json](#import_texture_packer_json)<br>
&emsp;6.13\. [is_valid_region_name](#is_valid_region_name)<br>
&emsp;6.14\. [load_from_file](#load_from_file)<br>
&emsp;6.15\. [load_from_text](#load_from_text)<br>
&emsp;6.16\. [make_grid_rects](#make_grid_rects)<br>
&emsp;6.17\. [make_unique_region_name](#make_unique_region_name)<br>
&emsp;6.18\. [remove_region](#remove_region)<br>
&emsp;6.19\. [rename_region](#rename_region)<br>
&emsp;6.20\. [save_to_file](#save_to_file)<br>
&emsp;6.21\. [set_region](#set_region)<br>
&emsp;6.22\. [set_region_margin](#set_region_margin)<br>
&emsp;6.23\. [texture_packer_name_to_region_name](#texture_packer_name_to_region_name)<br>
&emsp;6.24\. [to_text](#to_text)<br>
7\. [Example](#example)<br>
8\. [Guides](#guides)
<!-- /toc -->

## Description


A `SpriteSheet` references exactly one [Texture2D](https://docs.godotengine.org/en/stable/classes/class_texture2d.html) (the sprite sheet, see `texture`) and maps sprite names to rectangles in pixels of that texture (see `regions`). The regions may have any size. Each region is available by name as an [AtlasTexture](https://docs.godotengine.org/en/stable/classes/class_atlastexture.html) through `get_region_texture()`; these textures always reference the atlas texture and are updated when the atlas changes.



**C++ (GDExtension)**

Besides `.tres`, a sheet is read from and written to three fixed text layouts with `load_from_text()` and `to_text()` (or `load_from_file()` and `save_to_file()`) and can import TexturePacker JSON files (Hash and Array), the sprite sheet format used by Phaser and PixiJS:

**JSON** (`SpriteSheet.TEXT_FORMAT_JSON`): an object with the keys `TexturePath` and `AtlasImages`; `AtlasImages` maps each sprite name to an object with `X`, `Y`, `Width` and `Height`, in region order. Unknown keys are ignored.

```text
{
	"TexturePath": "res://ui/icons.png",
	"AtlasImages": {
		"My_Sprite": { "X": 0, "Y": 0, "Width": 100, "Height": 100 },
		"Coin": { "X": 100, "Y": 0, "Width": 32, "Height": 32 }
	}
}
```

**CSV** (`SpriteSheet.TEXT_FORMAT_CSV`): the first row is `TexturePath,<path>`, the second row the column names `Name,X,Y,Width,Height`, then one row per sprite.

**INI** (`SpriteSheet.TEXT_FORMAT_INI`): a section `[Atlas]` with the key `TexturePath`, then one section per sprite with the keys `X`, `Y`, `Width` and `Height`.

All three layouts have the optional keys (or columns) `MarginX`, `MarginY`, `SourceWidth` and `SourceHeight` for regions with a margin (see `set_region_margin()`); they are written only for regions that have one. CSV rows and INI sections are read and written with the same rules as the CSV and INI classes (quoting, comments, byte order mark).

Loading is all-or-nothing: the text is parsed and every region is validated first. On an error, the atlas is not changed and the error message names the sprite.

**Note:** Like other resources, a `SpriteSheet` is not thread-safe. Use it from one thread at a time.

## Properties


| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `bool` | [filter_clip](#filter_clip) | `false` |
| 0.1.0 | `Dictionary[StringName, Rect2i]` | [margins](#margins) | `{}` |
| 0.1.0 | `PackedStringArray` | [region_order](#region_order) | `PackedStringArray()` |
| 0.1.0 | `Dictionary[StringName, Rect2i]` | [regions](#regions) | `{}` |
| 0.1.0 | `Texture2D` | [texture](#texture) |  |
| 0.1.0 | `String` | [texture_path](#texture_path) | `""` |

## Methods


| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `PackedStringArray` | [add_regions](#add_regions)(rects: `Rect2i[]`, prefix: `String` = `"sprite_"`) |
| 0.1.0 | `PackedStringArray` | [auto_slice](#auto_slice)(prefix: `String` = `"sprite_"`, alpha_threshold: `float` = `0.1`) |
| 0.1.0 | `void` | [clear_regions](#clear_regions)() |
| 0.1.0 | `SpriteFrames` | [create_sprite_frames](#create_sprite_frames)(prefix: `String` = `""`, fps: `float` = `5.0`) |
| 0.1.0 | `Rect2i[]` | [detect_sprite_rects](#detect_sprite_rects)(image: `Image`, alpha_threshold: `float` = `0.1`) static |
| 0.1.0 | `Rect2i` | [get_region](#get_region)(name: `StringName`) const |
| 0.1.0 | `int` | [get_region_count](#get_region_count)() const |
| 0.1.0 | `Rect2i` | [get_region_margin](#get_region_margin)(name: `StringName`) const |
| 0.1.0 | `PackedStringArray` | [get_region_names](#get_region_names)() const |
| 0.1.0 | `AtlasTexture` | [get_region_texture](#get_region_texture)(name: `StringName`) |
| 0.1.0 | `bool` | [has_region](#has_region)(name: `StringName`) const |
| 0.1.0 | `Error` | [import_texture_packer_json](#import_texture_packer_json)(json: `String`, base_dir: `String` = `""`) |
| 0.1.0 | `bool` | [is_valid_region_name](#is_valid_region_name)(name: `String`) static |
| 0.1.0 | `Error` | [load_from_file](#load_from_file)(path: `String`) |
| 0.1.0 | `Error` | [load_from_text](#load_from_text)(text: `String`, format: `SpriteSheet.TextFormat`) |
| 0.1.0 | `Rect2i[]` | [make_grid_rects](#make_grid_rects)(area_size: `Vector2i`, cell_size: `Vector2i`, separation: `Vector2i` = `Vector2i(0, 0)`, offset: `Vector2i` = `Vector2i(0, 0)`) static |
| 0.1.0 | `String` | [make_unique_region_name](#make_unique_region_name)(prefix: `String`) const |
| 0.1.0 | `void` | [remove_region](#remove_region)(name: `StringName`) |
| 0.1.0 | `Error` | [rename_region](#rename_region)(from: `StringName`, to: `StringName`) |
| 0.1.0 | `Error` | [save_to_file](#save_to_file)(path: `String`) const |
| 0.1.0 | `Error` | [set_region](#set_region)(name: `StringName`, rect: `Rect2i`) |
| 0.1.0 | `Error` | [set_region_margin](#set_region_margin)(name: `StringName`, margin: `Rect2i`) |
| 0.1.0 | `String` | [texture_packer_name_to_region_name](#texture_packer_name_to_region_name)(file_name: `String`) static |
| 0.1.0 | `String` | [to_text](#to_text)(format: `SpriteSheet.TextFormat`) const |

## Enumerations


- `enum TextFormat`: the layout of `load_from_text()` and `to_text()`.
  - `TEXT_FORMAT_JSON = 0`: the keys `TexturePath` and `AtlasImages`.
  - `TEXT_FORMAT_INI = 1`: a section `[Atlas]` and one section per sprite.
  - `TEXT_FORMAT_CSV = 2`: the row `TexturePath,<path>`, a row of column names and one row per sprite.

## Property Descriptions


### filter_clip
`bool` **filter_clip** = `false`
- `void set_filter_clip(value: bool)`
- `bool is_filter_clip()`

Value of `AtlasTexture.filter_clip` for every texture of `get_region_texture()`. If `true`, the area outside a region is clipped to avoid bleeding of the surrounding pixels.

### margins
`Dictionary[StringName, Rect2i]` **margins** = `{}`
- `void set_margins(value: Dictionary[StringName, Rect2i])`
- `Dictionary[StringName, Rect2i] get_margins()`

The margins of the regions that have one (see `set_region_margin()`). Setting this property resets all other margins to zero; names of unknown regions are ignored with an error.

### region_order
`PackedStringArray` **region_order** = `PackedStringArray()`

The names of the regions in their order. Only used when saving and loading, because the text resource format sorts the keys of `regions`; use `get_region_names()` instead.

### regions
`Dictionary[StringName, Rect2i]` **regions** = `{}`
- `void set_regions(value: Dictionary[StringName, Rect2i])`
- `Dictionary[StringName, Rect2i] get_regions()`

The regions: sprite name to rectangle `(x, y, width, height)` in pixels of `texture`, in insertion order. Setting this property replaces all regions; invalid entries are skipped with an error. Regions that keep their name keep their margin and their [AtlasTexture](https://docs.godotengine.org/en/stable/classes/class_atlastexture.html).

**Note:** The returned dictionary is a copy. Use `set_region()` and `remove_region()` to change single regions.

### texture
`Texture2D` **texture**
- `void set_texture(value: Texture2D)`
- `Texture2D get_sheet_texture()`

The sprite sheet of this atlas. Any [Texture2D](https://docs.godotengine.org/en/stable/classes/class_texture2d.html) works ([CompressedTexture2D](https://docs.godotengine.org/en/stable/classes/class_compressedtexture2d.html) of an imported image, [ImageTexture](https://docs.godotengine.org/en/stable/classes/class_imagetexture.html), [GradientTexture2D](https://docs.godotengine.org/en/stable/classes/class_gradienttexture2d.html), [NoiseTexture2D](https://docs.godotengine.org/en/stable/classes/class_noisetexture2d.html), another [AtlasTexture](https://docs.godotengine.org/en/stable/classes/class_atlastexture.html), ...). Changing it updates every texture of `get_region_texture()` and clears `texture_path`. Regions outside a new, smaller texture are kept and reported in one error.

**Note:** Drawing never reads pixels. Only editor features such as thumbnails need `Texture2D.get_image()` to return an image.

### texture_path
`String` **texture_path** = `""`
- `void set_texture_path(value: String)`
- `String get_texture_path()`

The texture path read from the last loaded text file, written back unchanged by `to_text()`, so paths with a prefix such as `mods://` or `uid://` round-trip as text. Empty if `texture` was set from code.

## Method Descriptions


### add_regions
`PackedStringArray` **add_regions**(rects: `Rect2i[]`, prefix: `String` = `"sprite_"`)

Adds one region per rectangle of `rects`, at the end of the region order, and returns the new names. The names are `prefix` followed by a number, counting up from `0` and skipping names that exist already (`sprite_0`, `sprite_1`, ...).

Adding is all-or-nothing: if one rectangle is invalid (see `set_region()`) or `prefix` cannot start a valid name (see `is_valid_region_name()`), an error is printed, no region is added and an empty array is returned.

**GDScript**
```gdscript
var cells = SpriteSheet.make_grid_rects(atlas.texture.get_size(), Vector2i(32, 32))
var names = atlas.add_regions(cells, "tile_")
```

**C#**
```csharp
var cells = SpriteSheet.MakeGridRects((Vector2I)atlas.Texture.GetSize(), new Vector2I(32, 32));
string[] names = atlas.AddRegions(cells, "tile_");
```

### auto_slice
`PackedStringArray` **auto_slice**(prefix: `String` = `"sprite_"`, alpha_threshold: `float` = `0.1`)

Finds every sprite in the image of `texture` with `detect_sprite_rects()` and adds a region for each one that is not a region yet (no region has exactly that rectangle), named like in `add_regions()`. Returns the names of the new regions. Running it again after new sprites were painted into the sheet adds only the new ones.

Fails with an error and returns an empty array if `texture` is `null` or has no image data (see `Texture2D.get_image()`).

### clear_regions
`void` **clear_regions**()

Removes all regions. [AtlasTexture](https://docs.godotengine.org/en/stable/classes/class_atlastexture.html)s handed out before keep their last values.

### create_sprite_frames
`SpriteFrames` **create_sprite_frames**(prefix: `String` = `""`, fps: `float` = `5.0`)

Builds a [SpriteFrames](https://docs.godotengine.org/en/stable/classes/class_spriteframes.html) resource from the regions whose names start with `prefix`. The animation name is the region name without its trailing number and without a trailing `_`, `-`, `.` or space: `walk_0`, `walk_1` and `walk_10` become the animation `walk`. If nothing is left (for example with the prefix `walk_`), the prefix without its separator is used. Frames are sorted by their number in numeric order (`walk_2` before `walk_10`); regions without a number become one-frame animations. Every animation plays at `fps` frames per second and loops.

The frames are the [AtlasTexture](https://docs.godotengine.org/en/stable/classes/class_atlastexture.html)s of `get_region_texture()`, so they stay linked to the atlas. The animation `"default"` is removed unless a region produces it.

**GDScript**
```gdscript
var frames = atlas.create_sprite_frames("hero_", 12.0)
$Hero.sprite_frames = frames
$Hero.play("hero_walk")
```

**C#**
```csharp
SpriteFrames frames = atlas.CreateSpriteFrames("hero_", 12.0);
hero.SpriteFrames = frames;
hero.Play("hero_walk");
```

### detect_sprite_rects
`Rect2i[]` **detect_sprite_rects**(image: `Image`, alpha_threshold: `float` = `0.1`) static

Returns the bounding rectangles of all sprites in `image` (the "Auto Slice" of the editor). A pixel is opaque if its alpha is greater than `alpha_threshold` (0 to 1). Opaque pixels that touch, also diagonally, form one sprite; sprite boxes that overlap or touch afterwards are merged into one. Sprites need at least one transparent pixel between their boxes to stay apart.

The rectangles are sorted in rows: top to bottom, and left to right within a row. A row starts with the topmost remaining box and contains every box that starts above its bottom edge. Compressed images are decompressed on a copy; `image` is not changed.

### get_region
`Rect2i` **get_region**(name: `StringName`) const

Returns the rectangle of the region `name` in pixels of `texture`. Prints an error and returns an empty [Rect2i](https://docs.godotengine.org/en/stable/classes/class_rect2i.html) if the region does not exist.

### get_region_count
`int` **get_region_count**() const

Returns the number of regions.

### get_region_margin
`Rect2i` **get_region_margin**(name: `StringName`) const

Returns the margin of the region `name` (see `set_region_margin()`). Prints an error and returns an empty [Rect2i](https://docs.godotengine.org/en/stable/classes/class_rect2i.html) if the region does not exist.

### get_region_names
`PackedStringArray` **get_region_names**() const

Returns the names of all regions, in insertion order.

### get_region_texture
`AtlasTexture` **get_region_texture**(name: `StringName`)

Returns the [AtlasTexture](https://docs.godotengine.org/en/stable/classes/class_atlastexture.html) of the region `name`: its `AtlasTexture.atlas` is `texture`, its `AtlasTexture.region` the rectangle of the region, its `AtlasTexture.margin` the margin of the region and its `AtlasTexture.filter_clip` the value of `filter_clip`.

The texture is created on the first call and then returned again for the same name, so it can be compared and shared. It is updated whenever `texture`, `filter_clip`, the region or its margin changes, and it follows `rename_region()`. If the region is removed, the texture keeps its last values. Prints an error and returns `null` if the region does not exist.

### has_region
`bool` **has_region**(name: `StringName`) const

Returns `true` if a region named `name` exists.

### import_texture_packer_json
`Error` **import_texture_packer_json**(json: `String`, base_dir: `String` = `""`)

Replaces all regions with the frames of a TexturePacker JSON file, in the Hash (`"frames": {...}`) or Array (`"frames": [...]`) layout. `meta.image` becomes the texture path; a relative path is resolved against `base_dir` (usually the folder of the JSON file).

Frame file names become region names: an image extension is removed and slashes, backslashes, `:` and `"` become `_` (see `texture_packer_name_to_region_name()`).

Trimmed frames keep their original size: the offset and the size difference become the margin of the region (`set_region_margin()`). Rotated frames are not supported and make the import fail with an error that names the frame. Multi-texture files (`"textures"`) are not supported.

### is_valid_region_name
`bool` **is_valid_region_name**(name: `String`) static

Returns `true` if `name` can be used as a region name: not empty, no `/`, `:` or `"`, no control characters and no leading or trailing spaces.

### load_from_file
`Error` **load_from_file**(path: `String`)

Reads the file at `path` and loads it with `load_from_text()` in the format of its extension (the extension decides: `json`, `csv`, `ini`): `.json`, `.csv` or `.ini`. A `.json` file whose object has a `frames` key is imported with `import_texture_packer_json()` instead (relative image paths are resolved against the folder of the file). Returns `ERR_FILE_UNRECOGNIZED` for other extensions.

### load_from_text
`Error` **load_from_text**(text: `String`, format: `SpriteSheet.TextFormat`)

Replaces the texture and all regions with the content of `text` in the layout of `format` described in the class description: `TEXT_FORMAT_JSON` (keeping the order of `AtlasImages`), `TEXT_FORMAT_CSV` (column names in any order and case) or `TEXT_FORMAT_INI` (the first section `[Atlas]` holds the texture path, every other section is a sprite). Another value prints an error and returns `ERR_UNAVAILABLE`.

The texture path is stored in `texture_path`. If it equals `texture_path` or the resource path of the current `texture`, the current texture is kept; otherwise it is loaded with [`ResourceLoader.load()`](Class-ResourceLoader#load) (any path the engine can load, including `uid://` and path prefixes such as `mods://`). A missing texture path, a texture that cannot be loaded, an invalid name or a region outside the texture is an error; the sheet is then not changed.

**GDScript**
```gdscript
var sheet = SpriteSheet.new()
var error = sheet.load_from_text(FileAccess.get_file_as_string("res://ui/icons.csv"), SpriteSheet.TEXT_FORMAT_CSV)
```

**C#**
```csharp
var sheet = new SpriteSheet();
Error error = sheet.LoadFromText(FileAccess.GetFileAsString("res://ui/icons.csv"), SpriteSheet.TextFormat.Csv);
```

### make_grid_rects
`Rect2i[]` **make_grid_rects**(area_size: `Vector2i`, cell_size: `Vector2i`, separation: `Vector2i` = `Vector2i(0, 0)`, offset: `Vector2i` = `Vector2i(0, 0)`) static

Returns the cells of a uniform grid on an area of `area_size` pixels, row by row: cells of `cell_size`, starting at `offset`, with `separation` pixels between two cells. Only cells that lie completely inside the area are returned. Use it with `add_regions()` to cut a sheet into equal sprites.

Returns an empty array and prints an error if `cell_size` is not greater than 0, or if `separation` or `offset` is negative.

### make_unique_region_name
`String` **make_unique_region_name**(prefix: `String`) const

Returns `prefix` followed by the smallest number from `0` up that is not the name of a region yet, for example `"sprite_3"`. Returns an empty string and prints an error if `prefix + "0"` is not a valid name (see `is_valid_region_name()`).

### remove_region
`void` **remove_region**(name: `StringName`)

Removes the region `name`. The [AtlasTexture](https://docs.godotengine.org/en/stable/classes/class_atlastexture.html) handed out before for it keeps its last values.

### rename_region
`Error` **rename_region**(from: `StringName`, to: `StringName`)

Renames the region `from` to `to`. The region keeps its position in the order and its [AtlasTexture](https://docs.godotengine.org/en/stable/classes/class_atlastexture.html). Returns `ERR_DOES_NOT_EXIST` if `from` does not exist, `ERR_ALREADY_EXISTS` if `to` exists, and `ERR_INVALID_PARAMETER` if `to` is not a valid name.

### save_to_file
`Error` **save_to_file**(path: `String`) const

Writes `to_text()` (with the text-format project settings) to `path` in the layout of its extension: `.json`, `.csv` or `.ini`. Returns `ERR_FILE_UNRECOGNIZED` for other extensions.

### set_region
`Error` **set_region**(name: `StringName`, rect: `Rect2i`)

Adds the region `name` or changes its rectangle. A new region is appended to the order. The width and height must be greater than `0`, and if `texture` is set, the rectangle must lie completely inside it (the size is taken from `Texture2D.get_size()`, no pixels are read). Otherwise an error is printed, `ERR_INVALID_PARAMETER` is returned and nothing changes. See `is_valid_region_name()` for valid names.

**GDScript**
```gdscript
var atlas = SpriteSheet.new()
atlas.texture = load("res://ui/icons.png")
atlas.set_region("coin", Rect2i(0, 0, 16, 16))
atlas.set_region("sword", Rect2i(16, 0, 24, 48))
$Coin.texture = atlas.get_region_texture("coin")
```

**C#**
```csharp
var atlas = new SpriteSheet();
atlas.Texture = GD.Load<Texture2D>("res://ui/icons.png");
atlas.SetRegion("coin", new Rect2I(0, 0, 16, 16));
atlas.SetRegion("sword", new Rect2I(16, 0, 24, 48));
GetNode<Sprite2D>("Coin").Texture = atlas.GetRegionTexture("coin");
```

### set_region_margin
`Error` **set_region_margin**(name: `StringName`, margin: `Rect2i`)

Sets the margin of the region `name`, used as `AtlasTexture.margin` of its texture: `Rect2i.position` is the offset of the region inside the original sprite, `Rect2i.size` the size the original sprite is larger than the region. This restores the original size of trimmed sprites. All values must be `0` or greater.

### texture_packer_name_to_region_name
`String` **texture_packer_name_to_region_name**(file_name: `String`) static

Returns the region name used for a TexturePacker frame file name: `"hero/walk_01.png"` becomes `"hero_walk_01"`. Image extensions (`png`, `jpg`, `jpeg`, `webp`, `bmp`, `tga`, `gif`, `svg`, `ktx`, `dds`) are removed; slashes, backslashes, `:` and `"` become `_`.

### to_text
`String` **to_text**(format: `SpriteSheet.TextFormat`) const

Returns the sheet as text in the layout of `format` described in the class description, with the regions in their order: `TEXT_FORMAT_JSON`, `TEXT_FORMAT_CSV` (the margin columns are written only if at least one region has a margin) or `TEXT_FORMAT_INI`. Another value prints an error and returns an empty string.

The indentation of the JSON is the Project Setting `filesystem/resources/text_formats/indent` (an empty string writes one line). The layouts are fixed, so other options do not apply.

`TexturePath` is `texture_path` if it is set; otherwise the `uid://` path of `texture` if the texture has a UID, otherwise its resource path.

**GDScript**
```gdscript
var json = sheet.to_text(SpriteSheet.TEXT_FORMAT_JSON)
```

**C#**
```csharp
string json = sheet.ToText(SpriteSheet.TextFormat.Json);
```

## Example

**GDScript**

```gdscript
var atlas: SpriteSheet = load("res://ui/icons.atlas.tres")
$Icon.texture = atlas.get_region_texture("coin")
$Player.sprite_frames = atlas.create_sprite_frames("walk_")
```

**C#**

```csharp
var atlas = GD.Load<SpriteSheet>("res://ui/icons.atlas.tres");
GetNode<Sprite2D>("Icon").Texture = atlas.GetRegionTexture("coin");
GetNode<AnimatedSprite2D>("Player").SpriteFrames = atlas.CreateSpriteFrames("walk_");
```

**C++**

```cpp
Ref<SpriteSheet> atlas = ResourceLoader::get_singleton()->load("res://ui/icons.atlas.tres");
Ref<AtlasTexture> coin = atlas->get_region_texture("coin");
Ref<SpriteFrames> frames = atlas->create_sprite_frames("walk_");
```

## Guides


- [Guide: Sprite-Sheet](Sprite-Sheet)
