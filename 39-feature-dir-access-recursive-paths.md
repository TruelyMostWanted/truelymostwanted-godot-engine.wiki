# Listing file and folder paths recursively

<!-- toc -->
**Contents**

1\. [Introduction](#introduction)<br>
2\. [References](#references)<br>
3\. [What is not covered](#what-is-not-covered)<br>
4\. [Listing files recursively](#listing-files-recursively)<br>
5\. [Filtering by extension](#filtering-by-extension)<br>
6\. [Listing folders and extensions](#listing-folders-and-extensions)<br>
7\. [Hidden files and the instance methods](#hidden-files-and-the-instance-methods)<br>
8\. [Exported projects](#exported-projects)<br>
9\. [Limitations](#limitations)
<!-- /toc -->

## Introduction

`DirAccess.get_files_at()` and `DirAccess.get_directories_at()` return only the names in one folder. Mod loaders, asset browsers and manifest discovery need the full paths of everything below a folder, often only files with certain extensions. Until now, every project had to write the same recursive `get_files_at()`/`get_directories_at()` loop, which makes one call into the engine per folder and converts every name again.

This engine adds six methods to `DirAccess` that do the walk in C++:

| Instance method | Static method | Returns |
|---|---|---|
| `get_file_paths(recursive, extensions)` | `get_file_paths_at(path, recursive, extensions)` | full paths of files, optionally filtered by extension |
| `get_directory_paths(recursive)` | `get_directory_paths_at(path, recursive)` | full paths of folders |
| `get_file_extensions(recursive)` | `get_file_extensions_at(path, recursive)` | the distinct extensions found, lower case |

## References

- [Class-DirAccess](Class-DirAccess)
- Issue: [#39](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/39)
- Checks: [`39-feature-dir-access-recursive-paths/`](https://github.com/TruelyMostWanted/godot-custom-build-project/tree/main/godot-project/39-feature-dir-access-recursive-paths) in godot-custom-build-project

## What is not covered

- No glob patterns (`*.png`, `**/icons/*`) and no sorting options. The result is always sorted by path.
- No mapping of exported resources: in an exported game, `res://` returns the raw PCK entries (`*.import`, `*.remap`), see [Exported projects](#exported-projects).
- No file watching.

## Listing files recursively

Pass `true` as `recursive` to include all subfolders. The paths start with the path you passed, so they keep its prefix.

**GDScript**
```gdscript
for path in DirAccess.get_file_paths_at("user://saves", true):
	print(path)  # user://saves/slot1/save.json, user://saves/slot2/save.json, ...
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
#include <godot_cpp/classes/dir_access.hpp>
#include <godot_cpp/variant/utility_functions.hpp>

using namespace godot;

PackedStringArray paths = DirAccess::get_file_paths_at("user://saves", true);
for (const String &path : paths) {
	UtilityFunctions::print(path);
}
```

## Filtering by extension

The third argument is a list of extensions. Case is ignored and a leading dot is allowed, so `["png", "WEBP", ".jpg"]` matches `a.PNG`, `b.webp` and `c.jpg`.

**GDScript**
```gdscript
var images := DirAccess.get_file_paths_at("user://mods", true, ["png", "webp"])
```

**C#**
```csharp
string[] images = DirAccess.GetFilePathsAt("user://mods", true, ["png", "webp"]);
```

**C++ (GDExtension)**
```cpp
PackedStringArray images = DirAccess::get_file_paths_at("user://mods", true, PackedStringArray({ "png", "webp" }));
```

## Listing folders and extensions

`get_directory_paths_at()` returns the folders, `get_file_extensions_at()` tells which kinds of files exist, for example to decide which importers or loaders a mod needs.

**GDScript**
```gdscript
var folders := DirAccess.get_directory_paths_at("user://mods", true)
var kinds := DirAccess.get_file_extensions_at("user://mods/my_mod", true)  # ["json", "png", "tres"]
```

**C#**
```csharp
string[] folders = DirAccess.GetDirectoryPathsAt("user://mods", true);
string[] kinds = DirAccess.GetFileExtensionsAt("user://mods/my_mod", true);
```

**C++ (GDExtension)**
```cpp
PackedStringArray folders = DirAccess::get_directory_paths_at("user://mods", true);
PackedStringArray kinds = DirAccess::get_file_extensions_at("user://mods/my_mod", true);
```

## Hidden files and the instance methods

The static `*_at()` methods skip hidden files and folders, like `get_files_at()`. To include them, open the folder and set `include_hidden`; the instance methods list the folder the `DirAccess` is in.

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

## Exported projects

In the editor, `res://` is the project folder. In an exported game, `res://` is the PCK, and the methods return the entries as they are stored there, exactly like `get_files()`:

- Imported resources (textures, audio, models) appear as `icon.svg.import`, not as `icon.svg`.
- Resources converted on export appear as `scene.tscn.remap`.

So `get_file_paths_at("res://textures", true, ["png"])` finds nothing in an exported game, while `["import"]` finds the import files. To load such files, strip the `.import`/`.remap` suffix before calling `load()`, or use `ResourceLoader.list_directory()`, which maps the entries of one folder to loadable paths. For your own data files (JSON, text) that are exported as they are, the methods work the same in the editor and in the export.

## Limitations

| Platform | Works | Notes |
|---|---|---|
| Windows | ✔ | Junctions and symbolic links to folders are listed, but not followed. |
| Linux | ✔ | Hidden means the name starts with a dot. |
| macOS | ✔ | Same as Linux. |
| Android | ✔ | `res://` is read from the exported package, `user://` from the app folder. |
| iOS | ✔ | Same as macOS. |
| Web | ✔ | `res://` from the PCK, `user://` from IndexedDB. The export is single-threaded: the whole tree is read in one call and a large tree blocks the frame. |

- **Speed:** with 10,000 files in 500 folders under `user://` on a desktop PC (Windows, NTFS), `get_file_paths_at(path, true)` took about 260 ms, a recursive loop with `get_files_at()`/`get_directories_at()` about 455 ms in GDScript and in C#. Most of the time is spent by the operating system reading the folders, so the methods save about 40 %, not more. Filtering by extension costs nothing extra. Don't call them every frame; cache the result or run them on a worker thread (not on the Web).
- **Order:** the result is sorted by the full path, with the same rule as `get_files()`. `a/b.png` comes before `a/b/c.png`.
- **Links:** symbolic links (and Windows junctions) to folders are returned by `get_directory_paths*()`, but never entered, so a link can't cause an endless loop. Files behind a link are not listed.
- **Unreadable folders:** a subfolder that can't be read is skipped with a warning; the rest is still returned. If the start folder can't be opened, the methods print an error and return an empty array.
- **`res://` in exports:** raw PCK entries, see [Exported projects](#exported-projects).
