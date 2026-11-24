# Font files

Font files without an import (in `user://`, in a mod folder, or kept as raw files in `res://` or a PCK) load with `ResourceLoader.load()` as `FontFile`: TrueType, OpenType, WOFF, WOFF2, Type 1 and AngelCode BMFont. `ResourceSaver.save()` writes a loaded font back to its file format, byte for byte. Fonts that the editor imports keep loading through their importer. Shaders (`.gdshader`, `.gdshaderinc`) already load and save the same way.

Full API: [FontFile](Class-FontFile), [ResourceLoader](Class-ResourceLoader), [ResourceSaver](Class-ResourceSaver).

<!-- toc -->
**Contents**

1\. [Load a font the player added](#load-a-font-the-player-added)<br>
2\. [Supported font formats](#supported-font-formats)<br>
3\. [Load a bitmap font (BMFont)](#load-a-bitmap-font-bmfont)<br>
4\. [Use imported fonts](#use-imported-fonts)<br>
5\. [Load shader files at runtime](#load-shader-files-at-runtime)<br>
6\. [Platforms](#platforms)<br>
7\. [Limitations](#limitations)
<!-- /toc -->

## Load a font the player added

Load a font that a player put into `user://fonts`, show it in a `Label` and save a copy. The font is cached like any other resource (`load()` twice returns the same `FontFile`), and `ResourceLoader.load_threaded_request()` works too.

**GDScript**
```gdscript
var font := ResourceLoader.load("user://fonts/MyFont.ttf") as FontFile
$Label.add_theme_font_override("font", font)
$Label.add_theme_font_size_override("font_size", 24)

ResourceSaver.save(font, "user://fonts/MyFont_copy.ttf")  # same bytes as the source
```

**C#**
```csharp
var font = ResourceLoader.Load<FontFile>("user://fonts/MyFont.ttf");
var label = GetNode<Label>("Label");
label.AddThemeFontOverride("font", font);
label.AddThemeFontSizeOverride("font_size", 24);

ResourceSaver.Save(font, "user://fonts/MyFont_copy.ttf");
```

**C++ (GDExtension)**
```cpp
Ref<FontFile> font = ResourceLoader::get_singleton()->load("user://fonts/MyFont.ttf");
Label *label = Object::cast_to<Label>(get_node_internal("Label"));
label->add_theme_font_override("font", font);
label->add_theme_font_size_override("font_size", 24);

ResourceSaver::get_singleton()->save(font, "user://fonts/MyFont_copy.ttf");
```

`ResourceLoader.exists("user://fonts/MyFont.ttf", "Font")` tells whether a font file is there. A missing or empty file fails with `ERR_FILE_CANT_OPEN`, data that is no known font format with `ERR_FILE_UNRECOGNIZED`; both print a message with the path.

## Supported font formats

| Extension | Format | Load | Save |
|---|---|---|---|
| `.ttf`, `.otf` | TrueType, OpenType (TrueType or CFF outlines) | ✔ | ✔ sfnt data |
| `.ttc`, `.otc` | TrueType / OpenType collection | ✔ | ✔ sfnt data |
| `.woff` | WOFF 1.0 | ✔ | ✔ WOFF data |
| `.woff2` | WOFF 2.0 (needs Brotli, see [Platforms](#platforms)) | ✔ | ✔ WOFF2 data |
| `.pfb`, `.pfm` | PostScript Type 1 | ✔ | ✔ Type 1 data (`.pfm` unchecked) |
| `.fnt`, `.font` | AngelCode BMFont, text or binary (version 3) | ✔ | ✘ (use `.tres`, `.res`, `.fontdata`) |

A `FontFile` without `data` (a BMFont, or a font built with `set_glyph_*()` in code) cannot be saved to a font file: `ResourceSaver.save()` returns `ERR_INVALID_DATA` and writes nothing.

## Load a bitmap font (BMFont)

The `.fnt` file names its page textures (`page id=0 file="MyFont_0.png"`). They are read with `ImageLoader` from the folder of the `.fnt` file, so keep the PNG pages next to it. Load the `.fnt` file; the pages are not loaded on their own.

**GDScript**
```gdscript
var pixel_font := ResourceLoader.load("user://fonts/Pixel.fnt") as FontFile
print(pixel_font.fixed_size)  # size from the "info" line
```

**C#**
```csharp
var pixelFont = ResourceLoader.Load<FontFile>("user://fonts/Pixel.fnt");
GD.Print(pixelFont.FixedSize);
```

**C++ (GDExtension)**
```cpp
Ref<FontFile> pixel_font = ResourceLoader::get_singleton()->load("user://fonts/Pixel.fnt");
UtilityFunctions::print(pixel_font->get_fixed_size());
```

## Use imported fonts

A font under `res://` with a `.import` file is loaded by its importer, as before: `load("res://ui/Title.ttf")` returns the imported `FontFile` with the import options. The runtime loader takes only files the editor does not import:

- files without a `.import` file (`user://`, mod folders, folders with `.gdignore`),
- files with the import mode **Keep File (exported as is)** (`importer="keep"`): they are exported as raw files and load at runtime, also in an exported game,
- files with the import mode **Skip File** (`importer="skip"`).

## Load shader files at runtime

`.gdshader` (`Shader`) and `.gdshaderinc` (`ShaderInclude`) load and save from any path, `user://` included, without an import. An `#include` may name a `user://` path.

**GDScript**
```gdscript
var include := ShaderInclude.new()
include.code = "uniform vec4 tint : source_color = vec4(1.0);\n"
ResourceSaver.save(include, "user://shaders/tint.gdshaderinc")

var shader := Shader.new()
shader.code = "shader_type canvas_item;\n#include \"user://shaders/tint.gdshaderinc\"\nvoid fragment() { COLOR *= tint; }\n"
ResourceSaver.save(shader, "user://shaders/tinted.gdshader")

var material := ShaderMaterial.new()
material.shader = load("user://shaders/tinted.gdshader")
```

**C#**
```csharp
var include = new ShaderInclude { Code = "uniform vec4 tint : source_color = vec4(1.0);\n" };
ResourceSaver.Save(include, "user://shaders/tint.gdshaderinc");

var shader = new Shader { Code = "shader_type canvas_item;\n#include \"user://shaders/tint.gdshaderinc\"\nvoid fragment() { COLOR *= tint; }\n" };
ResourceSaver.Save(shader, "user://shaders/tinted.gdshader");

var material = new ShaderMaterial { Shader = GD.Load<Shader>("user://shaders/tinted.gdshader") };
```

**C++ (GDExtension)**
```cpp
Ref<ShaderInclude> include;
include.instantiate();
include->set_code("uniform vec4 tint : source_color = vec4(1.0);\n");
ResourceSaver::get_singleton()->save(include, "user://shaders/tint.gdshaderinc");

Ref<Shader> shader;
shader.instantiate();
shader->set_code("shader_type canvas_item;\n#include \"user://shaders/tint.gdshaderinc\"\nvoid fragment() { COLOR *= tint; }\n");
ResourceSaver::get_singleton()->save(shader, "user://shaders/tinted.gdshader");
```

Save the include before the shader that uses it: the shader resolves its includes when its code is set.

## Platforms

Works on Windows, Linux, macOS, Android, iOS.

- **Web**: Single-threaded export is fine. Fonts are read from `user://` (IndexedDB) or the PCK into memory.

Font data lives in memory (`FontFile.data`) and is read through `FileAccess`, so every path that `FileAccess` opens works. WOFF2 needs Brotli, which is built by default on every platform including Web (`brotli=yes`); an engine built with `brotli=no` cannot render WOFF2 fonts.

## Limitations

- No conversion between formats: TrueType data saves as `.ttf`/`.otf`/`.ttc`/`.otc`, never as `.woff2`, and the other way round.
- BMFont cannot be saved to `.fnt`; save it as `.tres`, `.res` or `.fontdata`.
- BMFont pages must be raw image files next to the `.fnt`. In an exported game an imported PNG under `res://` exists only as `.ctex`: give the pages the import mode Keep File, or ship the font in `user://` or a PCK as raw files.
- Import options (antialiasing, MSDF, hinting, fallbacks, preloaded glyphs) are not applied at runtime: the `FontFile` has its default settings. Set them on the `FontFile` after loading if needed.
- Monospace image fonts (`ResourceImporterImageFont`) have no runtime loader.

Issue: #96
