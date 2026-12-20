# File manifests

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#7](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/7) [#8](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/8) [!55](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/55) [!59](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/59)

Load all item definitions of a folder, all icons of a mod or all save slots with one call. A `FilesManifest` describes a set of files as data (folders, extensions, single files, a type), and `ResourceLoader` lists or loads everything it describes, in the editor and in an exported game alike. `FilesManifestServer` keeps manifests under names and reports when files appear or disappear.

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Load all textures of two folders](#load-all-textures-of-two-folders)<br>
3\. [Order](#order)<br>
4\. [Show a loading bar for a manifest](#show-a-loading-bar-for-a-manifest)<br>
5\. [List save slots and create the folder on the first start](#list-save-slots-and-create-the-folder-on-the-first-start)<br>
6\. [React when a player drops a file into the mods folder](#react-when-a-player-drops-a-file-into-the-mods-folder)<br>
7\. [Load manifests at startup](#load-manifests-at-startup)<br>
8\. [Further](#further)<br>
&emsp;8.1\. [Reference](#reference)<br>
&emsp;8.2\. [Platforms](#platforms)<br>
&emsp;8.3\. [Limitations](#limitations)
<!-- /toc -->

## How it works

A manifest has `folder_paths` (optionally `recursive`), `file_paths`, `extensions` and a `type_hint`. Folders are listed with `ResourceLoader.list_directory()`, which hides `.import` and `.remap` files and returns the original names, so a manifest of `res://` folders finds the same files after export. The result has a defined [order](#order): folders first, then single files, without duplicates. A file is taken when a loader recognizes it, its extension matches and, for a built-in `type_hint`, its type inherits the hint. Paths may use any [path prefix](Path-Prefixes). A manifest is a resource: edit it in the Inspector and save it as `.tres`.

Full API: [FilesManifest](Class-FilesManifest), [FilesManifestServer](Class-FilesManifestServer), [FilesManifestValidation](Class-FilesManifestValidation), [ResourceLoader](Class-ResourceLoader).


A manifest is a resource, so it can also be saved as a `.tres` and edited in the Inspector: folders, files, extensions and type hint.

![Inspector of a FilesManifest with type hint, extensions, folder paths and Recursive](images/File-Manifests/insp-files-manifest.png)

## Load all textures of two folders

**GDScript**
```gdscript
var manifest := FilesManifest.new()
manifest.type_hint = &"Texture2D"
manifest.extensions = PackedStringArray(["png", "webp"])
manifest.folder_paths = PackedStringArray(["res://art/icons", "res://art/portraits"])
manifest.recursive = true

var textures := ResourceLoader.load_manifest(manifest) # path -> resource
for path in textures:
	print(path, " ", (textures[path] as Texture2D).get_size())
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

Godot.Collections.Dictionary textures = ResourceLoader.LoadManifest(manifest);
foreach (var (path, value) in textures)
{
    GD.Print(path, " ", value.As<Texture2D>().GetSize());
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

Dictionary textures = ResourceLoader::get_singleton()->load_manifest(manifest);
Array paths = textures.keys();
for (int i = 0; i < paths.size(); i++) {
	Ref<Texture2D> texture = textures[paths[i]];
	UtilityFunctions::print(paths[i], " ", texture->get_size());
}
```

Extensions may be written as `png`, `.png` or `*.PNG`; they are stored as `.png`. A manifest saved as `.tres` is a normal resource file, for example one for item definitions and icons:

```ini
[gd_resource type="FilesManifest" format=3]

[resource]
extensions = PackedStringArray(".tres", ".svg")
folder_paths = PackedStringArray("res://data/items", "res://data/icons")
```

## Order

The order of the paths is the load order, so data that is layered (later files override earlier ones, like translation catalogs or mod overrides) can rely on it:

1. First the folders, in the order of `folder_paths`. The files of one folder (with its subfolders if `recursive`) are sorted by path.
2. Then the single files, in the order of `file_paths`.
3. A path that appears again keeps its first position.

`get_manifest_paths()`, `load_manifest()` (its `Dictionary` keeps the order) and `FilesManifestServer.get_file_paths()` all return this order.

A `*` in a folder path matches one folder level: `user://mods/*/translations` takes the `translations` folder of every mod, in the order of the mod folder names. Patterns inside a segment (`mod_*`) and `?` work too. Mods without a `translations` folder are skipped, and an empty `mods` folder is not an error; only a missing `user://mods` is (or it is created with `create_missing_folders`). Wildcards work with every [path prefix](Path-Prefixes).

**GDScript**
```gdscript
var translations := FilesManifest.new()
# Base game first, then every mod in name order: mods override the base game.
translations.folder_paths = PackedStringArray(["res://translations", "user://mods/*/translations"])
# A patch file last: it overrides everything.
translations.file_paths = PackedStringArray(["user://patch/fixes.tres"])
for path in ResourceLoader.get_manifest_paths(translations):
	print(path) # in load order
```

**C#**
```csharp
var translations = new FilesManifest
{
    // Base game first, then every mod in name order: mods override the base game.
    FolderPaths = ["res://translations", "user://mods/*/translations"],
    // A patch file last: it overrides everything.
    FilePaths = ["user://patch/fixes.tres"],
};
foreach (string path in ResourceLoader.GetManifestPaths(translations))
{
    GD.Print(path); // in load order
}
```

**C++ (GDExtension)**
```cpp
Ref<FilesManifest> translations;
translations.instantiate();
// Base game first, then every mod in name order: mods override the base game.
translations->set_folder_paths(PackedStringArray({ "res://translations", "user://mods/*/translations" }));
// A patch file last: it overrides everything.
translations->set_file_paths(PackedStringArray({ "user://patch/fixes.tres" }));
for (const String &path : ResourceLoader::get_singleton()->get_manifest_paths(translations)) {
	UtilityFunctions::print(path); // in load order
}
```

In the Inspector, `folder_paths` and `file_paths` have one row per path: a path field, a browse button, ▲/▼ to move the entry within its list, ✕ to remove it, and `+ Folder…`/`+ File…` below the list. Every change can be undone. The collapsible **Preview** at the bottom lists the resolved files in load order (extension and type filter applied) with their count, and the entries that resolve to nothing.

The path rows: a wildcard folder entry, ▲/▼ to reorder and ✕ to remove, with an entry that points to a missing folder and a missing file.

![Folder Paths and File Paths of a FilesManifest with a wildcard folder and the move up, move down and remove buttons](images/File-Manifests/insp-files-manifest-order.png)

The open Preview: the entries that resolve to nothing, then the files in load order.

![Preview of a FilesManifest: two entries resolve to nothing, five files listed in load order](images/File-Manifests/insp-files-manifest-preview.png)

## Show a loading bar for a manifest

`load_threaded_request_manifest()` requests every file; each path then reports its own progress.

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
		set_process(false)
		start_level()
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
        SetProcess(false);
        StartLevel();
    }
}
```

**C++ (GDExtension)**
```cpp
void LoadingScreen::_ready() {
	paths = ResourceLoader::get_singleton()->get_manifest_paths(manifest);
	ResourceLoader::get_singleton()->load_threaded_request_manifest(manifest);
}

void LoadingScreen::_process(double p_delta) {
	double total = 0.0;
	int done = 0;
	for (const String &path : paths) {
		Array progress;
		if (ResourceLoader::get_singleton()->load_threaded_get_status(path, progress) != ResourceLoader::THREAD_LOAD_IN_PROGRESS) {
			done++;
		}
		total += double(progress[0]);
	}
	progress_bar->set_value(total / paths.size() * 100.0);
	if (done == paths.size()) {
		set_process(false);
		start_level();
	}
}
```

Collect each resource with `load_threaded_get(path)`; the paths of `get_manifest_paths()` are the keys.

## List save slots and create the folder on the first start

A missing folder prints an error and is skipped. With `create_missing_folders`, it is created instead.

**GDScript**
```gdscript
var saves := FilesManifest.new()
saves.folder_paths = PackedStringArray(["user://saves"])
saves.extensions = PackedStringArray(["tres"])
saves.create_missing_folders = true
var slots := ResourceLoader.get_manifest_paths(saves) # empty on the first start
```

**C#**
```csharp
var saves = new FilesManifest
{
    FolderPaths = ["user://saves"],
    Extensions = ["tres"],
    CreateMissingFolders = true,
};
string[] slots = ResourceLoader.GetManifestPaths(saves);
```

**C++ (GDExtension)**
```cpp
Ref<FilesManifest> saves;
saves.instantiate();
saves->set_folder_paths(PackedStringArray({ "user://saves" }));
saves->set_extensions(PackedStringArray({ "tres" }));
saves->set_create_missing_folders(true);
PackedStringArray slots = ResourceLoader::get_singleton()->get_manifest_paths(saves);
```

## React when a player drops a file into the mods folder

Register the manifest under a name on `FilesManifestServer` and turn on watching. The server compares the folders every `watch_interval` seconds (0.5 by default) and emits `file_added` and `file_removed`.

**GDScript**
```gdscript
func _ready() -> void:
	var mods := FilesManifest.new()
	mods.folder_paths = PackedStringArray(["user://mods"])
	mods.extensions = PackedStringArray(["tres"])
	mods.create_missing_folders = true
	FilesManifestServer.register_manifest("mods", mods)
	FilesManifestServer.file_added.connect(_on_mod_file_added)
	FilesManifestServer.set_watching("mods", true)

func _on_mod_file_added(manifest_name: String, path: String) -> void:
	print("New mod file: ", path)
```

**C#**
```csharp
public override void _Ready()
{
    var mods = new FilesManifest
    {
        FolderPaths = ["user://mods"],
        Extensions = ["tres"],
        CreateMissingFolders = true,
    };
    FilesManifestServer.RegisterManifest("mods", mods);
    FilesManifestServer.Singleton.FileAdded += (manifestName, path) => GD.Print("New mod file: ", path);
    FilesManifestServer.SetWatching("mods", true);
}
```

**C++ (GDExtension)**
```cpp
FilesManifestServer *server = FilesManifestServer::get_singleton();
server->register_manifest("mods", mods);
server->connect("file_added", callable_mp(this, &ModBrowser::on_mod_file_added));
server->set_watching("mods", true);
```

`validate("mods")` returns a `FilesManifestValidation` with the missing folders and files and unknown extensions, for example to show a warning in a mod browser.

## Load manifests at startup

List manifests in the project setting `filesystem/manifests/autoload` (name to path of a `FilesManifest` resource). They are registered on first use of the server, so `FilesManifestServer.get_file_paths("items")` works without any setup code.

## Further

### Reference

| Call | Does |
|---|---|
| `ResourceLoader.load_manifest(manifest)` | `Dictionary` of path to resource. |
| `ResourceLoader.get_manifest_paths(manifest)` | Matching paths only. |
| `ResourceLoader.load_threaded_request_manifest(manifest)` | Background loading, one request per path. |
| `FilesManifestServer.register_manifest(name, manifest)` | Keeps a manifest under a name; `get_file_paths(name)`, `validate(name)`, `set_watching(name, on)`. |
| `file_added, file_removed, manifest_changed` | Signals of the server while watching. |

### Platforms

All platforms. Wildcard folders work wherever folders can be listed: the file system on desktop and mobile, `user://` on the Web, and `res://` inside an exported PCK or APK. On Android and iOS, `res://` is read-only, so `create_missing_folders` works only outside it (for example in `user://`). On the Web, files come from the PCK and `user://`, and `load_threaded_request_manifest()` blocks like `load_manifest()`.

### Limitations

- `type_hint` filters only by built-in and GDExtension classes; a `class_name` doesn't filter.
- Recursion stops after 64 folder levels; hidden folders are skipped.
- Watching polls on the main thread (by itself with a `SceneTree`, otherwise call `poll()`); large folders cost one listing per poll. There are no OS file watchers.
- Measured with 1,000 small `.tres` files: listing 3.3 ms, `load_manifest()` 367 ms, threaded loading about 200 ms.
- Test project: [`file-manifests`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/file-manifests)

Issues: #7, #8, #354
