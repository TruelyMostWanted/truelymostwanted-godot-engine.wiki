# PerformanceSummary

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#80](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/80)

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Statistics of a [PerformanceRecorder](Class-PerformanceRecorder) run: per column and frame-time hitches.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Method Descriptions](#method-descriptions)<br>
&emsp;3.1\. [get_column](#get_column)<br>
&emsp;3.2\. [get_column_names](#get_column_names)<br>
&emsp;3.3\. [get_columns](#get_columns)<br>
&emsp;3.4\. [get_duration_usec](#get_duration_usec)<br>
&emsp;3.5\. [get_frame_count](#get_frame_count)<br>
&emsp;3.6\. [get_hitch_count](#get_hitch_count)<br>
&emsp;3.7\. [get_hitch_frames](#get_hitch_frames)<br>
&emsp;3.8\. [get_hitch_threshold_usec](#get_hitch_threshold_usec)<br>
&emsp;3.9\. [get_recorded_frame_count](#get_recorded_frame_count)<br>
&emsp;3.10\. [has_column](#has_column)<br>
&emsp;3.11\. [is_percentiles_exact](#is_percentiles_exact)<br>
&emsp;3.12\. [to_text](#to_text)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description

A `PerformanceSummary` is returned by [`PerformanceRecorder.get_summary()`](Class-PerformanceRecorder#get_summary). It holds one [PerformanceColumnSummary](Class-PerformanceColumnSummary) per recorded column, the number of frames and rows, the duration, and the hitches (frames slower than [`PerformanceRecordingProfile.hitch_threshold_usec`](Class-PerformanceRecordingProfile#hitch_threshold_usec)). Check it against a [PerformanceBudget](Class-PerformanceBudget) with [`PerformanceBudget.check_summary()`](Class-PerformanceBudget#check_summary), or write it with `to_text()`.


**C++ (GDExtension)**
```cpp
Ref<PerformanceSummary> summary = PerformanceRecorder::get_singleton()->get_summary();
TypedArray<PerformanceColumnSummary> columns = summary->get_columns();
for (int i = 0; i < columns.size(); i++) {
	Ref<PerformanceColumnSummary> column = columns[i];
	UtilityFunctions::print(column->get_name(), ": p95 ", column->get_p95());
}
```

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `PerformanceColumnSummary` | [get_column](#get_column)(name: `String`) const |
| 0.1.0 | `PackedStringArray` | [get_column_names](#get_column_names)() const |
| 0.1.0 | `PerformanceColumnSummary[]` | [get_columns](#get_columns)() const |
| 0.1.0 | `int` | [get_duration_usec](#get_duration_usec)() const |
| 0.1.0 | `int` | [get_frame_count](#get_frame_count)() const |
| 0.1.0 | `int` | [get_hitch_count](#get_hitch_count)() const |
| 0.1.0 | `PackedInt64Array` | [get_hitch_frames](#get_hitch_frames)() const |
| 0.1.0 | `int` | [get_hitch_threshold_usec](#get_hitch_threshold_usec)() const |
| 0.1.0 | `int` | [get_recorded_frame_count](#get_recorded_frame_count)() const |
| 0.1.0 | `bool` | [has_column](#has_column)(name: `String`) const |
| 0.1.0 | `bool` | [is_percentiles_exact](#is_percentiles_exact)() const |
| 0.1.0 | `String` | [to_text](#to_text)() const |

## Method Descriptions

### get_column
`PerformanceColumnSummary` **get_column**(name: `String`) const

Returns the statistics of the column `name`. Prints an error and returns `null` if the column was not recorded; use `has_column()` to check first.

### get_column_names
`PackedStringArray` **get_column_names**() const

Returns the names of the columns, in CSV order.

### get_columns
`PerformanceColumnSummary[]` **get_columns**() const

Returns the statistics of all columns, in CSV order.

### get_duration_usec
`int` **get_duration_usec**() const

Returns the time from [`PerformanceRecorder.start()`](Class-PerformanceRecorder#start) to [`PerformanceRecorder.stop()`](Class-PerformanceRecorder#stop) (or to now while recording), in microseconds.

### get_frame_count
`int` **get_frame_count**() const

Returns the number of frames seen while recording, including the frames between two rows when [`PerformanceRecordingProfile.sample_interval_frames`](Class-PerformanceRecordingProfile#sample_interval_frames) is greater than `1`.

### get_hitch_count
`int` **get_hitch_count**() const

Returns the number of frames whose frame time was above `get_hitch_threshold_usec()`.

### get_hitch_frames
`PackedInt64Array` **get_hitch_frames**() const

Returns the process frame numbers ([`Engine.get_process_frames()`](https://docs.godotengine.org/en/latest/classes/class_engine.html#class-engine-method-get-process-frames)) of the hitches, oldest first. Only the first 1024 hitches are kept; `get_hitch_count()` keeps counting after that.

### get_hitch_threshold_usec
`int` **get_hitch_threshold_usec**() const

Returns the hitch threshold of the recording, in microseconds ([`PerformanceRecordingProfile.hitch_threshold_usec`](Class-PerformanceRecordingProfile#hitch_threshold_usec)). `0` means hitch detection was disabled.

### get_recorded_frame_count
`int` **get_recorded_frame_count**() const

Returns the number of recorded rows, like [`PerformanceRecorder.get_recorded_frame_count()`](Class-PerformanceRecorder#get_recorded_frame_count).

### has_column
`bool` **has_column**(name: `String`) const

Returns `true` if the column `name` was recorded.

### is_percentiles_exact
`bool` **is_percentiles_exact**() const

Returns `true` if the whole run fits in the ring buffer and all percentiles are exact. For longer runs the percentiles are estimated from a histogram (see [PerformanceColumnSummary](Class-PerformanceColumnSummary)).

### to_text
`String` **to_text**() const

Returns the summary as JSON text, the same content that [`PerformanceRecordingProfile.write_summary_json`](Class-PerformanceRecordingProfile#write_summary_json) writes to `<output>.summary.json`: `frame_count`, `recorded_frame_count`, `duration_usec`, `percentiles_exact`, `hitches` (`threshold_usec`, `count`, `frames`), `columns` (per column `count`, `min`, `max`, `avg`, `p50`, `p95`, `p99`) and, if the column `frame_time` was recorded, `frame_time_histogram` (`limits_usec` for 240, 120, 60, 30, 20 and 10 FPS, and `counts`, see [`PerformanceColumnSummary.get_histogram()`](Class-PerformanceColumnSummary#get_histogram)).

## Example

**GDScript**
```gdscript
var summary = PerformanceRecorder.get_summary()
print("%d frames, %d hitches" % [summary.get_frame_count(), summary.get_hitch_count()])
for column in summary.get_columns():
	print("%s: mean %.1f, p99 %.1f" % [column.get_name(), column.get_mean(), column.get_p99()])
```

**C#**
```csharp
var summary = PerformanceRecorder.GetSummary();
GD.Print($"{summary.GetFrameCount()} frames, {summary.GetHitchCount()} hitches");
foreach (var column in summary.GetColumns())
{
	GD.Print($"{column.GetName()}: mean {column.GetMean():F1}, p99 {column.GetP99():F1}");
}
```

## Guides

- [Guide: Performance-Recorder](Performance-Recorder)
