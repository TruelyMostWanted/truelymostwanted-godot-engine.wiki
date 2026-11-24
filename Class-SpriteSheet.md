# SpriteSheet

**Inherits:** `Resource` < `RefCounted` < `Object`

A sprite sheet with named regions of any size.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [filter_clip](#filter_clip)<br>
&emsp;5.2\. [margins](#margins)<br>
&emsp;5.3\. [regions](#regions)<br>
&emsp;5.4\. [texture](#texture)<br>
&emsp;5.5\. [texture_path](#texture_path)<br>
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
&emsp;6.24\. [to_text](#to_text)
<!-- /toc -->

## Description

A `SpriteSheet` references exactly one `Texture2D` (the sprite sheet, see [texture](#texture)) and maps sprite names to rectangles in pixels of that texture (see [regions](#regions)). The regions may have any size. Each region is available by name as an `AtlasTexture` through [get_region_texture](#get_region_texture); these textures always reference the atlas texture and are updated when the atlas changes.

Besides `.tres`, an atlas is read from and written to three fixed text layouts (JSON, CSV, INI) with `load_from_text()` and `to_text()` and can import TexturePacker JSON files (Hash and Array). The layouts are described in the guide [Sprite-Sheet](Sprite-Sheet#load-regions-from-json-csv-or-ini). Loading is all-or-nothing: on an error, the atlas is not changed and the error message names the sprite.

Like other resources, a `SpriteSheet` is not thread-safe. Use it from one thread at a time.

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

**C++ (GDExtension)**
```cpp
Ref<SpriteSheet> atlas = ResourceLoader::get_singleton()->load("res://ui/icons.atlas.tres");
Ref<AtlasTexture> coin = atlas->get_region_texture("coin");
Ref<SpriteFrames> frames = atlas->create_sprite_frames("walk_");
```

## Tutorials

- [Guide: Sprite-Sheet](Sprite-Sheet)

## Properties

| Type | Name | Default |
|---|---|---|
| `bool` | [filter_clip](#filter_clip) | `false` |
| `Dictionary[StringName, Rect2i]` | [margins](#margins) | `{}` |
| `Dictionary[StringName, Rect2i]` | [regions](#regions) | `{}` |
| `Texture2D` | [texture](#texture) | |
| `String` | [texture_path](#texture_path) | `""` |

## Methods

| Return | Signature |
|---|---|
| `PackedStringArray` | [add_regions](#add_regions)(rects: `Array[Rect2i]`, prefix: `String` = `"sprite_"`) |
| `PackedStringArray` | [auto_slice](#auto_slice)(prefix: `String` = `"sprite_"`, alpha_threshold: `float` = `0.1`) |
| `void` | [clear_regions](#clear_regions)() |
| `SpriteFrames` | [create_sprite_frames](#create_sprite_frames)(prefix: `String` = `""`, fps: `float` = `5.0`) |
| `Array[Rect2i]` | [detect_sprite_rects](#detect_sprite_rects)(image: `Image`, alpha_threshold: `float` = `0.1`) static |
| `Rect2i` | [get_region](#get_region)(name: `StringName`) const |
| `int` | [get_region_count](#get_region_count)() const |
| `Rect2i` | [get_region_margin](#get_region_margin)(name: `StringName`) const |
| `PackedStringArray` | [get_region_names](#get_region_names)() const |
| `AtlasTexture` | [get_region_texture](#get_region_texture)(name: `StringName`) |
| `bool` | [has_region](#has_region)(name: `StringName`) const |
| `Error` | [import_texture_packer_json](#import_texture_packer_json)(json: `String`, base_dir: `String` = `""`) |
| `bool` | [is_valid_region_name](#is_valid_region_name)(name: `String`) static |
| `Error` | [load_from_file](#load_from_file)(path: `String`) |
| `Error` | [load_from_text](#load_from_text)(text: `String`, format: `ResourceTextSerializer.Format`) |
| `Array[Rect2i]` | [make_grid_rects](#make_grid_rects)(area_size: `Vector2i`, cell_size: `Vector2i`, separation: `Vector2i` = `Vector2i(0, 0)`, offset: `Vector2i` = `Vector2i(0, 0)`) static |
| `String` | [make_unique_region_name](#make_unique_region_name)(prefix: `String`) const |
| `void` | [remove_region](#remove_region)(name: `StringName`) |
| `Error` | [rename_region](#rename_region)(from: `StringName`, to: `StringName`) |
| `Error` | [save_to_file](#save_to_file)(path: `String`) const |
| `Error` | [set_region](#set_region)(name: `StringName`, rect: `Rect2i`) |
| `Error` | [set_region_margin](#set_region_margin)(name: `StringName`, margin: `Rect2i`) |
| `String` | [texture_packer_name_to_region_name](#texture_packer_name_to_region_name)(file_name: `String`) static |
| `String` | [to_text](#to_text)(format: `ResourceTextSerializer.Format`, options: `SerializerOptions` = `null`) const |

## Property Descriptions

### filter_clip

`bool` **filter_clip** = `false`
- `void set_filter_clip(value: bool)`
- `bool is_filter_clip()`

Value of `AtlasTexture.filter_clip` for every texture of [get_region_texture](#get_region_texture). If `true`, the area outside a region is clipped to avoid bleeding of the surrounding pixels.

### margins

`Dictionary[StringName, Rect2i]` **margins** = `{}`
- `void set_margins(value: Dictionary[StringName, Rect2i])`
- `Dictionary[StringName, Rect2i] get_margins()`

The margins of the regions that have one (see [set_region_margin](#set_region_margin)). Setting this property resets all other margins to zero; names of unknown regions are ignored with an error. In C#: `Godot.Collections.Dictionary<StringName, Rect2I>`.

### regions

`Dictionary[StringName, Rect2i]` **regions** = `{}`
- `void set_regions(value: Dictionary[StringName, Rect2i])`
- `Dictionary[StringName, Rect2i] get_regions()`

The regions: sprite name to rectangle `(x, y, width, height)` in pixels of [texture](#texture), in insertion order. Setting this property replaces all regions; invalid entries are skipped with an error. Regions that keep their name keep their margin and their `AtlasTexture`. The returned dictionary is a copy; use [set_region](#set_region) and [remove_region](#remove_region) to change single regions. In C#: `Godot.Collections.Dictionary<StringName, Rect2I>`.

### texture

`Texture2D` **texture**
- `void set_texture(value: Texture2D)`
- `Texture2D get_sheet_texture()`

The sprite sheet of this atlas. Any `Texture2D` works (`CompressedTexture2D` of an imported image, `ImageTexture`, `GradientTexture2D`, `NoiseTexture2D`, another `AtlasTexture`, …). Changing it updates every texture of [get_region_texture](#get_region_texture) and clears [texture_path](#texture_path). Regions outside a new, smaller texture are kept and reported in one error.

The getter is named `get_sheet_texture()` because `get_region_texture(name)` returns the texture of one region. In GDScript and C#, use the property (`atlas.texture`, `atlas.Texture`).

Drawing never reads pixels. Only editor features such as thumbnails need `Texture2D.get_image()` to return an image.

### texture_path

`String` **texture_path** = `""`
- `void set_texture_path(value: String)`
- `String get_texture_path()`

The texture path read from the last loaded text file, written back unchanged by [to_text](#to_text), so paths with a prefix such as `mods://` or `uid://` round-trip as text. Empty if [texture](#texture) was set from code.

## Method Descriptions

### add_regions

`PackedStringArray` **add_regions**(rects: `Array[Rect2i]`, prefix: `String` = `"sprite_"`)

Adds one region per rectangle of `rects`, at the end of the region order, and returns the new names. The names are `prefix` followed by a number, counting up from `0` and skipping names that exist already (`sprite_0`, `sprite_1`, ...).

Adding is all-or-nothing: if one rectangle is invalid (see [set_region](#set_region)) or `prefix` cannot start a valid name (see [is_valid_region_name](#is_valid_region_name)), an error is printed, no region is added and an empty array is returned.

**GDScript**
```gdscript
var cells := SpriteSheet.make_grid_rects(atlas.texture.get_size(), Vector2i(32, 32))
var names := atlas.add_regions(cells, "tile_")
```

**C#**
```csharp
var cells = SpriteSheet.MakeGridRects((Vector2I)atlas.Texture.GetSize(), new Vector2I(32, 32));
string[] names = atlas.AddRegions(cells, "tile_");
```

**C++ (GDExtension)**
```cpp
TypedArray<Rect2i> cells = SpriteSheet::make_grid_rects(Vector2i(atlas->get_sheet_texture()->get_size()), Vector2i(32, 32));
PackedStringArray names = atlas->add_regions(cells, "tile_");
```

### auto_slice

`PackedStringArray` **auto_slice**(prefix: `String` = `"sprite_"`, alpha_threshold: `float` = `0.1`)

Finds every sprite in the image of [texture](#texture) with [detect_sprite_rects](#detect_sprite_rects) and adds a region for each one that is not a region yet (no region has exactly that rectangle), named like in [add_regions](#add_regions). Returns the names of the new regions. Running it again after new sprites were painted into the sheet adds only the new ones.

Fails with an error and returns an empty array if [texture](#texture) is `null` or has no image data (see `Texture2D.get_image()`).

**GDScript**
```gdscript
var atlas := SpriteSheet.new()
atlas.texture = load("res://enemies.png")
var names := atlas.auto_slice("enemy_")   # enemy_0, enemy_1, ...
```

**C#**
```csharp
var atlas = new SpriteSheet { Texture = GD.Load<Texture2D>("res://enemies.png") };
string[] names = atlas.AutoSlice("enemy_");
```

**C++ (GDExtension)**
```cpp
Ref<SpriteSheet> atlas;
atlas.instantiate();
atlas->set_texture(ResourceLoader::get_singleton()->load("res://enemies.png"));
PackedStringArray names = atlas->auto_slice("enemy_");
```

### clear_regions

`void` **clear_regions**()

Removes all regions. `AtlasTexture`s handed out before keep their last values.

### create_sprite_frames

`SpriteFrames` **create_sprite_frames**(prefix: `String` = `""`, fps: `float` = `5.0`)

Builds a `SpriteFrames` resource from the regions whose names start with `prefix`. The animation name is the region name without its trailing number and without a trailing `_`, `-`, `.` or space: `walk_0`, `walk_1` and `walk_10` become the animation `walk`. If nothing is left (for example with the prefix `walk_`), the prefix without its separator is used. Frames are sorted numerically; regions without a number become one-frame animations. Every animation plays at `fps` frames per second and loops. The frames are the textures of [get_region_texture](#get_region_texture), so they stay linked to the atlas. The animation `"default"` is removed unless a region produces it.

**GDScript**
```gdscript
$Hero.sprite_frames = atlas.create_sprite_frames("hero_", 12.0)
$Hero.play("hero_walk")
```

**C#**
```csharp
hero.SpriteFrames = atlas.CreateSpriteFrames("hero_", 12.0);
hero.Play("hero_walk");
```

**C++ (GDExtension)**
```cpp
hero->set_sprite_frames(atlas->create_sprite_frames("hero_", 12.0));
hero->play("hero_walk");
```

### detect_sprite_rects

`Array[Rect2i]` **detect_sprite_rects**(image: `Image`, alpha_threshold: `float` = `0.1`) static

Returns the bounding rectangles of all sprites in `image` (the "Auto Slice" of the editor). A pixel is opaque if its alpha is greater than `alpha_threshold` (0 to 1). Opaque pixels that touch, also diagonally, form one sprite; sprite boxes that overlap or touch afterwards are merged into one. Sprites need at least one transparent pixel between their boxes to stay apart.

The rectangles are sorted in rows: top to bottom, and left to right within a row. A row starts with the topmost remaining box and contains every box that starts above its bottom edge. Compressed images are decompressed on a copy; `image` is not changed.

### get_region

`Rect2i` **get_region**(name: `StringName`) const

Returns the rectangle of the region `name` in pixels of [texture](#texture). Prints an error and returns an empty `Rect2i` if the region does not exist.

### get_region_count

`int` **get_region_count**() const

Returns the number of regions.

### get_region_margin

`Rect2i` **get_region_margin**(name: `StringName`) const

Returns the margin of the region `name` (see [set_region_margin](#set_region_margin)). Prints an error and returns an empty `Rect2i` if the region does not exist.

### get_region_names

`PackedStringArray` **get_region_names**() const

Returns the names of all regions, in insertion order.

### get_region_texture

`AtlasTexture` **get_region_texture**(name: `StringName`)

Returns the `AtlasTexture` of the region `name`: `atlas` is [texture](#texture), `region` the rectangle, `margin` the margin of the region and `filter_clip` the value of [filter_clip](#filter_clip). The texture is created on the first call and returned again for the same name. It is updated whenever [texture](#texture), [filter_clip](#filter_clip), the region or its margin changes, and it follows [rename_region](#rename_region). If the region is removed, the texture keeps its last values. Prints an error and returns `null` if the region does not exist.

### has_region

`bool` **has_region**(name: `StringName`) const

Returns `true` if a region named `name` exists.

### import_texture_packer_json

`Error` **import_texture_packer_json**(json: `String`, base_dir: `String` = `""`)

Replaces all regions with the frames of a TexturePacker JSON file in the Hash or Array layout. `meta.image` becomes the texture path; a relative path is resolved against `base_dir`. Frame file names become region names (see [texture_packer_name_to_region_name](#texture_packer_name_to_region_name)). Trimmed frames keep their original size through the region margin. Rotated frames make the import fail with `ERR_INVALID_DATA` and an error that names the frame. Multi-texture files (`"textures"`) are not supported.

**GDScript**
```gdscript
var text := FileAccess.get_file_as_string("res://web/sheet.json")
atlas.import_texture_packer_json(text, "res://web")
```

**C#**
```csharp
string text = FileAccess.GetFileAsString("res://web/sheet.json");
atlas.ImportTexturePackerJson(text, "res://web");
```

**C++ (GDExtension)**
```cpp
String text = FileAccess::get_file_as_string("res://web/sheet.json");
atlas->import_texture_packer_json(text, "res://web");
```

### is_valid_region_name

`bool` **is_valid_region_name**(name: `String`) static

Returns `true` if `name` can be used as a region name: not empty, no `/`, `:` or `"`, no control characters and no leading or trailing spaces.

### load_from_file

`Error` **load_from_file**(path: `String`)

Reads the file at `path` and loads it by its extension: `.json` with [load_from_text](#load_from_text), or with [import_texture_packer_json](#import_texture_packer_json) if the JSON object has a `frames` key (relative image paths are resolved against the folder of the file), `.csv` and `.ini` with the matching format. Returns `ERR_FILE_UNRECOGNIZED` for other extensions.

### load_from_text

`Error` **load_from_text**(text: `String`, format: `ResourceTextSerializer.Format`)

Replaces the texture and all regions with the content of `text` in the layout of `format`: `FORMAT_JSON` (`TexturePath`, `AtlasImages`, keeping the order of `AtlasImages`; unknown keys are ignored), `FORMAT_CSV` (first row `TexturePath,<path>`, second row the column names `Name,X,Y,Width,Height`, optional `MarginX,MarginY,SourceWidth,SourceHeight`, any order and case, then one row per sprite) or `FORMAT_INI` (the first section `[Atlas]` holds `TexturePath`; every other section is a sprite with the keys `X`, `Y`, `Width`, `Height`, optional margin keys). Other formats print an error and return `ERR_UNAVAILABLE`.

The texture path is stored in [texture_path](#texture_path). If it equals [texture_path](#texture_path) or the resource path of the current [texture](#texture), the current texture is kept; otherwise it is loaded with `ResourceLoader.load()` (any loadable path, including `uid://` and path prefixes such as `mods://`). A missing `TexturePath`, a texture that cannot be loaded, an invalid name or a region outside the texture is an error; the sheet is then not changed.

**GDScript**
```gdscript
var sheet = SpriteSheet.new()
var error = sheet.load_from_text(FileAccess.get_file_as_string("res://ui/icons.csv"), ResourceTextSerializer.FORMAT_CSV)
```

**C#**
```csharp
var sheet = new SpriteSheet();
Error error = sheet.LoadFromText(FileAccess.GetFileAsString("res://ui/icons.csv"), ResourceTextSerializer.Format.Csv);
```

### make_grid_rects

`Array[Rect2i]` **make_grid_rects**(area_size: `Vector2i`, cell_size: `Vector2i`, separation: `Vector2i` = `Vector2i(0, 0)`, offset: `Vector2i` = `Vector2i(0, 0)`) static

Returns the cells of a uniform grid on an area of `area_size` pixels, row by row: cells of `cell_size`, starting at `offset`, with `separation` pixels between two cells. Only cells that lie completely inside the area are returned. Use it with [add_regions](#add_regions) to cut a sheet into equal sprites.

Returns an empty array and prints an error if `cell_size` is not greater than 0, or if `separation` or `offset` is negative.

### make_unique_region_name

`String` **make_unique_region_name**(prefix: `String`) const

Returns `prefix` followed by the smallest number from `0` up that is not the name of a region yet, for example `"sprite_3"`. Returns an empty string and prints an error if `prefix + "0"` is not a valid name (see [is_valid_region_name](#is_valid_region_name)).

### remove_region

`void` **remove_region**(name: `StringName`)

Removes the region `name`. The `AtlasTexture` handed out before keeps its last values.

### rename_region

`Error` **rename_region**(from: `StringName`, to: `StringName`)

Renames the region `from` to `to`. The region keeps its position and its `AtlasTexture`. Returns `ERR_DOES_NOT_EXIST` if `from` does not exist, `ERR_ALREADY_EXISTS` if `to` exists and `ERR_INVALID_PARAMETER` if `to` is not a valid name.

### save_to_file

`Error` **save_to_file**(path: `String`) const

Writes [to_text](#to_text) (with the text-format project settings) to `path` in the layout of its extension: `.json`, `.csv` or `.ini`. Returns `ERR_FILE_UNRECOGNIZED` for other extensions. On the Web, write to `user://`; `res://` is read-only in exported projects.

### set_region

`Error` **set_region**(name: `StringName`, rect: `Rect2i`)

Adds the region `name` or changes its rectangle. A new region is appended to the order. Width and height must be greater than 0, and if [texture](#texture) is set, the rectangle must lie completely inside it (the size comes from `Texture2D.get_size()`, no pixels are read). Otherwise an error is printed, `ERR_INVALID_PARAMETER` is returned and nothing changes.

**GDScript**
```gdscript
atlas.set_region("coin", Rect2i(0, 0, 16, 16))
```

**C#**
```csharp
atlas.SetRegion("coin", new Rect2I(0, 0, 16, 16));
```

**C++ (GDExtension)**
```cpp
atlas->set_region("coin", Rect2i(0, 0, 16, 16));
```

### set_region_margin

`Error` **set_region_margin**(name: `StringName`, margin: `Rect2i`)

Sets the margin of the region `name`, used as `AtlasTexture.margin`: the position is the offset of the region inside the original sprite, the size is how much larger the original sprite is. This restores the original size of trimmed sprites. All values must be 0 or greater.

### texture_packer_name_to_region_name

`String` **texture_packer_name_to_region_name**(file_name: `String`) static

Returns the region name used for a TexturePacker frame file name: `"hero/walk_01.png"` becomes `"hero_walk_01"`. Image extensions (`png`, `jpg`, `jpeg`, `webp`, `bmp`, `tga`, `gif`, `svg`, `ktx`, `dds`) are removed; `/`, `\`, `:` and `"` become `_`.

### to_text

`String` **to_text**(format: `ResourceTextSerializer.Format`, options: `SerializerOptions` = `null`) const

Returns the sheet as text in the layout of `format`, with the regions in their order: `FORMAT_JSON`, `FORMAT_CSV` (the margin columns are written only if at least one region has a margin) or `FORMAT_INI`. Other formats print an error and return an empty string.

Of `options`, only `SerializerOptions.indent` is used (JSON indentation per level; an empty string writes one line). The layouts are fixed, so the other options do not apply. If `options` is `null`, the project settings `filesystem/resources/text_formats/*` are used.

`TexturePath` is [texture_path](#texture_path) if it is set; otherwise the `uid://` path of [texture](#texture) if it has a UID, otherwise its resource path.

**GDScript**
```gdscript
var options = SerializerOptions.new()
options.indent = "	"
var json = sheet.to_text(ResourceTextSerializer.FORMAT_JSON, options)
```

**C#**
```csharp
var options = new SerializerOptions { Indent = "	" };
string json = sheet.ToText(ResourceTextSerializer.Format.Json, options);
```
