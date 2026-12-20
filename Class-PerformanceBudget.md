# PerformanceBudget

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#80](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/80)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A list of performance limits that a recorded run must stay within.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [rules](#rules)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [add_rule](#add_rule)<br>
&emsp;5.2\. [check_summary](#check_summary)<br>
&emsp;5.3\. [get_rule_count](#get_rule_count)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Description

A `PerformanceBudget` is a list of [PerformanceBudgetRule](Class-PerformanceBudgetRule)s. Create it in the Inspector and save it as a `.tres` file, then check a run with [`PerformanceRecorder.check_budget()`](Class-PerformanceRecorder#check_budget), or pass it on the command line with `--performance-budget <file>` (or `ProjectSettings.debug/performance_recording/budget`) to make an automated run exit with code `1` when a rule fails.


**C++ (GDExtension)**
```cpp
Ref<PerformanceBudget> budget;
budget.instantiate();
Ref<PerformanceBudgetRule> rule;
rule.instantiate();
rule->set_column("frame_time");
rule->set_percentile(99.0);
rule->set_limit(33333.0);
budget->add_rule(rule);
ResourceSaver::get_singleton()->save(budget, "res://perf/budget.tres");
```

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `PerformanceBudgetRule[]` | [rules](#rules) | `[]` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `void` | [add_rule](#add_rule)(rule: `PerformanceBudgetRule`) |
| 0.1.0 | `PerformanceBudgetResult` | [check_summary](#check_summary)(summary: `PerformanceSummary`) const |
| 0.1.0 | `int` | [get_rule_count](#get_rule_count)() const |

## Property Descriptions

### rules
`PerformanceBudgetRule[]` **rules** = `[]`
- `void set_rules(value: PerformanceBudgetRule[])`
- `PerformanceBudgetRule[] get_rules()`

The limits of the budget.

## Method Descriptions

### add_rule
`void` **add_rule**(rule: `PerformanceBudgetRule`)

Appends `rule` to `rules`.

### check_summary
`PerformanceBudgetResult` **check_summary**(summary: `PerformanceSummary`) const

Checks every rule against `summary` and returns the failures. A rule fails if its statistic is greater than [`PerformanceBudgetRule.limit`](Class-PerformanceBudgetRule#limit), if its column was not recorded, or if the column has no samples. Empty entries of `rules` are skipped.

### get_rule_count
`int` **get_rule_count**() const

Returns the number of entries in `rules`, including empty ones.

## Example

**GDScript**
```gdscript
var budget = PerformanceBudget.new()
var rule = PerformanceBudgetRule.new()
rule.column = "frame_time"
rule.statistic = PerformanceBudgetRule.STATISTIC_PERCENTILE
rule.percentile = 99.0
rule.limit = 33333.0 # 30 FPS
budget.add_rule(rule)

var result = PerformanceRecorder.check_budget(budget)
print(result.to_text())
```

**C#**
```csharp
var budget = new PerformanceBudget();
budget.AddRule(new PerformanceBudgetRule
{
	Column = "frame_time",
	Statistic = PerformanceBudgetRule.StatisticEnum.Percentile,
	Percentile = 99.0,
	Limit = 33333.0, // 30 FPS
});

var result = PerformanceRecorder.CheckBudget(budget);
GD.Print(result.ToText());
```

## Guides

- [Guide: Performance-Recorder](Performance-Recorder)
