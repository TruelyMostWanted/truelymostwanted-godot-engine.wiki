# OS

> [!IMPORTANT]
> **CREATED IN:** Godot<br>
> **LAST UPDATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#77](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/77) [#949](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/949)

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Provides access to common operating system functionalities.

> This page lists only what this engine adds to `OS`. Everything else is described in the official [OS](https://docs.godotengine.org/en/stable/classes/class_os.html) class reference.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
&emsp;1.1\. [User data folder](#user-data-folder)<br>
&emsp;1.2\. [--user-dir](#--user-dir)<br>
&emsp;1.3\. [Changed methods](#changed-methods)<br>
2\. [Methods](#methods)<br>
3\. [Method Descriptions](#method-descriptions)<br>
&emsp;3.1\. [get_process_memory_info](#get_process_memory_info)<br>
&emsp;3.2\. [get_process_memory_usage](#get_process_memory_usage)<br>
4\. [Decisions](#decisions)<br>
&emsp;4.1\. [Why does a wrong folder stop the game?](#why-does-a-wrong-folder-stop-the-game)<br>
&emsp;4.2\. [Why is there no method to change the folder later?](#why-is-there-no-method-to-change-the-folder-later)<br>
&emsp;4.3\. [Why `--user-dir`?](#why---user-dir)<br>
5\. [Example](#example)<br>
6\. [Guides](#guides)
<!-- /toc -->

## Description

`get_static_memory_usage()` only counts what the engine allocates itself and returns `0` in release builds. `get_memory_info()` describes the **system** (physical, free and available memory), not the running game. This engine adds two methods that return the memory of the **running process**, in every build (editor, debug and release exports) and on every platform, including the Web.

- `get_process_memory_usage()` returns one number, the best one per platform. It does not allocate and is cheap enough to be called every few frames.
- `get_process_memory_info()` returns a `Dictionary` with `resident`, `private`, `peak` and `heap`.

### User data folder

A start parameter chooses the `user://` folder for one run. `OS` has no new method, but `get_user_data_dir()` returns the chosen folder. Guide: [User-Data-Folder](User-Data-Folder).

```
godot --path my_game --user-dir /tmp/run_1
```

**GDScript**
```gdscript
print(OS.get_user_data_dir()) # /tmp/run_1
```

**C#**
```csharp
GD.Print(OS.GetUserDataDir()); // /tmp/run_1
```

### --user-dir
`--user-dir <path>`

Uses this folder for everything in `user://`: files of the game, logs, shader and pipeline caches.

- The folder is created if it is missing, with the folders above it. Nothing in it is ever deleted.
- A relative path starts in the project folder, in an export in the folder of the program. On web, Android and iOS, it starts in the storage of the app.
- Spaces are allowed, in quotes as usual. A slash at the end makes no difference.
- It wins over `application/config/use_custom_user_dir`. `--log-file` still decides where the log goes.
- Given twice, the last one counts.
- At the start, the output shows `user:// folder: <full path>`.
- The settings of the editor do not move, and neither do `get_data_dir()` and `get_config_dir()`.
- After a crash of an editor started this way, the project list does not offer the recovery mode.

| Where | Accepted |
|---|---|
| Editor, and games started from it | Yes |
| Debug export | Yes |
| Release export | No, an error |
| Project list | No, an error |

On invalid input, the game does not start and nothing is written. The exit code is 1:

| Input | Error |
|---|---|
| No path, an empty path, or another parameter follows directly | `Missing folder after --user-dir.` |
| A file | `Can't use <full path> as the user:// folder: it is a file.` |
| A folder that cannot be created | `Can't use <full path> as the user:// folder: it cannot be created.` |
| A folder without write access | `Can't use <full path> as the user:// folder: no write access.` |
| `user://test`, `res://test` or another prefix | `Can't use user://test as the user:// folder: not a path of the system.` |
| A release export | `--user-dir is not available in a release export.` |
| No project, so the project list would open | `--user-dir needs a project. Add --path <folder>.` |

If the folder is wrong in "Run Instances" or "Main Run Args", the editor shows the error and starts no game.

### Changed methods
| Method | With `--user-dir` |
|---|---|
| `get_user_data_dir()` | Returns the full path of the chosen folder. |
| `create_instance()` | The new game gets the same folder, unless the arguments contain another `--user-dir`. With `ApplicationParameterServer.to_arguments()`, the folder is passed only once. |
| `set_restart_on_exit()` | The restarted game gets the same folder, in the same way. |

- `create_process()` and `execute()` pass nothing on, because they also start other programs.
- `get_cmdline_args()` does not contain `--user-dir`, as with `--path` and other parameters that the engine reads at the start. [ApplicationParameterServer](Class-ApplicationParameterServer) ([#1551](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1551)) contains it.
- Without `--user-dir`, all methods work as before.

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `Dictionary` | [get_process_memory_info](#get_process_memory_info)() *const* |
| 0.1.0 | `int` | [get_process_memory_usage](#get_process_memory_usage)() *const* |

## Method Descriptions

### get_process_memory_info

`Dictionary` **get_process_memory_info**() *const*

Returns a `Dictionary` with the memory used by the running process, in bytes:

| Key | Meaning |
|---|---|
| `resident` | Physical memory currently used by the process (resident set or working set). On the Web, the size of the WebAssembly memory. |
| `private` | Memory that belongs to this process only. Windows: private commit charge. Linux and Android: resident memory that is not shared or file-backed. macOS, iOS, visionOS: physical footprint, the value the system memory limit is checked against. |
| `peak` | Highest `resident` value since the process started. On the Web, equal to `resident`, because WebAssembly memory never shrinks. |
| `heap` | Memory currently allocated through `malloc` (engine, modules and libraries). |

Each value is `-1` if it is unknown on the current platform: `heap` on Windows and on Linux without glibc, `private` on the Web. On BSD systems without a mounted `/proc`, only `peak` is known.

This method is slower than [get_process_memory_usage](#get_process_memory_usage) (on Linux and Android, `mallinfo()` walks the allocator arenas), so don't call it every frame.

### get_process_memory_usage

`int` **get_process_memory_usage**() *const*

Returns the memory used by the running process in bytes, or `0` if it is unknown on the current platform. It is the best single number per platform:

| Platform | Value |
|---|---|
| Windows | working set |
| Linux, Android | resident set (`/proc/self/statm`) |
| macOS, iOS, visionOS | physical footprint |
| Web | size of the WebAssembly memory |

Unlike `get_static_memory_usage()`, it works in release builds and includes memory that the engine does not allocate itself (graphics drivers, libraries, the .NET runtime). It does not allocate, is thread-safe and takes a few microseconds.

## Decisions
### Why does a wrong folder stop the game?

A run in the normal folder could overwrite a real save game.

### Why is there no method to change the folder later?

The log and the caches are already open by then.

### Why `--user-dir`?

It names the folder behind `user://`.

## Example

**GDScript**
```gdscript
var usage := OS.get_process_memory_usage()
print("Process memory: ", String.humanize_size(usage))

var info := OS.get_process_memory_info()
print("Peak: ", String.humanize_size(info["peak"]))
```

**C#**
```csharp
ulong usage = OS.GetProcessMemoryUsage();
GD.Print($"Process memory: {usage / (1024 * 1024)} MiB");

Godot.Collections.Dictionary info = OS.GetProcessMemoryInfo();
GD.Print($"Peak: {(long)info["peak"] / (1024 * 1024)} MiB");
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/os.hpp>
#include <godot_cpp/variant/utility_functions.hpp>

using namespace godot;

uint64_t usage = OS::get_singleton()->get_process_memory_usage();
UtilityFunctions::print("Process memory: ", String::humanize_size(usage));

Dictionary info = OS::get_singleton()->get_process_memory_info();
UtilityFunctions::print("Peak: ", String::humanize_size(int64_t(info["peak"])));
```

## Guides

- [Guide: Process-Memory](Process-Memory)
- [User Data Folder](User-Data-Folder)
