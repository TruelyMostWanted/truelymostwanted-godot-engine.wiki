# Font files

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#96](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/96) [!123](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/123)

Let players and mods bring their own fonts. `load()` reads TrueType, OpenType, WOFF, WOFF2, Type 1 and BMFont files at runtime as a `FontFile`, and `ResourceSaver.save()` writes a loaded font back to its file. Fonts installed on the player's system load by name, from code or from a `sysfont://` path. Shader files load and save from any folder the same way.

To follow along, open the folder `font-files/` of the [test project](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/font-files): `scenes/example_gd.tscn` (and `example_cs.tscn`) runs the snippets of this page in order, and `resources/` holds the example data (`bmfont/`, `fonts/`, `imported/`).

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Use a font the player added](#use-a-font-the-player-added)<br>
3\. [Load a bitmap font](#load-a-bitmap-font)<br>
4\. [Ship a raw font file in an export](#ship-a-raw-font-file-in-an-export)<br>
5\. [System fonts](#system-fonts)<br>
&emsp;5.1\. [Use a system font in the editor](#use-a-system-font-in-the-editor)<br>
&emsp;5.2\. [Find an installed font](#find-an-installed-font)<br>
&emsp;5.3\. [sysfont:// paths](#sysfont-paths)<br>
&emsp;5.4\. [Settings menu: use the system font](#settings-menu-use-the-system-font)<br>
6\. [Load a shader from user://](#load-a-shader-from-user)<br>
7\. [Platforms](#platforms)<br>
8\. [Limitations](#limitations)<br>
9\. [Measurements](#measurements)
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

## System fonts

A `SystemFont` made with `new()` quietly falls back to the default theme font when its family is not installed. To know whether a font exists, use `SystemFont.find()` or a `sysfont://` path: both give `null` for a font that is not installed. The result is an ordinary `SystemFont`, so its rendering options (antialiasing, hinting, MSDF) can be set as usual.

Some platforms answer a missing name with a similar font (Android scores its font list by style only, CoreText may fall back). `find()` therefore checks the font it got: the requested name must be its family name, its typographic family name (`Segoe UI` for the file `Segoe UI Semibold`) or one of its localized family names, case-insensitively. The generic names `sans-serif`, `serif`, `monospace`, `cursive` and `fantasy` always resolve to the platform's default font for that style.

Full API: [SystemFont](Class-SystemFont).

### Use a system font in the editor

1. Add a `Label` to a scene (or select a `Theme` resource).
2. In the Inspector, open **Theme Overrides > Fonts** and check **Font**. Open the drop-down of the slot and choose **New SystemFont**.
3. Click the new `SystemFont` and set **Font Names** (`Segoe UI`, `Noto Sans`: the first installed one wins), **Font Weight** and the rendering options. A name that is not installed falls back to the default theme font, so check names in code with `SystemFont.find()` below.
4. A saved scene or theme refers to a font by path. The Inspector has no field for typing a `sysfont://` path, but it shows such a font like any other resource. This label was written with the path in its scene file, as in a mod or a generated theme:

```ini
[gd_scene format=3]

[ext_resource type="SystemFont" path="sysfont://Segoe%20UI,Noto%20Sans?weight=600" id="1"]

[node name="Menu" type="Control"]

[node name="Title" type="Label" parent="."]
text = "Settings"
theme_override_fonts/font = ExtResource("1")
```

![Inspector of the Label Title filtered by font: Theme Overrides, Fonts, the Font slot checked and holding a SystemFont](images/Font-Files/insp-sysfont-label.png)

The rest of this section is the same from code.

### Find an installed font

`find(name, weight := 400, italic := false, stretch := 100)` looks up one family; `find_first(names, ...)` takes the first installed family of a list, for fonts that differ per platform. Weight, italic and stretch pick the closest face of the family.

**GDScript**
```gdscript
var font := SystemFont.find_first(["Segoe UI", "SF Pro Text", "Roboto", "Noto Sans"], 600)
if font:
	$Title.add_theme_font_override("font", font)

var code_font := SystemFont.find("Consolas")
print(code_font != null) # false if Consolas is not installed
```

**C#**
```csharp
SystemFont font = SystemFont.FindFirst(["Segoe UI", "SF Pro Text", "Roboto", "Noto Sans"], 600);
if (font != null)
{
    GetNode<Label>("Title").AddThemeFontOverride("font", font);
}

SystemFont codeFont = SystemFont.Find("Consolas");
GD.Print(codeFont != null); // false if Consolas is not installed
```

**C++ (GDExtension)**
```cpp
PackedStringArray families;
families.push_back("Segoe UI");
families.push_back("SF Pro Text");
families.push_back("Roboto");
families.push_back("Noto Sans");
Ref<SystemFont> font = SystemFont::find_first(families, 600);
if (font.is_valid()) {
	title->add_theme_font_override("font", font);
}

Ref<SystemFont> code_font = SystemFont::find("Consolas");
UtilityFunctions::print(code_font.is_valid());
```

Try it on any scene script. The output is from Windows 11; on other systems `Segoe UI` is not installed, so use a name you have.

**GDScript**
```gdscript
print("Segoe UI installed: ", SystemFont.find("Segoe UI") != null)
print("NoSuchFont installed: ", SystemFont.find("NoSuchFont") != null)
var first := SystemFont.find_first(["NoSuchFont", "Segoe UI"], 600)
print("find_first picks: ", first.font_names, " weight ", first.font_weight)
```

```text
Segoe UI installed: true
NoSuchFont installed: false
find_first picks: ["Segoe UI"] weight 600
```

`OS.get_system_fonts()` lists the installed families, for example to fill a font picker.

### sysfont:// paths

A system font can stand anywhere a resource path can: in a `Theme`, a setting, a manifest or a mod file. Loaded from such a path, it is an ordinary `SystemFont`; its resource path is the `sysfont://` text, so you see where it came from.

![Inspector of a SystemFont loaded from sysfont://Segoe%20UI,Noto%20Sans?weight=600: a Segoe UI Semibold preview, Font Names, Font Weight 600 and the Path in the Resource group](images/Font-Files/insp-system-font.png)

```
sysfont://<family>[,<family>...][?weight=700&italic=true&stretch=100]
```

- `<family>`: Family name, percent-encoded: `%20` or `+` for a space (`Segoe%20UI`). Several comma-separated names work like `find_first()`..
- `weight`: 100 to 999, default 400.
- `italic`: `true`/`false` (or `1`/`0`), default `false`.
- `stretch`: 50 to 200, default 100.

An unknown option or a value out of range fails with `ERR_INVALID_PARAMETER`, so a typo never gives the regular style silently. A font that is not installed fails with `ERR_FILE_NOT_FOUND`. `ResourceLoader.exists()` tells without an error message whether the font is installed.

**GDScript**
```gdscript
if ResourceLoader.exists("sysfont://Consolas"):
	$Code.add_theme_font_override("font", load("sysfont://Consolas"))

var theme := Theme.new()
theme.default_font = load("sysfont://Segoe%20UI,Noto%20Sans?weight=600")
ResourceSaver.save(theme, "user://ui_theme.tres")
```

**C#**
```csharp
if (ResourceLoader.Exists("sysfont://Consolas"))
{
    GetNode<Label>("Code").AddThemeFontOverride("font", GD.Load<Font>("sysfont://Consolas"));
}

var theme = new Theme { DefaultFont = GD.Load<Font>("sysfont://Segoe%20UI,Noto%20Sans?weight=600") };
ResourceSaver.Save(theme, "user://ui_theme.tres");
```

**C++ (GDExtension)**
```cpp
if (ResourceLoader::get_singleton()->exists("sysfont://Consolas")) {
	code_label->add_theme_font_override("font", ResourceLoader::get_singleton()->load("sysfont://Consolas"));
}

Ref<Theme> theme;
theme.instantiate();
theme->set_default_font(ResourceLoader::get_singleton()->load("sysfont://Segoe%20UI,Noto%20Sans?weight=600"));
ResourceSaver::get_singleton()->save(theme, "user://ui_theme.tres");
```

The saved theme keeps the reference as `[ext_resource type="SystemFont" path="sysfont://Segoe%20UI,Noto%20Sans?weight=600"]` and finds the font again when it loads, on whatever system that is.

Loaded fonts are cached by their exact path, like every resource: a second `load()` of the same path returns the same font. `?weight=700&italic=true` and `?italic=true&weight=700` are two cache entries.

### Settings menu: use the system font

A **Use system font** check box switches the whole UI between the font that ships with the game and the player's system UI font. The choice is stored as a path, so the setting file stays plain text.

**GDScript**
```gdscript
const GAME_FONT := "res://fonts/GameFont.ttf"
const SYSTEM_FONT := "sysfont://Segoe%20UI,SF%20Pro%20Text,Roboto,Noto%20Sans,sans-serif"

@onready var ui_theme: Theme = $UI.theme

func _ready() -> void:
	%UseSystemFont.disabled = not ResourceLoader.exists(SYSTEM_FONT) # always on the Web
	%UseSystemFont.toggled.connect(_on_use_system_font_toggled)

func _on_use_system_font_toggled(on: bool) -> void:
	var path := SYSTEM_FONT if on else GAME_FONT
	ui_theme.default_font = load(path)
	var config := ConfigFile.new()
	config.load("user://settings.cfg")
	config.set_value("display", "font", path)
	config.save("user://settings.cfg")
```

**C#**
```csharp
private const string GameFontPath = "res://fonts/GameFont.ttf";
private const string SystemFontPath = "sysfont://Segoe%20UI,SF%20Pro%20Text,Roboto,Noto%20Sans,sans-serif";

public override void _Ready()
{
    var useSystemFont = GetNode<CheckBox>("%UseSystemFont");
    useSystemFont.Disabled = !ResourceLoader.Exists(SystemFontPath); // always on the Web
    useSystemFont.Toggled += OnUseSystemFontToggled;
}

private void OnUseSystemFontToggled(bool on)
{
    string path = on ? SystemFontPath : GameFontPath;
    GetNode<Control>("UI").Theme.DefaultFont = GD.Load<Font>(path);
    var config = new ConfigFile();
    config.Load("user://settings.cfg");
    config.SetValue("display", "font", path);
    config.Save("user://settings.cfg");
}
```

**C++ (GDExtension)**
```cpp
static const char *GAME_FONT = "res://fonts/GameFont.ttf";
static const char *SYSTEM_FONT = "sysfont://Segoe%20UI,SF%20Pro%20Text,Roboto,Noto%20Sans,sans-serif";

void SettingsMenu::_on_use_system_font_toggled(bool p_on) {
	const String path = p_on ? SYSTEM_FONT : GAME_FONT;
	ui->get_theme()->set_default_font(ResourceLoader::get_singleton()->load(path));
	Ref<ConfigFile> config;
	config.instantiate();
	config->load("user://settings.cfg");
	config->set_value("display", "font", path);
	config->save("user://settings.cfg");
}
```

At start, `load(config.get_value("display", "font", GAME_FONT))` puts the saved font back. The generic `sans-serif` at the end of the list makes sure every desktop platform finds a font.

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

System fonts:

| Platform | Lookup | Notes |
|---|---|---|
| Windows | DirectWrite | |
| Linux, BSD | fontconfig | Without fontconfig, `find()` returns `null` and prints an error. |
| macOS, iOS | CoreText | |
| Android | the system's `fonts.xml` | Its family names (`sans-serif-condensed`, ...) are accepted; aliases that only substitute another font (`helvetica` → Roboto) give `null`. |
| Web | none | Browsers give no access to system font files: `find()` returns `null`, `ResourceLoader.exists("sysfont://...")` is `false`. Ship a `FontFile` in the PCK instead. |

## Limitations

- Import options (antialiasing, MSDF, hinting, fallbacks) are not applied at runtime; set them on the `FontFile` after loading.
- BMFont pages must be raw image files next to the `.fnt` file.
- Monospace image fonts have no runtime loader.
- `sysfont://` paths and `find()` pick one face per weight/italic/stretch; for other variable font axes, wrap the result in a `FontVariation`.
- A `sysfont://` path is cached under its exact text; two spellings of the same font are two cache entries.

Issues: #96, #365

## Measurements

Windows 11, editor build, 2026-11-27, font "Arial" (DirectWrite). Measured by the checks in `truelymostwanted-godot-engine-testing/unit-test-projects/font-files` (PERF lines).

| Operation | GDScript | C# |
|---|---|---|
| `SystemFont.find("Arial")` (resolve + name check) | 1.26 ms | 0.80 ms |
| `SystemFont.find()` for a missing font | 0.002 ms | 0.002 ms |
| `load("sysfont://Arial")`, first time | 1.09 ms | 0.80 ms |
| `load("sysfont://Arial")`, from the cache | 1.65 µs | 1.19 µs |

- Look fonts up once (for example when a settings menu opens), not every frame; repeated `load()` calls come from the cache.
