# Path prefixes and safe path resolution

<!-- toc -->
**Contents**

1\. [Introduction](#introduction)<br>
2\. [References](#references)<br>
3\. [What is not covered](#what-is-not-covered)<br>
4\. [Writing next to the executable](#writing-next-to-the-executable)<br>
5\. [Registering a prefix for a folder](#registering-a-prefix-for-a-folder)<br>
6\. [Registering a prefix with logic](#registering-a-prefix-with-logic)<br>
7\. [Registering a prefix per platform](#registering-a-prefix-per-platform)<br>
8\. [Default prefixes](#default-prefixes)<br>
9\. [Resolving a path](#resolving-a-path)<br>
10\. [Turning a global path back into a prefixed path](#turning-a-global-path-back-into-a-prefixed-path)<br>
11\. [Checking untrusted paths](#checking-untrusted-paths)<br>
12\. [Limitations](#limitations)
<!-- /toc -->

## Introduction

Godot knows four path prefixes: `res://`, `user://`, `uid://` and `pipe://`. Everything else, such as files next to the executable (mods, portable settings, logs) or in the OS folders for data, config, cache and temp, needs absolute paths that differ between editor, export and platform. And every project that accepts paths from players, mods or a network API writes its own checks against path traversal (`user://saves/../../`).

`PathPrefixServer` is a singleton with a table of path prefixes. Each prefix is resolved by logic, a `PathPrefix` object or a `Callable`, so a prefix can mean a different folder on each platform. `FileAccess`, `DirAccess`, `ResourceLoader`, `ResourceSaver` and `ProjectSettings.globalize_path()` resolve every registered prefix.

- **Engine prefixes** are registered first and are locked: `res://`, `user://`, `uid://`, `pipe://` and the new `exec://` (folder of the executable; the project folder in the editor).
- **Default prefixes** `appdata://`, `config://`, `cache://` and `temp://` are registered at startup for the OS folders. They can be replaced, removed or turned off.
- **Your own prefixes** (`mods://`, `levels://`, …) are one line, for all platforms or per platform.
- `resolve()` returns a `PathInfo` with every form of a path; `resolve_safe()` does the same for untrusted paths.

## References

- [Class-PathPrefixServer](Class-PathPrefixServer)
- [Class-PathPrefix](Class-PathPrefix)
- [Class-PathInfo](Class-PathInfo)
- Issue: [#3](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3)
- Checks: [`03-feature-path-prefix-server/`](https://github.com/TruelyMostWanted/godot-custom-build-project/tree/main/godot-project/03-feature-path-prefix-server) in godot-custom-build-project

## What is not covered

- What `res://`, `user://`, `uid://` and `pipe://` resolve to does not change.
- `ProjectSettings.localize_path()` does not map OS paths to the new prefixes, so that existing projects keep their behavior. Use `PathPrefixServer.localize()` or `resolve()`.
- No editor UI (FileSystem dock, file dialogs) for custom prefixes.
- No network or URL schemes (`http://`, `file://` are reserved names).

## Writing next to the executable

`exec://` is the folder of the executable in an exported project and the project folder in the editor. On macOS it is the folder that contains `Foo.app`. It is not available on Android, iOS and the Web.

**GDScript**
```gdscript
var log_file := FileAccess.open("exec://logs/session.txt", FileAccess.WRITE)
if PathPrefixServer.is_prefix_available("exec://"):
	print(PathPrefixServer.globalize("exec://mods"))
```

**C#**
```csharp
using var logFile = FileAccess.Open("exec://logs/session.txt", FileAccess.ModeFlags.Write);
if (PathPrefixServer.IsPrefixAvailable("exec://"))
{
    GD.Print(PathPrefixServer.Globalize("exec://mods"));
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/file_access.hpp>
#include <godot_cpp/classes/path_prefix_server.hpp>

Ref<FileAccess> log_file = FileAccess::open("exec://logs/session.txt", FileAccess::WRITE);
if (PathPrefixServer::get_singleton()->is_prefix_available("exec://")) {
	UtilityFunctions::print(PathPrefixServer::get_singleton()->globalize("exec://mods"));
}
```

## Registering a prefix for a folder

`register_prefix_folder()` maps a prefix to a folder. The folder may itself use a prefix; it is resolved on every call.

**GDScript**
```gdscript
PathPrefixServer.register_prefix_folder("mods://", "exec://mods")
var mods := DirAccess.open("mods://")
```

**C#**
```csharp
PathPrefixServer.RegisterPrefixFolder("mods://", "exec://mods");
using var mods = DirAccess.Open("mods://");
```

**C++ (GDExtension)**
```cpp
PathPrefixServer::get_singleton()->register_prefix_folder("mods://", "exec://mods");
Ref<DirAccess> mods = DirAccess::open("mods://");
```

Prefix names consist of lowercase letters, digits and `_`, followed by `://`. `http`, `https`, `file`, `ws`, `wss`, `ftp` and `data` are reserved.

## Registering a prefix with logic

For anything that is not one folder, use callables or a `PathPrefix` subclass. `_globalize()` receives the canonical prefixed path (`mods://a/b.txt`) and returns the real path; it may return a path with another prefix (`user://…`), which is resolved as well. `_localize()` is optional and maps a real path back.

The logic is called from any thread (for example from `ResourceLoader` threads). It must be thread-safe and must not touch the scene tree. The server does not hold its lock while it calls the logic.

**GDScript**
```gdscript
PathPrefixServer.register_prefix_callable("mods://",
		func(path: String) -> String: return "user://mods/" + path.trim_prefix("mods://"))

# Or as a class:
class_name LevelsPrefix
extends PathPrefix

func _globalize(path: String) -> String:
	return "user://levels/" + path.trim_prefix("levels://")
```

**C#**
```csharp
public partial class LevelsPrefix : PathPrefix
{
    public override string _Globalize(string path)
    {
        return "user://levels/" + path.TrimPrefix("levels://");
    }
}

PathPrefixServer.RegisterPrefix("levels://", new LevelsPrefix());
```

**C++ (GDExtension)**
```cpp
class LevelsPrefix : public PathPrefix {
	GDCLASS(LevelsPrefix, PathPrefix);

protected:
	static void _bind_methods() {}

public:
	String _globalize(const String &p_path) const override {
		return "user://levels/" + p_path.trim_prefix("levels://");
	}
};

// After GDREGISTER_CLASS(LevelsPrefix):
PathPrefixServer::get_singleton()->register_prefix("levels://", memnew(LevelsPrefix));
```

## Registering a prefix per platform

`platforms` are feature tags (`OS.has_feature()`). Empty means all platforms. A registration for named platforms that match wins over one for all platforms. Without a matching registration the prefix exists but is not available.

**GDScript**
```gdscript
PathPrefixServer.register_prefix_folder("saves://", "user://saves")
PathPrefixServer.register_prefix_folder("saves://", "exec://saves", ["windows", "linux"])
```

**C#**
```csharp
PathPrefixServer.RegisterPrefixFolder("saves://", "user://saves");
PathPrefixServer.RegisterPrefixFolder("saves://", "exec://saves", ["windows", "linux"]);
```

**C++ (GDExtension)**
```cpp
PathPrefixServer *server = PathPrefixServer::get_singleton();
server->register_prefix_folder("saves://", "user://saves");
server->register_prefix_folder("saves://", "exec://saves", PackedStringArray({ "windows", "linux" }));
```

## Default prefixes

With the project setting `filesystem/path_prefixes/defaults` (on by default, restart required), `appdata://`, `config://`, `cache://` and `temp://` map to `OS.get_data_dir()`, `get_config_dir()`, `get_cache_dir()` and `get_temp_dir()`. On the Web only `temp://` is registered, because the other folders are not persistent there. Replace one with `register_prefix()` or remove it with `unregister_prefix()`. Ready-made logic: `create_os_path_logic()`, `create_system_dir_logic()`, `create_folder_logic()`.

**GDScript**
```gdscript
PathPrefixServer.register_prefix("pictures://", PathPrefixServer.create_system_dir_logic(OS.SYSTEM_DIR_PICTURES))
```

**C#**
```csharp
PathPrefixServer.RegisterPrefix("pictures://", PathPrefixServer.CreateSystemDirLogic(OS.SystemDir.Pictures));
```

**C++ (GDExtension)**
```cpp
PathPrefixServer::get_singleton()->register_prefix("pictures://", PathPrefixServer::get_singleton()->create_system_dir_logic(OS::SYSTEM_DIR_PICTURES));
```

## Resolving a path

`resolve()` accepts a prefixed path, an OS path below a known prefix, or a path relative to `res://`. It normalizes separators, the case of the prefix and `.`/`..` segments. An unknown prefix gives an invalid `PathInfo` instead of the unchanged input.

**GDScript**
```gdscript
var info := PathPrefixServer.resolve("USER://saves\\a.json")
print(info.local_path)    # user://saves/a.json
print(info.relative_path) # saves/a.json
print(info.global_path)   # .../app_userdata/<project>/saves/a.json
```

**C#**
```csharp
PathInfo info = PathPrefixServer.Resolve("USER://saves\\a.json");
GD.Print(info.LocalPath);    // user://saves/a.json
GD.Print(info.RelativePath); // saves/a.json
GD.Print(info.GlobalPath);
```

**C++ (GDExtension)**
```cpp
Ref<PathInfo> info = PathPrefixServer::get_singleton()->resolve("USER://saves\\a.json");
UtilityFunctions::print(info->get_local_path());
```

## Turning a global path back into a prefixed path

`localize()` is the reverse of `globalize()`: it takes an OS path and returns the prefixed path for it. Every registered prefix that is a folder (`register_prefix_folder()`, the default prefixes, `exec://`, and callables or `PathPrefix` subclasses that implement `_localize()`) is checked. The prefix with the deepest folder wins; on a tie the earlier registration wins. If no prefix contains the path, the result is empty. `resolve()` does the same for an absolute OS path and fills `local_path`, `prefix` and `relative_path` of the returned `PathInfo`.

**GDScript**
```gdscript
var global_path := PathPrefixServer.globalize("appdata://saves/slot_1.json")
var local_path := PathPrefixServer.localize(global_path)  # "appdata://saves/slot_1.json"

var info := PathPrefixServer.resolve(global_path)
print(info.prefix, " ", info.relative_path)  # "appdata:// saves/slot_1.json"
```

**C#**
```csharp
string globalPath = PathPrefixServer.Globalize("appdata://saves/slot_1.json");
string localPath = PathPrefixServer.Localize(globalPath); // "appdata://saves/slot_1.json"

PathInfo info = PathPrefixServer.Resolve(globalPath);
GD.Print(info.Prefix, " ", info.RelativePath); // "appdata:// saves/slot_1.json"
```

**C++ (GDExtension)**
```cpp
PathPrefixServer *server = PathPrefixServer::get_singleton();
String global_path = server->globalize("appdata://saves/slot_1.json");
String local_path = server->localize(global_path); // "appdata://saves/slot_1.json"

Ref<PathInfo> info = server->resolve(global_path);
UtilityFunctions::print(info->get_prefix(), " ", info->get_relative_path());
```

A prefix registered with callables can be reversed only if it gets a `localize` callable (the fourth argument of `register_prefix_callable()`); a `PathPrefix` subclass implements `_localize()`. Prefixes without it are skipped. Files inside a PCK have no OS path, so there is nothing to reverse for them.

## Checking untrusted paths

`resolve_safe()` rejects `..` segments, paths without a prefix (including absolute OS paths), unknown or unavailable prefixes and paths outside `allowed_roots` with `ERR_FILE_BAD_PATH`, and read-only paths for writing with `ERR_FILE_NO_PERMISSION`.

**GDScript**
```gdscript
var info := PathPrefixServer.resolve_safe(path_from_player, true, ["user://saves/"])
if not info.valid:
	push_error(info.error_message)
	return
var file := FileAccess.open(info.local_path, FileAccess.WRITE)
```

**C#**
```csharp
PathInfo info = PathPrefixServer.ResolveSafe(pathFromPlayer, true, ["user://saves/"]);
if (!info.Valid)
{
    GD.PushError(info.ErrorMessage);
    return;
}
using var file = FileAccess.Open(info.LocalPath, FileAccess.ModeFlags.Write);
```

**C++ (GDExtension)**
```cpp
Ref<PathInfo> info = PathPrefixServer::get_singleton()->resolve_safe(path_from_player, true, PackedStringArray({ "user://saves/" }));
if (!info->is_valid()) {
	UtilityFunctions::push_error(info->get_error_message());
	return;
}
```

## Limitations

| Platform | `exec://` | Default prefixes | `pipe://` | Notes |
|---|---|---|---|---|
| Windows | folder of the `.exe` | all four | yes | case-insensitive `localize()` |
| Linux | folder of the executable | all four | yes | case-sensitive |
| macOS | folder that contains `Foo.app` | all four | yes | case-insensitive `localize()` |
| Android | not available | all four (app-internal folders) | yes | |
| iOS | not available | all four (app sandbox) | yes | |
| Web | not available | `temp://` only | not available | `user://` is the only persistent folder; `global_path` is a path in the browser file system |

- In the editor `exec://` and `res://` are the same folder: `localize()` returns `res://` for it (the earlier registration wins on a tie).
- `global_path` is empty for `res://` files inside a PCK.
- `resolve_safe()` does not resolve symbolic links or Windows short names (`PROGRA~1`) before checking `allowed_roots`.
- Saved resources (`.tres`, `.tscn`) store paths with their prefix. They load only where the same prefix is registered.
- The engine prefixes keep their fast path in `FileAccess`, `DirAccess` and `ProjectSettings`; only other prefixes go through the table.
