# Loading sets of files with a FilesManifest

<!-- toc -->
**Contents**

1\. [Introduction](#introduction)<br>
2\. [References](#references)<br>
3\. [What is not covered](#what-is-not-covered)<br>
4\. [Creating a manifest](#creating-a-manifest)<br>
5\. [Listing the paths](#listing-the-paths)<br>
6\. [Loading all resources](#loading-all-resources)<br>
7\. [Loading in the background](#loading-in-the-background)<br>
8\. [Missing folders](#missing-folders)<br>
9\. [Limitations](#limitations)
<!-- /toc -->

## Introduction

To load a set of files, a project usually lists folders with `DirAccess` or `ResourceLoader.list_directory()`, filters the names by extension and calls `load()` for each file. Every project writes this loop again, and the list of folders and extensions lives in code instead of data.

A [`FilesManifest`](Class-FilesManifest) is a resource that describes such a set as data: a type hint, extensions, folders (optionally with their subfolders) and single files. It can be edited in the Inspector and saved as `.tres` or `.res`. `ResourceLoader` loads everything a manifest describes in one call:

- `get_manifest_paths(manifest)`: the paths, without loading.
- `load_manifest(manifest, cache_mode)`: loads on the calling thread, returns `path -> Resource`.
- `load_threaded_request_manifest(manifest, use_sub_threads, cache_mode)`: one threaded request per path; poll each path with `load_threaded_get_status()`.

Folders are listed with `ResourceLoader.list_directory()`, which hides `.import`, `.remap` and `.uid` files and returns the original names. The same manifest therefore works in the editor and in an exported project, where imported files and converted text resources exist only as `.import` / `.remap` files inside the PCK.

## References

- [Class-FilesManifest](Class-FilesManifest)
- [Class-ResourceLoader](Class-ResourceLoader)
- [03-feature-path-prefix-server](03-feature-path-prefix-server) (path prefixes)
- Issue: [#7](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/7)
- Checks: [`07-feature-files-manifest/`](https://github.com/TruelyMostWanted/godot-custom-build-project/tree/main/godot-project/07-feature-files-manifest) in godot-custom-build-project

## What is not covered

- Saving all resources of a manifest. That may become a follow-up.
- Editing and watching manifests at runtime (`FilesManifestServer`, #8) and preload lists (`ResourceDatabase`, #9). Both build on this resource.
- Editor UI beyond the normal Inspector.
- Filtering by script class (`class_name`): a script class name in `type_hint` does not filter, see [Limitations](#limitations).

## Creating a manifest

Create a `FilesManifest` in the FileSystem dock (**New Resource…**) and fill in the Inspector, or build it in code. Extensions are normalized: `png`, `*.PNG` and `.png` all become `.png`. Paths may use any prefix of the [PathPrefixServer](Class-PathPrefixServer) (`res://`, `user://`, `exec://`, `appdata://`, custom prefixes); relative paths are relative to `res://`.

A saved manifest is a normal resource:

```ini
[gd_resource type="FilesManifest" format=3]

[resource]
extensions = PackedStringArray(".tres", ".svg")
folder_paths = PackedStringArray("res://data/items", "res://data/icons")
```

**GDScript**
```gdscript
var manifest := FilesManifest.new()
manifest.type_hint = &"Texture2D"
manifest.extensions = PackedStringArray(["png", "webp"])
manifest.folder_paths = PackedStringArray(["res://art/icons", "res://art/portraits"])
manifest.recursive = true
ResourceSaver.save(manifest, "res://data/textures.tres")
```

**C#**
```csharp
var manifest = new FilesManifest
{
    TypeHint = "Texture2D",
    Extensions = ["png", "webp"],
    FolderPaths = ["res://art/icons", "res://art/portraits"],
    Recursive = true,
};
ResourceSaver.Save(manifest, "res://data/textures.tres");
```

**C++ (GDExtension)**
```cpp
Ref<FilesManifest> manifest;
manifest.instantiate();
manifest->set_type_hint("Texture2D");
manifest->set_extensions(PackedStringArray({ "png", "webp" }));
manifest->set_folder_paths(PackedStringArray({ "res://art/icons", "res://art/portraits" }));
manifest->set_recursive(true);
ResourceSaver::get_singleton()->save(manifest, "res://data/textures.tres");
```

## Listing the paths

`get_manifest_paths()` returns the files of each folder (sorted, folder by folder in the order of `folder_paths`, files of a folder before its subfolders), then the single files of `file_paths`, without duplicates. Paths are returned in their canonical form (prefix in lowercase, `/` as separator, `.` and `..` resolved). Use these strings as keys for `load_threaded_get_status()` and `load_threaded_get()`.

Which files of a folder are taken:

- the file is recognized by a resource loader (`list_directory()` hides everything else, for example `.txt` files);
- its name ends with one of `extensions` (case-insensitive), or `extensions` is empty;
- if `type_hint` is a built-in class: its resource type, read from the file header, inherits from `type_hint`. Files whose type cannot be read without loading are kept.

Single files in `file_paths` are always included, regardless of `extensions` and `type_hint`.

**GDScript**
```gdscript
var manifest: FilesManifest = load("res://data/textures.tres")
for path in ResourceLoader.get_manifest_paths(manifest):
	print(path)
```

**C#**
```csharp
var manifest = GD.Load<FilesManifest>("res://data/textures.tres");
foreach (string path in ResourceLoader.GetManifestPaths(manifest))
{
    GD.Print(path);
}
```

**C++ (GDExtension)**
```cpp
Ref<FilesManifest> manifest = ResourceLoader::get_singleton()->load("res://data/textures.tres");
PackedStringArray paths = ResourceLoader::get_singleton()->get_manifest_paths(manifest);
for (const String &path : paths) {
	UtilityFunctions::print(path);
}
```

## Loading all resources

`load_manifest()` loads every path on the calling thread and returns a `Dictionary` that maps each path to its resource. Files that fail to load print an error and are left out. If `type_hint` is a built-in class, it is passed to the loaders as type hint.

**GDScript**
```gdscript
var textures := ResourceLoader.load_manifest(manifest)
for path in textures:
	var texture: Texture2D = textures[path]
	print(path, " ", texture.get_size())
```

**C#**
```csharp
Godot.Collections.Dictionary textures = ResourceLoader.LoadManifest(manifest);
foreach (var (path, value) in textures)
{
    var texture = value.As<Texture2D>();
    GD.Print(path, " ", texture.GetSize());
}
```

**C++ (GDExtension)**
```cpp
Dictionary textures = ResourceLoader::get_singleton()->load_manifest(manifest);
Array keys = textures.keys();
for (int i = 0; i < keys.size(); i++) {
	Ref<Texture2D> texture = textures[keys[i]];
	UtilityFunctions::print(keys[i], " ", texture->get_size());
}
```

## Loading in the background

`load_threaded_request_manifest()` starts one threaded request per path (like `load_threaded_request()`). It returns `OK` if every request started, otherwise the first error; the other paths are still requested. Each path then reports its own status and progress through `load_threaded_get_status()`, so a loading screen can show the progress of the whole set.

**GDScript**
```gdscript
var paths: PackedStringArray

func _ready() -> void:
	paths = ResourceLoader.get_manifest_paths(manifest)
	ResourceLoader.load_threaded_request_manifest(manifest)

func _process(_delta: float) -> void:
	var total := 0.0
	var done := 0
	for path in paths:
		var progress := []
		if ResourceLoader.load_threaded_get_status(path, progress) != ResourceLoader.THREAD_LOAD_IN_PROGRESS:
			done += 1
		total += progress[0]
	$ProgressBar.value = total / paths.size() * 100.0
	if done == paths.size():
		for path in paths:
			var resource := ResourceLoader.load_threaded_get(path)
		set_process(false)
```

**C#**
```csharp
private string[] _paths;

public override void _Ready()
{
    _paths = ResourceLoader.GetManifestPaths(_manifest);
    ResourceLoader.LoadThreadedRequestManifest(_manifest);
}

public override void _Process(double delta)
{
    double total = 0.0;
    int done = 0;
    foreach (string path in _paths)
    {
        var progress = new Godot.Collections.Array();
        if (ResourceLoader.LoadThreadedGetStatus(path, progress) != ResourceLoader.ThreadLoadStatus.InProgress)
        {
            done++;
        }
        total += progress[0].AsDouble();
    }
    GetNode<ProgressBar>("ProgressBar").Value = total / _paths.Length * 100.0;
    if (done == _paths.Length)
    {
        foreach (string path in _paths)
        {
            Resource resource = ResourceLoader.LoadThreadedGet(path);
        }
        SetProcess(false);
    }
}
```

**C++ (GDExtension)**
```cpp
PackedStringArray paths = ResourceLoader::get_singleton()->get_manifest_paths(manifest);
ResourceLoader::get_singleton()->load_threaded_request_manifest(manifest);
// Later, for example in _process():
for (const String &path : paths) {
	Array progress;
	if (ResourceLoader::get_singleton()->load_threaded_get_status(path, progress) == ResourceLoader::THREAD_LOAD_LOADED) {
		Ref<Resource> resource = ResourceLoader::get_singleton()->load_threaded_get(path);
	}
}
```

## Missing folders

A folder of `folder_paths` that does not exist prints an error and is skipped; the other folders and files are still listed. With `create_non_existing_folders = true` the folder is created with its parent folders instead (and is empty). Folders on read-only paths cannot be created and still report an error: `res://` in an exported project, and custom prefixes whose logic is read-only.

**GDScript**
```gdscript
var saves := FilesManifest.new()
saves.folder_paths = PackedStringArray(["user://saves"])
saves.extensions = PackedStringArray(["tres"])
saves.create_non_existing_folders = true
var slots := ResourceLoader.load_manifest(saves) # Empty on the first start, user://saves now exists.
```

**C#**
```csharp
var saves = new FilesManifest
{
    FolderPaths = ["user://saves"],
    Extensions = ["tres"],
    CreateNonExistingFolders = true,
};
Godot.Collections.Dictionary slots = ResourceLoader.LoadManifest(saves);
```

**C++ (GDExtension)**
```cpp
Ref<FilesManifest> saves;
saves.instantiate();
saves->set_folder_paths(PackedStringArray({ "user://saves" }));
saves->set_extensions(PackedStringArray({ "tres" }));
saves->set_create_non_existing_folders(true);
Dictionary slots = ResourceLoader::get_singleton()->load_manifest(saves);
```

## Limitations

| Platform | Works | Notes |
|---|---|---|
| Windows | ✔ | |
| Linux | ✔ | Folder and file names are case-sensitive; extensions are compared case-insensitively. |
| macOS | ✔ | `exec://` points into the app bundle. |
| Android | ✔ | `res://` is read from the APK/PCK; `create_non_existing_folders` works only outside `res://` (for example `user://`). |
| iOS | ✔ | Like Android. |
| Web | ✔ | Single-threaded export: `load_threaded_request_manifest()` runs each request on the calling thread, so it blocks like `load_manifest()`. Files exist only in the PCK (`res://`) and in `user://` (IndexedDB); new folders in `user://` are persisted asynchronously. There is no `exec://`. Keep manifests small, memory is limited. |

Other limits:

- **Type filter:** only built-in and GDExtension classes filter. A script class name (`class_name`) in `type_hint` does not filter and is not passed to the loaders. The type is read from the file header; for files whose type cannot be read without loading, the file is kept and loading decides.
- **One request per file:** `load_threaded_request_manifest()` starts one request per path. The worker thread pool queues them; for thousands of files `load_manifest()` on a thread of your own can be faster (see the timing printed by the checks).
- **Depth:** recursion stops at 64 folder levels below a manifest folder (protection against link loops). Hidden folders are skipped.
- **Order:** paths are sorted per folder, not globally.
- Measured with 1,000 small `.tres` files in two folders on a desktop PC (editor build): listing 3.3 ms, `load_manifest()` 367 ms, threaded loading (one request per file) 180–240 ms. Listing is cheap; the time is spent loading the files.
