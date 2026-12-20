# SystemFont

> [!IMPORTANT]
> **CREATED IN:** Godot<br>
> **LAST UPDATED IN:** [0.2.0](Whats-New-0.2.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#365](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/365)

**Inherits:** [Font](https://docs.godotengine.org/en/stable/classes/class_font.html)

A font loaded from a system font. Falls back to a default theme font if not implemented on the host OS.

> This page lists only what this engine adds to `SystemFont`. Everything else is described in the official [SystemFont](https://docs.godotengine.org/en/stable/classes/class_systemfont.html) class reference.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [allow_system_fallback](#allow_system_fallback)<br>
&emsp;4.2\. [antialiasing](#antialiasing)<br>
&emsp;4.3\. [disable_embedded_bitmaps](#disable_embedded_bitmaps)<br>
&emsp;4.4\. [font_italic](#font_italic)<br>
&emsp;4.5\. [font_names](#font_names)<br>
&emsp;4.6\. [font_stretch](#font_stretch)<br>
&emsp;4.7\. [font_weight](#font_weight)<br>
&emsp;4.8\. [force_autohinter](#force_autohinter)<br>
&emsp;4.9\. [generate_mipmaps](#generate_mipmaps)<br>
&emsp;4.10\. [hinting](#hinting)<br>
&emsp;4.11\. [keep_rounding_remainders](#keep_rounding_remainders)<br>
&emsp;4.12\. [modulate_color_glyphs](#modulate_color_glyphs)<br>
&emsp;4.13\. [msdf_pixel_range](#msdf_pixel_range)<br>
&emsp;4.14\. [msdf_size](#msdf_size)<br>
&emsp;4.15\. [multichannel_signed_distance_field](#multichannel_signed_distance_field)<br>
&emsp;4.16\. [oversampling](#oversampling)<br>
&emsp;4.17\. [subpixel_positioning](#subpixel_positioning)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [find](#find)<br>
&emsp;5.2\. [find_first](#find_first)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Description


`SystemFont` loads a font from a system font with the first matching name from `font_names`.

It will attempt to match font style, but it's not guaranteed.

The returned font might be part of a font collection or be a variable font with OpenType "weight", "width" and/or "italic" features set.

You can create [FontVariation](https://docs.godotengine.org/en/stable/classes/class_fontvariation.html) of the system font for precise control over its features.

**Note:** This class is implemented on iOS, Linux, macOS and Windows, on other platforms it will fallback to default theme font.

To get a font only if it is installed, use `find()` or `find_first()`: they return `null` instead of falling back to the default theme font.

A system font can also be loaded from a `sysfont://` path, for example in a [Theme](https://docs.godotengine.org/en/stable/classes/class_theme.html), a setting or a mod. The path holds one or more comma-separated family names (percent-encoded, `%20` or `+` for spaces) and the optional query options `weight` (100-999), `italic` (`true`/`false`) and `stretch` (50-200). The result is the same as `find_first()`; [`ResourceLoader.exists()`](https://docs.godotengine.org/en/latest/classes/class_resourceloader.html#class-resourceloader-method-exists) tells whether the font is installed. Loaded fonts are cached by their exact path.



**C++ (GDExtension)**

## Properties


| Version | Type | Name | Default |
|---|---|---|---|
| Godot | `bool` | [allow_system_fallback](#allow_system_fallback) | `true` |
| Godot | `TextServer.FontAntialiasing` | [antialiasing](#antialiasing) | `1` |
| Godot | `bool` | [disable_embedded_bitmaps](#disable_embedded_bitmaps) | `true` |
| Godot | `bool` | [font_italic](#font_italic) | `false` |
| Godot | `PackedStringArray` | [font_names](#font_names) | `PackedStringArray()` |
| Godot | `int` | [font_stretch](#font_stretch) | `100` |
| Godot | `int` | [font_weight](#font_weight) | `400` |
| Godot | `bool` | [force_autohinter](#force_autohinter) | `false` |
| Godot | `bool` | [generate_mipmaps](#generate_mipmaps) | `false` |
| Godot | `TextServer.Hinting` | [hinting](#hinting) | `1` |
| Godot | `bool` | [keep_rounding_remainders](#keep_rounding_remainders) | `true` |
| Godot | `bool` | [modulate_color_glyphs](#modulate_color_glyphs) | `false` |
| Godot | `int` | [msdf_pixel_range](#msdf_pixel_range) | `16` |
| Godot | `int` | [msdf_size](#msdf_size) | `48` |
| Godot | `bool` | [multichannel_signed_distance_field](#multichannel_signed_distance_field) | `false` |
| Godot | `float` | [oversampling](#oversampling) | `0.0` |
| Godot | `TextServer.SubpixelPositioning` | [subpixel_positioning](#subpixel_positioning) | `1` |

## Methods


| Version | Return | Signature |
|---|---|---|
| 0.2.0 | `SystemFont` | [find](#find)(name: `String`, weight: `int` = `400`, italic: `bool` = `false`, stretch: `int` = `100`) static |
| 0.2.0 | `SystemFont` | [find_first](#find_first)(names: `PackedStringArray`, weight: `int` = `400`, italic: `bool` = `false`, stretch: `int` = `100`) static |

## Property Descriptions


### allow_system_fallback
`bool` **allow_system_fallback** = `true`
- `void set_allow_system_fallback(value: bool)`
- `bool is_allow_system_fallback()`

If set to `true`, system fonts can be automatically used as fallbacks.

### antialiasing
`TextServer.FontAntialiasing` **antialiasing** = `1`
- `void set_antialiasing(value: TextServer.FontAntialiasing)`
- `TextServer.FontAntialiasing get_antialiasing()`

Font anti-aliasing mode.

### disable_embedded_bitmaps
`bool` **disable_embedded_bitmaps** = `true`
- `void set_disable_embedded_bitmaps(value: bool)`
- `bool get_disable_embedded_bitmaps()`

If set to `true`, embedded font bitmap loading is disabled (bitmap-only and color fonts ignore this property).

### font_italic
`bool` **font_italic** = `false`
- `void set_font_italic(value: bool)`
- `bool get_font_italic()`

If set to `true`, italic or oblique font is preferred.

### font_names
`PackedStringArray` **font_names** = `PackedStringArray()`
- `void set_font_names(value: PackedStringArray)`
- `PackedStringArray get_font_names()`

Array of font family names to search, first matching font found is used.

### font_stretch
`int` **font_stretch** = `100`
- `void set_font_stretch(value: int)`
- `int get_font_stretch()`

Preferred font stretch amount, compared to a normal width. A percentage value between `50%` and `200%`.

### font_weight
`int` **font_weight** = `400`
- `void set_font_weight(value: int)`
- `int get_font_weight()`

Preferred weight (boldness) of the font. A value in the `100...999` range, normal font weight is `400`, bold font weight is `700`.

### force_autohinter
`bool` **force_autohinter** = `false`
- `void set_force_autohinter(value: bool)`
- `bool is_force_autohinter()`

If set to `true`, auto-hinting is supported and preferred over font built-in hinting.

### generate_mipmaps
`bool` **generate_mipmaps** = `false`
- `void set_generate_mipmaps(value: bool)`
- `bool get_generate_mipmaps()`

If set to `true`, generate mipmaps for the font textures.

### hinting
`TextServer.Hinting` **hinting** = `1`
- `void set_hinting(value: TextServer.Hinting)`
- `TextServer.Hinting get_hinting()`

Font hinting mode.

### keep_rounding_remainders
`bool` **keep_rounding_remainders** = `true`
- `void set_keep_rounding_remainders(value: bool)`
- `bool get_keep_rounding_remainders()`

If set to `true`, when aligning glyphs to the pixel boundaries rounding remainders are accumulated to ensure more uniform glyph distribution. This setting has no effect if subpixel positioning is enabled.

### modulate_color_glyphs
`bool` **modulate_color_glyphs** = `false`
- `void set_modulate_color_glyphs(value: bool)`
- `bool is_modulate_color_glyphs()`

If set to `true`, color modulation is applied when drawing colored glyphs, otherwise it's applied to the monochrome glyphs only.

### msdf_pixel_range
`int` **msdf_pixel_range** = `16`
- `void set_msdf_pixel_range(value: int)`
- `int get_msdf_pixel_range()`

The width of the range around the shape between the minimum and maximum representable signed distance. If using font outlines, `msdf_pixel_range` must be set to at least *twice* the size of the largest font outline. The default `msdf_pixel_range` value of `16` allows outline sizes up to `8` to look correct.

### msdf_size
`int` **msdf_size** = `48`
- `void set_msdf_size(value: int)`
- `int get_msdf_size()`

Source font size used to generate MSDF textures. Higher values allow for more precision, but are slower to render and require more memory. Only increase this value if you notice a visible lack of precision in glyph rendering.

### multichannel_signed_distance_field
`bool` **multichannel_signed_distance_field** = `false`
- `void set_multichannel_signed_distance_field(value: bool)`
- `bool is_multichannel_signed_distance_field()`

If set to `true`, glyphs of all sizes are rendered using single multichannel signed distance field generated from the dynamic font vector data.

### oversampling
`float` **oversampling** = `0.0`
- `void set_oversampling(value: float)`
- `float get_oversampling()`

If set to a positive value, overrides the oversampling factor of the viewport this font is used in. See `Viewport.oversampling`. This value doesn't override the `oversampling` parameter of `draw_*` methods.

### subpixel_positioning
`TextServer.SubpixelPositioning` **subpixel_positioning** = `1`
- `void set_subpixel_positioning(value: TextServer.SubpixelPositioning)`
- `TextServer.SubpixelPositioning get_subpixel_positioning()`

Font glyph subpixel positioning mode. Subpixel positioning provides shaper text and better kerning for smaller font sizes, at the cost of memory usage and font rasterization speed. Use `TextServer.SUBPIXEL_POSITIONING_AUTO` to automatically enable it based on the font size.

## Method Descriptions


### find
`SystemFont` **find**(name: `String`, weight: `int` = `400`, italic: `bool` = `false`, stretch: `int` = `100`) static

Returns a new `SystemFont` for the installed font family `name` with `name` as the only entry of `font_names`, or `null` if the family is not installed. `weight`, `italic` and `stretch` select the face like `font_weight`, `font_italic` and `font_stretch`; the closest face of the family is used if there is no exact one.

Unlike a `SystemFont` created with `new()`, a missing font does not fall back to the default theme font. The name is compared case-insensitively with the family names of the resolved font (also its typographic and localized family names), because some platforms return a similar font for a missing name. The generic names `sans-serif`, `serif`, `monospace`, `cursive` and `fantasy` always resolve to the platform's default font for that style.

**GDScript**
```gdscript
var font = SystemFont.find("Segoe UI", 600)
if font:
	$Label.add_theme_font_override("font", font)
```

**C#**
```csharp
SystemFont font = SystemFont.Find("Segoe UI", 600);
if (font != null)
{
	GetNode<Label>("Label").AddThemeFontOverride("font", font);
}
```

**Note:** Always returns `null` on the Web platform, which has no access to system fonts, and on Linux without fontconfig.

### find_first
`SystemFont` **find_first**(names: `PackedStringArray`, weight: `int` = `400`, italic: `bool` = `false`, stretch: `int` = `100`) static

Returns the `find()` result of the first family in `names` that is installed, or `null` if none is. Empty names are skipped. Use it for a list of preferred fonts across platforms, for example `["Segoe UI", "SF Pro Text", "Noto Sans"]`.

## Example

**GDScript**

```gdscript
var title_font = load("sysfont://Segoe%20UI,Noto%20Sans?weight=700")
if ResourceLoader.exists("sysfont://Consolas"):
	$Code.add_theme_font_override("font", load("sysfont://Consolas"))
```

**C#**

```csharp
var titleFont = GD.Load<SystemFont>("sysfont://Segoe%20UI,Noto%20Sans?weight=700");
if (ResourceLoader.Exists("sysfont://Consolas"))
{
	GetNode<Label>("Code").AddThemeFontOverride("font", GD.Load<Font>("sysfont://Consolas"));
}
```

**C++**

```cpp
Ref<SystemFont> title_font = ResourceLoader::get_singleton()->load("sysfont://Segoe%20UI,Noto%20Sans?weight=700");
if (ResourceLoader::get_singleton()->exists("sysfont://Consolas")) {
	code_label->add_theme_font_override("font", ResourceLoader::get_singleton()->load("sysfont://Consolas"));
}
```

## Guides


- [Guide: Font Files, System fonts](Font-Files#system-fonts)
- [Font files](Font-Files)
