# Recursive directory listing

`DirAccess.get_files_at()` and `get_directories_at()` return only the names of one folder. Six `DirAccess` methods do the recursive walk in C++ and return full paths, optionally filtered by extension. Paths keep the prefix you passed.

| Instance method | Static method | Returns |
|---|---|---|
| `get_file_paths(recursive, extensions)` | `get_file_paths_at(path, recursive, extensions)` | full paths of files, optionally filtered by extension |
| `get_directory_paths(recursive)` | `get_directory_paths_at(path, recursive)` | full paths of folders |
| `get_file_extensions(recursive)` | `get_file_extensions_at(path, recursive)` | the distinct extensions found, lower case |

<!-- toc -->
**Contents**

1\. [Quick start](#quick-start)<br>
2\. [Hidden files](#hidden-files)<br>
3\. [Exported projects](#exported-projects)<br>
4\. [Platforms](#platforms)<br>
5\. [Limitations](#limitations)
<!-- /toc -->

## Quick start

Extensions ignore case and may have a leading dot: `["png", "WEBP", ".jpg"]` matches `a.PNG`, `b.webp`, `c.jpg`.

**GDScript**
```gdscript
for path in DirAccess.get_file_paths_at("user://saves", true):
	print(path)  # user://saves/slot1/save.json, user://saves/slot2/save.json, ...

var images := DirAccess.get_file_paths_at("user://mods", true, ["png", "webp"])
var folders := DirAccess.get_directory_paths_at("user://mods", true)
var kinds := DirAccess.get_file_extensions_at("user://mods/my_mod", true)  # ["json", "png", "tres"]
```

**C#**
```csharp
foreach (string path in DirAccess.GetFilePathsAt("user://saves", true))
{
    GD.Print(path);
}

string[] images = DirAccess.GetFilePathsAt("user://mods", true, ["png", "webp"]);
string[] folders = DirAccess.GetDirectoryPathsAt("user://mods", true);
string[] kinds = DirAccess.GetFileExtensionsAt("user://mods/my_mod", true);
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/dir_access.hpp>
using namespace godot;

PackedStringArray paths = DirAccess::get_file_paths_at("user://saves", true);
PackedStringArray images = DirAccess::get_file_paths_at("user://mods", true, PackedStringArray({ "png", "webp" }));
PackedStringArray folders = DirAccess::get_directory_paths_at("user://mods", true);
PackedStringArray kinds = DirAccess::get_file_extensions_at("user://mods/my_mod", true);
```

## Hidden files

The static `*_at()` methods skip hidden files and folders. To include them, open the folder and set `include_hidden`; the instance methods list the folder the `DirAccess` is in.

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

In an exported game `res://` is the PCK and the methods return the entries as stored, like `get_files()`: imported resources appear as `icon.svg.import`, converted ones as `scene.tscn.remap`. So `get_file_paths_at("res://textures", true, ["png"])` finds nothing in an export. Strip the suffix before `load()`, or use `ResourceLoader.list_directory()`. Data files exported as they are (JSON, text) work the same in editor and export.

## Platforms

| Platform | Works | Notes |
|---|---|---|
| Windows | ✔ | Junctions and symbolic links to folders are listed, not followed. |
| Linux, macOS, iOS | ✔ | Hidden means the name starts with a dot. |
| Android | ✔ | `res://` is read from the package, `user://` from the app folder. |
| Web | ✔ | `res://` from the PCK, `user://` from IndexedDB. Single-threaded: a large tree blocks the frame. |

## Limitations

- No glob patterns, no sorting options (always sorted by full path, like `get_files()`: `a/b.png` before `a/b/c.png`), no file watching.
- Symbolic links to folders are returned by `get_directory_paths*()` but never entered; files behind a link are not listed.
- A subfolder that can't be read is skipped with a warning; if the start folder can't be opened the methods print an error and return an empty array.
- Speed: 10,000 files in 500 folders under `user://` (Windows, NTFS): `get_file_paths_at(path, true)` about 260 ms, a recursive `get_files_at()` loop about 455 ms (GDScript and C#). The OS dominates, so the saving is about 40 %. Extension filtering costs nothing extra. Cache the result or use a worker thread (not on the Web).

Classes: [DirAccess](Class-DirAccess).
Issue: #39
