# PCK packages

`PCKPackageServer` is the one place for `.pck` files. `PCKPackage` is a `Resource`: a `.pck` also loads with `load()` and builds with `ResourceSaver.save()`, and a pack description can be saved as `.tres`. It opens a pack and lists its files without mounting it, reads and verifies single files, edits the file list in memory (`PCKPackage`), builds a new pack, extracts a pack into a folder, mounts and unmounts packs, and tells which pack provides a `res://` file. Mods, DLC, patches and level editors need exactly this. `ProjectSettings.load_resource_pack()` still works and now calls `PCKPackageServer.mount()`; `build()` uses `PCKPacker`.

<!-- toc -->
**Contents**

1\. [Quick start](#quick-start)<br>
2\. [Editing and building](#editing-and-building)<br>
3\. [Packs as resources](#packs-as-resources)<br>
4\. [Editing in the Inspector](#editing-in-the-inspector)<br>
5\. [Build a pack with the export pipeline](#build-a-pack-with-the-export-pipeline)<br>
&emsp;5.1\. [In the editor and on the command line](#in-the-editor-and-on-the-command-line)<br>
&emsp;5.2\. [Packs in normal exports](#packs-in-normal-exports)<br>
6\. [Extract a pack](#extract-a-pack)<br>
&emsp;6.1\. [In the editor](#in-the-editor)<br>
&emsp;6.2\. [Mounting a pack that contains itself](#mounting-a-pack-that-contains-itself)<br>
7\. [Mounting](#mounting)<br>
8\. [Encrypted packs](#encrypted-packs)<br>
9\. [Platforms](#platforms)<br>
10\. [Limitations](#limitations)
<!-- /toc -->

## Quick start

`open()` reads only the header and the file list. `get_entries()` returns one [PCKPackageEntry](Class-PCKPackageEntry) per file with the read-only properties `path`, `size`, `offset`, `md5`, `encrypted`, `removal`, `delta`, `pending`, `source_type` and `source`.

**GDScript**
```gdscript
var package := PCKPackageServer.open("user://mods/level_pack.pck")
if package:
	print(package.format_version, " ", package.engine_version)
	for entry in package.get_entries():
		print(entry.path, " ", entry.size, " ", entry.md5)
	var text := PCKPackageServer.read_file(package, "res://levels/readme.txt").get_string_from_utf8()
	print(PCKPackageServer.verify(package) == OK)

if PCKPackageServer.mount("user://mods/level_pack.pck") == OK:
	print(PCKPackageServer.get_mounted_packs())
	PCKPackageServer.unmount("user://mods/level_pack.pck")
```

**C#**
```csharp
PckPackage package = PckPackageServer.Open("user://mods/level_pack.pck");
if (package != null)
{
    GD.Print(package.FormatVersion, " ", package.EngineVersion);
    foreach (PckPackageEntry entry in package.GetEntries())
        GD.Print(entry.Path, " ", entry.Size, " ", entry.Md5);
    string text = PckPackageServer.ReadFile(package, "res://levels/readme.txt").GetStringFromUtf8();
    GD.Print(PckPackageServer.Verify(package) == Error.Ok);
}

if (PckPackageServer.Mount("user://mods/level_pack.pck") == Error.Ok)
{
    GD.Print(string.Join(", ", PckPackageServer.GetMountedPacks()));
    PckPackageServer.Unmount("user://mods/level_pack.pck");
}
```

**C++ (GDExtension)**
```cpp
PCKPackageServer *server = PCKPackageServer::get_singleton();
Ref<PCKPackage> package = server->open("user://mods/level_pack.pck");
if (package.is_valid()) {
	TypedArray<PCKPackageEntry> entries = package->get_entries();
	PackedByteArray data = server->read_file(package, "res://levels/readme.txt");
	Error err = server->verify(package);
}

if (server->mount("user://mods/level_pack.pck") == OK) {
	PackedStringArray mounted = server->get_mounted_packs();
	server->unmount("user://mods/level_pack.pck");
}
```

`open(path, key, offset)` also reads packs embedded in another file: pass the `offset`, or `0` for a pack appended to a self-contained executable. Format versions 2 to 4 are read, also from newer engines.

## Editing and building

Edits stay in memory until `build()` writes a new pack. `PCKPackage.new()` is an empty pack.

**GDScript**
```gdscript
var package := PCKPackageServer.open("user://mods/level_pack.pck")
package.add_file_from_buffer("res://levels/extra.txt", "Hello".to_utf8_buffer())
package.add_file("res://levels/icon.png", "user://export/icon.png")
package.remove_file("res://levels/old.tscn")
package.rename_file("res://levels/a.tscn", "res://levels/first.tscn")
package.add_removal("res://levels/from_base_game.tscn") # Removes the file from earlier packs when mounted.
PCKPackageServer.build(package, "user://mods/level_pack_v2.pck")
```

**C#**
```csharp
PckPackage package = PckPackageServer.Open("user://mods/level_pack.pck");
package.AddFileFromBuffer("res://levels/extra.txt", "Hello".ToUtf8Buffer());
package.AddFile("res://levels/icon.png", "user://export/icon.png");
package.RemoveFile("res://levels/old.tscn");
package.RenameFile("res://levels/a.tscn", "res://levels/first.tscn");
package.AddRemoval("res://levels/from_base_game.tscn");
PckPackageServer.Build(package, "user://mods/level_pack_v2.pck");
```

**C++ (GDExtension)**
```cpp
Ref<PCKPackage> package = PCKPackageServer::get_singleton()->open("user://mods/level_pack.pck");
package->add_file_from_buffer("res://levels/extra.txt", String("Hello").to_utf8_buffer());
package->remove_file("res://levels/old.tscn");
PCKPackageServer::get_singleton()->build(package, "user://mods/level_pack_v2.pck");
```

- `build()` first checks all source files; missing ones give `ERR_FILE_NOT_FOUND` (all listed, nothing written).
- `build()` writes the current pack format with the `alignment` and `encrypted_directory` of the package. Building onto the pack it was read from works (temporary file, then replace, then re-read). Building onto a mounted pack fails with `ERR_BUSY`; packs with delta patches can't be rebuilt (`ERR_UNAVAILABLE`).

## Packs as resources

`PCKPackage` is a `Resource`. A `.pck` file has a loader and a saver:

- `load("res://dlc.pck")` (C#: `GD.Load<PCKPackage>()`) opens the pack without mounting it. Only the directory is read. The result is cached by path like every resource, so a second `load()` returns the same object. `ResourceLoader.CACHE_MODE_REPLACE` reads a changed pack into the cached object. `PCKPackageServer.open()` always returns a fresh object.
- `ResourceSaver.save(package, "user://dlc.pck")` builds the pack with `PCKPackageServer.build()`, using the key of the package (`set_key()`) or the key compiled into the engine.
- A **pack description** is a `PCKPackage` that was not read from a `.pck` (`is_description()`, `pack_path` is empty). It records sources instead of data: files on disk (`add_file()`), data (`add_file_from_buffer()`) and files of the `base_pack`. Saved as `.tres`, it is plain text that can be versioned and built later. An opened pack saved as `.tres` becomes a description whose files come from the pack (`base_pack` is set to it).
- The storage-only properties `files` and `removals` hold the entries. `files` is an `Array` of `Dictionary`: `{path, source}`, `{path, data}` or `{path, from_pack}`, plus `encrypt` if the file is encrypted. `removals` is a `PackedStringArray`. Read and write them with `get("files")` and `set("files", ...)`; GDScript also accepts `package.files`.
- The key is never stored, not even in the `.tres`.

A description saved as `.tres`:

```
[gd_resource type="PCKPackage" format=3]

[resource]
base_pack = "res://base.pck"
alignment = 32
files = [{"path": "textures/a.png", "source": "res://art/a.png"}, {"path": "config.json", "data": PackedByteArray(123, 125)}, {"path": "new/b.txt", "from_pack": "old/b.txt"}]
removals = PackedStringArray("old/c.png")
```

**GDScript**
```gdscript
# Open a pack without mounting it.
var pack: PCKPackage = load("res://dlc.pck")
print(pack.pack_path, " ", pack.is_description()) # res://dlc.pck false

# Describe a pack, save the description as text, build the pack.
var desc := PCKPackage.new()
desc.base_pack = "res://base.pck"
desc.add_file("textures/a.png", "res://art/a.png")
desc.add_file_from_buffer("config.json", "{}".to_utf8_buffer())
var files: Array = desc.files
files.append({"path": "new/b.txt", "from_pack": "old/b.txt"})
desc.files = files
desc.add_removal("old/c.png")
ResourceSaver.save(desc, "res://packs/dlc.tres")
if ResourceSaver.save(desc, "user://dlc.pck") != OK:
	push_error("Build failed: a source file is missing?")

# Read the description again and set the key at runtime.
var again: PCKPackage = load("res://packs/dlc.tres")
again.set_key(my_key)
```

**C#**
```csharp
// Open a pack without mounting it.
PckPackage pack = GD.Load<PckPackage>("res://dlc.pck");
GD.Print(pack.PackPath, " ", pack.IsDescription()); // res://dlc.pck False

// Describe a pack, save the description as text, build the pack.
var desc = new PckPackage();
desc.BasePack = "res://base.pck";
desc.AddFile("textures/a.png", "res://art/a.png");
desc.AddFileFromBuffer("config.json", "{}".ToUtf8Buffer());
var files = (Godot.Collections.Array)desc.Get("files");
files.Add(new Godot.Collections.Dictionary { { "path", "new/b.txt" }, { "from_pack", "old/b.txt" } });
desc.Set("files", files);
desc.AddRemoval("old/c.png");
ResourceSaver.Save(desc, "res://packs/dlc.tres");
if (ResourceSaver.Save(desc, "user://dlc.pck") != Error.Ok)
    GD.PushError("Build failed: a source file is missing?");

// Read the description again and set the key at runtime.
var again = GD.Load<PckPackage>("res://packs/dlc.tres");
again.SetKey(myKey);
```

Do not wrap resources returned by the engine, like `pack` and `again`, in `using`, and do not call `Dispose()` on them: they are shared and cached.

**C++ (GDExtension)**
```cpp
// Open a pack without mounting it.
Ref<PCKPackage> pack = ResourceLoader::get_singleton()->load("res://dlc.pck");
String path = pack->get_pack_path(); // "res://dlc.pck"

// Describe a pack, save the description as text, build the pack.
Ref<PCKPackage> desc;
desc.instantiate();
desc->set_base_pack("res://base.pck");
desc->add_file("textures/a.png", "res://art/a.png");
desc->add_file_from_buffer("config.json", String("{}").to_utf8_buffer());
Array files = desc->get("files");
Dictionary from_pack;
from_pack["path"] = "new/b.txt";
from_pack["from_pack"] = "old/b.txt";
files.push_back(from_pack);
desc->set("files", files);
desc->add_removal("old/c.png");
ResourceSaver::get_singleton()->save(desc, "res://packs/dlc.tres");
Error err = ResourceSaver::get_singleton()->save(desc, "user://dlc.pck");
```

- Saving into `res://` works only in the editor. An exported game writes to `user://`.
- In the editor, `.pck` files get the type `PCKPackage` and a `.uid` file, and are exported as they are (no import).
- `load()` of a `.pck` never mounts it. Use `PCKPackageServer.mount()` for that.

## Editing in the Inspector

Select a `PCKPackage` in the FileSystem dock (a `.tres`/`.res` description or a `.pck`), or create one with **New Resource... > PCKPackage**. The Inspector shows a file list with the columns **Target Path** (the path inside the pack, without `res://`), **Source** (**MD5** for an opened pack), **Size** and **Encrypt**. Removals have their own group.

**A description** is editable:

1. Drag files and folders from the FileSystem dock onto the list (or use **Add Files...** / **Add Folder...**). The target path is the path relative to `res://`. `.import` and `.uid` sidecars, hidden files and `.godot/` are skipped; an existing target is replaced.
2. Double-click a target path to rename it. Empty paths, folders, `..` and duplicates are refused.
3. Tick **Encrypt** for files that the pack should encrypt. **Remove** drops the selected rows. **Add Removal...** adds paths that the pack deletes from earlier packs when it is mounted (a path is a file or a removal, never both).
4. **Build Pack...** asks for the `.pck` path and a key, then calls `PCKPackageServer.build()`. An empty key uses the key compiled into the engine; **Use Key from Export Preset** takes the preset key. The key is used once and never stored in the project.

Every edit can be undone with **Ctrl+Z**; save the description with **Ctrl+S**. `base_pack`, `alignment` and `encrypted_directory` stay in the Inspector below the list.

**An opened `.pck`** is read-only, so Ctrl+S cannot rebuild it by accident. **Extract...** opens the dialog from [Extract a pack](#in-the-editor). **Create Description...** saves a description with `base_pack` set to the `.pck`, every file as a `from_pack` entry, the removals, `alignment` and `encrypted_directory`, and opens it for editing.

Files that need an import (`.png`, `.glb`, ...) are packed as raw source files. The plugin is editor-only (Windows, Linux, macOS; Android and Web editors untested).

## Build a pack with the export pipeline

`PCKPackageServer.build()` copies the bytes of every source as it is. A description that lists `res://art/a.png` then produces a pack with the PNG source, but without its `.import` file and the imported texture, so `load("res://art/a.png")` fails in an exported game, where only imported files exist.

`PCKPackageExporter` (editor only) builds the same description with the export pipeline of an export preset:

| Entry | How it is packed |
|---|---|
| `add_file("x", "res://x")`: a `res://` source | In exported form for the preset's platform: `.import` file and imported artifacts (textures in the platform's formats: S3TC/BPTC on desktop, ETC2/ASTC on mobile and Web), `.remap` files, scenes and resources converted to binary, tokenized scripts. Export plugins, script export mode, exclude filter and options (shader baker) of the preset apply. |
| the files those resources depend on | Packed too (default), like "Export selected resources". Pass `include_dependencies = false` if the main game already ships them. |
| `add_file_from_buffer()`, a `user://` or absolute source, a file of `base_pack` | Copied as it is, like `build()`. Wins over an exported file with the same path. |
| `add_removal()` | A removal entry. |
| `res://x.import`, `.remap`, `.uid` | Not needed: the export writes them for their source. Listed without the source, they are refused. |

Rules:

- **The target must equal the source path** for `res://` sources, because the export (and the `.import`/`.remap` files) keep `res://` paths. `add_file("textures/a.png", "res://art/a.png")` is refused with an error that names the entry.
- **Never in the pack:** `project.binary`, `.godot/uid_cache.bin`, `.godot/global_script_class_cache.cfg`, `.godot/extension_list.cfg`, autoloads, icons and the files that export plugins add for the whole project. A pack mounted with `replace_files` would otherwise overwrite the game's copies.
- **Encryption:** the preset's settings ("Encrypt Exported PCK", include and exclude filters, "Encrypt Index") and key apply; entries with their own `encrypt` flag are encrypted too. Without a key in the preset (or in `GODOT_SCRIPT_ENCRYPTION_KEY`), the key compiled into the engine is used.
- **All or nothing:** if an entry can't be built (renamed target, missing source, a listed file that the export skipped), nothing is written and the method returns an error.
- `plan_description()` shows how the entries will be built, without building anything. It returns a [PCKBuildPlan](Class-PCKBuildPlan) with `export_sources`, `raw_files`, `removals`, `skipped` and `errors`.

**GDScript** (an `EditorScript` or a `@tool` script)
```gdscript
@tool
extends EditorScript

func _run():
	var description := PCKPackage.new()
	description.add_file("scenes/level_2.tscn", "res://scenes/level_2.tscn")
	description.add_file_from_buffer("dlc/info.json", '{"name": "Level 2"}'.to_utf8_buffer())
	ResourceSaver.save(description, "res://packs/level_2.tres")

	var plan := PCKPackageExporter.plan_description(description)
	print("exported: ", plan.export_sources, " copied: ", plan.raw_files, " errors: ", plan.errors)

	var err := PCKPackageExporter.export_description(description, "Windows Desktop", "user://level_2.pck")
	print("build: ", error_string(err))
```

**C#**
```csharp
#if TOOLS
using Godot;

[Tool]
public partial class BuildLevel2 : EditorScript
{
	public override void _Run()
	{
		var description = new PckPackage();
		description.AddFile("scenes/level_2.tscn", "res://scenes/level_2.tscn");
		description.AddFileFromBuffer("dlc/info.json", "{\"name\": \"Level 2\"}".ToUtf8Buffer());
		ResourceSaver.Save(description, "res://packs/level_2.tres");

		var plan = PckPackageExporter.PlanDescription(description);
		GD.Print("exported: ", plan.ExportSources, " copied: ", plan.RawFiles, " errors: ", plan.Errors);

		Error err = PckPackageExporter.ExportDescription(description, "Windows Desktop", "user://level_2.pck");
		GD.Print("build: ", err);
	}
}
#endif
```

**C++ (GDExtension, editor plugin)**
```cpp
Ref<PCKPackage> description;
description.instantiate();
description->add_file("scenes/level_2.tscn", "res://scenes/level_2.tscn");

Ref<PCKBuildPlan> plan = PCKPackageExporter::plan_description(description);
UtilityFunctions::print("errors: ", plan->get_errors());

Error err = PCKPackageExporter::export_description(description, "Windows Desktop", "user://level_2.pck");
if (err != OK) {
	UtilityFunctions::push_error("Build failed: ", UtilityFunctions::error_string(err));
}
```

In the game, the built pack is mounted like any other pack:

```gdscript
PCKPackageServer.mount("user://level_2.pck")
var level := load("res://scenes/level_2.tscn") as PackedScene # works: the .remap/.import files are in the pack
```

### In the editor and on the command line

- **Project → Tools → Build Pack from Description…**: choose the description (`.tres`/`.res`), the export preset and the target pack (default `user://<description>.pck`), optionally **Debug** and **Include Dependencies**, then **Build**. A toast shows the result; details are in the Output panel.
- **Command line** (release mode; a relative pack path is relative to the project folder):

  ```
  godot --headless --path <project> --export-pack-description "Windows Desktop" res://packs/level_2.tres builds/level_2.pck
  ```

  The editor waits for the first scan and import, builds the pack and quits with exit code `0`, or `1` if the build failed.
- **From an export plugin** (for example to build a second pack during an export): call `PCKPackageExporter.export_description_with_preset(description, get_export_preset(), path)`. During an export, the other plugins' `_export_begin()`/`_export_end()` are not called again, so they keep the state of the running export.

### Packs in normal exports

The editor registers an export plugin for packs:

- **Export targets are never exported.** A preset that exports into the project folder (for example `res://build/game.pck`, or `res://build/game.exe` with its `game.pck`) would otherwise put the last build into the next one, because `.pck` files are resources.
- **Encrypted nested packs:** the export warns when the preset encrypts a `.pck` file inside the main pack. Such a pack is decrypted whole every time one of its files is opened. Add `*.pck` to the encryption exclude filter.
- **Content shipped as a pack:** the preset option **PCK Packages → Excluded Descriptions** (`pck_packages/excluded_descriptions`) lists descriptions whose `res://` sources are left out of the preset's normal exports, so DLC content is not in the main pack too. Their dependencies stay in the main pack. The option is ignored while a description is built.

- **Pack-only resources:** a pack has no `uid_cache.bin`, so a `uid://` path to a resource that exists only in the pack does not load. Load it by its path.

Platforms: the build runs in the editor (Windows, Linux, macOS). The pack is built for the preset's platform, so build one pack per platform family (desktop, Android, iOS, Web) when they use different texture formats. Mounting the pack works everywhere `PCKPackageServer.mount()` works, also on the Web.

## Extract a pack

`PCKPackageServer.extract(package, target_dir, paths = [], policy = EXTRACT_SKIP, skip_engine_files = true)` writes the files of a pack into a folder and keeps their paths: `res://levels/a.tscn` becomes `<target_dir>/levels/a.tscn`. The pack does not need to be mounted. Games use it to unpack a mod into `user://`; the editor's "Extract Pack…" dialog calls it to unpack into the project.

It returns a `PCKExtractResult` (not a Dictionary):

| Property | Content |
|---|---|
| `written` | Target paths of the written files, in pack order (`written.size()` is the count). |
| `skipped` | Pack paths (`res://…`) that were not written. |
| `renamed` | Pack path → target path for files written under a new name. |
| `not_editable` | Converted or remapped files, `project.binary`, delta patches. |
| `dropped_uids` | UIDs that already belonged to other files. |
| `errors`, `error`, `is_ok()` | Messages, the first error code, `error == OK`. |

**Filter (`paths`):** empty means all files. An entry is a file, a folder (`"res://levels/"`) or a pattern with `*` and `?` (`"*.json"`), with or without `res://`. The `.import` and `.uid` files of a selected file are selected with it.

**Conflict policy:**

| `ExtractPolicy` | Existing file in the target folder |
|---|---|
| `EXTRACT_SKIP` (default) | stays, the pack file is listed in `skipped` |
| `EXTRACT_OVERWRITE` | is overwritten |
| `EXTRACT_RENAME` | stays; the pack file is written as `name_2.ext`, `name_3.ext`, … and listed in `renamed` |

`.import` and `.uid` files follow the file they belong to: if `icon.png` is renamed to `icon_2.png`, its import file becomes `icon_2.png.import`.

**Engine files (`skip_engine_files`, default `true`):** exported packs contain imported and converted files, not the sources. So `extract()` leaves out everything below `.godot/`, `.import`/`.uid` files whose source is not extracted, and removal entries; `.remap` files (listed under the original path, for example `res://level.tscn`), `project.binary` and delta patches go to `not_editable`. Packs built from a `PCKPackage` description with source files extract completely; for exported packs it is a best-effort copy.

**UIDs:** a UID from a `.uid` file, a `.tscn`/`.tres` header, an `.import` file or a binary `.scn`/`.res` is kept if no other file uses it, and is registered with `ResourceUID` at once, so `uid://` paths of the extracted files work before the next editor scan. A UID that already belongs to another file is dropped and listed in `dropped_uids`: the `.uid` file is not written, the `uid="…"` attribute is removed from text resources and `.import` files (the editor assigns a new UID on the next scan), and binary resources get a new UID.

**Progress:** `extract_progress(path, done, total)` is emitted after each selected file, on the main thread (deferred when `extract()` runs on another thread).

**GDScript**
```gdscript
var package := PCKPackageServer.open("user://downloads/mod.pck")
PCKPackageServer.extract_progress.connect(func(path: String, done: int, total: int):
	print("%d/%d %s" % [done, total, path]))
var result := PCKPackageServer.extract(package, "user://mods/my_mod", ["res://levels/", "*.json"], PCKPackageServer.EXTRACT_RENAME)
print("%d files written" % result.written.size())
for path in result.renamed:
	print(path, " -> ", result.renamed[path])
if not result.is_ok():
	push_error("\n".join(result.errors))
```

**C#**
```csharp
PckPackage package = PckPackageServer.Open("user://downloads/mod.pck");
PckPackageServer.ExtractProgress += (path, done, total) => GD.Print($"{done}/{total} {path}");
PckExtractResult result = PckPackageServer.Extract(package, "user://mods/my_mod", ["res://levels/", "*.json"], PckPackageServer.ExtractPolicy.Rename);
GD.Print($"{result.Written.Length} files written");
foreach (var (path, target) in result.Renamed)
{
    GD.Print(path, " -> ", target);
}
if (!result.IsOk())
{
    GD.PushError(string.Join("\n", result.Errors));
}
```

**C++ (GDExtension)**
```cpp
PCKPackageServer *server = PCKPackageServer::get_singleton();
Ref<PCKPackage> package = server->open("user://downloads/mod.pck");
PackedStringArray paths;
paths.push_back("res://levels/");
Ref<PCKExtractResult> result = server->extract(package, "user://mods/my_mod", paths, PCKPackageServer::EXTRACT_RENAME);
UtilityFunctions::print(result->get_written().size(), " files written");
if (!result->is_ok()) {
	UtilityFunctions::push_error(String("\n").join(result->get_errors()));
}
```

### In the editor

- **FileSystem dock:** right-click a single `.pck` file → **Extract Pack…**.
- **Inspector:** a `.pck` opened in the Inspector shows an **Extract…** button.

The dialog lists the files of the pack with checkboxes, their size and a status (New, Exists, Engine file, Not editable). Below are the target folder (default `res://`, the original paths), the policy for existing files (Skip, Overwrite, Rename) and **Skip Engine Files**. A preview line counts the selected files, the conflicts and the not editable files. For an encrypted pack, enter the key and press **Open**, or press **Use Key from Export Preset** (it takes the script encryption key of the first export preset that has one, also from `GODOT_SCRIPT_ENCRYPTION_KEY`). The key is never stored in the project.

**Extract** shows a progress bar, rescans the FileSystem dock when the target is in `res://`, and lists the result: written, renamed and skipped files, not editable files, dropped UIDs and errors.

### Mounting a pack that contains itself

`mount(path, replace_files = true)` returns `ERR_CYCLIC_LINK` (and prints an error) if `path` is a `res://` path that the pack itself contains, for example `res://dlc.pck` inside `dlc.pck`: the pack would replace itself, and every open would read from it again. Mount such a pack with `replace_files = false`, or remove its own path from it.

## Mounting

Signals: `pack_mounted(path)`, `pack_unmounted(path)` (`PCKPackageServer.pack_mounted.connect(...)`; C#: `PCKPackageServer.PackMounted += ...`).

- `mount()` returns `ERR_FILE_NOT_FOUND` or `ERR_FILE_UNRECOGNIZED` without printing, so games can probe for optional packs.
- `unmount()` removes the pack's files from `res://`; files it replaced or removed come back, because the file list is rebuilt from the remaining packs in mount order.
- `get_mounted_packs()` lists the main pack (also when embedded, and `res://assets.sparsepck` on Android), packs from `mount()` and from `load_resource_pack()`. The main pack can't be unmounted (`is_main_pack()`).
- Resources already loaded from the pack stay valid; they are not freed.

`get_providing_pack(path)` tells which pack provides a file (the last mounted wins). An empty string means no pack: project files in the editor, or files inside an Android APK.

```gdscript
PCKPackageServer.mount("user://dlc_1.pck")
PCKPackageServer.mount("user://dlc_2.pck") # Also has res://levels/boss.tscn.
print(PCKPackageServer.get_providing_pack("res://levels/boss.tscn")) # user://dlc_2.pck
```
```csharp
GD.Print(PckPackageServer.GetProvidingPack("res://levels/boss.tscn")); // user://dlc_2.pck
```
```cpp
String pack = PCKPackageServer::get_singleton()->get_providing_pack("res://levels/boss.tscn");
```

## Encrypted packs

A key is 64 hexadecimal characters (256 bits), as for `PCKPacker`; an empty key means the key compiled into the engine. With a wrong key, `open()` returns `null` for an encrypted file list and `read_file()` returns an empty array for an encrypted file; both print "wrong key or corrupt data". `build(package, path, key)` encrypts the encrypted entries again with `key`.

```gdscript
var package := PCKPackageServer.open("user://secret.pck", my_key)
if package == null:
	push_error("Wrong key or not a pack.")
```
```csharp
PckPackage package = PckPackageServer.Open("user://secret.pck", myKey);
```
```cpp
Ref<PCKPackage> package = PCKPackageServer::get_singleton()->open("user://secret.pck", my_key);
```

## Platforms

| Platform | Open / read / verify | Build | Extract | Mount / unmount |
|---|---|---|---|---|
| Windows, Linux, macOS | ✔ | ✔ any writable path | ✔ any writable folder (`res://` only in the editor) | ✔ |
| Android, iOS | ✔ | ✔ `user://` only | ✔ `user://` only | ✔; APK files outside packs: `get_providing_pack()` = "" |
| Web | ✔ packs in the main PCK or `user://` | ✔ `user://` only (IndexedDB, persisted asynchronously) | ✔ `user://` only (persisted asynchronously, one file at a time in memory) | ✔ |
| Editor | ✔ | ✔ | ✔ "Extract Pack…" dialog | ✔ |

## Limitations

- `unmount()` must be called on the main thread, and not while a threaded load reads from the pack. Its cost grows with the files in the remaining packs (only file lists are read).
- `mount()` uses the compiled-in key for encrypted packs.
- `read_file()`, `build()` and `extract()` hold one file at a time in memory.
- Breaking change in #83: `PCKPackage.path` is now `pack_path` (`PackPath`), because `Resource` has `get_path()`.
- `ResourceSaver.save()` of a `.pck` into `res://` works only in the editor.
- Sparse bundles (`res://assets.sparsepck`) open and list, but their files can't be read or verified.
- `extract()` does not decompile: imported (`.godot/imported/`) and converted (`.remap`) files of exported packs are not turned back into sources.
- No pack metadata, versions or dependencies.

Classes: [PCKPackageServer](Class-PCKPackageServer), [PCKPackage](Class-PCKPackage), [PCKExtractResult](Class-PCKExtractResult), [PCKPackageExporter](Class-PCKPackageExporter). Path prefixes: [Path-Prefixes](Path-Prefixes).
Issues: #10, #83, #84, #85, #86 (PCKBuildPlan)
