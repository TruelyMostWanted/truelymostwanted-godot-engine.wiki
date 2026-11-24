# PerformanceRecordingProfile

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Describes what `PerformanceRecorder` records, how often, and where the CSV file goes.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [buffer_frames](#buffer_frames)<br>
&emsp;4.2\. [builtins](#builtins)<br>
&emsp;4.3\. [delimiter](#delimiter)<br>
&emsp;4.4\. [flush_budget_usec](#flush_budget_usec)<br>
&emsp;4.5\. [flush_interval_frames](#flush_interval_frames)<br>
&emsp;4.6\. [hitch_threshold_usec](#hitch_threshold_usec)<br>
&emsp;4.7\. [include_custom_monitors](#include_custom_monitors)<br>
&emsp;4.8\. [metric_sources](#metric_sources)<br>
&emsp;4.9\. [metrics](#metrics)<br>
&emsp;4.10\. [monitors](#monitors)<br>
&emsp;4.11\. [output_path](#output_path)<br>
&emsp;4.12\. [process_memory_interval_frames](#process_memory_interval_frames)<br>
&emsp;4.13\. [sample_interval_frames](#sample_interval_frames)<br>
&emsp;4.14\. [write_summary_json](#write_summary_json)
<!-- /toc -->

## Description

A `PerformanceRecordingProfile` selects the columns of a recording (builtins, `Performance` monitors, custom monitors, native metric sources and pushed metrics), the sampling intervals, the size of the ring buffer and the CSV output. Save it as `.tres` to use it from the project settings (`debug/performance_recording/profile`) or the command line (`--record-performance-profile`).

A new profile starts with a default selection: the builtins `frame`, `time_usec`, `frame_time`, `process_time`, `physics_time`, `physics_steps`, `process_memory` and `recorder_time`, and the monitors `TIME_FPS`, `MEMORY_STATIC`, `OBJECT_COUNT`, `OBJECT_NODE_COUNT`, `RENDER_TOTAL_OBJECTS_IN_FRAME`, `RENDER_TOTAL_PRIMITIVES_IN_FRAME`, `RENDER_TOTAL_DRAW_CALLS_IN_FRAME` and `RENDER_VIDEO_MEM_USED`.

**GDScript**
```gdscript
var profile := PerformanceRecordingProfile.new()
profile.builtins = [PerformanceRecorder.BUILTIN_FRAME_TIME, PerformanceRecorder.BUILTIN_GPU_TIME]
profile.monitors = [Performance.TIME_FPS, Performance.RENDER_TOTAL_DRAW_CALLS_IN_FRAME]
profile.metrics = ["enemies_alive"]
profile.output_path = "user://perf/{platform}_{date}_{time}.csv"
PerformanceRecorder.start(profile)
```

**C#**
```csharp
var profile = new PerformanceRecordingProfile
{
    Builtins = [(int)PerformanceRecorder.Builtin.FrameTime, (int)PerformanceRecorder.Builtin.GpuTime],
    Monitors = [(int)Performance.Monitor.TimeFps, (int)Performance.Monitor.RenderTotalDrawCallsInFrame],
    Metrics = ["enemies_alive"],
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
profile->set_builtins(builtins);
profile->set_output_path("user://perf/{platform}_{date}_{time}.csv");
PerformanceRecorder::get_singleton()->start(profile);
```

## Tutorials

- [Guide: Performance-Recorder](Performance-Recorder)
- [Class-PerformanceRecorder](Class-PerformanceRecorder)

## Properties

| Type | Name | Default |
|---|---|---|
| `int` | [buffer_frames](#buffer_frames) | `3600` |
| `PackedInt32Array` | [builtins](#builtins) | `PackedInt32Array(0, 1, 2, 3, 4, 5, 6, 9)` |
| `String` | [delimiter](#delimiter) | `","` |
| `int` | [flush_budget_usec](#flush_budget_usec) | `2000` |
| `int` | [flush_interval_frames](#flush_interval_frames) | `300` |
| `int` | [hitch_threshold_usec](#hitch_threshold_usec) | `50000` |
| `bool` | [include_custom_monitors](#include_custom_monitors) | `false` |
| `PackedStringArray` | [metric_sources](#metric_sources) | `PackedStringArray()` |
| `PackedStringArray` | [metrics](#metrics) | `PackedStringArray()` |
| `PackedInt32Array` | [monitors](#monitors) | `PackedInt32Array(0, 4, 7, 9, 11, 12, 13, 14)` |
| `String` | [output_path](#output_path) | `"user://performance/{date}_{time}.csv"` |
| `int` | [process_memory_interval_frames](#process_memory_interval_frames) | `30` |
| `int` | [sample_interval_frames](#sample_interval_frames) | `1` |
| `bool` | [write_summary_json](#write_summary_json) | `false` |

## Property Descriptions

### buffer_frames
`int` **buffer_frames** = `3600`

Number of rows kept in memory (the ring buffer). All memory is allocated in `PerformanceRecorder.start()`: `columns × buffer_frames × 8` bytes. If `flush_interval_frames` is greater than `0`, the buffer holds at least `2 × flush_interval_frames` rows, so a flush split over frames never loses rows. On Web and mobile, a smaller value saves memory.

### builtins
`PackedInt32Array` **builtins** = `PackedInt32Array(0, 1, 2, 3, 4, 5, 6, 9)`

Engine values recorded per row, as `PerformanceRecorder.Builtin` values. They come first in the CSV, in this order.

### delimiter
`String` **delimiter** = `","`

Separator between the values of a row. Decimal numbers always use `.`, so use `";"` or `"\t"` for spreadsheet programs that expect a decimal comma.

### flush_budget_usec
`int` **flush_budget_usec** = `2000`

Maximum time in microseconds that writing rows may take per frame; the rest is written in the next frames. `0` writes all waiting rows at once. `flush()` and `stop()` ignore the budget.

### flush_interval_frames
`int` **flush_interval_frames** = `300`

Number of recorded rows after which they are appended to the CSV file. Rows not yet written are lost if the application is killed or crashes, so keep this short on mobile and Web. If `0`, nothing is written until `flush()` or `stop()`, and only the last `buffer_frames` rows are kept ("last N seconds" mode, in-game graphs).

### hitch_threshold_usec
`int` **hitch_threshold_usec** = `50000`
- `void set_hitch_threshold_usec(value: int)`
- `int get_hitch_threshold_usec()`

A frame that takes longer than this many microseconds is counted as a hitch in `PerformanceRecorder.get_summary()` (`PerformanceSummary.get_hitch_count()`). Every frame is checked, also the frames between two rows when `sample_interval_frames` is greater than `1`. `0` disables hitch detection. The default of 50 ms is three frames at 60 FPS.

### include_custom_monitors
`bool` **include_custom_monitors** = `false`

If `true`, every custom monitor of `Performance` that exists when recording starts gets a column. Custom monitors call a `Callable` per row, which costs more than the other columns. Values that are not numbers are empty cells.

### metric_sources
`PackedStringArray` **metric_sources** = `PackedStringArray()`

Names of native metric sources to record, for example `"dotnet"` for the .NET runtime metrics in .NET builds (see [Performance-Recorder: .NET runtime metrics](Performance-Recorder#record-net-garbage-collection)). Each value of a source gets a column `source/value`. Sources that are not registered are skipped with a warning.

### metrics
`PackedStringArray` **metrics** = `PackedStringArray()`

Names of the pushed metrics to record. If empty, all metrics registered when recording starts are recorded. Names that are not registered yet are registered as `METRIC_GAUGE`, so a profile used at startup can name metrics the game registers later.

### monitors
`PackedInt32Array` **monitors** = `PackedInt32Array(0, 4, 7, 9, 11, 12, 13, 14)`

`Performance` monitors recorded per row, as `Performance.Monitor` values. The column name is the monitor's name, for example `time/fps`. `TIME_PROCESS` and `TIME_PHYSICS_PROCESS` are the maximum of the last second; use the builtins `process_time` and `physics_time` for per-frame values.

### output_path
`String` **output_path** = `"user://performance/{date}_{time}.csv"`

Path of the CSV file. `{date}` (`YYYY-MM-DD`), `{time}` (`HH-MM-SS`) and `{platform}` (lower-case `OS.get_name()`) are replaced when recording starts. Missing directories are created; an existing file is overwritten. If empty, nothing is written and the rows stay in memory. Use `user://`; on Web it is the only writable location (IndexedDB).

### process_memory_interval_frames
`int` **process_memory_interval_frames** = `30`

Frames between two reads of the process memory. Reading it is a system call on most platforms; rows in between repeat the last value.

### sample_interval_frames
`int` **sample_interval_frames** = `1`

Records one row every this many frames. `1` records every frame. Counter metrics added in the frames in between are summed into the next row.

### write_summary_json
`bool` **write_summary_json** = `false`
- `void set_write_summary_json(value: bool)`
- `bool is_write_summary_json()`

If `true`, `PerformanceRecorder.stop()` (and the engine at exit) writes the summary (`PerformanceSummary.to_text()`) as JSON next to the CSV file: `output_path` with the extension replaced by `.summary.json`. Nothing is written if `output_path` is empty.
