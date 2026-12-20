# PerformanceColumnSummary

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#80](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/80)

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Statistics of one column of a [PerformanceRecorder](Class-PerformanceRecorder) run.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Method Descriptions](#method-descriptions)<br>
&emsp;3.1\. [get_histogram](#get_histogram)<br>
&emsp;3.2\. [get_maximum](#get_maximum)<br>
&emsp;3.3\. [get_mean](#get_mean)<br>
&emsp;3.4\. [get_minimum](#get_minimum)<br>
&emsp;3.5\. [get_name](#get_name)<br>
&emsp;3.6\. [get_p50](#get_p50)<br>
&emsp;3.7\. [get_p95](#get_p95)<br>
&emsp;3.8\. [get_p99](#get_p99)<br>
&emsp;3.9\. [get_percentile](#get_percentile)<br>
&emsp;3.10\. [get_sample_count](#get_sample_count)<br>
&emsp;3.11\. [is_exact](#is_exact)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description

A `PerformanceColumnSummary` holds the number of samples, the minimum, maximum and mean, and the 50th, 95th and 99th percentiles of one recorded column over the whole run. Get it from [`PerformanceSummary.get_column()`](Class-PerformanceSummary#get_column). Values are in the unit of the column: microseconds for the time builtins, bytes for memory.

Minimum, maximum and mean are always exact. The percentiles are exact while the whole run fits in the ring buffer of the recorder (`is_exact()`); for longer runs they are estimated from a log-scaled histogram with 8 buckets per power of two and are at most 9.05% away from the exact value (typically 2-4%).


**C++ (GDExtension)**
```cpp
Ref<PerformanceColumnSummary> frame_time = PerformanceRecorder::get_singleton()->get_summary()->get_column("frame_time");
UtilityFunctions::print("mean ", frame_time->get_mean(), " p95 ", frame_time->get_p95(), " max ", frame_time->get_maximum());
```

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `PackedInt64Array` | [get_histogram](#get_histogram)(limits: `PackedFloat64Array`) const |
| 0.1.0 | `float` | [get_maximum](#get_maximum)() const |
| 0.1.0 | `float` | [get_mean](#get_mean)() const |
| 0.1.0 | `float` | [get_minimum](#get_minimum)() const |
| 0.1.0 | `String` | [get_name](#get_name)() const |
| 0.1.0 | `float` | [get_p50](#get_p50)() const |
| 0.1.0 | `float` | [get_p95](#get_p95)() const |
| 0.1.0 | `float` | [get_p99](#get_p99)() const |
| 0.1.0 | `float` | [get_percentile](#get_percentile)(percentile: `float`) const |
| 0.1.0 | `int` | [get_sample_count](#get_sample_count)() const |
| 0.1.0 | `bool` | [is_exact](#is_exact)() const |

## Method Descriptions

### get_histogram
`PackedInt64Array` **get_histogram**(limits: `PackedFloat64Array`) const

Returns how many samples fall into each range between `limits`, which must be in ascending order. The result has one more element than `limits`: element `i` counts the samples that are less than or equal to `limits[i]` and greater than `limits[i - 1]`; the last element counts the samples above the last limit.

For example, a frame-time histogram with `[8333, 16667, 33333]` returns the frames that ran at 120 FPS or faster, at 60 FPS, at 30 FPS, and slower. For runs longer than the ring buffer the counts are estimated from the histogram buckets.

### get_maximum
`float` **get_maximum**() const

Returns the largest value of the column. `0.0` if there are no samples.

### get_mean
`float` **get_mean**() const

Returns the average value of the column. `0.0` if there are no samples.

### get_minimum
`float` **get_minimum**() const

Returns the smallest value of the column. `0.0` if there are no samples.

### get_name
`String` **get_name**() const

Returns the name of the column, as in the CSV header and [`PerformanceRecorder.get_column_names()`](Class-PerformanceRecorder#get_column_names).

### get_p50
`float` **get_p50**() const

Returns the median (50th percentile) of the column.

### get_p95
`float` **get_p95**() const

Returns the 95th percentile of the column: 95% of the samples are less than or equal to this value.

### get_p99
`float` **get_p99**() const

Returns the 99th percentile of the column: 99% of the samples are less than or equal to this value.

### get_percentile
`float` **get_percentile**(percentile: `float`) const

Returns any percentile of the column, `percentile` between `0.0` (the minimum) and `100.0` (the maximum). Values between two samples are interpolated linearly. Returns `0.0` if there are no samples.

### get_sample_count
`int` **get_sample_count**() const

Returns the number of values in the column. Empty cells (for example a gauge that was never set) are not counted.

### is_exact
`bool` **is_exact**() const

Returns `true` if the percentiles were computed from all samples, `false` if they were estimated from the histogram because the run was longer than the ring buffer.

## Example

**GDScript**
```gdscript
var frame_time = PerformanceRecorder.get_summary().get_column("frame_time")
print("p95: %.1f ms, max: %.1f ms" % [frame_time.get_p95() / 1000.0, frame_time.get_maximum() / 1000.0])
```

**C#**
```csharp
var frameTime = PerformanceRecorder.GetSummary().GetColumn("frame_time");
GD.Print($"p95: {frameTime.GetP95() / 1000.0:F1} ms, max: {frameTime.GetMaximum() / 1000.0:F1} ms");
```

## Guides

- [Guide: Performance-Recorder](Performance-Recorder)
