# PCKPackageExporter

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#86](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/86)

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Builds a [PCKPackage](Class-PCKPackage) description into a pack through the export pipeline of an export preset.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [What Applies When](#what-applies-when)<br>
4\. [Method Descriptions](#method-descriptions)<br>
&emsp;4.1\. [export_description](#export_description)<br>
&emsp;4.2\. [export_description_with_preset](#export_description_with_preset)<br>
&emsp;4.3\. [export_target_to_res_path](#export_target_to_res_path)<br>
&emsp;4.4\. [find_preset](#find_preset)<br>
&emsp;4.5\. [get_export_target_paths](#get_export_target_paths)<br>
&emsp;4.6\. [get_preset_names](#get_preset_names)<br>
&emsp;4.7\. [is_building](#is_building)<br>
&emsp;4.8\. [is_export_target](#is_export_target)<br>
&emsp;4.9\. [is_exporting](#is_exporting)<br>
&emsp;4.10\. [matches_encryption_filters](#matches_encryption_filters)<br>
&emsp;4.11\. [plan_description](#plan_description)<br>
&emsp;4.12\. [should_encrypt](#should_encrypt)<br>
5\. [Example](#example)<br>
6\. [Guides](#guides)
<!-- /toc -->

## Description

`PCKPackageExporter` builds a [PCKPackage](Class-PCKPackage) description with the export pipeline of an export preset. [`PCKPackageServer.build()`](Class-PCKPackageServer#build) copies the bytes of every source as it is instead.

- **Entries:** [What Applies When](#what-applies-when) says how each kind of entry is packed and encrypted.
- **Result:** the pack is written only if every entry could be built. Errors are printed and returned as an `Error` value.
- **Editor and command line:** both run the same build, see [export_description](#export_description).
- **Export plugin:** the editor also registers an export plugin for packs, see the same table.
- **Note:** This class is only available in editor builds and runs on the main thread. It cannot be instantiated: all methods are static.

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `Error` | [export_description](#export_description)(description: `PCKPackage`, preset_name: `String`, destination_path: `String`, debug: `bool` = `false`, include_dependencies: `bool` = `true`) static |
| 0.1.0 | `Error` | [export_description_with_preset](#export_description_with_preset)(description: `PCKPackage`, preset: `EditorExportPreset`, destination_path: `String`, debug: `bool` = `false`, include_dependencies: `bool` = `true`) static |
| 0.1.0 | `String` | [export_target_to_res_path](#export_target_to_res_path)(export_path: `String`, project_dir: `String`) static |
| 0.1.0 | `EditorExportPreset` | [find_preset](#find_preset)(name: `String`) static |
| 0.1.0 | `PackedStringArray` | [get_export_target_paths](#get_export_target_paths)() static |
| 0.1.0 | `PackedStringArray` | [get_preset_names](#get_preset_names)() static |
| 0.1.0 | `bool` | [is_building](#is_building)() static |
| 0.1.0 | `bool` | [is_export_target](#is_export_target)(path: `String`) static |
| 0.1.0 | `bool` | [is_exporting](#is_exporting)() static |
| 0.1.0 | `bool` | [matches_encryption_filters](#matches_encryption_filters)(path: `String`, include_filters: `PackedStringArray`, exclude_filters: `PackedStringArray`) static |
| 0.1.0 | `PCKBuildPlan` | [plan_description](#plan_description)(description: `PCKPackage`) static |
| 0.1.0 | `bool` | [should_encrypt](#should_encrypt)(preset: `EditorExportPreset`, path: `String`) static |

## What Applies When

| When | What applies or shows |
|---|---|
| A description is built with [`PCKPackageServer.build()`](Class-PCKPackageServer#build) | The bytes of every source are copied as they are. A description that lists `res://art/a.png` then produces a pack with the PNG source, but without the `.import` file and the imported texture, so `load("res://art/a.png")` fails in an exported game. |
| An entry whose source is a `res://` file | It is packed in exported form for the preset's platform: its `.import` file and imported artifacts (for example `.ctex` textures in the formats of the platform), `.remap` files, scenes and resources converted to binary, and tokenized scripts. The preset's export plugins, script export mode, exclude filter and options (such as the shader baker) apply. The target path of such an entry must equal its source path, because the export keeps `res://` paths; a renamed entry is refused. |
| A file these resources depend on | By default it is packed too, like in the "Export selected resources" mode. |
| A file that belongs to the main pack | It is never written: `project.binary`, the UID and global class caches, the GDExtension list, autoloads, icons, and the files that export plugins add for the whole project. |
| An entry with data in memory, with a source outside `res://` (`user://` or an absolute path), or read from [`PCKPackage.base_pack`](Class-PCKPackage#base_pack) | It is copied as it is. It wins over an exported file with the same path. |
| A removal entry | It is written as a removal. |
| A `.import`, `.remap` or `.uid` entry with a `res://` source | It is not needed: the export writes it for its source file. Listed without its source, it is refused. |
| A file the preset encrypts (see `should_encrypt()`), or an entry with its own `encrypt` flag | It is encrypted with the preset's encryption settings and key. Without a key in the preset, the key compiled into the engine is used. |
| The preset or [`PCKPackage.encrypted_directory`](Class-PCKPackage#encrypted_directory) asks for it | The directory is encrypted. |
| A file is the export target of a preset (for example `res://build/game.pck`, and the `.pck` next to an executable target) | The export plugin for packs, which the editor registers, keeps it out of new exports. |
| A preset encrypts a `.pck` file inside the main pack | The export plugin for packs warns: such a pack is decrypted whole every time one of its files is opened. |
| A description is listed in the export preset option `pck_packages/excluded_descriptions` | Its `res://` sources are left out of the preset's normal exports, so content shipped as a separate pack is not in the main pack too. |

## Method Descriptions

### export_description
`Error` **export_description**(description: `PCKPackage`, preset_name: `String`, destination_path: `String`, debug: `bool` = `false`, include_dependencies: `bool` = `true`) static

Builds `description` into a pack at `destination_path`, with the export pipeline of the export preset named `preset_name` (see `get_preset_names()`). `debug` exports like a debug export. If `include_dependencies` is `false`, only the listed `res://` files (with their own `.import`, `.remap` and imported files) are packed, not the files they depend on; use it when the main game already ships them.

Returns `ERR_DOES_NOT_EXIST` if there is no such preset. See `export_description_with_preset()` for the other errors.

The same build is available in the editor under **Project > Tools > Build Pack from Description...** and on the command line:

```text
godot --headless --path <project> --export-pack-description "Windows Desktop" res://packs/dlc.tres builds/dlc.pck
```

The command waits for the first scan and import of the project, builds the pack in release mode and quits with exit code `0`, or `1` if the build failed. A relative pack path is relative to the project folder.

### export_description_with_preset
`Error` **export_description_with_preset**(description: `PCKPackage`, preset: `EditorExportPreset`, destination_path: `String`, debug: `bool` = `false`, include_dependencies: `bool` = `true`) static

Like `export_description()`, with an [EditorExportPreset](https://docs.godotengine.org/en/stable/classes/class_editorexportpreset.html), for example the one an [EditorExportPlugin](https://docs.godotengine.org/en/stable/classes/class_editorexportplugin.html) gets from `EditorExportPlugin.get_export_preset()`. The preset is never changed: the export uses a temporary copy that is not added to the project's presets.

This method may be called during another export, for example from an export plugin. The export plugins' `EditorExportPlugin._export_begin()` and `EditorExportPlugin._export_end()` are then not called a second time, so they keep the state of the running export. Outside an export, they are called for the build like for "Export PCK/ZIP".

Returns `ERR_INVALID_PARAMETER` for a null description or preset, an empty destination path or a description that can't be built (see `plan_description()`), `ERR_FILE_NOT_FOUND` if a source file is missing, `ERR_BUSY` while another description is built, the project is scanned or `destination_path` is mounted, `ERR_FILE_MISSING_DEPENDENCIES` if the export wrote nothing for a listed file (it is excluded by the preset's exclude filter or skipped by an export plugin), and `ERR_UNCONFIGURED` outside the editor or without a matching export platform.

### export_target_to_res_path
`String` **export_target_to_res_path**(export_path: `String`, project_dir: `String`) static

Returns the `res://` path of the export target `export_path`, or an empty string if the target is outside the project folder `project_dir`. Export paths may be relative to the project folder, `res://` paths or absolute paths; backslashes are accepted. The comparison with `project_dir` ignores case.

**GDScript**
```gdscript
PCKPackageExporter.export_target_to_res_path("build/game.pck", "C:/Projects/Game") # "res://build/game.pck"
PCKPackageExporter.export_target_to_res_path("../builds/game.pck", "C:/Projects/Game") # ""
```

### find_preset
`EditorExportPreset` **find_preset**(name: `String`) static

Returns the export preset of the project named `name`, or `null` if there is none.

### get_export_target_paths
`PackedStringArray` **get_export_target_paths**() static

Returns the `res://` paths of the export targets of all presets that lie inside the project folder. For a target that is not a `.pck` or `.zip` file (an executable), the `.pck` next to it is listed too. These files are never exported.

### get_preset_names
`PackedStringArray` **get_preset_names**() static

Returns the names of the project's export presets, in the order of the Export dialog.

### is_building
`bool` **is_building**() static

Returns `true` while a description is built. Export plugins can use it to tell a pack build from a normal export.

### is_export_target
`bool` **is_export_target**(path: `String`) static

Returns `true` if `path` (a `res://` path or a path relative to `res://`) is listed by `get_export_target_paths()`.

### is_exporting
`bool` **is_exporting**() static

Returns `true` while an export runs, from the export plugins' `EditorExportPlugin._export_begin()` to their `EditorExportPlugin._export_end()`.

### matches_encryption_filters
`bool` **matches_encryption_filters**(path: `String`, include_filters: `PackedStringArray`, exclude_filters: `PackedStringArray`) static

Returns `true` if `path` matches one of `include_filters` and none of `exclude_filters`, with the rules of the export's encryption filters: `*` and `?` wildcards, case-insensitive, matched against the path with and without `res://`.

**GDScript**
```gdscript
PCKPackageExporter.matches_encryption_filters("res://dlc/a.pck", ["*"], ["*.pck"]) # false
```

### plan_description
`PCKBuildPlan` **plan_description**(description: `PCKPackage`) static

Returns how the entries of `description` would be built, without building anything: the `res://` sources that go through the export pipeline, the files copied as they are, the removals, the skipped `.import`, `.remap` and `.uid` entries, and one error message per entry that can't be built. Nothing is built while [`PCKBuildPlan.valid`](Class-PCKBuildPlan#valid) is `false`. A null `description` gives a plan with one error.

### should_encrypt
`bool` **should_encrypt**(preset: `EditorExportPreset`, path: `String`) static

Returns `true` if `preset` encrypts the file at `path` in its packs: the preset's "Encrypt Exported PCK" option is on and `matches_encryption_filters()` matches its include and exclude filters. Returns `false` for a null preset.

## Example

**GDScript**
```gdscript
@tool
extends EditorScript

func _run():
	var description := PCKPackage.new()
	description.add_file("scenes/level_2.tscn", "res://scenes/level_2.tscn")
	description.add_file("readme.txt", "user://dlc_readme.txt")
	var plan := PCKPackageExporter.plan_description(description)
	print(plan.export_sources, plan.raw_files, plan.errors)
	var err := PCKPackageExporter.export_description(description, "Windows Desktop", "user://dlc.pck")
	if err != OK:
		push_error("Build failed: %s" % error_string(err))
```

**C#**
```csharp
using Godot;

[Tool]
public partial class BuildDlc : EditorScript
{
	public override void _Run()
	{
		var description = new PckPackage();
		description.AddFile("scenes/level_2.tscn", "res://scenes/level_2.tscn");
		description.AddFile("readme.txt", "user://dlc_readme.txt");
		var plan = PckPackageExporter.PlanDescription(description);
		GD.Print(plan.ExportSources, plan.RawFiles, plan.Errors);
		Error err = PckPackageExporter.ExportDescription(description, "Windows Desktop", "user://dlc.pck");
		if (err != Error.Ok)
		{
			GD.PushError($"Build failed: {err}");
		}
	}
}
```

**C++ (GDExtension)**
```cpp
Ref<PCKPackage> description;
description.instantiate();
description->add_file("scenes/level_2.tscn", "res://scenes/level_2.tscn");
description->add_file("readme.txt", "user://dlc_readme.txt");
Ref<PCKBuildPlan> plan = PCKPackageExporter::plan_description(description);
UtilityFunctions::print(plan->get_export_sources(), plan->get_raw_files(), plan->get_errors());
Error err = PCKPackageExporter::export_description(description, "Windows Desktop", "user://dlc.pck");
if (err != OK) {
	UtilityFunctions::push_error("Build failed: ", UtilityFunctions::error_string(err));
}
```

## Guides

- [Guide: PCK Packages, Build a pack with the export pipeline](PCK-Packages#build-a-dlc-pack-with-imported-resources)
