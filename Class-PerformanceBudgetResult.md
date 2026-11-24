# PerformanceBudgetResult

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html)

Result of a [PerformanceBudget](Class-PerformanceBudget) check.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [get_checked_rule_count](#get_checked_rule_count)<br>
&emsp;5.2\. [get_exit_code](#get_exit_code)<br>
&emsp;5.3\. [get_failure_count](#get_failure_count)<br>
&emsp;5.4\. [get_failures](#get_failures)<br>
&emsp;5.5\. [is_passed](#is_passed)<br>
&emsp;5.6\. [to_text](#to_text)
<!-- /toc -->

## Description

A [PerformanceBudgetResult](Class-PerformanceBudgetResult) is returned by `PerformanceBudget.check_summary()` and `PerformanceRecorder.check_budget()`. It passes if no rule failed. In automated runs (test project, CI, `--quit-after`), end the run with `get_exit_code()`:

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

**C++ (GDExtension)**
```cpp
Ref<PerformanceBudgetResult> result = PerformanceRecorder::get_singleton()->check_budget(budget);
UtilityFunctions::print(result->to_text());
get_tree()->quit(result->get_exit_code());
```

## Tutorials

- [Guide: Performance-Recorder](Performance-Recorder)

## Properties

None.

## Methods

| Return | Signature |
|---|---|
| `int` | [get_checked_rule_count](#get_checked_rule_count)() const |
| `int` | [get_exit_code](#get_exit_code)() const |
| `int` | [get_failure_count](#get_failure_count)() const |
| `Array[PerformanceBudgetFailure]` | [get_failures](#get_failures)() const |
| `bool` | [is_passed](#is_passed)() const |
| `String` | [to_text](#to_text)() const |

## Method Descriptions

### get_checked_rule_count
`int` **get_checked_rule_count**() const

Returns the number of rules that were checked (empty entries of `PerformanceBudget.rules` are not counted).

### get_exit_code
`int` **get_exit_code**() const

Returns `0` if the budget passed and `1` if it failed, for `SceneTree.quit()`.

### get_failure_count
`int` **get_failure_count**() const

Returns the number of failed rules.

### get_failures
`Array[PerformanceBudgetFailure]` **get_failures**() const

Returns the failed rules, in the order of `PerformanceBudget.rules`.

### is_passed
`bool` **is_passed**() const

Returns `true` if no rule failed.

### to_text
`String` **to_text**() const

Returns a readable report: `"Performance budget passed (3 rules)."`, or a first line with the number of failed rules followed by one line per failure (`PerformanceBudgetFailure.get_message()`).
