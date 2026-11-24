# Process memory

`OS.get_static_memory_usage()` counts only the engine's own allocations and returns `0` in release exports, and `OS.get_memory_info()` describes the system. Two `OS` methods ask the operating system directly about the running process, in every build and on every platform.

| Method | Returns |
|---|---|
| `get_process_memory_usage()` | one number in bytes, the best one per platform; cheap, no allocation; `0` if unknown |
| `get_process_memory_info()` | `Dictionary` with `resident`, `private`, `peak` and `heap` in bytes (`-1` if unknown) |

`get_process_memory_usage()` is the value the platform's own tools show: Task Manager on Windows, `top`/RSS on Linux and Android, the Xcode memory gauge on macOS and iOS.

<!-- toc -->
**Contents**

1\. [Quick start](#quick-start)<br>
2\. [Reference](#reference)<br>
3\. [Platforms](#platforms)<br>
4\. [Limitations](#limitations)
<!-- /toc -->

## Quick start

**GDScript**
```gdscript
func _on_timer_timeout() -> void:
	$MemoryLabel.text = "Memory: " + String.humanize_size(OS.get_process_memory_usage())

var info := OS.get_process_memory_info()
for key in info:
	var value: int = info[key]
	print(key, ": ", "unknown" if value == -1 else String.humanize_size(value))
```

**C#**
```csharp
private void OnTimerTimeout()
{
    ulong usage = OS.GetProcessMemoryUsage();
    GetNode<Label>("MemoryLabel").Text = $"Memory: {usage / (1024.0 * 1024.0):F1} MiB";
}

Godot.Collections.Dictionary info = OS.GetProcessMemoryInfo();
foreach (var (key, value) in info)
{
    long bytes = (long)value;
    GD.Print($"{key}: {(bytes == -1 ? "unknown" : $"{bytes / (1024 * 1024)} MiB")}");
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

Dictionary info = OS::get_singleton()->get_process_memory_info();
Array keys = info.keys();
for (int i = 0; i < keys.size(); i++) {
	int64_t value = info[keys[i]];
	UtilityFunctions::print(keys[i], ": ", value == -1 ? String("unknown") : String::humanize_size(value));
}
```

Reading is cheap (a few microseconds), but not needed every frame. To see it in **Debugger > Monitors**, register a custom monitor:

```gdscript
func _ready() -> void:
	Performance.add_custom_monitor("game/process_memory_mib", func() -> float:
		return OS.get_process_memory_usage() / 1048576.0)
```
```csharp
Performance.AddCustomMonitor("game/process_memory_mib", Callable.From(() => OS.GetProcessMemoryUsage() / 1048576.0));
```
```cpp
Performance::get_singleton()->add_custom_monitor("game/process_memory_mib", callable_mp(this, &MyGame::get_process_memory_mib));
```

## Reference

| Key | Windows | Linux, Android | macOS, iOS, visionOS | Web |
|---|---|---|---|---|
| `resident` | working set | resident set | resident size | WebAssembly memory |
| `private` | private commit charge | resident memory that is not shared or file-backed | physical footprint | -1 |
| `peak` | peak working set | highest resident set | highest resident size | = `resident` |
| `heap` | -1 | used `malloc` memory (glibc, Android) | used `malloc` memory | used `malloc` memory |

Which value to use:

- **Memory budget on mobile:** `get_process_memory_usage()` (iOS: the physical footprint the system compares with the memory limit; Android: resident set).
- **Leak hunting:** `heap` grows when native allocations are not freed; `resident` also contains drivers, shared textures and the .NET runtime.
- **Windows commit limit:** `private`. **Highest value of a session:** `peak` (never goes down).

## Platforms

| Platform | Works | Notes |
|---|---|---|
| Windows | ✔ | `GetProcessMemoryInfo()`. `heap` is `-1`. |
| Linux | ✔ | `/proc/self/statm` and `getrusage()`. `heap` needs glibc (`-1` with musl). BSD: only `peak`, unless `/proc` is mounted. |
| macOS | ✔ | `task_info(TASK_VM_INFO)`, `malloc_zone_statistics()`. |
| Android | ✔ | Like Linux; `heap` from bionic's `mallinfo()`. |
| iOS | ✔ | Like macOS, allowed in the app sandbox. visionOS too. |
| Web | ✔ | `resident` and usage are the WebAssembly memory size, `heap` the used `malloc` memory, `private` is `-1`. Works single-threaded. WebAssembly memory only grows: `resident` stays high after a free, `heap` goes down. |

## Limitations

- No per-allocation tracking (use a debug build with `get_static_memory_usage()` or an external profiler), no GPU memory (`RenderingServer.get_rendering_info()`), no new `Performance` monitors.
- `get_process_memory_usage()` takes a few microseconds and never allocates; `get_process_memory_info()` is slower (heap statistics), do not call it every frame.
- All values are bytes.

Classes: [OS](Class-OS).
Issue: #77
