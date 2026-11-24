# Streaming assets

Every typed file below `res://` goes into the main pack, and imported files are shipped in their converted form. Some data should not go that way: videos that a player must seek in, raw audio or textures that are loaded with `Image.load_from_file()`, files that a native library opens by OS path, or data that modders should be able to replace.

The **streaming assets folder** (default `res://streaming_assets`) is shipped unchanged instead: copied next to the executable on Windows and Linux and placed into the bundle resources on macOS and iOS (`raw` mode), embedded into the main pack on Android, Web and other platforms (`embed` fallback), or left out (`none`). The built-in export plugin `StreamingAssetsExportPlugin` does this when the feature is enabled. At runtime `StreamingAssetsServer` finds the files and serves them through the `streaming://` prefix, on every platform with the same path.

Full API: [StreamingAssetsServer](Class-StreamingAssetsServer), [StreamingAssetsExportPlugin](Class-StreamingAssetsExportPlugin), [StreamingAssetsPackBuilder](Class-StreamingAssetsPackBuilder).

<!-- toc -->
**Contents**

1\. [Ship files next to the game](#ship-files-next-to-the-game)<br>
2\. [Read the files at runtime](#read-the-files-at-runtime)<br>
3\. [What the export does per platform](#what-the-export-does-per-platform)<br>
4\. [Ship the files as a pack](#ship-the-files-as-a-pack)<br>
5\. [Choose which files are shipped](#choose-which-files-are-shipped)<br>
6\. [Check a project before the export](#check-a-project-before-the-export)<br>
7\. [Bundle the files on macOS and iOS](#bundle-the-files-on-macos-and-ios)<br>
8\. [Check an export](#check-an-export)<br>
9\. [Platforms and limitations](#platforms-and-limitations)
<!-- /toc -->

## Ship files next to the game

The settings live under **Project Settings > Filesystem > Streaming Assets** (registered by `StreamingAssetsServer`). The export plugin reads them per export preset, so feature tag overrides such as `fallback.web` work.

- `filesystem/streaming_assets/enabled` (default `false`): the plugin does nothing while `false`
- `filesystem/streaming_assets/source_folder` (default `"res://streaming_assets"`): the folder that is skipped and shipped
- `filesystem/streaming_assets/mode` (default `Raw` (`0`)): `Pack` (`1`) is not available yet in the export and falls back to `Raw`
- `filesystem/streaming_assets/target_folder` (default `"{exe_name}_Data/StreamingAssets"`): relative to the folder of the executable (or of the `.pck`)
- `filesystem/streaming_assets/pack_file` (default `"{exe_name}.streaming.pck"`): `Pack` mode: the second pack next to the main pack
- `filesystem/streaming_assets/fallback` (default `Embed` (`0`)): `Embed` or `None` (`1`) on platforms without an external folder

`mode` and `fallback` are enums in the Inspector; their values match `StreamingAssetsServer.Mode` and `StreamingAssetsServer.Fallback`. All settings need a restart.

`{exe_name}` is the base name of the export file: `MyGame` for `MyGame.exe`, `MyGame.x86_64` or `MyGame.pck`. `{app_name}` (`application/config/name`) and `{version}` (`application/config/version`) work too. The export and the runtime expand them with the same method, `StreamingAssetsServer.expand_template()`.

**GDScript** (an editor tool script, for example in a project setup step)
```gdscript
@tool
extends EditorScript

func _run() -> void:
	ProjectSettings.set_setting("filesystem/streaming_assets/enabled", true)
	ProjectSettings.set_setting("filesystem/streaming_assets/fallback.web", StreamingAssetsServer.FALLBACK_NONE)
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
        ProjectSettings.SetSetting("filesystem/streaming_assets/fallback.web", (int)StreamingAssetsServer.Fallback.None);
        ProjectSettings.Save();
    }
}
#endif
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/project_settings.hpp>
#include <godot_cpp/classes/streaming_assets_server.hpp>

using namespace godot;

void enable_streaming_assets() {
	ProjectSettings *settings = ProjectSettings::get_singleton();
	settings->set_setting("filesystem/streaming_assets/enabled", true);
	settings->set_setting("filesystem/streaming_assets/fallback.web", StreamingAssetsServer::FALLBACK_NONE);
	settings->save();
}
```

Then export as usual, from the editor or the command line:

```powershell
godot --headless --path . --export-release "Windows Desktop" build/MyGame.exe
```

The export log has a **Streaming Assets** entry with the number of files, their size and the placement.

## Read the files at runtime

`streaming://` is an engine prefix of `PathPrefixServer`: locked, read-only (except for the source folder in the editor) and resolved once at startup by `StreamingAssetsServer`. Read the files with `FileAccess`, `DirAccess` and the runtime loaders (`Image.load_from_file()`, `AudioStreamOggVorbis.load_from_file()` and others).

| Run | `StreamingAssetsServer.get_location()` | `streaming://` points to | `get_os_path()` |
|---|---|---|---|
| Editor, game run from the editor | `LOCATION_SOURCE_FOLDER` | `res://streaming_assets` | the project folder |
| Windows, Linux export (`Raw`) | `LOCATION_EXTERNAL_FOLDER` | `<exe dir>/MyGame_Data/StreamingAssets` | that folder |
| macOS, iOS export (`Raw`) | `LOCATION_BUNDLE` | `<bundle resources>/MyGame_Data/StreamingAssets` | that folder |
| `Pack` mode | `LOCATION_PACK` | `res://streaming_assets` in the mounted pack | `""` |
| Android, Web, missing folder (`Embed`) | `LOCATION_EMBEDDED` | `res://streaming_assets` in the main pack | `""` |
| Disabled, or `None` without a folder | `LOCATION_NONE` | not available | `""` |

**GDScript**
```gdscript
func _ready() -> void:
	var file := FileAccess.open("streaming://config/levels.json", FileAccess.READ)
	if file:
		print(JSON.parse_string(file.get_as_text()))

	# Native libraries need an OS path. It is empty inside a pack (Android, Web).
	var video := StreamingAssetsServer.get_os_path("streaming://video/intro.ogv")
	if video.is_empty():
		print("Read through FileAccess instead")
```

**C#**
```csharp
public override void _Ready()
{
    using var file = FileAccess.Open("streaming://config/levels.json", FileAccess.ModeFlags.Read);
    if (file != null)
    {
        GD.Print(Json.ParseString(file.GetAsText()));
    }

    // Native libraries need an OS path. It is empty inside a pack (Android, Web).
    string video = StreamingAssetsServer.GetOsPath("streaming://video/intro.ogv");
    if (string.IsNullOrEmpty(video))
    {
        GD.Print("Read through FileAccess instead");
    }
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/file_access.hpp>
#include <godot_cpp/classes/streaming_assets_server.hpp>
#include <godot_cpp/variant/utility_functions.hpp>

using namespace godot;

void read_streaming_assets() {
	Ref<FileAccess> file = FileAccess::open("streaming://config/levels.json", FileAccess::READ);
	if (file.is_valid()) {
		UtilityFunctions::print(file->get_as_text());
	}
	String video = StreamingAssetsServer::get_singleton()->get_os_path("streaming://video/intro.ogv");
	if (video.is_empty()) {
		UtilityFunctions::print("Read through FileAccess instead");
	}
}
```

To test the layout of a desktop export without exporting, start a debug build or the editor binary with `--streaming-assets-path=<folder>`: `streaming://` then points to that folder (`LOCATION_EXTERNAL_FOLDER`). Only the `=` form is accepted. Release templates ignore it.

```powershell
godot --path . --streaming-assets-path=C:/Games/MyGame/MyGame_Data/StreamingAssets
```

In `Pack` mode, `StreamingAssetsServer` mounts `<main pack dir>/MyGame.streaming.pck` at startup, before autoloads and the main scene load. The files keep their `res://` paths and UIDs. A missing pack is an error only with the `None` fallback.

## What the export does per platform

| Export | Placement | Result |
|---|---|---|
| Windows, Linux/BSD (executable, also with `embed_pck`) | external | `build/MyGame_Data/StreamingAssets/…` next to `MyGame.exe`; an old copy is removed first |
| "Export PCK/ZIP only" to `.pck` (Windows, Linux) | external | the folder next to the `.pck` |
| Windows/Linux `.zip` export ("Export as ZIP") | fallback | a folder next to a `.zip` would not be part of the archive |
| macOS, iOS, visionOS (also `.zip`, `.dmg`, `.pkg`) | bundle | `Contents/Resources/MyGame_Data/StreamingAssets/…` on macOS (before signing), the same folder in the app bundle root on iOS and visionOS |
| `pack` mode: Windows, Linux/BSD | pack | `<exe_name>.streaming.pck` next to the main pack or the executable, see [Pack mode](#ship-the-files-as-a-pack) |
| Android, Web, other platforms | fallback | `embed`: raw files in the main pack at `res://streaming_assets/…`; `none`: not shipped |

In every case, the files of the folder, their `.import` remaps and their imported artifacts are **not** exported through the regular pipeline.

The copy runs after the export was written. If the export failed (the executable or `.pck` does not exist), nothing is copied and a warning is logged.

## Ship the files as a pack

With `filesystem/streaming_assets/mode` set to `pack`, the streaming assets folder is not copied as it is: at the end of a Windows or Linux/BSD export, the export plugin builds it through the export pipeline of the preset into a second pack, `filesystem/streaming_assets/pack_file` (default `{exe_name}.streaming.pck`), next to the main pack or the executable.

- Imported resources (their `.import` files and the imported artifacts for the platform), `.remap` files, converted scenes and tokenized scripts are packed like in the main pack. The preset's encryption settings and key apply.
- The main pack skips the folder. The UIDs of the folder stay in the main pack's UID cache, so `uid://` paths resolve.
- Files outside the folder that the streaming files depend on are not packed again: the main pack ships them.
- At startup, `StreamingAssetsServer` mounts the pack (`get_location()` returns `LOCATION_PACK`). The files load with their normal `res://` and `uid://` paths, and `streaming://` points to the folder.
- macOS, iOS and visionOS, `.zip` exports, Android and Web use `filesystem/streaming_assets/fallback` instead (`embed` puts the folder into the main pack): the streaming pack is built after the export and can't be added to an app bundle or archive any more.
- The export log lists the number of files and the size of the pack. A previous pack is removed first.

| Platform | Pack mode |
|---|---|
| Windows, Linux/BSD | `<exe_name>.streaming.pck` next to the main pack or the executable |
| Windows, Linux/BSD `.zip` | fallback |
| macOS, iOS, visionOS | fallback |
| Android, Web | fallback |

**GDScript**
```gdscript
# After an export with mode = pack, in the game:
var texture := load("res://streaming_assets/textures/sky.png") as Texture2D
print(StreamingAssetsServer.get_location() == StreamingAssetsServer.LOCATION_PACK)

# In the editor (EditorScript): what goes into the streaming pack.
var description := StreamingAssetsPackBuilder.make_description("res://streaming_assets")
var plan := PCKPackageExporter.plan_description(description)
print(plan.export_sources, plan.errors)
```

**C#**
```csharp
// After an export with mode = pack, in the game:
var texture = GD.Load<Texture2D>("res://streaming_assets/textures/sky.png");
GD.Print(StreamingAssetsServer.GetLocation() == StreamingAssetsServer.Location.Pack);

// In the editor (EditorScript): what goes into the streaming pack.
PckPackage description = StreamingAssetsPackBuilder.MakeDescription("res://streaming_assets");
PckBuildPlan plan = PckPackageExporter.PlanDescription(description);
GD.Print(plan.ExportSources, plan.Errors);
```

**C++ (GDExtension)**
```cpp
Ref<Texture2D> texture = ResourceLoader::get_singleton()->load("res://streaming_assets/textures/sky.png");
bool from_pack = StreamingAssetsServer::get_singleton()->get_location() == StreamingAssetsServer::LOCATION_PACK;

// Editor plugin: what goes into the streaming pack.
Ref<PCKPackage> description = StreamingAssetsPackBuilder::make_description("res://streaming_assets");
Ref<PCKBuildPlan> plan = PCKPackageExporter::plan_description(description);
UtilityFunctions::print(plan->get_export_sources(), plan->get_errors());
```

See [StreamingAssetsPackBuilder](Class-StreamingAssetsPackBuilder), [StreamingAssetsExportPlugin](Class-StreamingAssetsExportPlugin) and [PCKBuildPlan](Class-PCKBuildPlan).

## Choose which files are shipped

Every file below the source folder, recursively, except:

- names that start with `.` (`.gdignore`, `.DS_Store`, hidden folders);
- `*.import` and `*.uid` files;
- symbolic links to folders (no cycles).

Add a `.gdignore` file to the folder if the editor should not import its content at all. It is not shipped.

## Check a project before the export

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

## Bundle the files on macOS and iOS

On macOS, iOS and visionOS the streaming assets folder is placed into the bundle resources, with `EditorExportPlugin.add_bundle_resource(path, target = "")`. The method belongs to the upstream `EditorExportPlugin`; your own export plugins can use it for any data:

- `path`: a file or folder (`res://`, `user://` or absolute); a folder is copied recursively and unchanged.
- `target`: where the copy goes, relative to the bundle resources; empty means the name of `path`. It must be relative and without `.` or `..` segments, otherwise an error is printed and nothing is added.
- macOS: `Contents/Resources/<target>`, copied before the bundle is signed (`.app`, `.zip`, `.dmg`, `.pkg`). iOS, visionOS: `<App>.app/<target>`, staged in the Xcode project as folder or file references. Other platforms ignore it.
- Data only: code (shared objects, frameworks) keeps using `add_shared_object()` and `add_macos_plugin_file()`.

**GDScript**
```gdscript
@tool
extends EditorExportPlugin

func _get_name() -> String:
	return "MyBundleData"

func _export_begin(features: PackedStringArray, is_debug: bool, path: String, flags: int) -> void:
	add_bundle_resource("res://raw_data", "GameData/Raw")
```

**C#**
```csharp
#if TOOLS
[Tool]
public partial class MyBundleData : EditorExportPlugin
{
    public override string _GetName() => "MyBundleData";

    public override void _ExportBegin(string[] features, bool isDebug, string path, uint flags)
    {
        AddBundleResource("res://raw_data", "GameData/Raw");
    }
}
#endif
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/editor_export_plugin.hpp>

using namespace godot;

class MyBundleData : public EditorExportPlugin {
	GDCLASS(MyBundleData, EditorExportPlugin)

protected:
	static void _bind_methods() {}

public:
	String _get_name() const override { return "MyBundleData"; }
	void _export_begin(const PackedStringArray &p_features, bool p_is_debug, const String &p_path, uint32_t p_flags) override {
		add_bundle_resource("res://raw_data", "GameData/Raw");
	}
};
```

At runtime the resources are in `Contents/Resources` next to the executable's folder on macOS, the executable's folder on iOS and visionOS. For streaming assets, `StreamingAssetsServer` resolves it and `streaming://` works as on every other platform.

## Check an export

The host of the exports in the test project was Windows, so signing and running need a Mac:

1. macOS: export a `.zip` and check that `MyGame.app/Contents/Resources/MyGame_Data/StreamingAssets/` holds the files of the folder.
2. macOS with signing: `codesign --verify --deep --strict MyGame.app` succeeds (the folder is sealed by the signature).
3. iOS: open the exported Xcode project; the `bundle_resources` folder holds the files and `project.pbxproj` has a folder reference for the top-level item.
4. In the running game, `StreamingAssetsServer.get_location()` returns `LOCATION_BUNDLE` and `streaming://` reads the files.

## Platforms and limitations

- **Windows**: external folder next to the executable or `.pck`; `pack` mode: second pack.
- **Linux**: external folder next to the executable or `.pck`; `pack` mode: second pack.
- **macOS**: bundle: `Contents/Resources`, sealed by the app signature; `pack` mode falls back.
- **Android**: embedded into the APK's main pack; many small files are fine there.
- **iOS**: bundle: folder reference in the Xcode project, copied by Xcode; `pack` mode falls back.
- **Web**: embedded into the main `.pck`; the data is downloaded and held in memory like any pack content.

- Embedding holds the bytes of the whole folder in memory once during the export. Large folders belong into `raw` on desktop or into `pack`.
- The UID cache of the export still lists UIDs of files in the folder, even though their imported versions are not shipped. Loading such a `uid://` fails like any missing file.
- `{exe_name}`, `{app_name}` and `{version}` are expanded. Other placeholders make the target folder invalid, and the folder is then exported like any other folder (with an error in the export log).
- macOS and iOS: `fallback` does not apply, the folder always goes into the bundle. Signing, notarization and running need a Mac.
- `pack` mode needs a Windows or Linux/BSD executable export; everywhere else (macOS, iOS, `.zip`, Android, Web) it uses the `fallback` setting.
- Integrity checks of the external folder (a later idea with `FilesManifest`).

Issues: #88, #89, #90, #91
