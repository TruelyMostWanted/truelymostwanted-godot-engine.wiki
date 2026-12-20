# Process memory

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#77](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/77) [!82](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/82)

Show how much memory the game uses, in release builds too, and with the same number the platform's own tools show. `OS.get_static_memory_usage()` counts only the engine's own allocations and is `0` in release exports; the two new `OS` methods ask the operating system about the running process.

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Show the memory of the game](#show-the-memory-of-the-game)<br>
3\. [Add memory to the debugger monitors](#add-memory-to-the-debugger-monitors)<br>
4\. [Print the details](#print-the-details)<br>
5\. [Reference](#reference)<br>
6\. [Further](#further)<br>
&emsp;6.1\. [Platforms](#platforms)<br>
&emsp;6.2\. [Limitations](#limitations)<br>
&emsp;6.3\. [Related](#related)
<!-- /toc -->

## How it works

`OS.get_process_memory_usage()` returns one number in bytes: what Task Manager shows on Windows, the resident set on Linux and Android, and the physical footprint (the value the system compares with the memory limit) on macOS and iOS. `OS.get_process_memory_info()` returns a `Dictionary` with `resident`, `private`, `heap` and `peak`; a value the platform can't give is `-1`. Use `heap` to hunt leaks (it grows when native allocations are not freed) and `peak` for the highest value of a session.

Full API: [OS](Class-OS).

## Show the memory of the game

Update a label from a `Timer`; reading takes a few microseconds.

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
void MemoryDisplay::_on_timer_timeout() {
	uint64_t usage = OS::get_singleton()->get_process_memory_usage();
	get_node<Label>("MemoryLabel")->set_text("Memory: " + String::humanize_size(usage));
}
```

![Running game with a label showing Memory: 558.5 MiB](images/Process-Memory/memory-label.png)

## Add memory to the debugger monitors

Register a custom monitor; it appears under **Debugger > Monitors**.

**GDScript**
```gdscript
func _ready() -> void:
	Performance.add_custom_monitor("game/process_memory_mib", func() -> float:
		return OS.get_process_memory_usage() / 1048576.0)
```

**C#**
```csharp
Performance.AddCustomMonitor("game/process_memory_mib", Callable.From(() => OS.GetProcessMemoryUsage() / 1048576.0));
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

To record it to a file with the other metrics, see [Performance Recorder](Performance-Recorder).

## Print the details

**GDScript**
```gdscript
var info := OS.get_process_memory_info()
for key in info:
	print(key, ": ", "unknown" if info[key] == -1 else String.humanize_size(info[key]))
```

**C#**
```csharp
foreach (var (key, value) in OS.GetProcessMemoryInfo())
{
    long bytes = value.AsInt64();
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

`get_process_memory_info()` collects heap statistics and is slower; don't call it every frame.

![Editor Output panel listing resident, private, peak and heap memory of the game; heap shows unknown on Windows](images/Process-Memory/memory-details.png)

## Reference

| Call | Does |
|---|---|
| `OS.get_process_memory_usage()` | One value in bytes, cheap. |
| `OS.get_process_memory_info()` | `Dictionary` with `resident`, `private`, `heap`, `peak`; `-1` if unknown; slower. |

## Further

### Platforms

| Platform | Not available (`-1`) |
|---|---|
| Windows | `heap` |
| Linux, Android | `heap` with musl instead of glibc |
| macOS, iOS | none |
| Web | `private`; `resident` is the WebAssembly memory, which only grows |

### Limitations

- No tracking per allocation and no GPU memory (use `RenderingServer.get_rendering_info()`).
- All values are bytes.

### Related

- [Performance Recorder](Performance-Recorder) records the memory every frame.

Issue: #77
