# Path prefixes

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#3](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3) [#87](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/87) [#33](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/33) [!43](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/43) [!61](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/61) [!106](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/106)

Use short prefixes such as `mods://`, `exec://` or `appdata://` in every file path, the way you use `res://` and `user://`. A prefix stands for a folder (or your own logic) and can point somewhere else on each platform, so the game code stays the same everywhere. Paths that come from mods or players can be checked against path traversal before they are opened.

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Open the mods folder next to the executable](#open-the-mods-folder-next-to-the-executable)<br>
3\. [Use a different folder per platform](#use-a-different-folder-per-platform)<br>
4\. [Compute the folder with your own logic](#compute-the-folder-with-your-own-logic)<br>
5\. [Add a prefix for a system folder](#add-a-prefix-for-a-system-folder)<br>
6\. [Turn a prefixed path into an OS path and back](#turn-a-prefixed-path-into-an-os-path-and-back)<br>
7\. [Check paths from mods or players](#check-paths-from-mods-or-players)<br>
8\. [Point a prefix into res:// or user://](#point-a-prefix-into-res-or-user)<br>
9\. [Reference](#reference)<br>
10\. [Further](#further)<br>
&emsp;10.1\. [Platforms](#platforms)<br>
&emsp;10.2\. [Limitations](#limitations)<br>
&emsp;10.3\. [Related](#related)
<!-- /toc -->

## How it works

`PathPrefixServer` is a singleton with a table of prefixes. `FileAccess`, `DirAccess`, `ResourceLoader`, `ResourceSaver` and `ProjectSettings.globalize_path()` resolve every registered prefix. Three kinds exist:

- **Engine prefixes**, which can't be changed: `res://`, `user://`, `uid://`, `pipe://` and `exec://` (the folder of the executable; the project folder in the editor; on macOS the folder that contains `Foo.app`).
- **Default prefixes** for the OS folders: `appdata://`, `config://`, `cache://` and `temp://`. Turn them off with the project setting `filesystem/path_prefixes/defaults`.
- **Your own prefixes**: lowercase letters, digits and `_`, followed by `://`. Network schemes such as `http` and `file` are reserved.

Full API: [PathPrefixServer](Class-PathPrefixServer), [PathPrefix](Class-PathPrefix), [PathInfo](Class-PathInfo).

## Open the mods folder next to the executable

**GDScript**
```gdscript
PathPrefixServer.register_prefix_folder("mods://", "exec://mods")
var mods := DirAccess.open("mods://")
var manifest := FileAccess.get_file_as_string("mods://my_mod/mod.toml")
```

**C#**
```csharp
PathPrefixServer.RegisterPrefixFolder("mods://", "exec://mods");
using var mods = DirAccess.Open("mods://");
string manifest = FileAccess.GetFileAsString("mods://my_mod/mod.toml");
```

**C++ (GDExtension)**
```cpp
PathPrefixServer::get_singleton()->register_prefix_folder("mods://", "exec://mods");
Ref<DirAccess> mods = DirAccess::open("mods://");
String manifest = FileAccess::get_file_as_string("mods://my_mod/mod.toml");
```

`exec://` doesn't exist on Android, iOS and the Web. Check with `PathPrefixServer.is_prefix_available("mods://")` before you use a prefix on those platforms.

## Use a different folder per platform

Pass feature tags (as in `OS.has_feature()`) as the third argument. A registration for a named platform wins over one for all platforms.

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

On Windows and Linux, `saves://slot_1.json` is next to the executable; everywhere else it is in `user://saves`.

## Compute the folder with your own logic

A `Callable` or a `PathPrefix` subclass receives the full prefixed path (`levels://a/b.tres`) and returns the real path, which may use another prefix. It is called from any thread: keep it thread-safe and away from the scene tree and from `ResourceLoader`.

**GDScript**
```gdscript
PathPrefixServer.register_prefix_callable("levels://",
		func(path: String) -> String: return "user://levels/" + path.trim_prefix("levels://"))
```

**C#**
```csharp
public partial class LevelsPrefix : PathPrefix
{
    public override string _Globalize(string path) => "user://levels/" + path.TrimPrefix("levels://");
}
```

```csharp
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
```

```cpp
PathPrefixServer::get_singleton()->register_prefix("levels://", memnew(LevelsPrefix));
```

To map OS paths back with `localize()`, pass a second callable as the fourth argument of `register_prefix_callable()`, or implement `_localize()`.

## Add a prefix for a system folder

**GDScript**
```gdscript
PathPrefixServer.register_prefix("pictures://", PathPrefixServer.create_system_dir_prefix(OS.SYSTEM_DIR_PICTURES))
get_viewport().get_texture().get_image().save_png("pictures://screenshot.png")
```

**C#**
```csharp
PathPrefixServer.RegisterPrefix("pictures://", PathPrefixServer.CreateSystemDirPrefix(OS.SystemDir.Pictures));
GetViewport().GetTexture().GetImage().SavePng("pictures://screenshot.png");
```

**C++ (GDExtension)**
```cpp
PathPrefixServer *server = PathPrefixServer::get_singleton();
server->register_prefix("pictures://", server->create_system_dir_prefix(OS::SYSTEM_DIR_PICTURES));
get_viewport()->get_texture()->get_image()->save_png("pictures://screenshot.png");
```

## Turn a prefixed path into an OS path and back

`resolve()` returns a `PathInfo` with the parts of a path. It accepts a prefixed path, an OS path below a known folder, or a path relative to `res://`, and it normalizes separators, the case of the prefix and `.` and `..`.

**GDScript**
```gdscript
var info := PathPrefixServer.resolve("USER://saves\\a.json")
print(info.local_path)    # Prints user://saves/a.json
print(info.relative_path) # Prints saves/a.json

var os_path := PathPrefixServer.globalize("appdata://saves/slot_1.json")
print(PathPrefixServer.localize(os_path)) # Prints appdata://saves/slot_1.json
```

**C#**
```csharp
PathInfo info = PathPrefixServer.Resolve("USER://saves\\a.json");
GD.Print(info.LocalPath);    // Prints user://saves/a.json
GD.Print(info.RelativePath); // Prints saves/a.json

string osPath = PathPrefixServer.Globalize("appdata://saves/slot_1.json");
GD.Print(PathPrefixServer.Localize(osPath)); // Prints appdata://saves/slot_1.json
```

**C++ (GDExtension)**
```cpp
PathPrefixServer *server = PathPrefixServer::get_singleton();
Ref<PathInfo> info = server->resolve("USER://saves\\a.json");
UtilityFunctions::print(info->get_local_path()); // Prints user://saves/a.json

String os_path = server->globalize("appdata://saves/slot_1.json");
UtilityFunctions::print(server->localize(os_path)); // Prints appdata://saves/slot_1.json
```

`localize()` picks the prefix with the deepest matching folder and returns an empty string when no prefix matches.

## Check paths from mods or players

`resolve_safe()` rejects `..`, paths without a prefix (also absolute OS paths), unknown prefixes and paths outside the allowed folders. Open the file through the returned `local_path`.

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
Ref<FileAccess> file = FileAccess::open(info->get_local_path(), FileAccess::WRITE);
```

`error` is `ERR_FILE_BAD_PATH` for a rejected path and `ERR_FILE_NO_PERMISSION` for writing to a read-only prefix.

A read-only prefix (a `PathPrefix` whose `_is_read_only()` returns `true`, or `streaming://` in an exported game) is also enforced without `resolve_safe()`: `FileAccess.open()` in a write mode and the static `DirAccess` methods that change files (`make_dir_absolute()`, `make_dir_recursive_absolute()`, `remove_absolute()`, `rename_absolute()`, `copy_absolute()`) fail with `ERR_FILE_NO_PERMISSION` and print one error.

## Point a prefix into res:// or user://

A prefix whose folder is inside `res://` or `user://` is passed on as that engine path. In an export, its files are read from the PCK (or the APK on Android), and a resource loaded through it shares the cache entry with its `res://` path.

**GDScript**
```gdscript
PathPrefixServer.register_prefix_folder("levels://", "res://levels")
print(PathPrefixServer.resolve_engine_path("levels://a.json")) # Prints res://levels/a.json
var level := load("levels://a.tres")
```

**C#**
```csharp
PathPrefixServer.RegisterPrefixFolder("levels://", "res://levels");
GD.Print(PathPrefixServer.ResolveEnginePath("levels://a.json")); // Prints res://levels/a.json
Resource level = GD.Load("levels://a.tres");
```

**C++ (GDExtension)**
```cpp
PathPrefixServer *server = PathPrefixServer::get_singleton();
server->register_prefix_folder("levels://", "res://levels");
UtilityFunctions::print(server->resolve_engine_path("levels://a.json")); // Prints res://levels/a.json
Ref<Resource> level = ResourceLoader::get_singleton()->load("levels://a.tres");
```

Chains are followed (`levels://` to `streaming://levels` to `res://streaming_assets/levels` (`streaming://` is the prefix of [Streaming Assets](Streaming-Assets) when that feature is on)). `FileAccess.get_path()` and `Resource.resource_path` then show the `res://` path. A resource loaded through a prefix into `user://` keeps its prefixed path, so references between mod files stay portable.

![Editor Output panel with mods:// listing and manifest, resolve, globalize and localize results, resolve_safe accepting one path and rejecting three, and resolve_engine_path](images/Path-Prefixes/prefix-examples.png)

## Reference

| Call | Does |
|---|---|
| `register_prefix_folder(prefix, folder, platforms)` | Prefix to a folder, optionally per platform feature tag. |
| `register_prefix_callable(prefix, globalize, platforms, localize)` | Prefix computed by a `Callable`. |
| `register_prefix(prefix, PathPrefix)` | Prefix from a `PathPrefix` subclass or a built-in one (`create_system_dir_prefix()`, `create_folder_prefix()`, `create_os_path_prefix()`). |
| `resolve(path)` | `PathInfo` with `local_path`, `global_path`, `relative_path`, `prefix`. |
| `resolve_safe(path, access, allowed)` | Same, but rejects `..` and paths outside `allowed`; check `valid`. |
| `globalize(path), localize(os_path)` | Prefixed path to OS path and back. |
| `resolve_engine_path(path)` | The `res://` or `user://` path a prefix leads to. |
| `is_prefix_available(prefix)` | `false` where the folder doesn't exist, such as `exec://` on the Web. |

## Further

### Platforms

| Platform | `exec://` | Default prefixes |
|---|---|---|
| Windows, Linux | folder of the executable | all four |
| macOS | folder that contains `Foo.app` | all four |
| Android, iOS | not available | all four, inside the app |
| Web | not available | `temp://` only; `user://` is the only lasting folder |

`localize()` ignores case on Windows and macOS.

### Limitations

- `res://`, `user://`, `uid://` and `pipe://` keep their meaning. `ProjectSettings.localize_path()` doesn't know the new prefixes; use `PathPrefixServer.localize()`.
- No editor UI for custom prefixes (FileSystem dock, file dialogs).
- In the editor, `exec://` and `res://` are the same folder.
- `resolve_safe()` doesn't resolve symbolic links before it checks the allowed folders.
- `DirAccess.change_dir()` and the static helpers `FileAccess.get_modified_time()`, `get_md5()` and `get_sha256()` don't find packed files through a prefix into `res://`.
- Saved `.tres` and `.tscn` files store paths with their prefix; they load only where the same prefix is registered.

### Related

- [Streaming Assets](Streaming-Assets), [PCK Packages](PCK-Packages), [Recursive Directory Listing](Recursive-Directory-Listing).
- Test project: [`path-prefixes`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/path-prefixes)

Issues: #3, #87
