# StreamingAssetsExportPlugin

**Inherits:** [EditorExportPlugin](https://docs.godotengine.org/en/stable/classes/class_editorexportplugin.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Built-in export plugin that ships the streaming assets folder unchanged with an export.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Methods](#methods)<br>
4\. [Enumerations](#enumerations)<br>
&emsp;4.1\. [enum Mode](#enum-mode)<br>
&emsp;4.2\. [enum Fallback](#enum-fallback)<br>
&emsp;4.3\. [enum Placement](#enum-placement)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [collect_files](#collect_files)<br>
&emsp;5.2\. [expand_template](#expand_template)<br>
&emsp;5.3\. [is_file_excluded](#is_file_excluded)<br>
&emsp;5.4\. [is_path_in_folder](#is_path_in_folder)<br>
&emsp;5.5\. [is_valid_target_folder](#is_valid_target_folder)<br>
&emsp;5.6\. [resolve_placement](#resolve_placement)
<!-- /toc -->

## Description

The editor registers one instance of this export plugin. It is active when the project setting `filesystem/streaming_assets/enabled` is `true`, and handles the folder set in `filesystem/streaming_assets/source_folder` (default `"res://streaming_assets"`):

- Every file below the folder is skipped by the regular export, together with its `.import` remap and its imported artifacts. The files are never converted.
- **External** (Windows and Linux/BSD, mode `raw`): after the export, the folder is copied unchanged to `filesystem/streaming_assets/target_folder` (default `"{exe_name}_Data/StreamingAssets"`), relative to the folder of the exported executable or, for "Export PCK/ZIP only", of the `.pck`. A previous copy is removed first. `{exe_name}` is replaced by the base name of the export file.
- **Bundle** (macOS, iOS and visionOS, mode `raw`, also for `.zip`, `.dmg` and `.pkg` exports): every file is registered with `EditorExportPlugin.add_bundle_resource()`, so the exporter copies the folder to `filesystem/streaming_assets/target_folder` inside the bundle resources (`Contents/Resources` on macOS, the bundle root on iOS and visionOS) before the app is signed. `{exe_name}` is the name of the app bundle: the base name of the export file for `.app` exports and on iOS and visionOS, and the application name (`application/config/name`) for the other macOS formats.
- **Embed** (Android, Web, Windows and Linux/BSD `.zip` exports, and any other platform, with `filesystem/streaming_assets/fallback` set to `embed`): the files are added unchanged to the main pack at their `res://` paths.
- **None** (the same platforms, with the fallback set to `none`): the files are not shipped.

Files and folders whose name starts with `.` (such as `.gdignore`), `*.import` and `*.uid` files, and symbolic links to folders are never shipped.

The settings are read per export preset, so feature tag overrides such as `filesystem/streaming_assets/fallback.web` apply. When a setting does not exist, its default is used. The `pack` mode is not available yet: the folder is then exported in `raw` mode and a warning is shown.

The class exists in editor builds only and can't be instantiated from scripts. Its static helpers expose the rules the plugin uses.

**GDScript**
```gdscript
var files = StreamingAssetsExportPlugin.collect_files("res://streaming_assets")
var target = StreamingAssetsExportPlugin.expand_template("{exe_name}_Data/StreamingAssets", "MyGame")
print(files.size(), " files go to ", target) # MyGame_Data/StreamingAssets
```

**C#**
```csharp
#if TOOLS
string[] files = StreamingAssetsExportPlugin.CollectFiles("res://streaming_assets");
string target = StreamingAssetsExportPlugin.ExpandTemplate("{exe_name}_Data/StreamingAssets", "MyGame");
GD.Print(files.Length, " files go to ", target); // MyGame_Data/StreamingAssets
#endif
```

**C++ (GDExtension)**
```cpp
PackedStringArray files = StreamingAssetsExportPlugin::collect_files("res://streaming_assets");
String target = StreamingAssetsExportPlugin::expand_template("{exe_name}_Data/StreamingAssets", "MyGame");
```

## Tutorials

- [Guide: Streaming-Assets](Streaming-Assets)

## Methods

| Return | Signature |
|---|---|
| `PackedStringArray` | [collect_files](#collect_files)(folder: `String`) static |
| `String` | [expand_template](#expand_template)(template: `String`, exe_name: `String`) static |
| `bool` | [is_file_excluded](#is_file_excluded)(name: `String`) static |
| `bool` | [is_path_in_folder](#is_path_in_folder)(path: `String`, folder: `String`) static |
| `bool` | [is_valid_target_folder](#is_valid_target_folder)(folder: `String`) static |
| `Placement` | [resolve_placement](#resolve_placement)(features: `PackedStringArray`, export_path: `String`, fallback: `Fallback`) static |

## Enumerations

### enum Mode

| Constant | Value | Description |
|---|---|---|
| `MODE_RAW` | `0` | The files are copied unchanged and read at runtime through `streaming://`. Value `raw` of `filesystem/streaming_assets/mode`. |
| `MODE_PACK` | `1` | The folder is exported as a second pack. Value `pack`. Not available yet: the plugin exports in `MODE_RAW` instead. |

### enum Fallback

| Constant | Value | Description |
|---|---|---|
| `FALLBACK_EMBED` | `0` | On platforms without an external folder, the files are embedded unchanged into the main pack. Value `embed` of `filesystem/streaming_assets/fallback`. |
| `FALLBACK_NONE` | `1` | On platforms without an external folder, the files are not shipped. Value `none`. |

### enum Placement

| Constant | Value | Description |
|---|---|---|
| `PLACEMENT_EXTERNAL` | `0` | The folder is copied next to the export after it was written. |
| `PLACEMENT_EMBED` | `1` | The files are embedded unchanged into the main pack at their `res://` paths. |
| `PLACEMENT_NONE` | `2` | The files are left out of the export. |
| `PLACEMENT_BUNDLE` | `3` | The files are copied into the resources of the app bundle (macOS, iOS, visionOS) before it is signed. |

## Method Descriptions

### collect_files

`PackedStringArray` **collect_files**(folder: `String`) static

Returns the paths of all files below `folder` that the plugin ships, relative to `folder` and sorted. Subfolders are walked recursively. Entries for which [is_file_excluded](#is_file_excluded) returns `true`, hidden entries and symbolic links to folders are left out. `folder` can be a `res://` path or an absolute path. Returns an empty array if the folder does not exist.

### expand_template

`String` **expand_template**(template: `String`, exe_name: `String`) static

Replaces every `{exe_name}` in `template` with `exe_name` and returns the result. Other placeholders are left unchanged. The plugin passes the base name of the export file without its extension, for example `"MyGame"` for `MyGame.exe`.

### is_file_excluded

`bool` **is_file_excluded**(name: `String`) static

Returns `true` if a file or folder with the name `name` is never shipped: empty names, names that start with `.`, and names that end with `.import` or `.uid`.

### is_path_in_folder

`bool` **is_path_in_folder**(path: `String`, folder: `String`) static

Returns `true` if `path` is `folder` itself or lies below it. Both paths are simplified first, and a trailing slash of `folder` is ignored. A bare prefix such as `"res://"` or an empty `folder` never matches. The plugin uses this to skip the files of the source folder.

### is_valid_target_folder

`bool` **is_valid_target_folder**(folder: `String`) static

Returns `true` if `folder` can be used as the expanded target folder: it must be relative and not empty, and none of its components may be empty, `.`, `..` or contain a placeholder brace or a `:`. Backslashes count as slashes, and a trailing slash is allowed. The plugin refuses an invalid target, because it removes the old content of the target before copying.

### resolve_placement

`Placement` **resolve_placement**(features: `PackedStringArray`, export_path: `String`, fallback: `Fallback`) static

Returns where the plugin puts the streaming assets for an export with the given `features` (the export features of the preset) to `export_path`. Returns `PLACEMENT_BUNDLE` if `features` contains `"macos"`, `"ios"` or `"visionos"`. Returns `PLACEMENT_EXTERNAL` if `features` contains `"pc"` and `export_path` does not end with `.zip`. Otherwise returns `PLACEMENT_NONE` if `fallback` is `FALLBACK_NONE`, and `PLACEMENT_EMBED` if not.
