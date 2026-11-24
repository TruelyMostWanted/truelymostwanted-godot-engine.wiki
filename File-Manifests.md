# File manifests

A `FilesManifest` is a resource that describes a set of files as data: a type hint, extensions, folders (optionally with subfolders) and single files. It can be edited in the Inspector and saved as `.tres` or `.res`. `ResourceLoader` lists and loads everything a manifest describes in one call, and `FilesManifestServer` keeps manifests under names, validates them and reports when files appear or disappear.

Folders are listed with `ResourceLoader.list_directory()`, which hides `.import`, `.remap` and `.uid` files and returns the original names, so the same manifest works in the editor and in an exported project.

<!-- toc -->
**Contents**

1\. [Quick start](#quick-start)<br>
2\. [Reference](#reference)<br>
&emsp;2.1\. [Loading in the background](#loading-in-the-background)<br>
&emsp;2.2\. [Missing folders](#missing-folders)<br>
3\. [FilesManifestServer](#filesmanifestserver)<br>
4\. [Platforms](#platforms)<br>
5\. [Limitations](#limitations)
<!-- /toc -->

## Quick start

Extensions are normalized: `png`, `*.PNG` and `.png` all become `.png`. Paths may use any prefix of the [PathPrefixServer](Path-Prefixes); relative paths are relative to `res://`.

**GDScript**
```gdscript
var manifest := FilesManifest.new()
manifest.type_hint = &"Texture2D"
manifest.extensions = PackedStringArray(["png", "webp"])
manifest.folder_paths = PackedStringArray(["res://art/icons", "res://art/portraits"])
manifest.recursive = true
ResourceSaver.save(manifest, "res://data/textures.tres")

var textures := ResourceLoader.load_manifest(manifest)
for path in textures:
	var texture: Texture2D = textures[path]
	print(path, " ", texture.get_size())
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

Godot.Collections.Dictionary textures = ResourceLoader.LoadManifest(manifest);
foreach (var (path, value) in textures)
{
    var texture = value.As<Texture2D>();
    GD.Print(path, " ", texture.GetSize());
}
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

Dictionary textures = ResourceLoader::get_singleton()->load_manifest(manifest);
Array keys = textures.keys();
for (int i = 0; i < keys.size(); i++) {
	Ref<Texture2D> texture = textures[keys[i]];
	UtilityFunctions::print(keys[i], " ", texture->get_size());
}
```

A saved manifest is a normal resource:

```ini
[gd_resource type="FilesManifest" format=3]

[resource]
extensions = PackedStringArray(".tres", ".svg")
folder_paths = PackedStringArray("res://data/items", "res://data/icons")
```

## Reference

| Method | Purpose |
|---|---|
| `ResourceLoader.get_manifest_paths(manifest)` | The paths, without loading. |
| `ResourceLoader.load_manifest(manifest, cache_mode)` | Loads on the calling thread; returns `path -> Resource`. Files that fail print an error and are left out. |
| `ResourceLoader.load_threaded_request_manifest(manifest, use_sub_threads, cache_mode)` | One threaded request per path. Returns `OK` or the first error (other paths are still requested). |

Listing order: files of each folder sorted, folder by folder in the order of `folder_paths`, files of a folder before its subfolders; then `file_paths`; no duplicates. Paths are canonical (lowercase prefix, `/`, `.` and `..` resolved); use them as keys for `load_threaded_get_status()` and `load_threaded_get()`. A file of a folder is taken if a loader recognizes it, its name ends with one of `extensions` (case-insensitive, or `extensions` is empty), and, for a built-in `type_hint`, its type (read from the header) inherits the hint (files whose type cannot be read are kept). Single files in `file_paths` are always included.

### Loading in the background

Each path reports its own status, so a loading screen can show the progress of the whole set.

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

### Missing folders

A folder that does not exist prints an error and is skipped. With `create_missing_folders = true` it is created with its parents instead. Read-only paths (`res://` in an export, read-only custom prefixes) still report an error.

**GDScript**
```gdscript
var saves := FilesManifest.new()
saves.folder_paths = PackedStringArray(["user://saves"])
saves.extensions = PackedStringArray(["tres"])
saves.create_missing_folders = true
var slots := ResourceLoader.load_manifest(saves) # Empty on the first start, user://saves now exists.
```

**C#**
```csharp
var saves = new FilesManifest
{
    FolderPaths = ["user://saves"],
    Extensions = ["tres"],
    CreateMissingFolders = true,
};
Godot.Collections.Dictionary slots = ResourceLoader.LoadManifest(saves);
```

**C++ (GDExtension)**
```cpp
Ref<FilesManifest> saves;
saves.instantiate();
saves->set_folder_paths(PackedStringArray({ "user://saves" }));
saves->set_extensions(PackedStringArray({ "tres" }));
saves->set_create_missing_folders(true);
Dictionary slots = ResourceLoader::get_singleton()->load_manifest(saves);
```

## FilesManifestServer

The server keeps manifests under names. Mods, user content and level editors register a manifest once, edit it, check it, save it and get notified when files appear or disappear. Manifests listed in the project setting `filesystem/manifests/autoload` (name -> path of a `FilesManifest`) are registered on first use. Use the server from the main thread.

**GDScript**
```gdscript
FilesManifestServer.register_manifest("mods", FilesManifest.new())
FilesManifestServer.add_folder("mods", "user://mods")
FilesManifestServer.add_extension("mods", "tres")
var paths := FilesManifestServer.get_file_paths("mods")
FilesManifestServer.save_manifest("mods", "user://mods.tres")

# validate() returns a FilesManifestValidation: valid, error, missing_folders, missing_files, unknown_extensions.
var validation := FilesManifestServer.validate("mods")
if not validation.valid:
	print(validation.missing_folders, validation.unknown_extensions)
	FilesManifestServer.create_missing_folders("mods")

# Watching
FilesManifestServer.file_added.connect(func(name, path): print("added ", path))
FilesManifestServer.file_removed.connect(func(name, path): print("removed ", path))
FilesManifestServer.watch_interval = 0.5
FilesManifestServer.set_watching("mods", true)
```

**C#**
```csharp
FilesManifestServer.RegisterManifest("mods", new FilesManifest());
FilesManifestServer.AddFolder("mods", "user://mods");
FilesManifestServer.AddExtension("mods", "tres");
string[] paths = FilesManifestServer.GetFilePaths("mods");
FilesManifestServer.SaveManifest("mods", "user://mods.tres");

FilesManifestValidation validation = FilesManifestServer.Validate("mods");
if (!validation.Valid)
    FilesManifestServer.CreateMissingFolders("mods");

FilesManifestServer.Singleton.FileAdded += (name, path) => GD.Print("added ", path);
FilesManifestServer.Singleton.FileRemoved += (name, path) => GD.Print("removed ", path);
FilesManifestServer.SetWatching("mods", true);
```

**C++ (GDExtension)**
```cpp
FilesManifestServer *server = FilesManifestServer::get_singleton();
server->register_manifest("mods", memnew(FilesManifest));
server->add_folder("mods", "user://mods");
server->add_extension("mods", "tres");
PackedStringArray paths = server->get_file_paths("mods");

Ref<FilesManifestValidation> validation = server->validate("mods");
if (!validation->is_valid()) {
	server->create_missing_folders("mods");
}

server->connect("file_added", callable_mp(this, &MyNode::_on_file_added));
server->set_watching("mods", true);
```

## Platforms

| Platform | Works | Notes |
|---|---|---|
| Windows | ✔ | |
| Linux | ✔ | Folder and file names are case-sensitive; extensions are compared case-insensitively. |
| macOS | ✔ | `exec://` points into the app bundle. |
| Android, iOS | ✔ | `res://` is read from the APK/PCK and read-only; `create_missing_folders` works outside `res://`, for example `user://`. |
| Web | ✔ | Single-threaded export: `load_threaded_request_manifest()` blocks like `load_manifest()`. Files only in the PCK and `user://` (IndexedDB), no `exec://`. Keep manifests small. |

## Limitations

- **Type filter:** only built-in and GDExtension classes filter. A script class name (`class_name`) in `type_hint` does not filter and is not passed to the loaders.
- **Depth:** recursion stops at 64 folder levels (link-loop protection). Hidden folders are skipped. Paths are sorted per folder, not globally.
- **Watching** polls the folders every `watch_interval` seconds (default 0.5) on the main thread, automatically with a `SceneTree`; with another `MainLoop` call `poll()`. Large folders cost one listing per poll. There are no OS file watchers.
- Measured with 1,000 small `.tres` files in two folders (editor build): listing 3.3 ms, `load_manifest()` 367 ms, threaded loading 180–240 ms.
- Not covered: saving all resources of a manifest, an editor dock.

Classes: [FilesManifest](Class-FilesManifest), [FilesManifestServer](Class-FilesManifestServer), [ResourceLoader](Class-ResourceLoader). See also [Resource-Database](Resource-Database).
Issue: #7, #8
