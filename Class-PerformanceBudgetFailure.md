# PerformanceBudgetFailure

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#80](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/80)

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

One failed rule of a [PerformanceBudget](Class-PerformanceBudget) check.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Methods](#methods)<br>
4\. [Enumerations](#enumerations)<br>
&emsp;4.1\. [enum Reason](#enum-reason)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [get_actual_value](#get_actual_value)<br>
&emsp;5.2\. [get_limit](#get_limit)<br>
&emsp;5.3\. [get_message](#get_message)<br>
&emsp;5.4\. [get_reason](#get_reason)<br>
&emsp;5.5\. [get_rule](#get_rule)
<!-- /toc -->

## Description

A `PerformanceBudgetFailure` is part of a [PerformanceBudgetResult](Class-PerformanceBudgetResult). It tells which rule failed, why, and the measured value.

**C++ (GDExtension)**
```cpp
TypedArray<PerformanceBudgetFailure> failures = result->get_failures();
for (int i = 0; i < failures.size(); i++) {
	Ref<PerformanceBudgetFailure> failure = failures[i];
	if (failure->get_reason() == PerformanceBudgetFailure::REASON_OVER_LIMIT) {
		UtilityFunctions::print(failure->get_rule()->get_description(), ": ", failure->get_actual_value(), " > ", failure->get_limit());
	} else {
		UtilityFunctions::print(failure->get_message());
	}
}
```

## Tutorials

- [Guide: Performance-Recorder](Performance-Recorder)

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `float` | [get_actual_value](#get_actual_value)() const |
| 0.1.0 | `float` | [get_limit](#get_limit)() const |
| 0.1.0 | `String` | [get_message](#get_message)() const |
| 0.1.0 | `Reason` | [get_reason](#get_reason)() const |
| 0.1.0 | `PerformanceBudgetRule` | [get_rule](#get_rule)() const |

## Enumerations

### enum Reason

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.1.0 | `REASON_OVER_LIMIT` | 0 | The statistic is greater than the limit. |
| 0.1.0 | `REASON_COLUMN_MISSING` | 1 | The column of the rule was not recorded. Add it to the [PerformanceRecordingProfile](Class-PerformanceRecordingProfile). |
| 0.1.0 | `REASON_NO_SAMPLES` | 2 | The column was recorded, but all its cells are empty. |
| 0.1.0 | `REASON_MAX` | 3 | Represents the size of the `Reason` enum. |

## Method Descriptions

### get_actual_value
`float` **get_actual_value**() const

Returns the measured value of the statistic. `0.0` with `REASON_COLUMN_MISSING` and `REASON_NO_SAMPLES`.

### get_limit
`float` **get_limit**() const

Returns the limit of the rule at the time of the check ([`PerformanceBudgetRule.limit`](Class-PerformanceBudgetRule#limit)).

### get_message
`String` **get_message**() const

Returns a readable message, for example `"frame_time p95 = 18200 exceeds the limit 16667."`.

### get_reason
`Reason` **get_reason**() const

Returns why the rule failed.

### get_rule
`PerformanceBudgetRule` **get_rule**() const

Returns the rule that failed.
