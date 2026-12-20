# PCK packages

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#10](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/10) [#83](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/83) [#84](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/84) and 2 more [!63](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/63) [!109](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/109) [!126](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/126) and 4 more

Mods, DLC, patches and level editors all work with `.pck` files. `PCKPackageServer` opens a pack and lists its files without mounting it, reads and verifies single files, builds and extracts packs, and mounts and unmounts them while the game runs. A `PCKPackage` is a resource, so a pack can also be described as a `.tres`, edited in the PCK Package dock and built later.

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Edit a pack description in the PCK Package dock](#edit-a-pack-description-in-the-pck-package-dock)<br>
3\. [Edit the file list as a table](#edit-the-file-list-as-a-table)<br>
4\. [Extract a pack in the editor](#extract-a-pack-in-the-editor)<br>
5\. [Describe a pack as a .tres file](#describe-a-pack-as-a-tres-file)<br>
6\. [List the files of a mod pack](#list-the-files-of-a-mod-pack)<br>
7\. [Mount a DLC and unmount it again](#mount-a-dlc-and-unmount-it-again)<br>
&emsp;7.1\. [See what a pack brought](#see-what-a-pack-brought)<br>
&emsp;7.2\. [Cached resources of replaced files](#cached-resources-of-replaced-files)<br>
8\. [Add a file to a pack](#add-a-file-to-a-pack)<br>
9\. [Build a DLC pack with imported resources](#build-a-dlc-pack-with-imported-resources)<br>
10\. [Keep DLC content out of the main export](#keep-dlc-content-out-of-the-main-export)<br>
11\. [Unpack a mod into user://](#unpack-a-mod-into-user)<br>
12\. [Open an encrypted pack](#open-an-encrypted-pack)<br>
13\. [Further](#further)<br>
&emsp;13.1\. [Platforms](#platforms)<br>
&emsp;13.2\. [Limitations](#limitations)<br>
&emsp;13.3\. [Related](#related)<br>
14\. [Measurements](#measurements)
<!-- /toc -->

## How it works

`PCKPackageServer.open()` reads only the header and the file list of a pack and returns a `PCKPackage`; nothing is mounted. Edits to a `PCKPackage` stay in memory until `build()` writes a new pack. `mount()` adds a pack's files to `res://`, and `unmount()` removes them again, so files that a pack replaced come back. `load("res://dlc.pck")` and `ResourceSaver.save(package, "user://dlc.pck")` work too. A `PCKPackage` that was not read from a file is a **description**: it records where each file comes from (a file on disk, data, or a file of a `base_pack`) and is saved as text. `ProjectSettings.load_resource_pack()` still works and calls `mount()`.

Full API: [PCKPackageServer](Class-PCKPackageServer), [PCKPackage](Class-PCKPackage), [PCKPackageEntry](Class-PCKPackageEntry), [PCKExtractResult](Class-PCKExtractResult), [PCKPackageExporter](Class-PCKPackageExporter), [PCKBuildPlan](Class-PCKBuildPlan).

## Edit a pack description in the PCK Package dock

Create a description with **New Resource... > PCKPackage**, or select a `.tres` or `.pck` in the FileSystem dock. The **PCK Package** dock opens at the bottom of the editor by itself; the Inspector shows a read-only summary.

![PCK Package dock: the folders of a description on the left, its files on the right with the columns Order, Source Path, Size, Destination Path and Encrypted](images/PCK-Packages/pck-package-dock.png)

- **Left:** the folders of the pack (`res://` layout) with the number of files, and **Removals** with the paths the pack hides from earlier packs.
- **Right:** the files of the selected folder, or of all folders below it with **Subfolders**. The columns are `source_path`, `size`, `destination_path` and `encrypted`; the number on the left is the order in the pack. Sorting, search, multi-selection and the status bar come from the data table grid.

1. Drag files and folders from the FileSystem dock onto the table to add them with their path (`res://art/a.png` becomes `art/a.png`), or onto a folder of the tree to add them below it. Hold Ctrl while dropping to type the destination folder. `.import` and `.uid` files are skipped. **Add** and **Add Folder...** open a file dialog instead.
2. Double-click a `destination_path` or `source_path` to change it, or tick **encrypted**. Drag a folder of the tree onto another folder to move all its files.
3. Select rows and press the trash button to remove them. Drop files onto **Removals** to hide them from earlier packs.
4. Undo with Ctrl+Z; save the description with Ctrl+S. Moving a source file in the FileSystem dock updates the `source_path` of the file in one undo step.

In the dock toolbar, **Build Pack...** asks for the `.pck` path and a key and builds the pack. **Use Key from Export Preset** takes the preset's key; the key is not stored. An opened `.pck` is read-only: its dock toolbar has **Extract Pack...** to unpack it and **Create Description...** to turn it into an editable description. The Inspector only summarizes the pack. A source file that no longer exists is marked in the `source_path` cell.

![An opened .pck: the Inspector shows a summary line (format, engine version, 3 files, 1.02 KiB, read-only), the PCK Package dock lists the files with Create Description... and Extract Pack...](images/PCK-Packages/insp-pck-package.png)

## Edit the file list as a table

`PCKPackage.to_data_table()` returns the files as a `DataTable` (columns `source_path`, `size`, `destination_path`, `encrypted`) and `set_from_data_table()` replaces the files with its rows, so a pack can be exported to CSV or JSON, edited in a spreadsheet and imported again.

**GDScript**
```gdscript
var table := package.to_data_table()
var destination := table.find_column("destination_path")
for row in table.get_row_count():
	table.set_cell(row, destination, "res://dlc/" + str(table.get_cell(row, destination)).trim_prefix("res://"))
package.set_from_data_table(table)
```

**C#**
```csharp
DataTable table = package.ToDataTable();
int destination = table.FindColumn("destination_path");
for (int row = 0; row < table.GetRowCount(); row++)
{
    table.SetCell(row, destination, "res://dlc/" + table.GetCell(row, destination).AsString().TrimPrefix("res://"));
}
package.SetFromDataTable(table);
```

**C++ (GDExtension)**
```cpp
Ref<DataTable> table = package->to_data_table();
int destination = table->find_column("destination_path");
for (int row = 0; row < table->get_row_count(); row++) {
	table->set_cell(row, destination, "res://dlc/" + String(table->get_cell(row, destination)).trim_prefix("res://"));
}
package->set_from_data_table(table);
```

A row with the same `destination_path` and `source_path` as before keeps its file, also data in memory and files of the pack. Removal entries are not rows and stay.

## Extract a pack in the editor

Right-click a `.pck` in the FileSystem dock and choose **Extract Pack...**, or press **Extract Pack...** in the PCK Package dock. The dialog lists the files with checkboxes and a status, the target folder (default `res://`), what to do with existing files, and **Skip Engine Files**. For an encrypted pack, enter the key or press **Use Key from Export Preset**. After **Extract**, the FileSystem dock is rescanned.

## Describe a pack as a .tres file

A description lists where each file comes from and can be kept in version control. `ResourceSaver.save()` with the extension `.pck` builds it.

**GDScript**
```gdscript
var desc := PCKPackage.new()
desc.base_pack = "res://base.pck"
desc.add_file("textures/a.png", "res://art/a.png")
desc.add_file_from_buffer("config.json", "{}".to_utf8_buffer())
desc.add_removal("old/c.png")
ResourceSaver.save(desc, "res://packs/dlc.tres")
ResourceSaver.save(desc, "user://dlc.pck") # builds the pack
```

**C#**
```csharp
var desc = new PckPackage { BasePack = "res://base.pck" };
desc.AddFile("textures/a.png", "res://art/a.png");
desc.AddFileFromBuffer("config.json", "{}".ToUtf8Buffer());
desc.AddRemoval("old/c.png");
ResourceSaver.Save(desc, "res://packs/dlc.tres");
ResourceSaver.Save(desc, "user://dlc.pck");
```

**C++ (GDExtension)**
```cpp
Ref<PCKPackage> desc;
desc.instantiate();
desc->set_base_pack("res://base.pck");
desc->add_file("textures/a.png", "res://art/a.png");
desc->add_file_from_buffer("config.json", String("{}").to_utf8_buffer());
desc->add_removal("old/c.png");
ResourceSaver::get_singleton()->save(desc, "res://packs/dlc.tres");
ResourceSaver::get_singleton()->save(desc, "user://dlc.pck");
```

A description in a `.tres` file, here with a file taken from the base pack under a new name (`from_pack`):

```ini
[gd_resource type="PCKPackage" format=3]

[resource]
base_pack = "res://base.pck"
alignment = 32
files = [{"destination_path": "textures/a.png", "source": "res://art/a.png"}, {"destination_path": "config.json", "data": PackedByteArray(123, 125)}, {"destination_path": "new/b.txt", "from_pack": "old/b.txt"}]
removals = PackedStringArray("old/c.png")
```

The encryption key is never stored; set it at runtime with `set_key()`. Saving into `res://` works only in the editor.

## List the files of a mod pack

Show the contents of a pack in a mod browser before the player enables it.

**GDScript**
```gdscript
var package := PCKPackageServer.open("user://mods/level_pack.pck")
if package == null:
	return
for entry in package.get_entries():
	print(entry.destination_path, " ", entry.size)
var readme := PCKPackageServer.read_file(package, "res://levels/readme.txt").get_string_from_utf8()
var intact := PCKPackageServer.verify(package) == OK # checks the MD5 of every file
```

**C#**
```csharp
PckPackage package = PckPackageServer.Open("user://mods/level_pack.pck");
if (package == null)
{
    return;
}
foreach (PckPackageEntry entry in package.GetEntries())
{
    GD.Print(entry.DestinationPath, " ", entry.Size);
}
string readme = PckPackageServer.ReadFile(package, "res://levels/readme.txt").GetStringFromUtf8();
bool intact = PckPackageServer.Verify(package) == Error.Ok;
```

**C++ (GDExtension)**
```cpp
PCKPackageServer *server = PCKPackageServer::get_singleton();
Ref<PCKPackage> package = server->open("user://mods/level_pack.pck");
if (package.is_null()) {
	return;
}
TypedArray<PCKPackageEntry> entries = package->get_entries();
String readme = server->read_file(package, "res://levels/readme.txt").get_string_from_utf8();
bool intact = server->verify(package) == OK;
```

In C#, the classes are called `PckPackageServer`, `PckPackage`, `PckPackageEntry`, `PckExtractResult`, `PckMountResult`, `PckBuildPlan` and `PckPackageExporter`. To read a pack embedded in another file, pass its offset: `open(path, key, offset)`, or `0` for a pack appended to the executable.

## Mount a DLC and unmount it again

**GDScript**
```gdscript
if PCKPackageServer.mount("user://dlc/forest.pck") == OK:
	get_tree().change_scene_to_file("res://dlc/forest/level.tscn")

# Back in the main menu:
PCKPackageServer.unmount("user://dlc/forest.pck")
```

**C#**
```csharp
if (PckPackageServer.Mount("user://dlc/forest.pck") == Error.Ok)
{
    GetTree().ChangeSceneToFile("res://dlc/forest/level.tscn");
}

PckPackageServer.Unmount("user://dlc/forest.pck");
```

**C++ (GDExtension)**
```cpp
PCKPackageServer *server = PCKPackageServer::get_singleton();
if (server->mount("user://dlc/forest.pck") == OK) {
	get_tree()->change_scene_to_file("res://dlc/forest/level.tscn");
}

server->unmount("user://dlc/forest.pck");
```

A missing or broken pack returns `ERR_FILE_NOT_FOUND` or `ERR_FILE_UNRECOGNIZED` without printing, so optional packs can be probed. When two packs contain the same file, the last mounted wins; `get_providing_pack("res://levels/boss.tscn")` tells which pack that is. `get_mounted_packs()` lists all packs, and the signals `pack_mounted` and `pack_unmounted` report changes and carry a `PCKMountResult`. Resources already loaded from a pack stay valid after `unmount()`.

### See what a pack brought

`pack_mounted(path, result)` and `pack_unmounted(path, result)` tell which files a pack added, replaced or removed. The lists are collected while the pack is read, so mounting needs no second scan (see Measurements). It works for every mount, also for `ProjectSettings.load_resource_pack()`.

**GDScript**
```gdscript
PCKPackageServer.pack_mounted.connect(func(path: String, result: PCKMountResult) -> void:
	print(path, ": ", result.file_count, " files")
	print("new: ", result.added_files)
	print("replaced: ", result.replaced_files))
```

**C#**
```csharp
PckPackageServer.PackMounted += (path, result) =>
{
    GD.Print(path, ": ", result.FileCount, " files");
    GD.Print("new: ", result.AddedFiles);
    GD.Print("replaced: ", result.ReplacedFiles);
};
```

**C++ (GDExtension)**
```cpp
PCKPackageServer::get_singleton()->connect("pack_mounted", callable_mp(this, &MyNode::_on_pack_mounted));

void MyNode::_on_pack_mounted(const String &p_path, const Ref<PCKMountResult> &p_result) {
	UtilityFunctions::print(p_path, ": ", p_result->get_file_count(), " files");
}
```

`pack_unmounted` lists `removed_files` (gone from `res://`) and `restored_files` (served again by an earlier pack). To load new files in the background, pass `result.added_files` to the preload steps of the `ResourceDatabase`.

### Cached resources of replaced files

A resource that is already loaded keeps its old content when a pack replaces its file: `load()` returns the cached one. The project setting `application/packs/replaced_resources` decides what the server does with such resources, after a mount and also after an unmount that brings an old file back:

![Project Settings, Application > Packs: Replaced Resources](images/PCK-Packages/ps-application-packs.png)

| Value | Effect |
|---|---|
| `Keep` | Nothing; the cached resource stays as it is. |
| `Reload` (default) | `Resource::reload_from_file()` (Godot's C++ virtual, not callable from scripts): holders of the resource see the new content. |
| `Evict` | The resource leaves the cache (its path is cleared); the next `load()` reads the new file. |

The signal `resources_reloaded(paths)` follows `pack_mounted` or `pack_unmounted` and lists the paths that were reloaded or evicted.

**GDScript**
```gdscript
PCKPackageServer.resources_reloaded.connect(func(paths: PackedStringArray) -> void:
	print("Reloaded: ", paths))
ProjectSettings.set_setting("application/packs/replaced_resources", PCKPackageServer.REPLACED_EVICT)
```

**C#**
```csharp
PckPackageServer.ResourcesReloaded += paths => GD.Print("Reloaded: ", paths);
ProjectSettings.SetSetting("application/packs/replaced_resources", (int)PckPackageServer.ReplacedResources.Evict);
```

**C++ (GDExtension)**
```cpp
ProjectSettings::get_singleton()->set_setting("application/packs/replaced_resources", PCKPackageServer::REPLACED_EVICT);
```

`FilesManifestServer` also reacts to both signals: watched manifests report `file_added` and `file_removed` right after a mount instead of at the next poll.

## Add a file to a pack

Open the pack, change its file list and build a new pack.

**GDScript**
```gdscript
var package := PCKPackageServer.open("user://mods/level_pack.pck")
package.add_file_from_buffer("res://levels/extra.txt", "Hello".to_utf8_buffer())
package.add_file("res://levels/icon.png", "user://export/icon.png")
package.remove_file("res://levels/old.tscn")
package.add_removal("res://levels/from_base_game.tscn") # hides this file of earlier packs when mounted
PCKPackageServer.build(package, "user://mods/level_pack_v2.pck")
```

**C#**
```csharp
PckPackage package = PckPackageServer.Open("user://mods/level_pack.pck");
package.AddFileFromBuffer("res://levels/extra.txt", "Hello".ToUtf8Buffer());
package.AddFile("res://levels/icon.png", "user://export/icon.png");
package.RemoveFile("res://levels/old.tscn");
package.AddRemoval("res://levels/from_base_game.tscn");
PckPackageServer.Build(package, "user://mods/level_pack_v2.pck");
```

**C++ (GDExtension)**
```cpp
PCKPackageServer *server = PCKPackageServer::get_singleton();
Ref<PCKPackage> package = server->open("user://mods/level_pack.pck");
package->add_file_from_buffer("res://levels/extra.txt", String("Hello").to_utf8_buffer());
package->add_file("res://levels/icon.png", "user://export/icon.png");
package->remove_file("res://levels/old.tscn");
package->add_removal("res://levels/from_base_game.tscn");
server->build(package, "user://mods/level_pack_v2.pck");
```

`build()` checks all sources first: if one is missing, it returns `ERR_FILE_NOT_FOUND` and writes nothing. Building onto the pack it was read from works; building onto a mounted pack returns `ERR_BUSY`.

## Build a DLC pack with imported resources

`build()` copies files as they are. A pack built from `res://art/a.png` then contains the PNG source, but an exported game needs the imported texture and the `.import` file. `PCKPackageExporter` (editor only) builds a description through the export pipeline of an export preset: imported files, converted scenes, tokenized scripts and the files they depend on. For `res://` sources, the target path must be the source path.

**GDScript**
```gdscript
@tool
extends EditorScript

func _run() -> void:
	var description := PCKPackage.new()
	description.add_file("scenes/level_2.tscn", "res://scenes/level_2.tscn")
	description.add_file_from_buffer("dlc/info.json", '{"name": "Level 2"}'.to_utf8_buffer())

	var plan := PCKPackageExporter.plan_description(description)
	print("exported: ", plan.export_sources, " copied: ", plan.raw_files, " errors: ", plan.errors)

	var err := PCKPackageExporter.export_description(description, "Windows Desktop", "user://level_2.pck")
	print(error_string(err))
```

**C#**
```csharp
#if TOOLS
[Tool]
public partial class BuildLevel2 : EditorScript
{
    public override void _Run()
    {
        var description = new PckPackage();
        description.AddFile("scenes/level_2.tscn", "res://scenes/level_2.tscn");
        description.AddFileFromBuffer("dlc/info.json", "{\"name\": \"Level 2\"}".ToUtf8Buffer());

        PckBuildPlan plan = PckPackageExporter.PlanDescription(description);
        GD.Print("exported: ", plan.ExportSources, " copied: ", plan.RawFiles, " errors: ", plan.Errors);

        Error err = PckPackageExporter.ExportDescription(description, "Windows Desktop", "user://level_2.pck");
        GD.Print(err);
    }
}
#endif
```

**C++ (GDExtension)**
```cpp
Ref<PCKPackage> description;
description.instantiate();
description->add_file("scenes/level_2.tscn", "res://scenes/level_2.tscn");

Ref<PCKBuildPlan> plan = PCKPackageExporter::plan_description(description);
UtilityFunctions::print("errors: ", plan->get_errors());

Error err = PCKPackageExporter::export_description(description, "Windows Desktop", "user://level_2.pck");
```

In the editor, the same is **Project > Tools > Build Pack from Description...**. On the command line:

```powershell
godot --headless --path <project> --export-pack-description "Windows Desktop" res://packs/level_2.tres builds/level_2.pck
```

The exit code is `0` on success and `1` on failure. In the game, mount the pack and load `res://scenes/level_2.tscn` as usual. Build one pack per platform family (desktop, Android, iOS, Web), because the texture formats differ.

## Keep DLC content out of the main export

In the export preset, list the DLC descriptions under **PCK Packages > Excluded Descriptions**. Their `res://` sources are then left out of the normal export, so the content ships only in the DLC pack; the files they depend on stay in the main pack. `.pck` files that are themselves export targets inside the project are never exported again.

## Unpack a mod into user://

`extract()` writes the files of a pack into a folder and keeps their paths: `res://levels/a.tscn` becomes `user://mods/my_mod/levels/a.tscn`. The pack doesn't have to be mounted.

**GDScript**
```gdscript
var package := PCKPackageServer.open("user://downloads/mod.pck")
PCKPackageServer.extract_progress.connect(func(path: String, done: int, total: int) -> void:
	$Progress.value = 100.0 * done / total)
var result := PCKPackageServer.extract(package, "user://mods/my_mod", ["res://levels/", "*.json"], PCKPackageServer.EXTRACT_RENAME)
if not result.is_ok():
	push_error("\n".join(result.errors))
```

**C#**
```csharp
PckPackage package = PckPackageServer.Open("user://downloads/mod.pck");
PckPackageServer.ExtractProgress += (path, done, total) => GetNode<ProgressBar>("Progress").Value = 100.0 * done / total;
PckExtractResult result = PckPackageServer.Extract(package, "user://mods/my_mod", ["res://levels/", "*.json"], PckPackageServer.ExtractPolicy.Rename);
if (!result.IsOk())
{
    GD.PushError(string.Join("\n", result.Errors));
}
```

**C++ (GDExtension)**
```cpp
PCKPackageServer *server = PCKPackageServer::get_singleton();
Ref<PCKPackage> package = server->open("user://downloads/mod.pck");
Ref<PCKExtractResult> result = server->extract(package, "user://mods/my_mod", PackedStringArray({ "res://levels/", "*.json" }), PCKPackageServer::EXTRACT_RENAME);
if (!result->is_ok()) {
	UtilityFunctions::push_error(String("\n").join(result->get_errors()));
}
```

The filter takes files, folders and patterns with `*` and `?`; empty means all files. For existing files, `EXTRACT_SKIP` (the default) keeps them, `EXTRACT_OVERWRITE` replaces them and `EXTRACT_RENAME` writes the new file as `name_2.ext`. The result lists what was `written`, `skipped` and `renamed`. Exported packs contain imported files, not sources, so their engine files are left out (`skip_engine_files`); packs built from a description extract completely.

## Open an encrypted pack

A key is 64 hexadecimal characters, as for `PCKPacker`; an empty key means the key compiled into the engine. With a wrong key, `open()` returns `null` and prints "wrong key or corrupt data".

**GDScript**
```gdscript
var package := PCKPackageServer.open("user://secret.pck", my_key)
if package == null:
	push_error("Wrong key or not a pack.")
```

**C#**
```csharp
PckPackage package = PckPackageServer.Open("user://secret.pck", myKey);
if (package == null)
{
    GD.PushError("Wrong key or not a pack.");
}
```

**C++ (GDExtension)**
```cpp
Ref<PCKPackage> package = PCKPackageServer::get_singleton()->open("user://secret.pck", my_key);
if (package.is_null()) {
	UtilityFunctions::push_error("Wrong key or not a pack.");
}
```

`build(package, path, key)` encrypts the files marked as encrypted with `key`. `mount()` always uses the key compiled into the engine.

## Further

### Platforms

All platforms open, read, build, extract and mount packs. On Android, iOS and the Web, packs are built and extracted into `user://` only; on the Web, `user://` is IndexedDB and is saved in the background. The Inspector editor and `PCKPackageExporter` run in the desktop editor. On Android, files inside the APK but outside a pack have no providing pack (`get_providing_pack()` returns `""`).

### Limitations

- Call `unmount()` on the main thread, and not while a background load reads from the pack.
- `read_file()`, `build()` and `extract()` hold one file at a time in memory.
- Packs with delta patches can't be rebuilt; sparse bundles (`res://assets.sparsepck`) can be listed but not read.
- `extract()` doesn't decompile: imported and converted files of an exported pack don't turn back into sources.
- A pack has no UID cache: load a resource that exists only in a pack by its path, not by `uid://`.
- No metadata, versions or dependencies between packs.
- Without a main pack (in the editor and in tool scripts), `mount()` switches `res://` to the directory access of packs, as `ProjectSettings.load_resource_pack()` does. After that, renaming or removing files in `res://` fails, and the editor can leave `.uidren` files behind.

### Related

- [Streaming Assets](Streaming-Assets) for files next to the game, [Path Prefixes](Path-Prefixes) for `mods://`, [File Manifests](File-Manifests) to list pack content.
- Test project: [`pck-packages`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/pck-packages)

## Measurements

Mounting a pack of 1,000 files; the extra time is what the file lists cost.

| What | Expected | Measured |
|---|---|---|
| Extra time of the lists, 1,000 files | below 1 ms (one string append per file) | 26 us (about 1.4 %) |
| `add_pack` without lists | reference | 1,826 us |
| `add_pack` with lists | within 5 % of the reference | 1,852 us |

Machine and build: Windows 11 dev PC, editor build with Mono and tests (not a release template), average of 50 runs.

Issues: #10, #83, #84, #85, #86, #653
