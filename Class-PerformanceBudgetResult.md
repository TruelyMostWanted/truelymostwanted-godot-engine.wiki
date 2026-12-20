# PerformanceBudgetResult

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#80](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/80)

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Result of a [PerformanceBudget](Class-PerformanceBudget) check.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Method Descriptions](#method-descriptions)<br>
&emsp;3.1\. [get_checked_rule_count](#get_checked_rule_count)<br>
&emsp;3.2\. [get_exit_code](#get_exit_code)<br>
&emsp;3.3\. [get_failure_count](#get_failure_count)<br>
&emsp;3.4\. [get_failures](#get_failures)<br>
&emsp;3.5\. [is_passed](#is_passed)<br>
&emsp;3.6\. [to_text](#to_text)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description

A `PerformanceBudgetResult` is returned by [`PerformanceBudget.check_summary()`](Class-PerformanceBudget#check_summary) and [`PerformanceRecorder.check_budget()`](Class-PerformanceRecorder#check_budget). It passes if no rule failed. In automated runs (test project, CI, `--quit-after`), end the run with `get_exit_code()`:


**C++ (GDExtension)**
```cpp
Ref<PerformanceBudgetResult> result = PerformanceRecorder::get_singleton()->check_budget(budget);
UtilityFunctions::print(result->to_text());
get_tree()->quit(result->get_exit_code());
```

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `int` | [get_checked_rule_count](#get_checked_rule_count)() const |
| 0.1.0 | `int` | [get_exit_code](#get_exit_code)() const |
| 0.1.0 | `int` | [get_failure_count](#get_failure_count)() const |
| 0.1.0 | `PerformanceBudgetFailure[]` | [get_failures](#get_failures)() const |
| 0.1.0 | `bool` | [is_passed](#is_passed)() const |
| 0.1.0 | `String` | [to_text](#to_text)() const |

## Method Descriptions

### get_checked_rule_count
`int` **get_checked_rule_count**() const

Returns the number of rules that were checked (empty entries of [`PerformanceBudget.rules`](Class-PerformanceBudget#rules) are not counted).

### get_exit_code
`int` **get_exit_code**() const

Returns `0` if the budget passed and `1` if it failed, for `SceneTree.quit()`.

### get_failure_count
`int` **get_failure_count**() const

Returns the number of failed rules.

### get_failures
`PerformanceBudgetFailure[]` **get_failures**() const

Returns the failed rules, in the order of [`PerformanceBudget.rules`](Class-PerformanceBudget#rules).

### is_passed
`bool` **is_passed**() const

Returns `true` if no rule failed.

### to_text
`String` **to_text**() const

Returns a readable report: `"Performance budget passed (3 rules)."`, or a first line with the number of failed rules followed by one line per failure ([`PerformanceBudgetFailure.get_message()`](Class-PerformanceBudgetFailure#get_message)).

## Example

**GDScript**
```gdscript
var result = PerformanceRecorder.check_budget(load("res://perf/budget.tres"))
for failure in result.get_failures():
	printerr(failure.get_message())
get_tree().quit(result.get_exit_code())
```

**C#**
```csharp
var result = PerformanceRecorder.CheckBudget(GD.Load<PerformanceBudget>("res://perf/budget.tres"));
foreach (var failure in result.GetFailures())
{
	GD.PrintErr(failure.GetMessage());
}
GetTree().Quit(result.GetExitCode());
```

## Guides

- [Guide: Performance-Recorder](Performance-Recorder)
