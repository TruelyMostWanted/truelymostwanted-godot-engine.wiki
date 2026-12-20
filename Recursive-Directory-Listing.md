# Recursive directory listing

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#39](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/39) [!44](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/44)

List every file below a folder with one call, for example all save games, all images of a mod or all subfolders of a level pack. `DirAccess` walks the tree in C++ and returns full paths, optionally filtered by extension.

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [List all files below a folder](#list-all-files-below-a-folder)<br>
3\. [Find the images of a mod](#find-the-images-of-a-mod)<br>
4\. [Include hidden files](#include-hidden-files)<br>
5\. [List files in an exported game](#list-files-in-an-exported-game)<br>
6\. [Reference](#reference)<br>
7\. [Further](#further)<br>
&emsp;7.1\. [Platforms](#platforms)<br>
&emsp;7.2\. [Limitations](#limitations)<br>
&emsp;7.3\. [Related](#related)
<!-- /toc -->

## How it works

`get_file_paths_at()`, `get_directory_paths_at()` and `get_file_extensions_at()` are static and take the folder, `recursive` and an optional extension filter; the same methods without `_at` work on an open `DirAccess`. Paths keep the prefix you passed (`user://`, `res://` or a [path prefix](Path-Prefixes)) and are sorted by full path. Extensions ignore case and may have a leading dot.

Full API: [DirAccess](Class-DirAccess).

## List all files below a folder

**GDScript**
```gdscript
for path in DirAccess.get_file_paths_at("user://saves", true):
	print(path)
```

**C#**
```csharp
foreach (string path in DirAccess.GetFilePathsAt("user://saves", true))
{
    GD.Print(path);
}
```

**C++ (GDExtension)**
```cpp
for (const String &path : DirAccess::get_file_paths_at("user://saves", true)) {
	UtilityFunctions::print(path);
}
```

`get_directory_paths_at("user://saves", true)` lists the folders the same way.

![Editor Output panel: recursive file list of user://saves, folder list, PNG and WebP images of a mod, list of extensions](images/Recursive-Directory-Listing/listing-output.png)

## Find the images of a mod

**GDScript**
```gdscript
var images := DirAccess.get_file_paths_at("user://mods/my_mod", true, ["png", "webp"])
var kinds := DirAccess.get_file_extensions_at("user://mods/my_mod", true) # for example ["json", "png", "tres"]
```

**C#**
```csharp
string[] images = DirAccess.GetFilePathsAt("user://mods/my_mod", true, ["png", "webp"]);
string[] kinds = DirAccess.GetFileExtensionsAt("user://mods/my_mod", true);
```

**C++ (GDExtension)**
```cpp
PackedStringArray images = DirAccess::get_file_paths_at("user://mods/my_mod", true, PackedStringArray({ "png", "webp" }));
PackedStringArray kinds = DirAccess::get_file_extensions_at("user://mods/my_mod", true);
```

## Include hidden files

The static methods skip hidden files and folders. Open the folder and set `include_hidden` to list them too.

**GDScript**
```gdscript
var dir := DirAccess.open("user://config")
dir.include_hidden = true
var all_files := dir.get_file_paths(true)
```

**C#**
```csharp
using DirAccess dir = DirAccess.Open("user://config");
dir.IncludeHidden = true;
string[] allFiles = dir.GetFilePaths(true);
```

**C++ (GDExtension)**
```cpp
Ref<DirAccess> dir = DirAccess::open("user://config");
dir->set_include_hidden(true);
PackedStringArray all_files = dir->get_file_paths(true);
```

## List files in an exported game

In an export, `res://` is the PCK, and the listing shows its entries as stored: `icon.svg.import`, `level.tscn.remap`. So `get_file_paths_at("res://textures", true, ["png"])` finds nothing there. To list loadable resources in `res://`, use `ResourceLoader.list_directory()` or a [file manifest](File-Manifests). Files exported as they are (JSON, text) list the same in the editor and in the export.

## Reference

| Call | Does |
|---|---|
| `DirAccess.get_file_paths_at(dir, recursive, extensions)` | Static: full file paths. |
| `DirAccess.get_directory_paths_at(dir, recursive)` | Static: full folder paths. |
| `DirAccess.get_file_extensions_at(dir, recursive)` | Static: the extensions found. |
| `get_file_paths(recursive, extensions)` | Same on an open `DirAccess`; honors `include_hidden`. |

## Further

### Platforms

All platforms. Symbolic links and junctions to folders are listed but not entered. On the Web, `res://` comes from the PCK and `user://` from IndexedDB; a large tree blocks the frame in the single-threaded export.

### Limitations

- No glob patterns, no other sort order, no file watching.
- A subfolder that can't be read is skipped with a warning; when the start folder can't be opened, the result is empty and an error is printed.
- The OS takes most of the time: 10,000 files in 500 folders took about 260 ms, against about 455 ms for a loop over `get_files_at()`. Cache the result or use a thread (not on the Web).

### Related

- [Path Prefixes](Path-Prefixes), [File Manifests](File-Manifests).

Issue: #39
