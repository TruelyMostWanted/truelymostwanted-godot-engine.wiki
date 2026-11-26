# Font files

Let players and mods bring their own fonts. `load()` reads TrueType, OpenType, WOFF, WOFF2, Type 1 and BMFont files at runtime as a `FontFile`, and `ResourceSaver.save()` writes a loaded font back to its file. Shader files load and save from any folder the same way.

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Use a font the player added](#use-a-font-the-player-added)<br>
3\. [Load a bitmap font](#load-a-bitmap-font)<br>
4\. [Ship a raw font file in an export](#ship-a-raw-font-file-in-an-export)<br>
5\. [Load a shader from user://](#load-a-shader-from-user)<br>
6\. [Platforms](#platforms)<br>
7\. [Limitations](#limitations)
<!-- /toc -->

## How it works

A runtime loader reads the file into `FontFile.data` (or, for BMFont, builds the glyphs from the `.fnt` file and its page images). The saver writes `data` back byte for byte, so a `.ttf` stays a `.ttf`. Fonts that the editor imports keep loading through their importer with its options ([which files load raw](Loader-Index#load-runtime-files-next-to-imported-ones)). A missing file fails with `ERR_FILE_CANT_OPEN`, data in no known format with `ERR_FILE_UNRECOGNIZED`.

Full API: [FontFile](Class-FontFile), [ResourceLoader](Class-ResourceLoader), [ResourceSaver](Class-ResourceSaver).

Look at the FileSystem dock: font files of several formats sit next to each other.

![FileSystem dock with .ttf, .woff2 and .otf files](images/Font-Files/filesystem-fonts.png)

## Use a font the player added

**GDScript**
```gdscript
var font := load("user://fonts/MyFont.ttf") as FontFile
$Label.add_theme_font_override("font", font)
$Label.add_theme_font_size_override("font_size", 24)
```

**C#**
```csharp
var font = GD.Load<FontFile>("user://fonts/MyFont.ttf");
var label = GetNode<Label>("Label");
label.AddThemeFontOverride("font", font);
label.AddThemeFontSizeOverride("font_size", 24);
```

**C++ (GDExtension)**
```cpp
Ref<FontFile> font = ResourceLoader::get_singleton()->load("user://fonts/MyFont.ttf");
label->add_theme_font_override("font", font);
label->add_theme_font_size_override("font_size", 24);
```

`.otf`, `.ttc`, `.otc`, `.woff`, `.woff2`, `.pfb` and `.pfm` load the same way. `ResourceSaver.save(font, "user://fonts/copy.ttf")` writes the same bytes again; there is no conversion between formats.

## Load a bitmap font

A BMFont `.fnt` file names its page images (`page id=0 file="Pixel_0.png"`). Keep the PNG pages next to the `.fnt` file and load only the `.fnt`.

**GDScript**
```gdscript
var pixel_font := load("user://fonts/Pixel.fnt") as FontFile
print(pixel_font.fixed_size) # the size from the "info" line
```

**C#**
```csharp
var pixelFont = GD.Load<FontFile>("user://fonts/Pixel.fnt");
GD.Print(pixelFont.FixedSize);
```

**C++ (GDExtension)**
```cpp
Ref<FontFile> pixel_font = ResourceLoader::get_singleton()->load("user://fonts/Pixel.fnt");
UtilityFunctions::print(pixel_font->get_fixed_size());
```

A BMFont has no `data`, so it can't be saved as `.fnt`; save it as `.tres` or `.res`.

## Ship a raw font file in an export

An imported font exists in the export only in its imported form. To ship the file itself (for example the pages of a BMFont, which must be raw PNG files), select it in the FileSystem dock and set **Import As** to **Keep File (exported as is)** in the Import dock. The file is then exported unchanged and loads with the runtime loader. A file with **Skip File** loads with the runtime loader as well.

![Import dock of a font: Import As, Rendering options and the Reimport button](images/Font-Files/import-font.png)

Scroll to the top of the Import dock and open the **Import As** list to switch to **Keep File (exported as is)** or **Skip File**.

## Load a shader from user://

`.gdshader` and `.gdshaderinc` files load and save from any path. An `#include` may name a `user://` path; save the include first, because a shader resolves its includes when its code is set.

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

Ref<ShaderMaterial> material;
material.instantiate();
material->set_shader(ResourceLoader::get_singleton()->load("user://shaders/tinted.gdshader"));
```

## Platforms

All platforms. On the Web, fonts come from `user://` (IndexedDB) or the PCK and are held in memory. WOFF2 needs Brotli, which every platform builds by default; a build with `brotli=no` can't render WOFF2 fonts.

## Limitations

- Import options (antialiasing, MSDF, hinting, fallbacks) are not applied at runtime; set them on the `FontFile` after loading.
- BMFont pages must be raw image files next to the `.fnt` file.
- Monospace image fonts have no runtime loader.

Issue: #96
