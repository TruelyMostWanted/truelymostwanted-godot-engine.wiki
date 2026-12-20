# OS

> [!IMPORTANT]
> **EXTENDED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#77](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/77)

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Provides access to common operating system functionalities.

> This page lists only what this engine adds to `OS`. Everything else is described in the official [OS](https://docs.godotengine.org/en/stable/classes/class_os.html) class reference.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Methods](#methods)<br>
4\. [Method Descriptions](#method-descriptions)<br>
&emsp;4.1\. [get_process_memory_info](#get_process_memory_info)<br>
&emsp;4.2\. [get_process_memory_usage](#get_process_memory_usage)
<!-- /toc -->

## Description

`get_static_memory_usage()` only counts what the engine allocates itself and returns `0` in release builds. `get_memory_info()` describes the **system** (physical, free and available memory), not the running game. This engine adds two methods that return the memory of the **running process**, in every build (editor, debug and release exports) and on every platform, including the Web.

- `get_process_memory_usage()` returns one number, the best one per platform. It does not allocate and is cheap enough to be called every few frames.
- `get_process_memory_info()` returns a `Dictionary` with `resident`, `private`, `peak` and `heap`.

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

## Tutorials

- [Guide: Process-Memory](Process-Memory)

## Methods

| Return | Signature |
|---|---|
| `Dictionary` | [get_process_memory_info](#get_process_memory_info)() *const* |
| `int` | [get_process_memory_usage](#get_process_memory_usage)() *const* |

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
