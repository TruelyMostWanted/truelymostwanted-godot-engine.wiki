# PerformanceBudgetRule

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#80](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/80)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

One limit of a [PerformanceBudget](Class-PerformanceBudget).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Enumerations](#enumerations)<br>
&emsp;5.1\. [enum Statistic](#enum-statistic)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [column](#column)<br>
&emsp;6.2\. [limit](#limit)<br>
&emsp;6.3\. [percentile](#percentile)<br>
&emsp;6.4\. [statistic](#statistic)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [get_description](#get_description)
<!-- /toc -->

## Description

A `PerformanceBudgetRule` says that a statistic of a recorded column must not be greater than `limit`, for example "the 95th percentile of `frame_time` is at most 16667 microseconds". A rule with `STATISTIC_HITCH_COUNT` limits the number of hitches instead and ignores `column`.

To limit a value from below (for example a minimum FPS), record its inverse or a negated custom metric: every rule is an upper limit.

**C++ (GDExtension)**
```cpp
Ref<PerformanceBudgetRule> rule;
rule.instantiate();
rule->set_column("frame_time");
rule->set_statistic(PerformanceBudgetRule::STATISTIC_PERCENTILE);
rule->set_percentile(95.0);
rule->set_limit(16667.0);
```

## Tutorials

- [Guide: Performance-Recorder](Performance-Recorder)

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `String` | [column](#column) | `"frame_time"` |
| 0.1.0 | `float` | [limit](#limit) | `16667.0` |
| 0.1.0 | `float` | [percentile](#percentile) | `95.0` |
| 0.1.0 | `Statistic` | [statistic](#statistic) | `3` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `String` | [get_description](#get_description)() const |

## Enumerations

### enum Statistic

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.1.0 | `STATISTIC_MINIMUM` | 0 | The smallest value of the column ([`PerformanceColumnSummary.get_minimum()`](Class-PerformanceColumnSummary#get_minimum)). |
| 0.1.0 | `STATISTIC_MAXIMUM` | 1 | The largest value of the column ([`PerformanceColumnSummary.get_maximum()`](Class-PerformanceColumnSummary#get_maximum)). |
| 0.1.0 | `STATISTIC_MEAN` | 2 | The average value of the column ([`PerformanceColumnSummary.get_mean()`](Class-PerformanceColumnSummary#get_mean)). |
| 0.1.0 | `STATISTIC_PERCENTILE` | 3 | The percentile `percentile` of the column ([`PerformanceColumnSummary.get_percentile()`](Class-PerformanceColumnSummary#get_percentile)). |
| 0.1.0 | `STATISTIC_HITCH_COUNT` | 4 | The number of hitches of the run ([`PerformanceSummary.get_hitch_count()`](Class-PerformanceSummary#get_hitch_count)). `column` is ignored. |
| 0.1.0 | `STATISTIC_MAX` | 5 | Represents the size of the `Statistic` enum. |

## Property Descriptions

### column
`String` **column** = `"frame_time"`
- `void set_column(value: String)`
- `String get_column()`

Name of the recorded column, as in [`PerformanceRecorder.get_column_names()`](Class-PerformanceRecorder#get_column_names). Ignored with `STATISTIC_HITCH_COUNT`.

### limit
`float` **limit** = `16667.0`
- `void set_limit(value: float)`
- `float get_limit()`

Largest allowed value of the statistic, in the unit of the column (microseconds for the time builtins, bytes for memory). The rule fails if the statistic is greater than this value.

### percentile
`float` **percentile** = `95.0`
- `void set_percentile(value: float)`
- `float get_percentile()`

Percentile between `0.0` and `100.0` used with `STATISTIC_PERCENTILE`.

### statistic
`Statistic` **statistic** = `3`
- `void set_statistic(value: Statistic)`
- `Statistic get_statistic()`

Which statistic of the column is compared with `limit`.

## Method Descriptions

### get_description
`String` **get_description**() const

Returns a short text of the rule, such as `"frame_time p95"`, `"process_memory max"` or `"hitch count"`. Used in [`PerformanceBudgetFailure.get_message()`](Class-PerformanceBudgetFailure#get_message).
