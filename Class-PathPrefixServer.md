# PathPrefixServer

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#3](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3)

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A table of path prefixes such as `user://` or `mods://`, and safe path resolution.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Signals](#signals)<br>
&emsp;3.1\. [prefix_registered(prefix: `String`)](#prefix_registeredprefix-string)<br>
&emsp;3.2\. [prefix_unregistered(prefix: `String`)](#prefix_unregisteredprefix-string)<br>
4\. [Enumerations](#enumerations)<br>
&emsp;4.1\. [enum OSPath](#enum-ospath)<br>
&emsp;4.2\. [enum AccessMode](#enum-accessmode)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [create_folder_prefix](#create_folder_prefix)<br>
&emsp;5.2\. [create_os_path_prefix](#create_os_path_prefix)<br>
&emsp;5.3\. [create_system_dir_prefix](#create_system_dir_prefix)<br>
&emsp;5.4\. [get_prefixes](#get_prefixes)<br>
&emsp;5.5\. [globalize](#globalize)<br>
&emsp;5.6\. [has_prefix](#has_prefix)<br>
&emsp;5.7\. [is_prefix_available](#is_prefix_available)<br>
&emsp;5.8\. [is_prefix_locked](#is_prefix_locked)<br>
&emsp;5.9\. [is_prefix_read_only](#is_prefix_read_only)<br>
&emsp;5.10\. [localize](#localize)<br>
&emsp;5.11\. [register_prefix](#register_prefix)<br>
&emsp;5.12\. [register_prefix_callable](#register_prefix_callable)<br>
&emsp;5.13\. [register_prefix_folder](#register_prefix_folder)<br>
&emsp;5.14\. [resolve](#resolve)<br>
&emsp;5.15\. [resolve_engine_path](#resolve_engine_path)<br>
&emsp;5.16\. [resolve_safe](#resolve_safe)<br>
&emsp;5.17\. [unregister_prefix](#unregister_prefix)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Description

The `PathPrefixServer` keeps a table of path prefixes. Each prefix is resolved by logic, a [PathPrefix](Class-PathPrefix) or a [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html), that turns a prefixed path into a real path on the current platform. [FileAccess](https://docs.godotengine.org/en/stable/classes/class_fileaccess.html), [DirAccess](Class-DirAccess), [ResourceLoader](Class-ResourceLoader), [ResourceSaver](Class-ResourceSaver) and `ProjectSettings.globalize_path()` resolve every registered prefix.

The engine prefixes are registered first and are locked: `res://`, `user://`, `uid://`, `pipe://` and `exec://`. `exec://` is the folder of the executable in an exported project (on macOS the folder that contains the `.app` bundle) and the project folder in the editor. It is not available on Android, iOS and the Web.

If `ProjectSettings.filesystem/path_prefixes/defaults` is enabled, `appdata://`, `config://`, `cache://` and `temp://` are registered at startup for the OS folders of [`OS.get_data_dir()`](https://docs.godotengine.org/en/latest/classes/class_os.html#class-os-method-get-data-dir), [`OS.get_config_dir()`](https://docs.godotengine.org/en/latest/classes/class_os.html#class-os-method-get-config-dir), [`OS.get_cache_dir()`](https://docs.godotengine.org/en/latest/classes/class_os.html#class-os-method-get-cache-dir) and [`OS.get_temp_dir()`](https://docs.godotengine.org/en/latest/classes/class_os.html#class-os-method-get-temp-dir). They can be replaced or removed. On the Web only `temp://` is registered, because the other folders are not persistent there.

A prefix whose folder is inside `res://` or `user://` (for example `register_prefix_folder("streaming://", "res://streaming_assets")`) is passed on as that engine path by `FileAccess.open()`, `FileAccess.file_exists()`, [`DirAccess.open()`](https://docs.godotengine.org/en/latest/classes/class_diraccess.html#class-diraccess-method-open), [`DirAccess.dir_exists_absolute()`](https://docs.godotengine.org/en/latest/classes/class_diraccess.html#class-diraccess-method-dir-exists-absolute), [`DirAccess.make_dir_absolute()`](https://docs.godotengine.org/en/latest/classes/class_diraccess.html#class-diraccess-method-make-dir-absolute), [`DirAccess.make_dir_recursive_absolute()`](https://docs.godotengine.org/en/latest/classes/class_diraccess.html#class-diraccess-method-make-dir-recursive-absolute) and [`DirAccess.remove_absolute()`](https://docs.godotengine.org/en/latest/classes/class_diraccess.html#class-diraccess-method-remove-absolute) (see `resolve_engine_path()`). It therefore reads from the PCK in exported projects, also on Android, iOS and the Web. `FileAccess.get_path()` of such a file returns the engine path. [ResourceLoader](Class-ResourceLoader) does the same for prefixes into `res://`: the loaded resource has the `res://` path and shares the cache with it. Resources loaded through a prefix into `user://` keep the prefixed path, so that saved references stay portable.

`resolve()` returns a [PathInfo](Class-PathInfo) with all forms of a path. `resolve_safe()` does the same for untrusted paths from players, mods or the network.


**C++ (GDExtension)**
```cpp
PathPrefixServer *server = PathPrefixServer::get_singleton();
server->register_prefix_folder("mods://", "exec://mods");
Ref<FileAccess> file = FileAccess::open("mods://readme.txt", FileAccess::READ);

Ref<PathInfo> info = server->resolve_safe(player_path, PathPrefixServer::ACCESS_WRITE, PackedStringArray({ "user://saves/" }));
if (!info->is_valid()) {
	UtilityFunctions::push_error(info->get_error_message());
}
```

**Note:** `ProjectSettings.localize_path()` does not map OS paths to registered prefixes, so that existing projects keep their behavior. Use `localize()` or `resolve()` for that.

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `PathPrefix` | [create_folder_prefix](#create_folder_prefix)(folder: `String`) const |
| 0.1.0 | `PathPrefix` | [create_os_path_prefix](#create_os_path_prefix)(path: `OSPath`) const |
| 0.1.0 | `PathPrefix` | [create_system_dir_prefix](#create_system_dir_prefix)(dir: `OS.SystemDir`, shared_storage: `bool` = `true`) const |
| 0.1.0 | `PackedStringArray` | [get_prefixes](#get_prefixes)() const |
| 0.1.0 | `String` | [globalize](#globalize)(path: `String`) const |
| 0.1.0 | `bool` | [has_prefix](#has_prefix)(prefix: `String`) const |
| 0.1.0 | `bool` | [is_prefix_available](#is_prefix_available)(prefix: `String`) const |
| 0.1.0 | `bool` | [is_prefix_locked](#is_prefix_locked)(prefix: `String`) const |
| 0.1.0 | `bool` | [is_prefix_read_only](#is_prefix_read_only)(prefix: `String`) const |
| 0.1.0 | `String` | [localize](#localize)(global_path: `String`) const |
| 0.1.0 | `Error` | [register_prefix](#register_prefix)(prefix: `String`, path_prefix: `PathPrefix`, platforms: `PackedStringArray` = `PackedStringArray()`) |
| 0.1.0 | `Error` | [register_prefix_callable](#register_prefix_callable)(prefix: `String`, globalize: `Callable`, platforms: `PackedStringArray` = `PackedStringArray()`, localize: `Callable` = `Callable()`, is_available: `Callable` = `Callable()`) |
| 0.1.0 | `Error` | [register_prefix_folder](#register_prefix_folder)(prefix: `String`, folder: `String`, platforms: `PackedStringArray` = `PackedStringArray()`) |
| 0.1.0 | `PathInfo` | [resolve](#resolve)(path: `String`) const |
| 0.1.0 | `String` | [resolve_engine_path](#resolve_engine_path)(path: `String`) const |
| 0.1.0 | `PathInfo` | [resolve_safe](#resolve_safe)(path: `String`, access: `AccessMode`, allowed_roots: `PackedStringArray` = `PackedStringArray()`) const |
| 0.1.0 | `Error` | [unregister_prefix](#unregister_prefix)(prefix: `String`, platforms: `PackedStringArray` = `PackedStringArray()`) |

## Signals

### prefix_registered(prefix: `String`)

Emitted on the main thread after `prefix` was registered or replaced.

### prefix_unregistered(prefix: `String`)

Emitted on the main thread after a registration of `prefix` was removed.

## Enumerations

### enum OSPath

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.1.0 | `OS_PATH_DATA` | 0 | The folder of [`OS.get_data_dir()`](https://docs.godotengine.org/en/latest/classes/class_os.html#class-os-method-get-data-dir). |
| 0.1.0 | `OS_PATH_CONFIG` | 1 | The folder of [`OS.get_config_dir()`](https://docs.godotengine.org/en/latest/classes/class_os.html#class-os-method-get-config-dir). |
| 0.1.0 | `OS_PATH_CACHE` | 2 | The folder of [`OS.get_cache_dir()`](https://docs.godotengine.org/en/latest/classes/class_os.html#class-os-method-get-cache-dir). |
| 0.1.0 | `OS_PATH_TEMP` | 3 | The folder of [`OS.get_temp_dir()`](https://docs.godotengine.org/en/latest/classes/class_os.html#class-os-method-get-temp-dir). |

C#: `PathPrefixServer.OSPath.Data`, `.Config`, `.Cache`, `.Temp`.

### enum AccessMode

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.1.0 | `ACCESS_READ` | 0 | The path is only read. `resolve_safe()` accepts read-only prefixes. |
| 0.1.0 | `ACCESS_WRITE` | 1 | The path is written. `resolve_safe()` rejects read-only prefixes with `ERR_FILE_NO_PERMISSION`. |

C#: `PathPrefixServer.AccessMode.Read`, `.Write`.

## Method Descriptions

### create_folder_prefix
`PathPrefix` **create_folder_prefix**(folder: `String`) const

Returns a [PathPrefix](Class-PathPrefix) that maps a prefix to `folder`. `folder` is an absolute path or a path with another prefix, for example `exec://mods`; it is resolved on every call.

### create_os_path_prefix
`PathPrefix` **create_os_path_prefix**(path: `OSPath`) const

Returns a [PathPrefix](Class-PathPrefix) that maps a prefix to an OS folder, see `OSPath`.

### create_system_dir_prefix
`PathPrefix` **create_system_dir_prefix**(dir: `OS.SystemDir`, shared_storage: `bool` = `true`) const

Returns a [PathPrefix](Class-PathPrefix) that maps a prefix to the system folder `dir`, see [`OS.get_system_dir()`](https://docs.godotengine.org/en/latest/classes/class_os.html#class-os-method-get-system-dir).

### get_prefixes
`PackedStringArray` **get_prefixes**() const

Returns all registered prefixes in the order of their first registration. The engine prefixes come first.

### globalize
`String` **globalize**(path: `String`) const

Returns the real path for `path`. Returns `path` unchanged if it has no prefix, or if the prefix is unknown or not available.

### has_prefix
`bool` **has_prefix**(prefix: `String`) const

Returns `true` if `prefix` is registered, for any platform.

### is_prefix_available
`bool` **is_prefix_available**(prefix: `String`) const

Returns `true` if `prefix` is registered for this platform and its logic reports it as available.

### is_prefix_locked
`bool` **is_prefix_locked**(prefix: `String`) const

Returns `true` if `prefix` is an engine prefix that cannot be changed.

### is_prefix_read_only
`bool` **is_prefix_read_only**(prefix: `String`) const

Returns `true` if paths with `prefix` cannot be written to on this platform.

### localize
`String` **localize**(global_path: `String`) const

Returns the prefixed path for the OS path `global_path`, or an empty string if it is not below any prefix. If several prefixes contain the path, the one with the deepest folder wins; on a tie the earlier registration wins (for example `res://` before `exec://` in the editor). The comparison ignores case on Windows and macOS.

### register_prefix
`Error` **register_prefix**(prefix: `String`, path_prefix: `PathPrefix`, platforms: `PackedStringArray` = `PackedStringArray()`)

Registers `path_prefix` for `prefix`. `prefix` consists of lowercase letters, digits and `_`, followed by `://`; URL schemes such as `http://` are not allowed.

`platforms` are feature tags (see [`OS.has_feature()`](https://docs.godotengine.org/en/latest/classes/class_os.html#class-os-method-has-feature)), for example `["windows", "linux"]`. Empty means all platforms. A registration for named platforms that match wins over one for all platforms. Registering again with the same platforms replaces the logic.

Returns `ERR_LOCKED` for engine prefixes and `ERR_INVALID_PARAMETER` for invalid names.

### register_prefix_callable
`Error` **register_prefix_callable**(prefix: `String`, globalize: `Callable`, platforms: `PackedStringArray` = `PackedStringArray()`, localize: `Callable` = `Callable()`, is_available: `Callable` = `Callable()`)

Registers a prefix whose logic is given as callables: `globalize` receives the prefixed path and returns the real path, `localize` receives a real path and returns the prefixed path or an empty string, `is_available` returns a `bool`. See `register_prefix()` for `prefix` and `platforms`.

**Note:** The callables can be called from any thread and must be thread-safe. They must not load resources, because [ResourceLoader](Class-ResourceLoader) may call them while it holds its internal lock.

### register_prefix_folder
`Error` **register_prefix_folder**(prefix: `String`, folder: `String`, platforms: `PackedStringArray` = `PackedStringArray()`)

Registers a prefix that maps to `folder`, see `create_folder_prefix()` and `register_prefix()`.

### resolve
`PathInfo` **resolve**(path: `String`) const

Resolves `path` into a [PathInfo](Class-PathInfo). `path` is a prefixed path, an OS path below a known prefix, or a path relative to `res://`. Separators (`\\` to `/`), the case of the prefix and `.`/`..` segments are normalized. An unknown prefix gives an invalid result instead of the unchanged input.

### resolve_engine_path
`String` **resolve_engine_path**(path: `String`) const

Follows the prefix chain of `path` until it reaches `res://`, `user://` or `uid://`, and returns that path with `.`/`..` segments resolved. For example `streaming://levels/a.json` returns `res://streaming_assets/levels/a.json` after `register_prefix_folder("streaming://", "res://streaming_assets")`. A prefix whose folder uses another prefix is followed through it (at most 8 steps).

Returns `path` unchanged if it has no registered prefix, if a prefix in the chain is unavailable, or if the chain ends in an OS path or loops. Engine paths are returned unchanged.

[FileAccess](https://docs.godotengine.org/en/stable/classes/class_fileaccess.html), [DirAccess](Class-DirAccess) and [ResourceLoader](Class-ResourceLoader) call this method, so that a prefix that points into `res://` reads from the PCK in exported projects. [ResourceLoader](Class-ResourceLoader) uses the result only if it starts with `res://` or `uid://`.

### resolve_safe
`PathInfo` **resolve_safe**(path: `String`, access: `AccessMode`, allowed_roots: `PackedStringArray` = `PackedStringArray()`) const

Resolves an untrusted `path` like `resolve()`, but the result is invalid with `ERR_FILE_BAD_PATH` for `..` segments, paths without a prefix (including absolute OS paths), unknown or unavailable prefixes, and paths outside `allowed_roots` (for example `["user://saves/", "exec://mods/"]`). If `access` is `ACCESS_WRITE` and the prefix is read-only, the result is invalid with `ERR_FILE_NO_PERMISSION`.

**Note:** Symbolic links and Windows short names are not resolved before the check.

### unregister_prefix
`Error` **unregister_prefix**(prefix: `String`, platforms: `PackedStringArray` = `PackedStringArray()`)

Removes the registration of `prefix` for `platforms`, or all its registrations if `platforms` is empty. Returns `ERR_LOCKED` for engine prefixes and `ERR_DOES_NOT_EXIST` if there is no such registration.

## Example

**GDScript**
```gdscript
PathPrefixServer.register_prefix_folder("mods://", "exec://mods")
var file := FileAccess.open("mods://readme.txt", FileAccess.READ)

var info := PathPrefixServer.resolve_safe(player_path, PathPrefixServer.ACCESS_WRITE, ["user://saves/"])
if not info.valid:
	push_error(info.error_message)
```

**C#**
```csharp
PathPrefixServer.RegisterPrefixFolder("mods://", "exec://mods");
using var file = FileAccess.Open("mods://readme.txt", FileAccess.ModeFlags.Read);

PathInfo info = PathPrefixServer.ResolveSafe(playerPath, PathPrefixServer.AccessMode.Write, ["user://saves/"]);
if (!info.Valid)
{
    GD.PushError(info.ErrorMessage);
}
```

## Guides

- [Guide: Path-Prefixes](Path-Prefixes)
- [How to add a Server (singleton)](How-To-Add-A-Server)
