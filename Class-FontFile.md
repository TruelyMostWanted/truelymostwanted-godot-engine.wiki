# FontFile

> [!IMPORTANT]
> **CREATED IN:** Godot<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#96](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/96)

**Inherits:** [Font](https://docs.godotengine.org/en/stable/classes/class_font.html) < [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Holds font source data and prerendered glyph cache, imported from a dynamic or a bitmap font.

> This page lists only what this engine adds to or changes in `FontFile`. Everything else is described in the official [FontFile](https://docs.godotengine.org/en/stable/classes/class_fontfile.html) class reference.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Property Descriptions](#property-descriptions)<br>
&emsp;3.1\. [data](#data)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description

In this engine, font files without an import (for example in `user://`, in a mod folder or in a PCK as raw files) are loaded with `ResourceLoader.load()` as `FontFile`: TrueType (`.ttf`, `.ttc`), OpenType (`.otf`, `.otc`), WOFF (`.woff`), WOFF2 (`.woff2`), Type 1 (`.pfb`, `.pfm`) and AngelCode BMFont (`.fnt`, `.font`). BMFont page textures are read from the folder of the `.fnt` file. Font files under `res://` that have a `.import` file are still loaded through their importer; with the import mode "Keep File (exported as is)" or "Skip File" they are loaded at runtime like files without an import.

`ResourceSaver.save()` writes the [data](#data) of a `FontFile` back to a `.ttf`, `.ttc`, `.otf`, `.otc`, `.woff`, `.woff2`, `.pfb` or `.pfm` file, byte for byte. The data must already be in the format of the target extension (no conversion); a `FontFile` without `data` (a bitmap font or a font built in code) can only be saved as `.res`, `.tres` or `.fontdata` and fails with `ERR_INVALID_DATA` otherwise.

There are no new methods: the API is `ResourceLoader.load()` and `ResourceSaver.save()`.

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| Godot | `PackedByteArray` | [data](#data) | `PackedByteArray()` |

## Property Descriptions

### data

`PackedByteArray` **data** = `PackedByteArray()`
- `void set_data(value: PackedByteArray)`
- `PackedByteArray get_data()`

Contents of the dynamic font source file, unchanged (for WOFF and WOFF2 still compressed). `ResourceSaver.save()` writes these bytes back to a font file of the same format. Empty for bitmap fonts.

## Example

**GDScript**
```gdscript
var user_font := ResourceLoader.load("user://fonts/MyFont.ttf") as FontFile
$Label.add_theme_font_override("font", user_font)
ResourceSaver.save(user_font, "user://fonts/MyFont_copy.ttf")
```

**C#**
```csharp
var userFont = ResourceLoader.Load<FontFile>("user://fonts/MyFont.ttf");
GetNode<Label>("Label").AddThemeFontOverride("font", userFont);
ResourceSaver.Save(userFont, "user://fonts/MyFont_copy.ttf");
```

**C++ (GDExtension)**
```cpp
Ref<FontFile> user_font = ResourceLoader::get_singleton()->load("user://fonts/MyFont.ttf");
Object::cast_to<Label>(get_node_internal("Label"))->add_theme_font_override("font", user_font);
ResourceSaver::get_singleton()->save(user_font, "user://fonts/MyFont_copy.ttf");
```

## Guides

- [Guide: Font-Files](Font-Files)
