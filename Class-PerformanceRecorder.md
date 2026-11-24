# PerformanceRecorder

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Records per-frame performance metrics into a ring buffer and a CSV file.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Methods](#methods)<br>
4\. [Signals](#signals)<br>
&emsp;4.1\. [flushed(rows: `int`)](#flushedrows-int)<br>
&emsp;4.2\. [recording_started()](#recording_started)<br>
&emsp;4.3\. [recording_stopped(path: `String`)](#recording_stoppedpath-string)<br>
5\. [Enumerations](#enumerations)<br>
&emsp;5.1\. [enum Builtin](#enum-builtin)<br>
&emsp;5.2\. [enum MetricKind](#enum-metrickind)<br>
6\. [C++ only: MetricSource](#c-only-metricsource)<br>
7\. [.NET runtime metrics](#net-runtime-metrics)<br>
8\. [Method Descriptions](#method-descriptions)<br>
&emsp;8.1\. [add_metric](#add_metric)<br>
&emsp;8.2\. [check_budget](#check_budget)<br>
&emsp;8.3\. [flush](#flush)<br>
&emsp;8.4\. [get_column](#get_column)<br>
&emsp;8.5\. [get_column_names](#get_column_names)<br>
&emsp;8.6\. [get_metric_id](#get_metric_id)<br>
&emsp;8.7\. [get_output_path](#get_output_path)<br>
&emsp;8.8\. [get_recorded_frame_count](#get_recorded_frame_count)<br>
&emsp;8.9\. [get_summary](#get_summary)<br>
&emsp;8.10\. [has_metric_source](#has_metric_source)<br>
&emsp;8.11\. [is_recording](#is_recording)<br>
&emsp;8.12\. [register_metric](#register_metric)<br>
&emsp;8.13\. [set_metric](#set_metric)<br>
&emsp;8.14\. [start](#start)<br>
&emsp;8.15\. [stop](#stop)
<!-- /toc -->

## Description

`PerformanceRecorder` records one row per frame (or every few frames, see `PerformanceRecordingProfile.sample_interval_frames`) with engine timings, `Performance` monitors, process memory, metrics pushed by the game, and values of native metric sources. The rows go into a ring buffer that is allocated when recording starts, and are appended to a CSV file every `PerformanceRecordingProfile.flush_interval_frames` rows. It works in release builds, without the editor or debugger, on every platform including Web.

Unlike `Performance`, whose time monitors are the maximum of the last second, the recorder sees the exact time of every frame. The engine calls it once per frame, after rendering; when not recording, this costs a single check.

Recording starts by calling `start()`, with the project setting `debug/performance_recording/enabled`, or with the command line option `--record-performance <file>` (together with `--record-performance-profile <file>`, `--fixed-fps` and `--quit-after` for benchmark runs).

**Summary and budgets:** while recording, the recorder also keeps the count, minimum, maximum and sum of every column and a histogram, so `get_summary()` returns the statistics of the whole run, also when it is longer than the ring buffer. Frames slower than `PerformanceRecordingProfile.hitch_threshold_usec` are counted as hitches. `check_budget()` compares the summary with a [PerformanceBudget](Class-PerformanceBudget). With the command line option `--performance-budget <file>` (or the project setting `debug/performance_recording/budget`), the budget is checked when the engine quits and the exit code is `1` if it fails. See [Performance Recorder](Performance-Recorder#check-a-performance-budget-in-ci).

The singleton is `PerformanceRecorder` in GDScript, the static class `PerformanceRecorder` in C# (instance type `PerformanceRecorderInstance`) and `PerformanceRecorder::get_singleton()` in GDExtension.

**GDScript**
```gdscript
var enemies_id := PerformanceRecorder.register_metric(&"enemies_alive")


func _ready() -> void:
	PerformanceRecorder.start(load("res://perf/default.tres"))


func _process(_delta: float) -> void:
	PerformanceRecorder.set_metric(enemies_id, enemies.size())
```

**C#**
```csharp
private readonly int _enemiesId = PerformanceRecorder.RegisterMetric("enemies_alive");

public override void _Ready()
{
    PerformanceRecorder.Start(GD.Load<PerformanceRecordingProfile>("res://perf/default.tres"));
}

public override void _Process(double delta)
{
    PerformanceRecorder.SetMetric(_enemiesId, _enemies.Count);
}
```

**C++ (GDExtension)**
```cpp
PerformanceRecorder *recorder = PerformanceRecorder::get_singleton();
int enemies_id = recorder->register_metric("enemies_alive");
recorder->start(ResourceLoader::get_singleton()->load("res://perf/default.tres"));
recorder->set_metric(enemies_id, enemies.size());
```

Missing values are empty CSV cells and `NAN` in `get_column()`: for example a gauge that was never set, or the process memory on a platform that cannot report it.

On Android, iOS and Web the application can be closed without a clean shutdown: call `flush()` on `NOTIFICATION_APPLICATION_PAUSED` / `NOTIFICATION_APPLICATION_FOCUS_OUT`. On Web, the file lives in IndexedDB (`user://`); every write opens, appends and closes it, so it is persisted. Offer it with `JavaScriptBridge.download_buffer()`.

`start()`, `stop()`, `flush()` and the methods that read recorded data must be called on the main thread. `register_metric()`, `set_metric()` and `add_metric()` can be called from any thread.

## Tutorials

- [Guide: Performance-Recorder](Performance-Recorder)

## Methods

| Return | Signature |
|---|---|
| `void` | [add_metric](#add_metric)(id: `int`, delta: `float`) |
| `PerformanceBudgetResult` | [check_budget](#check_budget)(budget: `PerformanceBudget`) const |
| `Error` | [flush](#flush)() |
| `PackedFloat64Array` | [get_column](#get_column)(name: `StringName`) const |
| `PackedStringArray` | [get_column_names](#get_column_names)() const |
| `int` | [get_metric_id](#get_metric_id)(name: `StringName`) const |
| `String` | [get_output_path](#get_output_path)() const |
| `int` | [get_recorded_frame_count](#get_recorded_frame_count)() const |
| `PerformanceSummary` | [get_summary](#get_summary)() const |
| `bool` | [has_metric_source](#has_metric_source)(name: `StringName`) const |
| `bool` | [is_recording](#is_recording)() const |
| `int` | [register_metric](#register_metric)(name: `StringName`, kind: `MetricKind` = `METRIC_GAUGE`) |
| `void` | [set_metric](#set_metric)(id: `int`, value: `float`) |
| `Error` | [start](#start)(profile: `PerformanceRecordingProfile` = `null`) |
| `void` | [stop](#stop)() |

## Signals

### flushed(rows: `int`)

Emitted on the main thread after `rows` rows were appended to the CSV file. A flush split over several frames emits it once per frame.

### recording_started()

Emitted when recording starts.

### recording_stopped(path: `String`)

Emitted by `stop()` after the remaining rows are written. `path` is the CSV file, or an empty string if nothing was written.

## Enumerations

### enum Builtin

| Constant | Value | Description |
|---|---|---|
| `BUILTIN_FRAME` | 0 | Column `frame`: the frame number (`Engine.get_process_frames()`). |
| `BUILTIN_TIME_USEC` | 1 | Column `time_usec`: microseconds since recording started. |
| `BUILTIN_FRAME_TIME` | 2 | Column `frame_time`: microseconds the engine spent on this frame (physics, process and rendering), without the wait for the next frame. |
| `BUILTIN_PROCESS_TIME` | 3 | Column `process_time`: microseconds spent in process and rendering this frame. |
| `BUILTIN_PHYSICS_TIME` | 4 | Column `physics_time`: microseconds of the longest physics step of this frame (`0` if no step ran). |
| `BUILTIN_PHYSICS_STEPS` | 5 | Column `physics_steps`: number of physics steps in this frame. |
| `BUILTIN_PROCESS_MEMORY` | 6 | Column `process_memory`: bytes used by the process (`OS.get_process_memory_usage()`), read every `process_memory_interval_frames` frames. Empty if unknown. |
| `BUILTIN_PROCESS_MEMORY_PEAK` | 7 | Column `process_memory_peak`: highest `process_memory` read since recording started. |
| `BUILTIN_GPU_TIME` | 8 | Column `gpu_time`: GPU time of the root viewport in milliseconds. Enabled on the root viewport while recording; from the latest frame with GPU results (a few frames late). `0` with the Compatibility renderer and on Web. |
| `BUILTIN_RECORDER_TIME` | 9 | Column `recorder_time`: microseconds the recorder spent on this row, including CSV writes since the previous row. |
| `BUILTIN_MAX` | 10 | Size of the enum. |

C#: `PerformanceRecorder.Builtin.Frame`, `.TimeUsec`, `.FrameTime`, `.ProcessTime`, `.PhysicsTime`, `.PhysicsSteps`, `.ProcessMemory`, `.ProcessMemoryPeak`, `.GpuTime`, `.RecorderTime`, `.Max`. Profiles store them as `int`: `(int)PerformanceRecorder.Builtin.FrameTime`.

### enum MetricKind

| Constant | Value | Description |
|---|---|---|
| `METRIC_GAUGE` | 0 | Keeps its value until it is set again, for example a number of enemies. |
| `METRIC_COUNTER` | 1 | Reset to `0` after each recorded row, so a row holds what was added since the previous row, for example spawned enemies. |

C#: `PerformanceRecorder.MetricKind.Gauge`, `.Counter`.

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

## Method Descriptions

### add_metric
`void` **add_metric**(id: `int`, delta: `float`)

Adds `delta` to the metric `id`. For a `METRIC_COUNTER` the sum is recorded and reset to `0` after each row. A gauge that was never set starts from `0`. Lock-free and thread-safe.

### check_budget
[PerformanceBudgetResult](Class-PerformanceBudgetResult) **check_budget**(budget: [PerformanceBudget](Class-PerformanceBudget)) const

Checks the current (or last) recording against `budget`: a shortcut for `budget.check_summary(get_summary())`. Use `PerformanceBudgetResult.get_exit_code()` to end an automated run with a failing exit code.

**GDScript**
```gdscript
var result := PerformanceRecorder.check_budget(load("res://perf/budget.tres"))
if not result.is_passed():
	printerr(result.to_text())
get_tree().quit(result.get_exit_code())
```

**C#**
```csharp
var result := PerformanceRecorder.CheckBudget(GD.Load<PerformanceBudget>("res://perf/budget.tres"));
if (!result.IsPassed())
{
    GD.PrintErr(result.ToText());
}
GetTree().Quit(result.GetExitCode());
```

### flush
`Error` **flush**()

Writes all rows that are not written yet to the CSV file at once, ignoring `flush_budget_usec`. Works while recording and after `stop()`. With `flush_interval_frames` set to `0`, this writes the last `buffer_frames` rows. Emits `flushed` if rows were written. Returns `ERR_UNCONFIGURED` without an output path and `ERR_FILE_CANT_WRITE` if the file cannot be written.

### get_column
`PackedFloat64Array` **get_column**(name: `StringName`) const

Returns the values of the column `name` that are still in the ring buffer, oldest first (at most `buffer_frames` rows). Missing values are `NAN`. The data stays available after `stop()` until the next `start()`.

### get_column_names
`PackedStringArray` **get_column_names**() const

Returns the column names of the current (or last) recording, in CSV order: builtins, `Performance` monitors, custom monitors, metric sources (`source/value`), then pushed metrics.

### get_metric_id
`int` **get_metric_id**(name: `StringName`) const

Returns the id of the metric `name`, or `-1` if it is not registered.

### get_output_path
`String` **get_output_path**() const

Returns the CSV path of the current (or last) recording with the placeholders replaced, or an empty string if the rows stay in memory only.

### get_recorded_frame_count
`int` **get_recorded_frame_count**() const

Returns the number of rows recorded since `start()`, including rows that are no longer in the ring buffer.

### get_summary
[PerformanceSummary](Class-PerformanceSummary) **get_summary**() const

Returns the statistics of the current (or last) recording: minimum, maximum, mean and percentiles per column, and the hitches. While recording, the summary covers the rows up to now. The data stays available after `stop()` until the next `start()`.

The percentiles are exact while the whole run fits in the ring buffer (`PerformanceRecordingProfile.buffer_frames`); for longer runs they are estimated from a histogram and are at most 9.05% away from the exact value (see `PerformanceSummary.is_percentiles_exact()`). Minimum, maximum and mean are always exact. Empty cells are skipped.

### has_metric_source
`bool` **has_metric_source**(name: `StringName`) const

Returns `true` if a native metric source called `name` is registered, for example `"dotnet"` with the .NET runtime metrics.

### is_recording
`bool` **is_recording**() const

Returns `true` while recording.

### register_metric
`int` **register_metric**(name: `StringName`, kind: `MetricKind` = `METRIC_GAUGE`)

Registers a metric pushed with `set_metric()` or `add_metric()` and returns its id. If `name` is already registered, its id is returned and its kind is set to `kind`. At most 256 metrics; returns `-1` if the limit is reached. Metrics registered while recording get a column from the next `start()`. Thread-safe.

### set_metric
`void` **set_metric**(id: `int`, value: `float`)

Sets the value of the metric `id`; it is recorded in the next row. Lock-free and thread-safe.

### start
`Error` **start**(profile: `PerformanceRecordingProfile` = `null`)

Starts recording with `profile`, or with a new `PerformanceRecordingProfile` (default columns) if `profile` is `null`. A running recording is stopped first. Allocates the ring buffer, creates missing directories of the output path and emits `recording_started`. The CSV file is created at the first write; an existing file is overwritten.

### stop
`void` **stop**()

Stops recording, writes all remaining rows and emits `recording_stopped`. The engine also writes the remaining rows when it quits normally (without signals).
