# StreamingAssetsExportPlugin

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#89](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/89)

**Inherits:** [EditorExportPlugin](https://docs.godotengine.org/en/stable/classes/class_editorexportplugin.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Built-in export plugin that ships the streaming assets folder with an export.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Enumerations](#enumerations)<br>
&emsp;3.1\. [enum Mode](#enum-mode)<br>
&emsp;3.2\. [enum Fallback](#enum-fallback)<br>
&emsp;3.3\. [enum Placement](#enum-placement)<br>
4\. [What Applies When](#what-applies-when)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [collect_files](#collect_files)<br>
&emsp;5.2\. [expand_template](#expand_template)<br>
&emsp;5.3\. [is_file_excluded](#is_file_excluded)<br>
&emsp;5.4\. [is_path_in_folder](#is_path_in_folder)<br>
&emsp;5.5\. [is_valid_target_folder](#is_valid_target_folder)<br>
&emsp;5.6\. [resolve_placement](#resolve_placement)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Description

The editor registers one instance of this export plugin. It is active when the project setting `filesystem/streaming_assets/enabled` is `true`, and handles the folder set in `filesystem/streaming_assets/source_folder` (default `"res://streaming_assets"`).

- The regular export skips every file below the folder, together with its `.import` remap and its imported artifacts.
- Where the files go depends on the platform, the mode and the fallback: [What Applies When](#what-applies-when).
- The static methods expose the rules the plugin uses, for example to check a project before exporting it.
- **Note:** This class is only available in editor builds. It cannot be instantiated from scripts.

## Methods


| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `PackedStringArray` | [collect_files](#collect_files)(folder: `String`) static |
| 0.1.0 | `String` | [expand_template](#expand_template)(template: `String`, exe_name: `String`) static |
| 0.1.0 | `bool` | [is_file_excluded](#is_file_excluded)(name: `String`) static |
| 0.1.0 | `bool` | [is_path_in_folder](#is_path_in_folder)(path: `String`, folder: `String`) static |
| 0.1.0 | `bool` | [is_valid_target_folder](#is_valid_target_folder)(folder: `String`) static |
| 0.1.0 | `Placement` | [resolve_placement](#resolve_placement)(features: `PackedStringArray`, export_path: `String`, fallback: `Fallback`, mode: `Mode` = `0`) static |

## Enumerations


### enum Mode

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.1.0 | `MODE_RAW` | 0 | The files are copied unchanged and read at runtime through `streaming://`. Value `raw` of `filesystem/streaming_assets/mode`. |
| 0.1.0 | `MODE_PACK` | 1 | The folder is built through the export pipeline into a second pack next to the main pack (see `PLACEMENT_PACK`). Value `pack` of `filesystem/streaming_assets/mode`. |

### enum Fallback

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.1.0 | `FALLBACK_EMBED` | 0 | On platforms without an external folder, the files are embedded unchanged into the main pack. Value `embed` of `filesystem/streaming_assets/fallback`. |
| 0.1.0 | `FALLBACK_NONE` | 1 | On platforms without an external folder, the files are not shipped. Value `none` of `filesystem/streaming_assets/fallback`. |

### enum Placement

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.1.0 | `PLACEMENT_EXTERNAL` | 0 | The folder is copied next to the export after it was written. |
| 0.1.0 | `PLACEMENT_EMBED` | 1 | The files are embedded unchanged into the main pack at their `res://` paths. |
| 0.1.0 | `PLACEMENT_NONE` | 2 | The files are left out of the export. |
| 0.1.0 | `PLACEMENT_BUNDLE` | 3 | The files are copied into the resources of the app bundle (macOS, iOS, visionOS) before it is signed. |
| 0.1.0 | `PLACEMENT_PACK` | 4 | The folder is built into the streaming pack next to the main pack after the export was written (see [StreamingAssetsPackBuilder](Class-StreamingAssetsPackBuilder)). |

## What Applies When


| When | What applies or shows |
|---|---|
| **External:** Windows and Linux/BSD, mode `raw` | After the export, the folder is copied unchanged to `filesystem/streaming_assets/target_folder` (default `"{exe_name}_Data/StreamingAssets"`), relative to the folder of the exported executable or, for "Export PCK/ZIP only", of the `.pck`. A previous copy is removed first. `{exe_name}` is replaced by the base name of the export file. |
| **Pack:** Windows and Linux/BSD, mode `pack` | After the export, the folder is built through the export pipeline of the preset into a second pack, `filesystem/streaming_assets/pack_file` (default `"{exe_name}.streaming.pck"`), next to the main pack or the executable, with [StreamingAssetsPackBuilder](Class-StreamingAssetsPackBuilder). Imported resources, `.remap` files and converted scenes are packed like in the main pack, and the preset's encryption settings apply. [StreamingAssetsServer](Class-StreamingAssetsServer) mounts the pack at startup, so the files load with their `res://` and `uid://` paths. A previous pack is removed first. The export log lists the size of the pack. |
| **Bundle:** macOS, iOS and visionOS, mode `raw`, also for `.zip`, `.dmg` and `.pkg` exports | Every file is registered with `EditorExportPlugin.add_bundle_resource()`, so the exporter copies the folder to `filesystem/streaming_assets/target_folder` inside the bundle resources (`Contents/Resources` on macOS, the bundle root on iOS and visionOS) before the app is signed. `{exe_name}` is the name of the app bundle: the base name of the export file for `.app` exports and on iOS and visionOS, and the application name (`ProjectSettings.application/config/name`) for the other macOS formats. |
| **Embed:** Android, Web, Windows and Linux/BSD `.zip` exports, and any other platform, with `filesystem/streaming_assets/fallback` set to `embed` | The files are added unchanged to the main pack at their `res://` paths. |
| **None:** the same platforms, with the fallback set to `none` | The files are not shipped. |
| Mode `pack` on macOS, iOS and visionOS, in `.zip` exports, on Android and Web | The fallback is used, because the streaming pack is built after the export and can't be added to an app bundle or archive any more. |
| Mode `raw` | The files are never converted. |
| A setting has a feature tag override, such as `filesystem/streaming_assets/fallback.web` | It applies: the settings are read per export preset. |
| A setting does not exist | Its default is used. |
| A pack is built from a [PCKPackage](Class-PCKPackage) description with [PCKPackageExporter](Class-PCKPackageExporter) (see [`PCKPackageExporter.is_building()`](Class-PCKPackageExporter#is_building)) | The pack holds the files of the description only: the folder is neither embedded into it nor copied next to it, and the state of a running export is kept. |
| Every export with the plugin active | The export log lists the number of files and their total size, and the chosen placement. |

## Method Descriptions


### collect_files
`PackedStringArray` **collect_files**(folder: `String`) static

Returns the paths of all files below `folder` that the plugin ships, relative to `folder` and sorted. Subfolders are walked recursively. Entries for which `is_file_excluded()` returns `true`, hidden entries and symbolic links to folders are left out. `folder` can be a `res://` path or an absolute path. Returns an empty array if the folder does not exist.

### expand_template
`String` **expand_template**(template: `String`, exe_name: `String`) static

Expands the placeholders in `template` with [`StreamingAssetsServer.expand_template()`](Class-StreamingAssetsServer#expand_template), the same helper the runtime uses to find the folder: `{exe_name}`, `{app_name}` and `{version}`. Other placeholders are left unchanged. The plugin passes the base name of the export file without its extension, for example `"MyGame"` for `MyGame.exe`.

### is_file_excluded
`bool` **is_file_excluded**(name: `String`) static

Returns `true` if a file or folder with the name `name` is never shipped: empty names, names that start with `.` (such as `.gdignore`), and names that end with `.import` or `.uid`.

### is_path_in_folder
`bool` **is_path_in_folder**(path: `String`, folder: `String`) static

Returns `true` if `path` is `folder` itself or lies below it. Both paths are simplified first, and a trailing slash of `folder` is ignored. A bare prefix such as `"res://"` or an empty `folder` never matches. The plugin uses this to skip the files of the source folder.

### is_valid_target_folder
`bool` **is_valid_target_folder**(folder: `String`) static

Returns `true` if `folder` can be used as the expanded target folder: it must be relative and not empty, and none of its components may be empty, `.`, `..` or contain a placeholder brace or a `:`. Backslashes count as slashes, and a trailing slash is allowed. The plugin refuses an invalid target, because it removes the old content of the target before copying.

### resolve_placement
`Placement` **resolve_placement**(features: `PackedStringArray`, export_path: `String`, fallback: `Fallback`, mode: `Mode` = `0`) static

Returns where the plugin puts the streaming assets for an export with the given `features` (the export features of the preset) to `export_path` in `mode`. In `MODE_RAW`, returns `PLACEMENT_BUNDLE` if `features` contains `"macos"`, `"ios"` or `"visionos"`, and `PLACEMENT_EXTERNAL` if `features` contains `"pc"` and `export_path` does not end with `.zip`. In `MODE_PACK`, returns `PLACEMENT_PACK` if `features` contains `"pc"` but none of `"macos"`, `"ios"` and `"visionos"`, and `export_path` does not end with `.zip`. Otherwise returns `PLACEMENT_NONE` if `fallback` is `FALLBACK_NONE`, and `PLACEMENT_EMBED` if not.

## Example

**GDScript**

```gdscript
var files = StreamingAssetsExportPlugin.collect_files("res://streaming_assets")
var target = StreamingAssetsExportPlugin.expand_template("{exe_name}_Data/StreamingAssets", "MyGame")
print(files.size(), " files go to ", target) # MyGame_Data/StreamingAssets
```

**C#**

```csharp
string[] files = StreamingAssetsExportPlugin.CollectFiles("res://streaming_assets");
string target = StreamingAssetsExportPlugin.ExpandTemplate("{exe_name}_Data/StreamingAssets", "MyGame");
GD.Print(files.Length, " files go to ", target); // MyGame_Data/StreamingAssets
```

**C++**

```cpp
PackedStringArray files = StreamingAssetsExportPlugin::collect_files("res://streaming_assets");
String target = StreamingAssetsExportPlugin::expand_template("{exe_name}_Data/StreamingAssets", "MyGame");
```

## Guides


- [Guide: Streaming-Assets](Streaming-Assets)
