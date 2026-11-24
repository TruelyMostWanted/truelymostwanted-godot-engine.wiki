# Path prefixes

Godot knows four path prefixes: `res://`, `user://`, `uid://` and `pipe://`. `PathPrefixServer` is a singleton with a table of further prefixes (`exec://`, `appdata://`, your own `mods://`, …), each resolved by a folder, a `Callable` or a `PathPrefix` object, so a prefix can mean a different folder per platform. `FileAccess`, `DirAccess`, `ResourceLoader`, `ResourceSaver` and `ProjectSettings.globalize_path()` resolve every registered prefix. `resolve_safe()` checks untrusted paths against path traversal.

- **Engine prefixes** (locked): `res://`, `user://`, `uid://`, `pipe://` and `exec://` (folder of the executable; the project folder in the editor; on macOS the folder that contains `Foo.app`).
- **Default prefixes** `appdata://`, `config://`, `cache://`, `temp://` map to the OS folders; they can be replaced, removed or turned off.
- **Your own prefixes** are one line, for all platforms or per platform.

<!-- toc -->
**Contents**

1\. [Quick start](#quick-start)<br>
2\. [Reference](#reference)<br>
3\. [Prefix with logic](#prefix-with-logic)<br>
4\. [Prefix per platform](#prefix-per-platform)<br>
5\. [Default prefixes](#default-prefixes)<br>
6\. [Resolving and localizing](#resolving-and-localizing)<br>
7\. [Untrusted paths](#untrusted-paths)<br>
8\. [Prefixes into res:// and user://](#prefixes-into-res-and-user)<br>
9\. [Platforms](#platforms)<br>
10\. [Limitations](#limitations)
<!-- /toc -->

## Quick start

**GDScript**
```gdscript
var log_file := FileAccess.open("exec://logs/session.txt", FileAccess.WRITE)
if PathPrefixServer.is_prefix_available("exec://"):
	print(PathPrefixServer.globalize("exec://mods"))

PathPrefixServer.register_prefix_folder("mods://", "exec://mods")
var mods := DirAccess.open("mods://")
```

**C#**
```csharp
using var logFile = FileAccess.Open("exec://logs/session.txt", FileAccess.ModeFlags.Write);
if (PathPrefixServer.IsPrefixAvailable("exec://"))
{
    GD.Print(PathPrefixServer.Globalize("exec://mods"));
}

PathPrefixServer.RegisterPrefixFolder("mods://", "exec://mods");
using var mods = DirAccess.Open("mods://");
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/file_access.hpp>
#include <godot_cpp/classes/path_prefix_server.hpp>

Ref<FileAccess> log_file = FileAccess::open("exec://logs/session.txt", FileAccess::WRITE);
if (PathPrefixServer::get_singleton()->is_prefix_available("exec://")) {
	UtilityFunctions::print(PathPrefixServer::get_singleton()->globalize("exec://mods"));
}

PathPrefixServer::get_singleton()->register_prefix_folder("mods://", "exec://mods");
Ref<DirAccess> mods = DirAccess::open("mods://");
```

Prefix names consist of lowercase letters, digits and `_`, followed by `://`. `http`, `https`, `file`, `ws`, `wss`, `ftp` and `data` are reserved.

## Reference

| Method | Purpose |
|---|---|
| `register_prefix_folder(prefix, folder, platforms = [])` | Prefix for a folder (may itself use a prefix). |
| `register_prefix_callable(prefix, globalize, ..., localize)` | Prefix by `Callable`. |
| `register_prefix(prefix, path_prefix, platforms = [])` | Prefix by a `PathPrefix` object. |
| `unregister_prefix(prefix)`, `is_prefix_available(prefix)` | Remove or check a prefix. |
| `globalize(path)` / `localize(path)` | Prefixed path <-> OS path. |
| `resolve(path)` | `PathInfo` with every form of a path (`local_path`, `relative_path`, `global_path`, `prefix`). |
| `resolve_engine_path(path)` | Follows a prefix chain to `res://`, `user://` or `uid://` (used by `FileAccess`, `DirAccess`, `ResourceLoader`). |
| `resolve_safe(path, access, allowed_roots)` | `resolve()` for untrusted paths. |
| `create_os_path_prefix()`, `create_system_dir_prefix()`, `create_folder_prefix()` | Ready-made logic. |

## Prefix with logic

`_globalize()` receives the canonical prefixed path (`mods://a/b.txt`) and returns the real path; it may return a path with another prefix, which is resolved too. `_localize()` is optional and maps a real path back. The logic is called from any thread: it must be thread-safe and must not touch the scene tree. The server holds no lock while it calls it.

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

## Prefix per platform

`platforms` are feature tags (`OS.has_feature()`); empty means all. A registration for matching named platforms wins over one for all. Without a match the prefix exists but is not available.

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

With the project setting `filesystem/path_prefixes/defaults` (on by default, restart required), `appdata://`, `config://`, `cache://` and `temp://` map to `OS.get_data_dir()`, `get_config_dir()`, `get_cache_dir()` and `get_temp_dir()`. On the Web only `temp://` is registered.

**GDScript**
```gdscript
PathPrefixServer.register_prefix("pictures://", PathPrefixServer.create_system_dir_prefix(OS.SYSTEM_DIR_PICTURES))
```

**C#**
```csharp
PathPrefixServer.RegisterPrefix("pictures://", PathPrefixServer.CreateSystemDirPrefix(OS.SystemDir.Pictures));
```

**C++ (GDExtension)**
```cpp
PathPrefixServer::get_singleton()->register_prefix("pictures://", PathPrefixServer::get_singleton()->create_system_dir_prefix(OS::SYSTEM_DIR_PICTURES));
```

## Resolving and localizing

`resolve()` accepts a prefixed path, an OS path below a known prefix, or a path relative to `res://`. It normalizes separators, the case of the prefix and `.`/`..`. An unknown prefix gives an invalid `PathInfo`.

**GDScript**
```gdscript
var info := PathPrefixServer.resolve("USER://saves\\a.json")
print(info.local_path)    # user://saves/a.json
print(info.relative_path) # saves/a.json
print(info.global_path)   # .../app_userdata/<project>/saves/a.json

var global_path := PathPrefixServer.globalize("appdata://saves/slot_1.json")
var local_path := PathPrefixServer.localize(global_path)  # "appdata://saves/slot_1.json"
var info2 := PathPrefixServer.resolve(global_path)
print(info2.prefix, " ", info2.relative_path)  # "appdata:// saves/slot_1.json"
```

**C#**
```csharp
PathInfo info = PathPrefixServer.Resolve("USER://saves\\a.json");
GD.Print(info.LocalPath);    // user://saves/a.json
GD.Print(info.RelativePath); // saves/a.json
GD.Print(info.GlobalPath);

string globalPath = PathPrefixServer.Globalize("appdata://saves/slot_1.json");
string localPath = PathPrefixServer.Localize(globalPath); // "appdata://saves/slot_1.json"
PathInfo info2 = PathPrefixServer.Resolve(globalPath);
GD.Print(info2.Prefix, " ", info2.RelativePath); // "appdata:// saves/slot_1.json"
```

**C++ (GDExtension)**
```cpp
PathPrefixServer *server = PathPrefixServer::get_singleton();
Ref<PathInfo> info = server->resolve("USER://saves\\a.json");
UtilityFunctions::print(info->get_local_path());

String global_path = server->globalize("appdata://saves/slot_1.json");
String local_path = server->localize(global_path); // "appdata://saves/slot_1.json"
Ref<PathInfo> info2 = server->resolve(global_path);
UtilityFunctions::print(info2->get_prefix(), " ", info2->get_relative_path());
```

`localize()` checks every registered prefix that is a folder (`register_prefix_folder()`, default prefixes, `exec://`, callables and `PathPrefix` subclasses with a localize function). The deepest folder wins; on a tie the earlier registration wins; no match gives an empty result. A callable prefix needs a `localize` callable (fourth argument of `register_prefix_callable()`); a subclass implements `_localize()`.

## Untrusted paths

`resolve_safe()` rejects `..` segments, paths without a prefix (including absolute OS paths), unknown or unavailable prefixes and paths outside `allowed_roots` with `ERR_FILE_BAD_PATH`, and read-only paths for writing with `ERR_FILE_NO_PERMISSION`.

**GDScript**
```gdscript
var info := PathPrefixServer.resolve_safe(path_from_player, PathPrefixServer.ACCESS_WRITE, ["user://saves/"])
if not info.valid:
	push_error(info.error_message)
	return
var file := FileAccess.open(info.local_path, FileAccess.WRITE)
```

**C#**
```csharp
PathInfo info = PathPrefixServer.ResolveSafe(pathFromPlayer, PathPrefixServer.AccessMode.Write, ["user://saves/"]);
if (!info.Valid)
{
    GD.PushError(info.ErrorMessage);
    return;
}
using var file = FileAccess.Open(info.LocalPath, FileAccess.ModeFlags.Write);
```

**C++ (GDExtension)**
```cpp
Ref<PathInfo> info = PathPrefixServer::get_singleton()->resolve_safe(path_from_player, PathPrefixServer::ACCESS_WRITE, PackedStringArray({ "user://saves/" }));
if (!info->is_valid()) {
	UtilityFunctions::push_error(info->get_error_message());
	return;
}
```

## Prefixes into res:// and user://

A prefix whose folder is inside `res://` or `user://` is passed on as that engine path, so in an exported project its files are read from the PCK (or the APK on Android), not looked up on the disk. `FileAccess.open()`, `file_exists()`, `DirAccess.open()`, `dir_exists_absolute()`, `make_dir_absolute()`, `make_dir_recursive_absolute()` and `remove_absolute()` do this through `resolve_engine_path()`; `ResourceLoader` does it for prefixes into `res://`. Chains are followed (`levels://` -> `streaming://levels` -> `res://streaming_assets/levels`), also through logic or callables that return a `res://` path.

**GDScript**
```gdscript
PathPrefixServer.register_prefix_folder("streaming://", "res://streaming_assets")
print(PathPrefixServer.resolve_engine_path("streaming://levels/a.json")) # res://streaming_assets/levels/a.json
var text := FileAccess.get_file_as_string("streaming://levels/a.json") # from the PCK in an export
var level := load("streaming://levels/a.tres") # same cache entry as res://streaming_assets/levels/a.tres
```

**C#**
```csharp
PathPrefixServer.RegisterPrefixFolder("streaming://", "res://streaming_assets");
GD.Print(PathPrefixServer.ResolveEnginePath("streaming://levels/a.json")); // res://streaming_assets/levels/a.json
string text = FileAccess.GetFileAsString("streaming://levels/a.json"); // from the PCK in an export
Resource level = GD.Load("streaming://levels/a.tres"); // same cache entry as res://streaming_assets/levels/a.tres
```

**C++ (GDExtension)**
```cpp
PathPrefixServer::get_singleton()->register_prefix_folder("streaming://", "res://streaming_assets");
String path = PathPrefixServer::get_singleton()->resolve_engine_path("streaming://levels/a.json");
String text = FileAccess::get_file_as_string("streaming://levels/a.json");
Ref<Resource> level = ResourceLoader::get_singleton()->load("streaming://levels/a.tres");
```

- `FileAccess.get_path()`, `DirAccess.get_current_dir()` and `Resource.resource_path` return the engine path (`res://streaming_assets/...`), not the alias.
- Resources loaded through a prefix into `user://` keep the prefixed `resource_path`, so saved references between mod files stay portable.
- Prefixes that end in an OS path (`exec://`, `appdata://`, `temp://`) are globalized as before.
- Writing through an alias into `res://` works as for `res://`: in the editor it writes into the project, in an export it is read-only.

## Platforms

| Platform | `exec://` | Default prefixes | `pipe://` | Notes |
|---|---|---|---|---|
| Windows | folder of the `.exe` | all four | yes | case-insensitive `localize()` |
| Linux | folder of the executable | all four | yes | case-sensitive |
| macOS | folder that contains `Foo.app` | all four | yes | case-insensitive `localize()` |
| Android | not available | all four (app-internal folders) | yes | |
| iOS | not available | all four (app sandbox) | yes | |
| Web | not available | `temp://` only | not available | `user://` is the only persistent folder |

## Limitations

- What `res://`, `user://`, `uid://` and `pipe://` resolve to does not change. `ProjectSettings.localize_path()` does not map OS paths to the new prefixes; use `PathPrefixServer.localize()` or `resolve()`.
- No editor UI (FileSystem dock, file dialogs) for custom prefixes. No network schemes.
- In the editor `exec://` and `res://` are the same folder: `localize()` returns `res://`.
- `global_path` is empty for `res://` files inside a PCK; there is nothing to reverse for them.
- `resolve_safe()` does not resolve symbolic links or Windows short names before checking `allowed_roots`.
- `DirAccess.change_dir("streaming://...")` and the static `FileAccess` helpers `get_modified_time()`, `get_md5()`, `get_sha256()` and `get_unix_permissions()` still globalize an alias to an OS path; for a `res://` alias in an export they do not find packed files.
- Logic and callables of prefixes must not load resources: `ResourceLoader` may call them while it holds its internal lock.
- Saved resources (`.tres`, `.tscn`) store paths with their prefix and load only where the same prefix is registered.

Classes: [PathPrefixServer](Class-PathPrefixServer), [PathPrefix](Class-PathPrefix), [PathInfo](Class-PathInfo).
Issue: #3, #87
