# Streaming assets

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#88](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/88) [#89](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/89) [#90](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/90) and 1 more [!110](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/110) [!125](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/125) [!127](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/127) and 5 more

Some files should not go into the main pack in imported form: videos a player seeks in, raw data that a native library opens by OS path, files that modders replace. Put them into one folder, `res://streaming_assets`, and the export ships it unchanged next to the game. At runtime, `streaming://` reads the files with the same path on every platform.

To follow along, open the folder [`streaming-assets`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/streaming-assets) of the test project. Its `project.godot` sets **Source Folder** to `res://streaming-assets/resources/streaming_assets`, which holds the `config/levels.json` of this page, and `scenes/example_gd.tscn` runs the snippets below.

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Ship a folder next to the game](#ship-a-folder-next-to-the-game)<br>
3\. [Read a streaming file at runtime](#read-a-streaming-file-at-runtime)<br>
&emsp;3.1\. [Streaming files are read-only](#streaming-files-are-read-only)<br>
4\. [Give a native library the OS path](#give-a-native-library-the-os-path)<br>
5\. [Ship the folder as a second pack](#ship-the-folder-as-a-second-pack)<br>
6\. [Test the desktop layout without exporting](#test-the-desktop-layout-without-exporting)<br>
7\. [See what an export will ship](#see-what-an-export-will-ship)<br>
8\. [Add your own data to a macOS or iOS bundle](#add-your-own-data-to-a-macos-or-ios-bundle)<br>
9\. [Further](#further)<br>
&emsp;9.1\. [Platforms](#platforms)<br>
&emsp;9.2\. [Limitations](#limitations)<br>
&emsp;9.3\. [Related](#related)
<!-- /toc -->

## How it works

When **Filesystem > Streaming Assets > Enabled** is on, the export plugin `StreamingAssetsExportPlugin` leaves the folder out of the normal export and ships it according to the **Mode**:

- **Raw** (default): Windows and Linux get a folder next to the executable (`MyGame_Data/StreamingAssets`); macOS and iOS get it inside the app bundle.
- **Pack**: Windows and Linux get a second pack, `MyGame.streaming.pck`, built with the export pipeline, so imported resources work in it.
- Where neither is possible (Android, Web, `.zip` exports), the **Fallback** applies: **Embed** puts the raw files into the main pack, **None** leaves them out.

At startup, `StreamingAssetsServer` finds the files and registers the prefix `streaming://`. In the editor, and in a game started from the editor, it points to the source folder. Files whose names start with `.`, and `.import` and `.uid` files are not shipped.

Full API: [StreamingAssetsServer](Class-StreamingAssetsServer), [StreamingAssetsExportPlugin](Class-StreamingAssetsExportPlugin), [StreamingAssetsPackBuilder](Class-StreamingAssetsPackBuilder).

## Ship a folder next to the game

1. Create `res://streaming_assets` and put the files there. Add a `.gdignore` file if the editor should not import them.
2. Turn on **Project Settings > Filesystem > Streaming Assets > Enabled** (with **Advanced Settings** on) and restart the editor.
3. Export as usual. The export log has a **Streaming Assets** entry with the number of files and their size.

![Project Settings, section Filesystem > Streaming Assets](images/Streaming-Assets/ps-filesystem-streaming-assets.png)

A Windows export to `build/MyGame.exe` then contains `build/MyGame_Data/StreamingAssets/`. The settings can be overridden per platform with feature tags, for example `filesystem/streaming_assets/fallback.web` = **None** to keep large files out of the Web export. The same from a tool script:

**GDScript**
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
ProjectSettings *settings = ProjectSettings::get_singleton();
settings->set_setting("filesystem/streaming_assets/enabled", true);
settings->set_setting("filesystem/streaming_assets/fallback.web", StreamingAssetsServer::FALLBACK_NONE);
settings->save();
```

## Read a streaming file at runtime

**GDScript**
```gdscript
var file := FileAccess.open("streaming://config/levels.json", FileAccess.READ)
if file:
	var levels = JSON.parse_string(file.get_as_text())
```

**C#**
```csharp
using var file = FileAccess.Open("streaming://config/levels.json", FileAccess.ModeFlags.Read);
if (file != null)
{
    var levels = Json.ParseString(file.GetAsText());
}
```

**C++ (GDExtension)**
```cpp
Ref<FileAccess> file = FileAccess::open("streaming://config/levels.json", FileAccess::READ);
if (file.is_valid()) {
	Variant levels = JSON::parse_string(file->get_as_text());
}
```

`DirAccess`, `load()` and the runtime loaders for [images](Image-Files), [audio](Audio-Files) and [video](Video-Files) work with `streaming://` too. `StreamingAssetsServer.get_location()` tells where the files are: `LOCATION_SOURCE_FOLDER` in the editor, `LOCATION_EXTERNAL_FOLDER` next to the executable, `LOCATION_BUNDLE` in a macOS or iOS bundle, `LOCATION_PACK` in the second pack, `LOCATION_EMBEDDED` in the main pack, `LOCATION_NONE` when there are none.

### Streaming files are read-only

An exported game never writes to `streaming://`. `FileAccess.open()` in a write mode returns `null` with `ERR_FILE_NO_PERMISSION`, and the static `DirAccess` methods that change files (`make_dir_absolute()`, `make_dir_recursive_absolute()`, `remove_absolute()`, `rename_absolute()`, and `copy_absolute()` to a `streaming://` target) return `ERR_FILE_NO_PERMISSION`. Each refusal prints one error: `Cannot write to 'streaming://...': the prefix 'streaming://' is read-only.` Save files the game creates to `user://`.

**GDScript**
```gdscript
var file := FileAccess.open("streaming://config/levels.json", FileAccess.WRITE)
if file == null:
	print(FileAccess.get_open_error() == ERR_FILE_NO_PERMISSION) # Prints true in an exported game
```

In the editor and in games started from it, `streaming://` is the source folder, so writes work there; tools can update the folder. A listing with `DirAccess` then also returns the `.import` and `.uid` files of the folder, which an export leaves out. Skip them when you list files:

**GDScript**
```gdscript
for name in DirAccess.get_files_at("streaming://config"):
	if name.ends_with(".import") or name.ends_with(".uid"):
		continue
	print(name)
```

**C#**
```csharp
foreach (string name in DirAccess.GetFilesAt("streaming://config"))
{
    if (name.EndsWith(".import") || name.EndsWith(".uid"))
        continue;
    GD.Print(name);
}
```

**C++ (GDExtension)**
```cpp
for (const String &name : DirAccess::get_files_at("streaming://config")) {
	if (name.ends_with(".import") || name.ends_with(".uid")) {
		continue;
	}
	UtilityFunctions::print(name);
}
```

## Give a native library the OS path

A library outside Godot can't read `streaming://`. `get_os_path()` returns the real path where one exists and an empty string when the files are inside a pack (Android, Web, Pack mode).

**GDScript**
```gdscript
var video_path := StreamingAssetsServer.get_os_path("streaming://video/intro.mp4")
if video_path.is_empty():
	play_through_file_access()
else:
	native_player.open(video_path)
```

**C#**
```csharp
string videoPath = StreamingAssetsServer.GetOsPath("streaming://video/intro.mp4");
if (string.IsNullOrEmpty(videoPath))
{
    PlayThroughFileAccess();
}
else
{
    _nativePlayer.Open(videoPath);
}
```

**C++ (GDExtension)**
```cpp
String video_path = StreamingAssetsServer::get_singleton()->get_os_path("streaming://video/intro.mp4");
if (video_path.is_empty()) {
	play_through_file_access();
} else {
	native_player->open(video_path);
}
```

## Ship the folder as a second pack

Set **Mode** to **Pack**. A Windows or Linux export then builds the folder through the export pipeline of the preset into `MyGame.streaming.pck` next to the main pack, with imported files, converted scenes and the preset's encryption. `StreamingAssetsServer` mounts it at startup, before autoloads, so the files load with their normal `res://` and `uid://` paths.

**GDScript**
```gdscript
var sky := load("res://streaming_assets/textures/sky.png") as Texture2D
print(StreamingAssetsServer.get_location() == StreamingAssetsServer.LOCATION_PACK) # true in a Pack-mode export
```

**C#**
```csharp
var sky = GD.Load<Texture2D>("res://streaming_assets/textures/sky.png");
GD.Print(StreamingAssetsServer.GetLocation() == StreamingAssetsServer.Location.Pack);
```

**C++ (GDExtension)**
```cpp
Ref<Texture2D> sky = ResourceLoader::get_singleton()->load("res://streaming_assets/textures/sky.png");
bool from_pack = StreamingAssetsServer::get_singleton()->get_location() == StreamingAssetsServer::LOCATION_PACK;
```

On macOS, iOS, Android, the Web and for `.zip` exports, Pack mode uses the fallback. To see in the editor what goes into the pack, pass `StreamingAssetsPackBuilder.make_description("res://streaming_assets")` to `PCKPackageExporter.plan_description()` (see [PCK Packages](PCK-Packages#build-a-dlc-pack-with-imported-resources)).

## Test the desktop layout without exporting

Start a debug build with `--streaming-assets-path=<folder>`; `streaming://` then points to that folder, as in a desktop export. Only the `=` form works, and release templates ignore it.

```powershell
godot --path . --streaming-assets-path=C:/Games/MyGame/MyGame_Data/StreamingAssets
```

## See what an export will ship

`StreamingAssetsExportPlugin` has static methods for tool scripts and CI. It exists in editor builds only.

**GDScript**
```gdscript
@tool
extends EditorScript

func _run() -> void:
	var files := StreamingAssetsExportPlugin.collect_files("res://streaming_assets")
	var target := StreamingAssetsExportPlugin.expand_template("{exe_name}_Data/StreamingAssets", "MyGame")
	print("%d files go to %s" % [files.size(), target])
```

**C#**
```csharp
#if TOOLS
string[] files = StreamingAssetsExportPlugin.CollectFiles("res://streaming_assets");
string target = StreamingAssetsExportPlugin.ExpandTemplate("{exe_name}_Data/StreamingAssets", "MyGame");
GD.Print($"{files.Length} files go to {target}");
#endif
```

**C++ (GDExtension)**
```cpp
PackedStringArray files = StreamingAssetsExportPlugin::collect_files("res://streaming_assets");
String target = StreamingAssetsExportPlugin::expand_template("{exe_name}_Data/StreamingAssets", "MyGame");
UtilityFunctions::print(files.size(), " files go to ", target);
```

The target folder and the pack name may use `{exe_name}` (`MyGame` for `MyGame.exe`), `{app_name}` and `{version}`.

## Add your own data to a macOS or iOS bundle

`EditorExportPlugin.add_bundle_resource(path, target)` copies a file or folder into the app bundle's resources; the streaming assets use it too. Other platforms ignore it.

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

On macOS the copy goes to `Contents/Resources/GameData/Raw` before the bundle is signed; on iOS and visionOS into the app bundle through the Xcode project. The target must be relative and without `..`.

## Further

### Platforms

| Platform | Raw | Pack |
|---|---|---|
| Windows, Linux | folder next to the executable or `.pck` | second pack |
| macOS, iOS, visionOS | inside the app bundle | fallback |
| Android, Web | fallback | fallback |

With the Embed fallback, the files are part of the main pack; on the Web they are downloaded and held in memory like any pack content.

### Limitations

- Embedding holds the whole folder in memory once during the export; put large folders into Raw or Pack on desktop.
- The UID cache of the export still lists files of the folder; loading such a `uid://` in Raw mode fails like a missing file.
- Signing, notarization and running a macOS or iOS export need a Mac.
- No integrity check of the external folder.
- `streaming://` is read-only in exports; see [Streaming files are read-only](#streaming-files-are-read-only).

### Related

- [Path Prefixes](Path-Prefixes), [PCK Packages](PCK-Packages).
- Test project: [`streaming-assets`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/streaming-assets)

Issues: #88, #89, #90, #91
