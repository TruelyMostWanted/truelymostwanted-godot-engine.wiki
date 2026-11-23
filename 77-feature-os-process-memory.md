# Reading the memory of the running process

<!-- toc -->
**Contents**

1\. [Introduction](#introduction)<br>
2\. [References](#references)<br>
3\. [What is not covered](#what-is-not-covered)<br>
4\. [One number for a memory display](#one-number-for-a-memory-display)<br>
5\. [Details: resident, private, peak, heap](#details-resident-private-peak-heap)<br>
6\. [Watching memory over time](#watching-memory-over-time)<br>
7\. [Which value to use](#which-value-to-use)<br>
8\. [Limitations](#limitations)
<!-- /toc -->

## Introduction

Godot had no way to read the memory of the running game in a release export:

- `OS.get_static_memory_usage()` and `Performance.MEMORY_STATIC` count only what the engine allocates itself, and only in debug builds. In release exports they return `0`.
- `OS.get_memory_info()` describes the **system** (physical, free, available memory), not the game.
- C# can use `System.Diagnostics.Process`, which is expensive and not available in GDScript or GDExtension.

This engine adds two methods to `OS` that ask the operating system directly, in every build and on every platform:

| Method | Returns |
|---|---|
| `get_process_memory_usage()` | one number in bytes, the best one per platform; cheap, no allocation |
| `get_process_memory_info()` | `Dictionary` with `resident`, `private`, `peak` and `heap` in bytes (`-1` if unknown) |

## References

- [Class-OS](Class-OS)
- Issue: [#77](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/77)
- Checks: [`77-feature-os-process-memory/`](https://github.com/TruelyMostWanted/godot-custom-build-project/tree/main/godot-project/77-feature-os-process-memory) in godot-custom-build-project

## What is not covered

- No per-allocation tracking: the values say *how much*, not *who* allocated it. Use a debug build and `get_static_memory_usage()`, or an external profiler, for that.
- No GPU memory: video memory stays in `RenderingServer.get_rendering_info()` (`RENDERING_INFO_VIDEO_MEM_USED`).
- No new `Performance` monitors. Register a custom monitor yourself if you want the value in the editor's Monitors tab (see below).

## One number for a memory display

`get_process_memory_usage()` is the value the platform's own tools show: Task Manager on Windows, `top`/RSS on Linux and Android, the Xcode memory gauge on macOS and iOS.

**GDScript**
```gdscript
func _on_timer_timeout() -> void:
	$MemoryLabel.text = "Memory: " + String.humanize_size(OS.get_process_memory_usage())
```

**C#**
```csharp
private void OnTimerTimeout()
{
    ulong usage = OS.GetProcessMemoryUsage();
    GetNode<Label>("MemoryLabel").Text = $"Memory: {usage / (1024.0 * 1024.0):F1} MiB";
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/label.hpp>
#include <godot_cpp/classes/os.hpp>

using namespace godot;

void MemoryDisplay::_on_timer_timeout() {
	uint64_t usage = OS::get_singleton()->get_process_memory_usage();
	get_node<Label>("MemoryLabel")->set_text("Memory: " + String::humanize_size(usage));
}
```

## Details: resident, private, peak, heap

`get_process_memory_info()` returns four values. Each is `-1` if the platform can't report it.

| Key | Windows | Linux, Android | macOS, iOS, visionOS | Web |
|---|---|---|---|---|
| `resident` | working set | resident set | resident size | WebAssembly memory |
| `private` | private commit charge | resident memory that is not shared or file-backed | physical footprint | -1 |
| `peak` | peak working set | highest resident set | highest resident size | = `resident` |
| `heap` | -1 | used `malloc` memory (glibc, Android) | used `malloc` memory | used `malloc` memory |

**GDScript**
```gdscript
var info := OS.get_process_memory_info()
for key in info:
	var value: int = info[key]
	print(key, ": ", "unknown" if value == -1 else String.humanize_size(value))
```

**C#**
```csharp
Godot.Collections.Dictionary info = OS.GetProcessMemoryInfo();
foreach (var (key, value) in info)
{
    long bytes = (long)value;
    GD.Print($"{key}: {(bytes == -1 ? "unknown" : $"{bytes / (1024 * 1024)} MiB")}");
}
```

**C++ (GDExtension)**
```cpp
Dictionary info = OS::get_singleton()->get_process_memory_info();
Array keys = info.keys();
for (int i = 0; i < keys.size(); i++) {
	int64_t value = info[keys[i]];
	UtilityFunctions::print(keys[i], ": ", value == -1 ? String("unknown") : String::humanize_size(value));
}
```

## Watching memory over time

The usage is cheap (a few microseconds), but reading it every frame is not needed. Read it every few frames or with a timer, and register a custom monitor to see it in the editor's **Debugger > Monitors** tab:

**GDScript**
```gdscript
func _ready() -> void:
	Performance.add_custom_monitor("game/process_memory_mib", func() -> float:
		return OS.get_process_memory_usage() / 1048576.0)
```

**C#**
```csharp
public override void _Ready()
{
    Performance.AddCustomMonitor("game/process_memory_mib", Callable.From(() => OS.GetProcessMemoryUsage() / 1048576.0));
}
```

**C++ (GDExtension)**
```cpp
double MyGame::get_process_memory_mib() const {
	return OS::get_singleton()->get_process_memory_usage() / 1048576.0;
}

void MyGame::_ready() {
	Performance::get_singleton()->add_custom_monitor("game/process_memory_mib", callable_mp(this, &MyGame::get_process_memory_mib));
}
```

## Which value to use

- **Memory budget on mobile:** `get_process_memory_usage()`. On iOS it is the physical footprint, the value the system compares with the app's memory limit before it terminates the app. On Android it is the resident set.
- **Leak hunting in long runs:** `heap` grows when native allocations are not freed; `resident` also contains drivers, textures in shared memory and the .NET runtime.
- **Windows commit limit:** `private` is the commit charge; it grows even for memory that is paged out.
- **Highest value of a session:** `peak`. It never goes down.

## Limitations

| Platform | Works | Notes |
|---|---|---|
| Windows | ✔ | `GetProcessMemoryInfo()`. `heap` is `-1`. |
| Linux | ✔ | `/proc/self/statm` and `getrusage()`. `heap` needs glibc (`-1` with musl). BSD: only `peak`, unless `/proc` is mounted. |
| macOS | ✔ | `task_info(TASK_VM_INFO)`, `malloc_zone_statistics()`. |
| Android | ✔ | Same as Linux; `heap` from bionic's `mallinfo()`. |
| iOS | ✔ | Same as macOS, allowed in the app sandbox. visionOS too. |
| Web | ✔ | `resident` and the usage are the WebAssembly memory size, `heap` the used `malloc` memory, `private` is `-1`. Works in the single-threaded export. |

- **Speed:** `get_process_memory_usage()` takes a few microseconds (one `/proc` read on Linux and Android, one system call on the other platforms) and never allocates. `get_process_memory_info()` is slower because of the heap statistics; don't call it every frame.
- **Web:** WebAssembly memory only grows. After a large allocation is freed, `resident` stays high; `heap` goes down.
- **Units:** all values are bytes. `get_process_memory_usage()` returns `0` instead of `-1` when it is unknown.
