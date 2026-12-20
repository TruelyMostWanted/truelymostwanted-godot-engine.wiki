# PerformanceRecorder

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#78](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/78)

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Records per-frame performance metrics into a ring buffer and a CSV file.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Signals](#signals)<br>
&emsp;3.1\. [flushed(rows: `int`)](#flushedrows-int)<br>
&emsp;3.2\. [recording_started()](#recording_started)<br>
&emsp;3.3\. [recording_stopped(path: `String`)](#recording_stoppedpath-string)<br>
4\. [Enumerations](#enumerations)<br>
&emsp;4.1\. [enum Builtin](#enum-builtin)<br>
&emsp;4.2\. [enum MetricKind](#enum-metrickind)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [add_metric](#add_metric)<br>
&emsp;5.2\. [check_budget](#check_budget)<br>
&emsp;5.3\. [flush](#flush)<br>
&emsp;5.4\. [get_column](#get_column)<br>
&emsp;5.5\. [get_column_names](#get_column_names)<br>
&emsp;5.6\. [get_metric_id](#get_metric_id)<br>
&emsp;5.7\. [get_output_path](#get_output_path)<br>
&emsp;5.8\. [get_recorded_frame_count](#get_recorded_frame_count)<br>
&emsp;5.9\. [get_summary](#get_summary)<br>
&emsp;5.10\. [has_metric_source](#has_metric_source)<br>
&emsp;5.11\. [is_recording](#is_recording)<br>
&emsp;5.12\. [register_metric](#register_metric)<br>
&emsp;5.13\. [set_metric](#set_metric)<br>
&emsp;5.14\. [start](#start)<br>
&emsp;5.15\. [stop](#stop)<br>
6\. [C++ only: MetricSource](#c-only-metricsource)<br>
7\. [.NET runtime metrics](#net-runtime-metrics)<br>
8\. [Example](#example)<br>
9\. [Guides](#guides)
<!-- /toc -->

## Description

`PerformanceRecorder` records one row per frame (or every few frames, see [`PerformanceRecordingProfile.sample_interval_frames`](Class-PerformanceRecordingProfile#sample_interval_frames)) with engine timings, [Performance](https://docs.godotengine.org/en/stable/classes/class_performance.html) monitors, process memory, metrics pushed by the game, and values of native metric sources. The rows go into a ring buffer that is allocated when recording starts, and are appended to a CSV file every [`PerformanceRecordingProfile.flush_interval_frames`](Class-PerformanceRecordingProfile#flush_interval_frames) rows. It works in release builds, without the editor or debugger, on every platform including Web.

Unlike [Performance](https://docs.godotengine.org/en/stable/classes/class_performance.html), whose time monitors are the maximum of the last second, the recorder sees the exact time of every frame. The engine calls it once per frame, after rendering; when not recording, this costs a single check.

Recording can start in three ways, all with the same result: by calling `start()`, with the project setting `ProjectSettings.debug/performance_recording/enabled`, or with the command line option `--record-performance <file>` (together with `--record-performance-profile <file>`, `--fixed-fps` and `--quit-after` for benchmark runs).


**C++ (GDExtension)**
```cpp
PerformanceRecorder *recorder = PerformanceRecorder::get_singleton();
int enemies_id = recorder->register_metric("enemies_alive");
recorder->start(ResourceLoader::get_singleton()->load("res://perf/default.tres"));
recorder->set_metric(enemies_id, enemies.size());
```

**Summary and budgets:** while recording, the recorder also keeps the count, minimum, maximum and sum of every column and a fixed-size histogram, so `get_summary()` returns the statistics of the whole run, also when it is longer than the ring buffer. Frames slower than [`PerformanceRecordingProfile.hitch_threshold_usec`](Class-PerformanceRecordingProfile#hitch_threshold_usec) are counted as hitches. `check_budget()` compares the summary with a [PerformanceBudget](Class-PerformanceBudget); with the command line option `--performance-budget <file>` (or `ProjectSettings.debug/performance_recording/budget`) the budget is checked when the engine quits, and the exit code is `1` if it fails. With [`PerformanceRecordingProfile.write_summary_json`](Class-PerformanceRecordingProfile#write_summary_json), the summary is also written as JSON next to the CSV file.

```text
godot --headless --path . --fixed-fps 60 --quit-after 600 --record-performance user://perf/run.csv --performance-budget res://perf/budget.tres
```

Missing values are written as empty CSV cells and returned as `NAN` by `get_column()`: for example a gauge that was never set, or the process memory on a platform that cannot report it.

**.NET runtime metrics:** in .NET builds of Godot, the C# module registers the metric source `"dotnet"` once the .NET runtime is initialized. Add `"dotnet"` to [`PerformanceRecordingProfile.metric_sources`](Class-PerformanceRecordingProfile#metric_sources) to record the columns `dotnet/gc_allocated_bytes`, `dotnet/gc_total_memory_bytes`, `dotnet/gc_heap_size_bytes`, `dotnet/gc_fragmented_bytes`, `dotnet/gc_committed_bytes`, `dotnet/gc_pause_time_percent`, `dotnet/gc_pause_total_ms`, `dotnet/gc_collections_gen0`, `dotnet/gc_collections_gen1`, `dotnet/gc_collections_gen2`, `dotnet/threadpool_threads`, `dotnet/threadpool_pending`, `dotnet/threadpool_completed`, `dotnet/lock_contentions` and `dotnet/jit_compiled_methods`, plus the per-row deltas `dotnet/gc_allocated_bytes_delta`, `dotnet/gc_collections_delta` and `dotnet/gc_pause_delta_ms` (empty in the first row of a recording). Totals count since the start of the process; heap size, fragmented and committed bytes and the pause time percentage describe the last garbage collection. All values are read with a single call into .NET per row, without allocating. The same values (without the deltas) are also available as [Performance](https://docs.godotengine.org/en/stable/classes/class_performance.html) custom monitors `dotnet/<name>`, for example `Performance.get_custom_monitor(&"dotnet/gc_allocated_bytes")`; they are read at most once per frame. The source does not exist on Web (no .NET support) or in builds without .NET; `has_metric_source()` tells whether it is available. On iOS (NativeAOT), `jit_compiled_methods` is `0`; on Android (Mono runtime), the last-collection values and the pause time can be `0`.

**Note:** On Android, iOS and Web the application can be closed without a clean shutdown. Rows that are not written yet are lost, so call `flush()` when the application is paused (see `Node.NOTIFICATION_APPLICATION_PAUSED` and `Node.NOTIFICATION_APPLICATION_FOCUS_OUT`).

**Note:** On Web, the CSV file lives in IndexedDB (`user://`). Every write opens, appends and closes the file, so it is persisted. Read it with `FileAccess.get_file_as_bytes()` and offer it with `JavaScriptBridge.download_buffer()`.

**Note:** `start()`, `stop()`, `flush()` and the methods that read recorded data must be called on the main thread. `register_metric()`, `set_metric()` and `add_metric()` can be called from any thread.

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `void` | [add_metric](#add_metric)(id: `int`, delta: `float`) |
| 0.1.0 | `PerformanceBudgetResult` | [check_budget](#check_budget)(budget: `PerformanceBudget`) const |
| 0.1.0 | `Error` | [flush](#flush)() |
| 0.1.0 | `PackedFloat64Array` | [get_column](#get_column)(name: `StringName`) const |
| 0.1.0 | `PackedStringArray` | [get_column_names](#get_column_names)() const |
| 0.1.0 | `int` | [get_metric_id](#get_metric_id)(name: `StringName`) const |
| 0.1.0 | `String` | [get_output_path](#get_output_path)() const |
| 0.1.0 | `int` | [get_recorded_frame_count](#get_recorded_frame_count)() const |
| 0.1.0 | `PerformanceSummary` | [get_summary](#get_summary)() const |
| 0.1.0 | `bool` | [has_metric_source](#has_metric_source)(name: `StringName`) const |
| 0.1.0 | `bool` | [is_recording](#is_recording)() const |
| 0.1.0 | `int` | [register_metric](#register_metric)(name: `StringName`, kind: `MetricKind` = `0`) |
| 0.1.0 | `void` | [set_metric](#set_metric)(id: `int`, value: `float`) |
| 0.1.0 | `Error` | [start](#start)(profile: `PerformanceRecordingProfile` = `null`) |
| 0.1.0 | `void` | [stop](#stop)() |

## Signals

### flushed(rows: `int`)

Emitted on the main thread after `rows` rows were appended to the CSV file. A flush split over several frames emits it once per frame.

### recording_started()

Emitted when recording starts.

### recording_stopped(path: `String`)

Emitted by `stop()` after the remaining rows are written. `path` is the CSV file, or an empty string if nothing was written.

## Enumerations

### enum Builtin

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.1.0 | `BUILTIN_FRAME` | 0 | Column `frame`: the frame number ([`Engine.get_process_frames()`](https://docs.godotengine.org/en/latest/classes/class_engine.html#class-engine-method-get-process-frames)). |
| 0.1.0 | `BUILTIN_TIME_USEC` | 1 | Column `time_usec`: microseconds since recording started. |
| 0.1.0 | `BUILTIN_FRAME_TIME` | 2 | Column `frame_time`: microseconds the engine spent on this frame (physics, process and rendering), without the wait for the next frame. |
| 0.1.0 | `BUILTIN_PROCESS_TIME` | 3 | Column `process_time`: microseconds spent in process and rendering this frame. |
| 0.1.0 | `BUILTIN_PHYSICS_TIME` | 4 | Column `physics_time`: microseconds of the longest physics step of this frame (`0` if no step ran). |
| 0.1.0 | `BUILTIN_PHYSICS_STEPS` | 5 | Column `physics_steps`: number of physics steps in this frame. |
| 0.1.0 | `BUILTIN_PROCESS_MEMORY` | 6 | Column `process_memory`: memory used by the process in bytes ([`OS.get_process_memory_usage()`](Class-OS#get_process_memory_usage)), read every [`PerformanceRecordingProfile.process_memory_interval_frames`](Class-PerformanceRecordingProfile#process_memory_interval_frames) frames. Empty if the platform cannot report it. |
| 0.1.0 | `BUILTIN_PROCESS_MEMORY_PEAK` | 7 | Column `process_memory_peak`: highest `process_memory` value read since recording started. For the peak of the whole process, see [`OS.get_process_memory_info()`](Class-OS#get_process_memory_info). |
| 0.1.0 | `BUILTIN_GPU_TIME` | 8 | Column `gpu_time`: GPU time of the root viewport in milliseconds (`RenderingServer.viewport_get_measured_render_time_gpu()`). The measurement is enabled on the root viewport while recording and disabled by `stop()`. The value is from the latest frame whose GPU results are available, usually a few frames earlier. `0` with the Compatibility renderer and on Web. |
| 0.1.0 | `BUILTIN_RECORDER_TIME` | 9 | Column `recorder_time`: microseconds the recorder spent on this row, including the CSV writes done since the previous row. Use it to check the cost of a recording. |
| 0.1.0 | `BUILTIN_MAX` | 10 | Represents the size of the `Builtin` enum. |

C#: `PerformanceRecorder.Builtin.Frame`, `.TimeUsec`, `.FrameTime`, `.ProcessTime`, `.PhysicsTime`, `.PhysicsSteps`, `.ProcessMemory`, `.ProcessMemoryPeak`, `.GpuTime`, `.RecorderTime`, `.Max`. Profiles store them as `int`: `(int)PerformanceRecorder.Builtin.FrameTime`.

### enum MetricKind

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.1.0 | `METRIC_GAUGE` | 0 | The metric keeps its value until it is set again, for example a number of enemies. |
| 0.1.0 | `METRIC_COUNTER` | 1 | The metric is reset to `0` after each recorded row, so a row holds what was added since the previous row, for example spawned enemies. |

C#: `PerformanceRecorder.MetricKind.Gauge`, `.Counter`.

## Method Descriptions

### add_metric
`void` **add_metric**(id: `int`, delta: `float`)

Adds `delta` to the metric `id`. For a `METRIC_COUNTER` the sum is recorded and reset to `0` after each row. A gauge that was never set starts from `0`. Lock-free and thread-safe.

### check_budget
`PerformanceBudgetResult` **check_budget**(budget: `PerformanceBudget`) const

Checks the current (or last) recording against `budget`: a shortcut for `budget.check_summary(get_summary())`. Use [`PerformanceBudgetResult.get_exit_code()`](Class-PerformanceBudgetResult#get_exit_code) to end an automated run with a failing exit code.

**GDScript**
```gdscript
var result = PerformanceRecorder.check_budget(load("res://perf/budget.tres"))
if not result.is_passed():
	printerr(result.to_text())
get_tree().quit(result.get_exit_code())
```

**C#**
```csharp
var result = PerformanceRecorder.CheckBudget(GD.Load<PerformanceBudget>("res://perf/budget.tres"));
if (!result.IsPassed())
{
	GD.PrintErr(result.ToText());
}
GetTree().Quit(result.GetExitCode());
```

### flush
`Error` **flush**()

Writes all rows that are not written yet to the CSV file at once, ignoring [`PerformanceRecordingProfile.flush_budget_usec`](Class-PerformanceRecordingProfile#flush_budget_usec). Works while recording and after `stop()`. With [`PerformanceRecordingProfile.flush_interval_frames`](Class-PerformanceRecordingProfile#flush_interval_frames) set to `0`, this writes the last [`PerformanceRecordingProfile.buffer_frames`](Class-PerformanceRecordingProfile#buffer_frames) rows. Emits `flushed` if rows were written.

Returns `ERR_UNCONFIGURED` if there is no output path, and `ERR_FILE_CANT_WRITE` if the file cannot be written.

### get_column
`PackedFloat64Array` **get_column**(name: `StringName`) const

Returns the values of the column `name` that are still in the ring buffer, oldest first: the last [`PerformanceRecordingProfile.buffer_frames`](Class-PerformanceRecordingProfile#buffer_frames) rows at most. Missing values are `NAN`. The data stays available after `stop()` until the next `start()`. Useful for in-game graphs.

### get_column_names
`PackedStringArray` **get_column_names**() const

Returns the names of the columns of the current (or last) recording, in CSV order: builtins, [Performance](https://docs.godotengine.org/en/stable/classes/class_performance.html) monitors, custom monitors, metric sources (`source/value`), then pushed metrics.

### get_metric_id
`int` **get_metric_id**(name: `StringName`) const

Returns the id of the metric `name`, or `-1` if it is not registered.

### get_output_path
`String` **get_output_path**() const

Returns the path of the CSV file of the current (or last) recording, with the placeholders replaced. Returns an empty string if the rows stay in memory only.

### get_recorded_frame_count
`int` **get_recorded_frame_count**() const

Returns the number of rows recorded since `start()`, including rows that are no longer in the ring buffer.

### get_summary
`PerformanceSummary` **get_summary**() const

Returns the statistics of the current (or last) recording: minimum, maximum, mean and percentiles per column, and the hitches. While recording, the summary covers the rows up to now. The data stays available after `stop()` until the next `start()`.

The percentiles are exact while the whole run fits in the ring buffer ([`PerformanceRecordingProfile.buffer_frames`](Class-PerformanceRecordingProfile#buffer_frames)); for longer runs they are estimated from a histogram and are at most 9.05% away from the exact value (see [`PerformanceSummary.is_percentiles_exact()`](Class-PerformanceSummary#is_percentiles_exact)). Minimum, maximum and mean are always exact. Empty cells are skipped.

### has_metric_source
`bool` **has_metric_source**(name: `StringName`) const

Returns `true` if a native metric source called `name` is registered. Metric sources are registered by engine modules in C++, for example the .NET runtime metrics.

### is_recording
`bool` **is_recording**() const

Returns `true` while recording.

### register_metric
`int` **register_metric**(name: `StringName`, kind: `MetricKind` = `0`)

Registers a metric that the game pushes with `set_metric()` or `add_metric()`, and returns its id. If `name` is already registered, its id is returned and its kind is set to `kind`. At most 256 metrics can be registered; returns `-1` if the limit is reached.

Metrics registered while recording get a column from the next `start()`. Thread-safe.

### set_metric
`void` **set_metric**(id: `int`, value: `float`)

Sets the value of the metric `id`. The value is recorded in the next row. Lock-free and thread-safe.

### start
`Error` **start**(profile: `PerformanceRecordingProfile` = `null`)

Starts recording with `profile`, or with a new [PerformanceRecordingProfile](Class-PerformanceRecordingProfile) (default columns) if `profile` is `null`. A running recording is stopped first. Allocates the ring buffer, creates missing directories of the output path and emits `recording_started`. The CSV file is created at the first write.

### stop
`void` **stop**()

Stops recording, writes all remaining rows to the CSV file and emits `recording_stopped`. The engine also writes the remaining rows when it quits normally.

## C++ only: MetricSource

Engine modules add columns through `PerformanceRecorder::MetricSource` (not bound to scripts or GDExtension):

```cpp
struct MetricSource {
	virtual void get_metric_names(Vector<StringName> &r_names) const = 0; // Read once in start().
	virtual void sample(double *r_values) = 0; // Main thread, once per row: one value per name (NaN = no value).
	virtual ~MetricSource() {}
};

void register_metric_source(const StringName &p_name, MetricSource *p_source); // Main thread.
void unregister_metric_source(const StringName &p_name); // A running recording keeps the columns, they stay empty.
```

A profile selects sources by name in `metric_sources`; the columns are named `<source>/<value>`.

In .NET builds, the C# module registers the source `dotnet` (garbage collector, allocations, thread pool, lock contention, JIT; 15 values plus 3 per-row deltas), also available as `Performance` custom monitors `dotnet/<name>`. Not available on Web. See [Performance-Recorder: .NET runtime metrics](Performance-Recorder#record-net-garbage-collection).

## .NET runtime metrics

Columns of the metric source `dotnet` (in .NET builds; not on the Web). Totals count since the process started; heap size, fragmented and committed bytes and the pause percentage describe the last garbage collection. The deltas are recorder-only and empty in the first row.

| Column `dotnet/...` | Unit | .NET API |
|---|---|---|
| `gc_allocated_bytes` | bytes | `GC.GetTotalAllocatedBytes(false)` |
| `gc_total_memory_bytes` | bytes | `GC.GetTotalMemory(false)` |
| `gc_heap_size_bytes` | bytes | `GC.GetGCMemoryInfo().HeapSizeBytes` |
| `gc_fragmented_bytes` | bytes | `GCMemoryInfo.FragmentedBytes` |
| `gc_committed_bytes` | bytes | `GCMemoryInfo.TotalCommittedBytes` |
| `gc_pause_time_percent` | % | `GCMemoryInfo.PauseTimePercentage` |
| `gc_pause_total_ms` | ms | `GC.GetTotalPauseDuration()` |
| `gc_collections_gen0`, `gen1`, `gen2` | count | `GC.CollectionCount(n)` |
| `threadpool_threads` | count | `ThreadPool.ThreadCount` |
| `threadpool_pending` | count | `ThreadPool.PendingWorkItemCount` |
| `threadpool_completed` | count | `ThreadPool.CompletedWorkItemCount` |
| `lock_contentions` | count | `Monitor.LockContentionCount` |
| `jit_compiled_methods` | count | `JitInfo.GetCompiledMethodCount(false)` (`0` on iOS) |
| `gc_allocated_bytes_delta` | bytes | allocated since the previous row |
| `gc_collections_delta` | count | collections since the previous row |
| `gc_pause_delta_ms` | ms | GC pause time since the previous row |

## Example

**GDScript**
```gdscript
var enemies_id = PerformanceRecorder.register_metric(&"enemies_alive")
var spawned_id = PerformanceRecorder.register_metric(&"enemies_spawned", PerformanceRecorder.METRIC_COUNTER)

func _ready():
	PerformanceRecorder.start(load("res://perf/default.tres"))

func _process(_delta):
	PerformanceRecorder.set_metric(enemies_id, enemies.size())

func spawn_enemy():
	PerformanceRecorder.add_metric(spawned_id, 1)
```

**C#**
```csharp
private int _enemiesId = PerformanceRecorder.RegisterMetric("enemies_alive");
private int _spawnedId = PerformanceRecorder.RegisterMetric("enemies_spawned", PerformanceRecorder.MetricKind.Counter);

public override void _Ready()
{
	PerformanceRecorder.Start(GD.Load<PerformanceRecordingProfile>("res://perf/default.tres"));
}

public override void _Process(double delta)
{
	PerformanceRecorder.SetMetric(_enemiesId, _enemies.Count);
}

private void SpawnEnemy()
{
	PerformanceRecorder.AddMetric(_spawnedId, 1);
}
```

## Guides

- [Guide: Performance-Recorder](Performance-Recorder)
