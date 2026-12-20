# StreamingAssetsPackBuilder

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#91](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/91)

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Builds the streaming assets folder into the streaming pack.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Method Descriptions](#method-descriptions)<br>
&emsp;3.1\. [build](#build)<br>
&emsp;3.2\. [get_pack_path](#get_pack_path)<br>
&emsp;3.3\. [make_description](#make_description)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description


In the streaming assets mode `pack` (`filesystem/streaming_assets/mode`), [StreamingAssetsExportPlugin](Class-StreamingAssetsExportPlugin) uses this class at the end of a Windows or Linux/BSD export: it builds the folder `filesystem/streaming_assets/source_folder` into a second pack, `filesystem/streaming_assets/pack_file` (default `"{exe_name}.streaming.pck"`), next to the main pack or the executable. At startup, [StreamingAssetsServer](Class-StreamingAssetsServer) mounts that pack, so the files load with their `res://` and `uid://` paths, and `streaming://` points to the folder.

The folder goes through the export pipeline of the preset with [`PCKPackageExporter.export_description_with_preset()`](Class-PCKPackageExporter#export_description_with_preset): imported resources (their `.import` files and imported artifacts for the platform), `.remap` files, converted scenes and resources, and tokenized scripts are packed like in the main pack, and the preset's encryption settings and key apply. Files outside the folder that the streaming files depend on are not packed: the main pack ships them. The UIDs of the streaming files stay in the main pack's UID cache, because the main export only skips the files.



**Note:** This class is only available in editor builds and runs on the main thread. It cannot be instantiated: all methods are static.

## Methods


| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `Error` | [build](#build)(preset: `EditorExportPreset`, source_folder: `String`, target_path: `String`, debug: `bool` = `false`) static |
| 0.1.0 | `String` | [get_pack_path](#get_pack_path)(export_path: `String`, pack_file: `String`) static |
| 0.1.0 | `PCKPackage` | [make_description](#make_description)(source_folder: `String`) static |

## Method Descriptions


### build
`Error` **build**(preset: `EditorExportPreset`, source_folder: `String`, target_path: `String`, debug: `bool` = `false`) static

Builds the files of `source_folder` (see `make_description()`) into a pack at `target_path`, with the export pipeline of `preset` and without the dependencies outside the folder. `debug` exports like a debug export. Returns `ERR_INVALID_PARAMETER` for a null preset, an empty target path or a `source_folder` that is not a folder below `res://`. See [`PCKPackageExporter.export_description_with_preset()`](Class-PCKPackageExporter#export_description_with_preset) for the other errors.

### get_pack_path
`String` **get_pack_path**(export_path: `String`, pack_file: `String`) static

Returns the path of the streaming pack for an export to `export_path`: `pack_file` in the folder of `export_path`. This is the folder of the main pack, also for an executable with an embedded pack. Returns an empty string if `export_path` is empty or `pack_file` is not a plain file name (it contains a folder, for example).

**GDScript**
```gdscript
StreamingAssetsPackBuilder.get_pack_path("C:/Builds/Game.exe", "Game.streaming.pck") # "C:/Builds/Game.streaming.pck"
```

### make_description
`PCKPackage` **make_description**(source_folder: `String`) static

Returns a [PCKPackage](Class-PCKPackage) description with one entry per file below `source_folder`, whose target is the `res://` path of the file without `res://`. The files are those of [`StreamingAssetsExportPlugin.collect_files()`](Class-StreamingAssetsExportPlugin#collect_files), without files imported as "Skip File" (`importer="skip"` in their `.import` file), which the export never writes. Returns `null` if `source_folder` is not a folder below `res://`.

## Example

**GDScript**

```gdscript
@tool
extends EditorScript

func _run():
	var description := StreamingAssetsPackBuilder.make_description("res://streaming_assets")
	print(description.get_file_paths())
	var preset := PCKPackageExporter.find_preset("Windows Desktop")
	var err := StreamingAssetsPackBuilder.build(preset, "res://streaming_assets", "C:/Builds/Game.streaming.pck")
	print(error_string(err))
```

**C#**

```csharp
using Godot;

[Tool]
public partial class BuildStreamingPack : EditorScript
{
	public override void _Run()
	{
		PckPackage description = StreamingAssetsPackBuilder.MakeDescription("res://streaming_assets");
		GD.Print(description.GetFilePaths());
		EditorExportPreset preset = PckPackageExporter.FindPreset("Windows Desktop");
		Error err = StreamingAssetsPackBuilder.Build(preset, "res://streaming_assets", "C:/Builds/Game.streaming.pck");
		GD.Print(err);
	}
}
```

## Guides


- [Guide: Streaming Assets, Pack mode](Streaming-Assets#ship-the-folder-as-a-second-pack)
- [Streaming assets](Streaming-Assets)
