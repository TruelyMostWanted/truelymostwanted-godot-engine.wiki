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
2\. [Methods](#methods)<br>
3\. [What Applies When](#what-applies-when)<br>
&emsp;3.1\. [--user-dir](#--user-dir)<br>
4\. [Method Descriptions](#method-descriptions)<br>
&emsp;4.1\. [get_process_memory_info](#get_process_memory_info)<br>
&emsp;4.2\. [get_process_memory_usage](#get_process_memory_usage)<br>
5\. [Decisions](#decisions)<br>
&emsp;5.1\. [Why does a wrong folder stop the game?](#why-does-a-wrong-folder-stop-the-game)<br>
&emsp;5.2\. [Why is there no method to change the folder later?](#why-is-there-no-method-to-change-the-folder-later)<br>
&emsp;5.3\. [Why `--user-dir`?](#why---user-dir)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Description

This engine adds two methods that return the memory of the **running process**, and a start parameter that chooses the `user://` folder for one run.

- [get_process_memory_usage](#get_process_memory_usage) returns one number, the best one per platform.
- [get_process_memory_info](#get_process_memory_info) returns a `Dictionary` with `resident`, `private`, `peak` and `heap`.
- Both work in every build (editor, debug and release exports) and on every platform, including the Web.
- [--user-dir](#--user-dir) chooses the folder. `OS` has no new method, but `get_user_data_dir()` returns the chosen folder. Guide: [User-Data-Folder](User-Data-Folder).

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `Dictionary` | [get_process_memory_info](#get_process_memory_info)() *const* |
| 0.1.0 | `int` | [get_process_memory_usage](#get_process_memory_usage)() *const* |

## What Applies When

### --user-dir
`--user-dir <path>`

Uses this folder for everything in `user://`: files of the game, logs, shader and pipeline caches.

| When | What applies |
|---|---|
| The folder is missing | It is created, with the folders above it. Nothing in it is ever deleted. |
| A relative path | It starts in the project folder, in an export in the folder of the program. On web, Android and iOS, it starts in the storage of the app. |
| Spaces, a slash at the end | Spaces are allowed, in quotes as usual. A slash at the end makes no difference. |
| `application/config/use_custom_user_dir` is set too | `--user-dir` wins over it. `--log-file` still decides where the log goes. |
| Given twice | The last one counts. |
| At the start | The output shows `user:// folder: <full path>`. |
| The settings of the editor, `get_data_dir()` and `get_config_dir()` | They do not move. |
| After a crash of an editor started this way | The project list does not offer the recovery mode. |
| Editor, and games started from it | Accepted. |
| Debug export | Accepted. |
| Release export | Not accepted, an error: `--user-dir is not available in a release export.` |
| Project list: no project, so the project list would open | Not accepted, an error: `--user-dir needs a project. Add --path <folder>.` |
| Any invalid input (the errors of this table) | The game does not start and nothing is written. The exit code is 1. |
| No path, an empty path, or another parameter follows directly | `Missing folder after --user-dir.` |
| A file | `Can't use <full path> as the user:// folder: it is a file.` |
| A folder that cannot be created | `Can't use <full path> as the user:// folder: it cannot be created.` |
| A folder without write access | `Can't use <full path> as the user:// folder: no write access.` |
| `user://test`, `res://test` or another prefix | `Can't use user://test as the user:// folder: not a path of the system.` |
| The folder is wrong in "Run Instances" or "Main Run Args" | The editor shows the error and starts no game. |
| `get_user_data_dir()` with `--user-dir` | Returns the full path of the chosen folder. |
| `create_instance()` with `--user-dir` | The new game gets the same folder, unless the arguments contain another `--user-dir`. With `ApplicationParameterServer.to_arguments()`, the folder is passed only once. |
| `set_restart_on_exit()` with `--user-dir` | The restarted game gets the same folder, in the same way. |
| `create_process()` and `execute()` | They pass nothing on, because they also start other programs. |
| `get_cmdline_args()` | It does not contain `--user-dir`, as with `--path` and other parameters that the engine reads at the start. [ApplicationParameterServer](Class-ApplicationParameterServer) ([#1551](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1551)) contains it. |
| Without `--user-dir` | All methods work as before. |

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

`get_memory_info()` describes the **system** (physical, free and available memory), not the running game.

### get_process_memory_usage

`int` **get_process_memory_usage**() *const*

Returns the memory used by the running process in bytes, or `0` if it is unknown on the current platform. It is the best single number per platform:

| Platform | Value |
|---|---|
| Windows | working set |
| Linux, Android | resident set (`/proc/self/statm`) |
| macOS, iOS, visionOS | physical footprint |
| Web | size of the WebAssembly memory |

Unlike `get_static_memory_usage()`, it works in release builds and includes memory that the engine does not allocate itself (graphics drivers, libraries, the .NET runtime). It does not allocate, is thread-safe and takes a few microseconds: cheap enough to be called every few frames.

`get_static_memory_usage()` only counts what the engine allocates itself and returns `0` in release builds.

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

The `user://` folder for one run:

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

## Guides

- [Guide: Process-Memory](Process-Memory)
- [User Data Folder](User-Data-Folder)
