# Performance recorder

`Performance` gives values for the current moment, and its time monitors are the **maximum of the last second**. The debugger profiler samples once per second and exists only in debug builds. Neither tells you how long *each* frame took in a release export on a phone or in a browser.

`PerformanceRecorder` is an engine singleton that records **one row per frame** (or every N frames) into a ring buffer and appends the rows to a CSV file:

- exact per-frame engine timings: frame time, process time, physics time, physics steps,
- `Performance` monitors (FPS, objects, draw calls, video memory, ...),
- process memory (`OS.get_process_memory_usage()`, see [Process-Memory](Process-Memory)),
- GPU time of the root viewport,
- metrics your game pushes from GDScript, C# or GDExtension,
- `Performance` custom monitors and native metric sources of engine modules, such as the .NET runtime metrics (`dotnet`).

It works in release builds, without the editor or debugger, on Windows, Linux, macOS, Android, iOS and Web. The CSV opens in any spreadsheet program, pandas or a plotting tool.

| Class | Role |
|---|---|
| [PerformanceRecorder](Class-PerformanceRecorder) | singleton: start, stop, flush, push metrics, read columns |
| [PerformanceRecordingProfile](Class-PerformanceRecordingProfile) | `Resource`: columns, intervals, buffer size, CSV path |

Full API: [PerformanceRecorder](Class-PerformanceRecorder), [PerformanceRecordingProfile](Class-PerformanceRecordingProfile).

<!-- toc -->
**Contents**

