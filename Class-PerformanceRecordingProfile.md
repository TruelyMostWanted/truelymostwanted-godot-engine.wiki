# PerformanceRecordingProfile

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#78](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/78)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Describes what [PerformanceRecorder](Class-PerformanceRecorder) records, how often, and where the CSV file goes.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Property Descriptions](#property-descriptions)<br>
&emsp;3.1\. [buffer_frames](#buffer_frames)<br>
&emsp;3.2\. [builtins](#builtins)<br>
&emsp;3.3\. [delimiter](#delimiter)<br>
&emsp;3.4\. [flush_budget_usec](#flush_budget_usec)<br>
&emsp;3.5\. [flush_interval_frames](#flush_interval_frames)<br>
&emsp;3.6\. [hitch_threshold_usec](#hitch_threshold_usec)<br>
&emsp;3.7\. [include_custom_monitors](#include_custom_monitors)<br>
&emsp;3.8\. [metric_sources](#metric_sources)<br>
&emsp;3.9\. [metrics](#metrics)<br>
&emsp;3.10\. [monitors](#monitors)<br>
&emsp;3.11\. [output_path](#output_path)<br>
&emsp;3.12\. [process_memory_interval_frames](#process_memory_interval_frames)<br>
&emsp;3.13\. [sample_interval_frames](#sample_interval_frames)<br>
&emsp;3.14\. [write_summary_json](#write_summary_json)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description

A `PerformanceRecordingProfile` selects the columns of a recording (builtins, [Performance](https://docs.godotengine.org/en/stable/classes/class_performance.html) monitors, custom monitors, native metric sources and pushed metrics), the sampling intervals, the size of the ring buffer and the CSV output. Save it as a `.tres` file to use it from the project settings (`ProjectSettings.debug/performance_recording/profile`) or the command line (`--record-performance-profile`).

A new profile starts with a default selection: the builtins `PerformanceRecorder.BUILTIN_FRAME`, `PerformanceRecorder.BUILTIN_TIME_USEC`, `PerformanceRecorder.BUILTIN_FRAME_TIME`, `PerformanceRecorder.BUILTIN_PROCESS_TIME`, `PerformanceRecorder.BUILTIN_PHYSICS_TIME`, `PerformanceRecorder.BUILTIN_PHYSICS_STEPS`, `PerformanceRecorder.BUILTIN_PROCESS_MEMORY` and `PerformanceRecorder.BUILTIN_RECORDER_TIME`, and the monitors `Performance.TIME_FPS`, `Performance.MEMORY_STATIC`, `Performance.OBJECT_COUNT`, `Performance.OBJECT_NODE_COUNT`, `Performance.RENDER_TOTAL_OBJECTS_IN_FRAME`, `Performance.RENDER_TOTAL_PRIMITIVES_IN_FRAME`, `Performance.RENDER_TOTAL_DRAW_CALLS_IN_FRAME` and `Performance.RENDER_VIDEO_MEM_USED`.


**C++ (GDExtension)**
```cpp
Ref<PerformanceRecordingProfile> profile;
profile.instantiate();
PackedInt32Array builtins;
builtins.push_back(PerformanceRecorder::BUILTIN_FRAME_TIME);
profile->set_builtins(builtins);
profile->set_output_path("user://perf/{platform}_{date}_{time}.csv");
PerformanceRecorder::get_singleton()->start(profile);
```

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `int` | [buffer_frames](#buffer_frames) | `3600` |
| 0.1.0 | `PackedInt32Array` | [builtins](#builtins) | `PackedInt32Array(0, 1, 2, 3, 4, 5, 6, 9)` |
| 0.1.0 | `String` | [delimiter](#delimiter) | `","` |
| 0.1.0 | `int` | [flush_budget_usec](#flush_budget_usec) | `2000` |
| 0.1.0 | `int` | [flush_interval_frames](#flush_interval_frames) | `300` |
| 0.1.0 | `int` | [hitch_threshold_usec](#hitch_threshold_usec) | `50000` |
| 0.1.0 | `bool` | [include_custom_monitors](#include_custom_monitors) | `false` |
| 0.1.0 | `PackedStringArray` | [metric_sources](#metric_sources) | `PackedStringArray()` |
| 0.1.0 | `PackedStringArray` | [metrics](#metrics) | `PackedStringArray()` |
| 0.1.0 | `PackedInt32Array` | [monitors](#monitors) | `PackedInt32Array(0, 4, 7, 9, 11, 12, 13, 14)` |
| 0.1.0 | `String` | [output_path](#output_path) | `"user://performance/{date}_{time}.csv"` |
| 0.1.0 | `int` | [process_memory_interval_frames](#process_memory_interval_frames) | `30` |
| 0.1.0 | `int` | [sample_interval_frames](#sample_interval_frames) | `1` |
| 0.1.0 | `bool` | [write_summary_json](#write_summary_json) | `false` |

## Property Descriptions

### buffer_frames
`int` **buffer_frames** = `3600`
- `void set_buffer_frames(value: int)`
- `int get_buffer_frames()`

Number of rows kept in memory (the ring buffer). All memory is allocated in [`PerformanceRecorder.start()`](Class-PerformanceRecorder#start): `columns × buffer_frames × 8` bytes. If `flush_interval_frames` is greater than `0`, the buffer holds at least `2 × flush_interval_frames` rows, so that a flush split over several frames never loses rows. On Web and mobile, a smaller value saves memory.

### builtins
`PackedInt32Array` **builtins** = `PackedInt32Array(0, 1, 2, 3, 4, 5, 6, 9)`
- `void set_builtins(value: PackedInt32Array)`
- `PackedInt32Array get_builtins()`

Engine values recorded per row, as `PerformanceRecorder.Builtin` values. They come first in the CSV, in this order.

### delimiter
`String` **delimiter** = `","`
- `void set_delimiter(value: String)`
- `String get_delimiter()`

Separator between the values of a CSV row. Decimal numbers always use `.` as decimal separator, so use `";"` or `"\t"` for spreadsheet programs that expect a decimal comma.

### flush_budget_usec
`int` **flush_budget_usec** = `2000`
- `void set_flush_budget_usec(value: int)`
- `int get_flush_budget_usec()`

Maximum time in microseconds that writing rows to the CSV file may take per frame. If more rows are waiting, the rest is written in the next frames. `0` writes all waiting rows at once. [`PerformanceRecorder.flush()`](Class-PerformanceRecorder#flush) and [`PerformanceRecorder.stop()`](Class-PerformanceRecorder#stop) ignore the budget.

### flush_interval_frames
`int` **flush_interval_frames** = `300`
- `void set_flush_interval_frames(value: int)`
- `int get_flush_interval_frames()`

Number of recorded rows after which they are appended to the CSV file. Rows that are not yet written are lost if the application is killed or crashes, so keep this short on mobile and Web.

If `0`, nothing is written until [`PerformanceRecorder.flush()`](Class-PerformanceRecorder#flush) or [`PerformanceRecorder.stop()`](Class-PerformanceRecorder#stop), and only the last `buffer_frames` rows are kept. Use this to record "the last N seconds" before a hitch, or for in-game graphs with [`PerformanceRecorder.get_column()`](Class-PerformanceRecorder#get_column).

### hitch_threshold_usec
`int` **hitch_threshold_usec** = `50000`
- `void set_hitch_threshold_usec(value: int)`
- `int get_hitch_threshold_usec()`

A frame that takes longer than this many microseconds is counted as a hitch in [`PerformanceRecorder.get_summary()`](Class-PerformanceRecorder#get_summary) ([`PerformanceSummary.get_hitch_count()`](Class-PerformanceSummary#get_hitch_count)). Every frame is checked, also the frames between two rows when `sample_interval_frames` is greater than `1`. `0` disables hitch detection. The default of 50 ms is three frames at 60 FPS.

### include_custom_monitors
`bool` **include_custom_monitors** = `false`
- `void set_include_custom_monitors(value: bool)`
- `bool is_include_custom_monitors()`

If `true`, every custom monitor of [Performance](https://docs.godotengine.org/en/stable/classes/class_performance.html) that exists when recording starts gets a column (see `Performance.add_custom_monitor()`). Custom monitors call a [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html) per row, which costs more than the other columns. Values that are not numbers are written as empty cells.

### metric_sources
`PackedStringArray` **metric_sources** = `PackedStringArray()`
- `void set_metric_sources(value: PackedStringArray)`
- `PackedStringArray get_metric_sources()`

Names of native metric sources to record, for example `"dotnet"` for the .NET runtime metrics in .NET builds (see [PerformanceRecorder](Class-PerformanceRecorder)). Each value of a source gets a column `source/value`. Sources that are not registered are skipped with a warning.

### metrics
`PackedStringArray` **metrics** = `PackedStringArray()`
- `void set_metrics(value: PackedStringArray)`
- `PackedStringArray get_metrics()`

Names of the pushed metrics to record (see [`PerformanceRecorder.register_metric()`](Class-PerformanceRecorder#register_metric)). If empty, all metrics registered when recording starts are recorded. Names that are not registered yet are registered as `PerformanceRecorder.METRIC_GAUGE`, so a profile used at startup can name metrics that the game registers later.

### monitors
`PackedInt32Array` **monitors** = `PackedInt32Array(0, 4, 7, 9, 11, 12, 13, 14)`
- `void set_monitors(value: PackedInt32Array)`
- `PackedInt32Array get_monitors()`

[Performance](https://docs.godotengine.org/en/stable/classes/class_performance.html) monitors recorded per row, as `Performance.Monitor` values. The column name is the monitor's name, for example `time/fps`.

**Note:** `Performance.TIME_PROCESS` and `Performance.TIME_PHYSICS_PROCESS` are the maximum of the last second. Use `PerformanceRecorder.BUILTIN_PROCESS_TIME` and `PerformanceRecorder.BUILTIN_PHYSICS_TIME` for per-frame values.

### output_path
`String` **output_path** = `"user://performance/{date}_{time}.csv"`
- `void set_output_path(value: String)`
- `String get_output_path()`

Path of the CSV file. The placeholders `{date}` (`YYYY-MM-DD`), `{time}` (`HH-MM-SS`) and `{platform}` (lower-case [`OS.get_name()`](https://docs.godotengine.org/en/latest/classes/class_os.html#class-os-method-get-name)) are replaced when recording starts. Missing directories are created. An existing file is overwritten. If empty, nothing is written and the rows stay in memory.

A path under `user://` is recommended. On Web it is the only writable location (stored in IndexedDB).

### process_memory_interval_frames
`int` **process_memory_interval_frames** = `30`
- `void set_process_memory_interval_frames(value: int)`
- `int get_process_memory_interval_frames()`

Number of frames between two reads of the process memory (`PerformanceRecorder.BUILTIN_PROCESS_MEMORY`). Reading it is a system call on most platforms; rows in between repeat the last value.

### sample_interval_frames
`int` **sample_interval_frames** = `1`
- `void set_sample_interval_frames(value: int)`
- `int get_sample_interval_frames()`

Records one row every this many frames. `1` records every frame. Values of `PerformanceRecorder.METRIC_COUNTER` metrics added in the frames in between are summed into the next row.

### write_summary_json
`bool` **write_summary_json** = `false`
- `void set_write_summary_json(value: bool)`
- `bool is_write_summary_json()`

If `true`, [`PerformanceRecorder.stop()`](Class-PerformanceRecorder#stop) (and the engine at exit) writes the summary ([`PerformanceSummary.to_text()`](Class-PerformanceSummary#to_text)) as JSON next to the CSV file: `output_path` with the extension replaced by `.summary.json`. Nothing is written if `output_path` is empty.

## Example

**GDScript**
```gdscript
var profile = PerformanceRecordingProfile.new()
profile.builtins = [PerformanceRecorder.BUILTIN_FRAME_TIME, PerformanceRecorder.BUILTIN_GPU_TIME]
profile.monitors = [Performance.TIME_FPS, Performance.RENDER_TOTAL_DRAW_CALLS_IN_FRAME]
profile.metrics = ["enemies_alive"]
profile.output_path = "user://perf/{platform}_{date}_{time}.csv"
PerformanceRecorder.start(profile)
```

**C#**
```csharp
var profile = new PerformanceRecordingProfile();
profile.Builtins = [(int)PerformanceRecorder.Builtin.FrameTime, (int)PerformanceRecorder.Builtin.GpuTime];
profile.Monitors = [(int)Performance.Monitor.TimeFps, (int)Performance.Monitor.RenderTotalDrawCallsInFrame];
profile.Metrics = ["enemies_alive"];
profile.OutputPath = "user://perf/{platform}_{date}_{time}.csv";
PerformanceRecorder.Start(profile);
```

## Guides

- [Guide: Performance-Recorder](Performance-Recorder)
- See also: [Class-PerformanceRecorder](Class-PerformanceRecorder)
