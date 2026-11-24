# Streaming assets

Every typed file below `res://` goes into the main pack, and imported files are shipped in their converted form. Some data should not go that way: videos that a player must seek in, raw audio or textures that are loaded with `Image.load_from_file()`, files that a native library opens by OS path, or data that modders should be able to replace.

The **streaming assets folder** (default `res://streaming_assets`) is shipped unchanged instead: copied next to the executable on Windows and Linux (`raw` mode), embedded into the main pack on Android, Web and other platforms (`embed` fallback), or left out (`none`). The built-in export plugin `StreamingAssetsExportPlugin` does this when the feature is enabled. At runtime the files are read through the `streaming://` prefix (#88).

<!-- toc -->
**Contents**

1\. [Quick start](#quick-start)<br>
2\. [What the export does per platform](#what-the-export-does-per-platform)<br>
3\. [Which files are shipped](#which-files-are-shipped)<br>
4\. [Checking a project before the export](#checking-a-project-before-the-export)<br>
5\. [Platforms and limitations](#platforms-and-limitations)
<!-- /toc -->

## Quick start

The settings live under **Project Settings > Filesystem > Streaming Assets** (registered by `StreamingAssetsServer`). The export plugin reads them per export preset, so feature tag overrides such as `fallback.web` work.

| Setting | Default | Used by the export |
|---|---|---|
| `filesystem/streaming_assets/enabled` | `false` | the plugin does nothing while `false` |
| `filesystem/streaming_assets/source_folder` | `"res://streaming_assets"` | the folder that is skipped and shipped |
| `filesystem/streaming_assets/mode` | `raw` | `pack` is not available yet and falls back to `raw` |
| `filesystem/streaming_assets/target_folder` | `"{exe_name}_Data/StreamingAssets"` | relative to the folder of the executable (or of the `.pck`) |
| `filesystem/streaming_assets/fallback` | `embed` | `embed` or `none` on platforms without an external folder |

`{exe_name}` is the base name of the export file: `MyGame` for `MyGame.exe`, `MyGame.x86_64` or `MyGame.pck`.

**GDScript** (an editor tool script, for example in a project setup step)
```gdscript
@tool
extends EditorScript

func _run() -> void:
	ProjectSettings.set_setting("filesystem/streaming_assets/enabled", true)
	ProjectSettings.set_setting("filesystem/streaming_assets/fallback.web", "none")
	ProjectSettings.save()
```

**C#**
```csharp
#if TOOLS
[Tool]
public partial class EnableStreamingAssets : EditorScript
{
    public override void _Run()
    {
        ProjectSettings.SetSetting("filesystem/streaming_assets/enabled", true);
        ProjectSettings.SetSetting("filesystem/streaming_assets/fallback.web", "none");
        ProjectSettings.Save();
    }
}
#endif
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/project_settings.hpp>

using namespace godot;

void enable_streaming_assets() {
	ProjectSettings *settings = ProjectSettings::get_singleton();
	settings->set_setting("filesystem/streaming_assets/enabled", true);
	settings->set_setting("filesystem/streaming_assets/fallback.web", "none");
	settings->save();
}
```

Then export as usual, from the editor or the command line:

```
godot --headless --path . --export-release "Windows Desktop" build/MyGame.exe
```

The export log has a **Streaming Assets** entry with the number of files, their size and the placement.

## What the export does per platform

| Export | Placement | Result |
|---|---|---|
| Windows, Linux/BSD (executable, also with `embed_pck`) | external | `build/MyGame_Data/StreamingAssets/…` next to `MyGame.exe`; an old copy is removed first |
| "Export PCK/ZIP only" to `.pck` (Windows, Linux) | external | the folder next to the `.pck` |
| Any `.zip` export (also Windows/Linux "Export as ZIP") | fallback | a folder next to a `.zip` would not be part of the archive |
| macOS, iOS, visionOS | fallback | bundle resources come with #90 |
| Android, Web, other platforms | fallback | `embed`: raw files in the main pack at `res://streaming_assets/…`; `none`: not shipped |

In every case, the files of the folder, their `.import` remaps and their imported artifacts are **not** exported through the regular pipeline.

The copy runs after the export was written. If the export failed (the executable or `.pck` does not exist), nothing is copied and a warning is logged.

## Which files are shipped

Every file below the source folder, recursively, except:

- names that start with `.` (`.gdignore`, `.DS_Store`, hidden folders);
- `*.import` and `*.uid` files;
- symbolic links to folders (no cycles).

Add a `.gdignore` file to the folder if the editor should not import its content at all. It is not shipped.

## Checking a project before the export

The rules are exposed as static methods, so a tool script or a CI step can show what an export would ship. The class exists in editor builds only.

**GDScript**
```gdscript
@tool
extends EditorScript

func _run() -> void:
	var source: String = ProjectSettings.get_setting("filesystem/streaming_assets/source_folder", "res://streaming_assets")
	var files := StreamingAssetsExportPlugin.collect_files(source)
	var target := StreamingAssetsExportPlugin.expand_template("{exe_name}_Data/StreamingAssets", "MyGame")
	print("%d files go to %s" % [files.size(), target])

	var placement := StreamingAssetsExportPlugin.resolve_placement(
			PackedStringArray(["pc", "windows"]), "build/MyGame.exe",
			StreamingAssetsExportPlugin.FALLBACK_EMBED)
	assert(placement == StreamingAssetsExportPlugin.PLACEMENT_EXTERNAL)
```

**C#**
```csharp
#if TOOLS
string source = (string)ProjectSettings.GetSetting("filesystem/streaming_assets/source_folder", "res://streaming_assets");
string[] files = StreamingAssetsExportPlugin.CollectFiles(source);
string target = StreamingAssetsExportPlugin.ExpandTemplate("{exe_name}_Data/StreamingAssets", "MyGame");
GD.Print($"{files.Length} files go to {target}");

var placement = StreamingAssetsExportPlugin.ResolvePlacement(
    new[] { "pc", "windows" }, "build/MyGame.exe",
    StreamingAssetsExportPlugin.Fallback.Embed);
#endif
```

**C++ (GDExtension)** (editor plugins only)
```cpp
#include <godot_cpp/classes/streaming_assets_export_plugin.hpp>
#include <godot_cpp/variant/utility_functions.hpp>

using namespace godot;

void print_streaming_assets() {
	PackedStringArray files = StreamingAssetsExportPlugin::collect_files("res://streaming_assets");
	String target = StreamingAssetsExportPlugin::expand_template("{exe_name}_Data/StreamingAssets", "MyGame");
	UtilityFunctions::print(files.size(), " files go to ", target);
}
```

## Platforms and limitations

| Platform | Works | Notes |
|---|---|---|
| Windows | ✔ | external folder next to the executable or `.pck` |
| Linux | ✔ | external folder next to the executable or `.pck` |
| macOS | ✔ (fallback) | embedded until #90 adds `Contents/Resources` |
| Android | ✔ (fallback) | embedded into the APK's main pack; many small files are fine there |
| iOS | ✔ (fallback) | embedded until #90 adds bundle resources |
| Web | ✔ (fallback) | embedded into the main `.pck`; the data is downloaded and held in memory like any pack content |

- Embedding holds the bytes of the whole folder in memory once during the export. Large folders belong into `raw` on desktop or into `pack` (#91).
- The UID cache of the export still lists UIDs of files in the folder, even though their imported versions are not shipped. Loading such a `uid://` fails like any missing file.
- Only `{exe_name}` is expanded. Other placeholders make the target folder invalid, and the folder is then exported like any other folder (with an error in the export log).
- macOS and iOS app bundles: the folder belongs into the bundle resources, which needs a new export hook (#90). Until then, these platforms use the fallback.
- The `pack` mode (a second `.pck` built from the folder, #91). Until then, `mode = pack` exports in `raw` mode and shows a warning.
- Reading the files at runtime (`streaming://`, #88).
- Integrity checks of the external folder (a later idea with `FilesManifest`).

Class: [StreamingAssetsExportPlugin](Class-StreamingAssetsExportPlugin).
Issue: #89