1\. [Record frame times to a CSV file](#record-frame-times-to-a-csv-file)<br>
2\. [Choose the columns with a profile](#choose-the-columns-with-a-profile)<br>
3\. [Push your own metrics](#push-your-own-metrics)<br>
4\. [Start from the project settings or the command line](#start-from-the-project-settings-or-the-command-line)<br>
5\. [Keep only the last seconds](#keep-only-the-last-seconds)<br>
6\. [Mobile, Web and platforms](#mobile-web-and-platforms)<br>
7\. [Record .NET runtime metrics](#record-net-runtime-metrics)<br>
8\. [Add a metric source in a C++ module](#add-a-metric-source-in-a-c-module)<br>
9\. [Cost](#cost)<br>
10\. [Limitations](#limitations)
<!-- /toc -->

## Record frame times to a CSV file

Without a profile, the recorder uses the default columns: `frame`, `time_usec`, `frame_time`, `process_time`, `physics_time`, `physics_steps`, `process_memory`, `recorder_time`, and the monitors `time/fps`, `memory/static`, `object/objects`, `object/nodes`, `raster/total_objects_drawn`, `raster/total_primitives_drawn`, `raster/total_draw_calls`, `video/video_mem`. The file goes to `user://performance/<date>_<time>.csv`.

**GDScript**
```gdscript
func _ready() -> void:
	PerformanceRecorder.recording_stopped.connect(func(path): print("CSV written to ", ProjectSettings.globalize_path(path)))
	PerformanceRecorder.start()

func _exit_tree() -> void:
	PerformanceRecorder.stop()
```

**C#**
```csharp
public override void _Ready()
{
    PerformanceRecorder.RecordingStopped += path => GD.Print($"CSV written to {ProjectSettings.GlobalizePath(path)}");
    PerformanceRecorder.Start();
}

public override void _ExitTree()
{
    PerformanceRecorder.Stop();
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/performance_recorder.hpp>

using namespace godot;

void Game::_ready() {
	PerformanceRecorder::get_singleton()->start();
}

void Game::_exit_tree() {
	PerformanceRecorder::get_singleton()->stop();
}
```

A CSV file looks like this (times in microseconds, memory in bytes):

```csv
frame,time_usec,frame_time,process_time,physics_time,physics_steps,process_memory,recorder_time,time/fps,...
1203,16702,2310,1904,288,1,187654144,3,60,...
1204,33391,2276,1880,0,0,187654144,2,60,...
```

Missing values are empty cells, for example a metric that was never set.

## Choose the columns with a profile

A `PerformanceRecordingProfile` selects the columns, intervals and output. Create one in the Inspector (**New Resource > PerformanceRecordingProfile**) and save it as `.tres`, or build it in code.

**GDScript**
```gdscript
var profile := PerformanceRecordingProfile.new()
profile.builtins = [PerformanceRecorder.BUILTIN_FRAME_TIME, PerformanceRecorder.BUILTIN_GPU_TIME, PerformanceRecorder.BUILTIN_PROCESS_MEMORY]
profile.monitors = [Performance.TIME_FPS, Performance.RENDER_TOTAL_DRAW_CALLS_IN_FRAME]
profile.sample_interval_frames = 2 # One row every second frame.
profile.output_path = "user://perf/{platform}_{date}_{time}.csv"
PerformanceRecorder.start(profile)
```

**C#**
```csharp
var profile = new PerformanceRecordingProfile
{
    Builtins = [(int)PerformanceRecorder.Builtin.FrameTime, (int)PerformanceRecorder.Builtin.GpuTime, (int)PerformanceRecorder.Builtin.ProcessMemory],
    Monitors = [(int)Performance.Monitor.TimeFps, (int)Performance.Monitor.RenderTotalDrawCallsInFrame],
    SampleIntervalFrames = 2,
    OutputPath = "user://perf/{platform}_{date}_{time}.csv",
};
PerformanceRecorder.Start(profile);
```

**C++ (GDExtension)**
```cpp
Ref<PerformanceRecordingProfile> profile;
profile.instantiate();
PackedInt32Array builtins;
builtins.push_back(PerformanceRecorder::BUILTIN_FRAME_TIME);
builtins.push_back(PerformanceRecorder::BUILTIN_GPU_TIME);
profile->set_builtins(builtins);
profile->set_output_path("user://perf/{platform}_{date}_{time}.csv");
PerformanceRecorder::get_singleton()->start(profile);
```

| Builtin | Column | Unit |
|---|---|---|
| `BUILTIN_FRAME` | `frame` | `Engine.get_process_frames()` |
| `BUILTIN_TIME_USEC` | `time_usec` | µs since start |
| `BUILTIN_FRAME_TIME` | `frame_time` | µs of engine work this frame (physics + process + rendering), without waiting |
| `BUILTIN_PROCESS_TIME` | `process_time` | µs of process + rendering |
| `BUILTIN_PHYSICS_TIME` | `physics_time` | µs of the longest physics step |
| `BUILTIN_PHYSICS_STEPS` | `physics_steps` | count |
| `BUILTIN_PROCESS_MEMORY` | `process_memory` | bytes, read every `process_memory_interval_frames` |
| `BUILTIN_PROCESS_MEMORY_PEAK` | `process_memory_peak` | bytes, highest value read since start |
| `BUILTIN_GPU_TIME` | `gpu_time` | ms, root viewport, a few frames late; 0 on Compatibility and Web |
| `BUILTIN_RECORDER_TIME` | `recorder_time` | µs the recorder itself needed for this row |

Set `include_custom_monitors` to also record every custom monitor of `Performance` (they call a `Callable` per row, so they are opt-in).

## Push your own metrics

Register a metric once, keep its id, and set it whenever it changes. A **gauge** keeps its value; a **counter** is summed and reset after each row. `set_metric()` and `add_metric()` are lock-free and can be called from any thread.

**GDScript**
```gdscript
var enemies_id := PerformanceRecorder.register_metric(&"enemies_alive")
var spawned_id := PerformanceRecorder.register_metric(&"enemies_spawned", PerformanceRecorder.METRIC_COUNTER)

func _process(_delta: float) -> void:
	PerformanceRecorder.set_metric(enemies_id, get_tree().get_node_count_in_group(&"enemies"))

func spawn_enemy() -> void:
	PerformanceRecorder.add_metric(spawned_id, 1)
```

**C#**
```csharp
private readonly int _enemiesId = PerformanceRecorder.RegisterMetric("enemies_alive");
private readonly int _spawnedId = PerformanceRecorder.RegisterMetric("enemies_spawned", PerformanceRecorder.MetricKind.Counter);

public override void _Process(double delta)
{
    PerformanceRecorder.SetMetric(_enemiesId, GetTree().GetNodeCountInGroup("enemies"));
}

private void SpawnEnemy() => PerformanceRecorder.AddMetric(_spawnedId, 1);
```

**C++ (GDExtension)**
```cpp
int enemies_id = PerformanceRecorder::get_singleton()->register_metric("enemies_alive");
// Each frame:
PerformanceRecorder::get_singleton()->set_metric(enemies_id, enemies.size());
```

The columns are fixed when recording starts. With an empty `metrics` list, every metric registered at that moment is recorded. Metrics named in `metrics` that are not registered yet are registered as gauges, so a profile used at startup can list metrics the game registers later.

## Start from the project settings or the command line

| Way | How |
|---|---|
| API | `PerformanceRecorder.start(profile)` |
| Project settings | `debug/performance_recording/enabled`, `.../profile` (a `.tres`), `.../output_path` (overrides the profile's path) |
| Command line | `--record-performance <file>` and `--record-performance-profile <file>` |

The project settings take effect in the running game, not in the editor. Use feature tags to record only in some exports, for example `debug/performance_recording/enabled.web = false`. The command line options also work with release export templates. For a reproducible benchmark run:

```powershell
game.exe --record-performance user://bench.csv --record-performance-profile res://perf/bench.tres --fixed-fps 60 --quit-after 3600
```

`--fixed-fps` gives every frame the same delta, `--quit-after` stops after 3600 frames; the remaining rows are written when the engine quits.

## Keep only the last seconds

With `flush_interval_frames = 0` nothing is written until `flush()` or `stop()`, and the ring buffer keeps only the last `buffer_frames` rows. Use it to capture "the last 10 seconds before a hitch", or for in-game graphs with `get_column()`.

**GDScript**
```gdscript
func _ready() -> void:
	var profile := PerformanceRecordingProfile.new()
	profile.flush_interval_frames = 0
	profile.buffer_frames = 600 # 10 s at 60 FPS.
	profile.output_path = "user://hitches/{date}_{time}.csv"
	PerformanceRecorder.start(profile)

func _process(delta: float) -> void:
	if delta > 0.1:
		PerformanceRecorder.flush() # Writes the last 600 rows.
	var frame_times := PerformanceRecorder.get_column(&"frame_time") # Oldest first, for an in-game graph.
```

**C#**
```csharp
public override void _Process(double delta)
{
    if (delta > 0.1)
    {
        PerformanceRecorder.Flush();
    }
    double[] frameTimes = PerformanceRecorder.GetColumn("frame_time");
}
```

**C++ (GDExtension)**
```cpp
PackedFloat64Array frame_times = PerformanceRecorder::get_singleton()->get_column("frame_time");
```

## Mobile, Web and platforms

- **Android, iOS:** the system can kill the app in the background without a clean shutdown. Rows that are not written yet are lost, so keep `flush_interval_frames` short (default 300) and flush when the app is paused:

  ```gdscript
  func _notification(what: int) -> void:
  	if what == NOTIFICATION_APPLICATION_PAUSED or what == NOTIFICATION_APPLICATION_FOCUS_OUT:
  		PerformanceRecorder.flush()
  ```
  Get the file with `adb pull` (Android) or from the app container (iOS, Xcode or the Files app).
- **Web:** everything runs on the main thread. A flush is split over several frames by `flush_budget_usec` (default 2000 µs per frame). Every chunk opens, appends and closes the file, so `user://` (IndexedDB) is synced. Use a smaller `buffer_frames` to save memory, and offer the file as a download:

  ```gdscript
  var path := PerformanceRecorder.get_output_path()
  PerformanceRecorder.stop()
  JavaScriptBridge.download_buffer(FileAccess.get_file_as_bytes(path), path.get_file(), "text/csv")
  ```
- **GPU time** is `0` with the Compatibility renderer (GLES3) and on Web (no GPU timestamps in WebGL).

| Platform | Recorder | Process memory | GPU time |
|---|---|---|---|
| Windows, Linux, macOS | yes | yes | Forward+/Mobile yes, Compatibility 0 |
| Android, iOS | yes | yes | Vulkan/Metal yes, Compatibility 0 |
| Web | yes (single-threaded, flush split by budget) | yes (heap size) | 0 |

## Record .NET runtime metrics

In .NET builds of Godot, the C# module registers the native metric source **`dotnet`** as soon as the .NET runtime is initialized. Add `"dotnet"` to `metric_sources` of the profile to record garbage collector, allocation, thread pool and JIT values next to the frame times. The same values are also `Performance` custom monitors `dotnet/<name>`, so they show up in the editor's **Debugger > Monitors** tab while the game runs.

| Column `dotnet/...` | Unit | .NET API | Meaning |
|---|---|---|---|
| `gc_allocated_bytes` | bytes | `GC.GetTotalAllocatedBytes(false)` | total allocated on the managed heap since the process started |
| `gc_total_memory_bytes` | bytes | `GC.GetTotalMemory(false)` | bytes currently thought to be allocated (live estimate) |
| `gc_heap_size_bytes` | bytes | `GC.GetGCMemoryInfo().HeapSizeBytes` | heap size after the last collection |
| `gc_fragmented_bytes` | bytes | `GCMemoryInfo.FragmentedBytes` | free space inside the heap after the last collection |
| `gc_committed_bytes` | bytes | `GCMemoryInfo.TotalCommittedBytes` | memory committed by the GC after the last collection |
| `gc_pause_time_percent` | % | `GCMemoryInfo.PauseTimePercentage` | share of time paused by GC, as of the last collection |
| `gc_pause_total_ms` | ms | `GC.GetTotalPauseDuration()` | total GC pause time since the process started |
| `gc_collections_gen0/1/2` | count | `GC.CollectionCount(n)` | collections per generation since the process started (gen 0 counts every collection) |
| `threadpool_threads` | count | `ThreadPool.ThreadCount` | thread pool threads |
| `threadpool_pending` | count | `ThreadPool.PendingWorkItemCount` | queued work items |
| `threadpool_completed` | count | `ThreadPool.CompletedWorkItemCount` | completed work items since the process started |
| `lock_contentions` | count | `Monitor.LockContentionCount` | contended `lock` statements since the process started |
| `jit_compiled_methods` | count | `JitInfo.GetCompiledMethodCount(false)` | methods compiled by the JIT |
| `gc_allocated_bytes_delta` | bytes | | allocated since the previous row (recorder only) |
| `gc_collections_delta` | count | | collections since the previous row (recorder only) |
| `gc_pause_delta_ms` | ms | | GC pause time since the previous row (recorder only) |

The deltas are empty in the first row of a recording. Totals and deltas let you find the frames that allocate and the frames where a collection caused a spike in `frame_time`.

**GDScript**
```gdscript
func _ready() -> void:
	if not PerformanceRecorder.has_metric_source(&"dotnet"):
		return # Not a .NET build, or Web.
	var profile := PerformanceRecordingProfile.new()
	profile.metric_sources = PackedStringArray(["dotnet"])
	PerformanceRecorder.start(profile)
	print(Performance.get_custom_monitor(&"dotnet/gc_allocated_bytes"))
```

**C#**
```csharp
public override void _Ready()
{
    var profile = new PerformanceRecordingProfile { MetricSources = ["dotnet"] };
    PerformanceRecorder.Start(profile);
    GD.Print(Performance.GetCustomMonitor("dotnet/gc_collections_gen0"));
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/performance.hpp>
#include <godot_cpp/classes/performance_recorder.hpp>
#include <godot_cpp/classes/performance_recording_profile.hpp>
#include <godot_cpp/variant/utility_functions.hpp>

using namespace godot;

void Game::_ready() {
	PerformanceRecorder *recorder = PerformanceRecorder::get_singleton();
	if (!recorder->has_metric_source("dotnet")) {
		return;
	}
	Ref<PerformanceRecordingProfile> profile;
	profile.instantiate();
	PackedStringArray sources;
	sources.push_back("dotnet");
	profile->set_metric_sources(sources);
	recorder->start(profile);
	UtilityFunctions::print(Performance::get_singleton()->get_custom_monitor("dotnet/gc_heap_size_bytes"));
}
```

A CSV file with the source looks like this:

```csv
frame,...,dotnet/gc_allocated_bytes,...,dotnet/gc_collections_gen0,...,dotnet/gc_allocated_bytes_delta,dotnet/gc_collections_delta,dotnet/gc_pause_delta_ms
1203,...,48211456,...,12,...,,,
1204,...,48236032,...,12,...,24576,0,0
```

**Cost.** One row is a single call from C++ into .NET that writes all 15 values into a buffer owned by the engine; the deltas are computed in C++. `GC.GetGCMemoryInfo()` allocates, so it is only called again after a collection (its values only change then); in steady state sampling does **not allocate** and does not disturb the values it measures. The `Performance` monitors share one cached sample per frame, so the Monitors tab costs one call into .NET per update instead of one per monitor. `System.Diagnostics.Process` is not used; process memory comes from `OS.get_process_memory_usage()` (column `process_memory`).

**Platforms.**

| Platform | `dotnet` source | Notes |
|---|---|---|
| Windows, Linux, macOS | yes | all values |
| Android | yes | Mono runtime: the last-collection values and the pause time can be `0` |
| iOS | yes | NativeAOT: `jit_compiled_methods` is `0` |
| Web | no | .NET is not supported on Web; the source and the monitors do not exist |

The default profile does not include `dotnet`; the source is also absent in builds without .NET. `PerformanceRecorder.has_metric_source(&"dotnet")` tells whether it is available.

## Add a metric source in a C++ module

Engine modules can add their own columns through the C++ interface `PerformanceRecorder::MetricSource`. A profile selects a source by name in `metric_sources`; its columns are named `<source>/<value>`. This is not exposed to scripts or GDExtension: push metrics with `set_metric()` instead.

```cpp
struct MyModuleMetrics : public PerformanceRecorder::MetricSource {
	void get_metric_names(Vector<StringName> &r_names) const override {
		r_names.push_back("queue_length");
		r_names.push_back("cache_hits");
	}
	void sample(double *r_values) override { // Main thread, once per row, no allocation.
		r_values[0] = queue.size();
		r_values[1] = cache_hits;
	}
};

static MyModuleMetrics metrics;
PerformanceRecorder::get_singleton()->register_metric_source("my_module", &metrics);
// Before the module is unloaded:
PerformanceRecorder::get_singleton()->unregister_metric_source("my_module");
```

## Cost

- **Not recording:** one `bool` check per frame.
- **Recording:** all memory is allocated in `start()` (`columns × buffer_frames × 8` bytes, about 0.5 MB for 16 columns × 3600 frames). Per row there is no allocation and no lock. Process memory is read every 30 frames by default.
- **Flush:** rows are formatted into a reused buffer and appended with one write per chunk, every `flush_interval_frames` rows.
- **Measured** (Windows, headless, 20 columns): average 33.6–35.6 µs per row, maximum 565–643 µs on flush frames. The `recorder_time` column shows the cost per row.

## Limitations

- The frame in which `stop()` is called is not recorded.
- At most 256 pushed metrics.
- `start()`, `stop()`, `flush()` and `get_column()` must be called on the main thread.
- The columns are fixed at `start()`; metrics registered later need a new `start()`.
- `gpu_time` lags a few frames behind and uses the root viewport only. `stop()` turns off GPU time measurement on the root viewport, also if a script had turned it on itself.
- Crashes: up to `flush_interval_frames` rows are lost; the recorder does not write from crash handlers.
- An existing file at the output path is overwritten; use `{date}` and `{time}` for unique names.
- .NET runtime metrics: no per-type allocation tracking and no EventPipe tracing; not available on Web.
- Summary statistics (min, average, percentiles) and budget checks come with [#80](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/80).
- No editor UI, no binary format, no network streaming. For zone-level analysis use an external profiler build (`profiler=tracy`).

See also: [Process-Memory](Process-Memory).

Issues: #78, #79
