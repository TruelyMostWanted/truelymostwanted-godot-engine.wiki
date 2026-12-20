# AchievementCondition

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#638](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/638) [!763](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/763)

Inherits: Resource

A condition of an `Achievement` on the value of a statistic. See [Achievements](Achievements) for the guide.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Enumerations](#enumerations)<br>
5\. [Example](#example)<br>
6\. [Guides](#guides)
<!-- /toc -->

## Description

- Compares the value of a statistic of `StatisticsServer` with `value`, for example `enemies_killed >= 500`.
- The `statistic` is the full id of the statistic, as `StatisticsServer` knows it, including the prefix of its `Statistics.id` (see `StatisticsServer.get_statistic_ids()`).
- A statistic that is not loaded never meets the condition.
- `Achievement.match_mode` decides whether one or all conditions must hold.

## Properties

| Version | Type | Name | Default | Description |
|---|---|---|---|---|
| 0.3.0 | `StringName` | `statistic` | `&""` | The full id of the statistic. A statistic that is not loaded never meets the condition. |
| 0.3.0 | `int` | `compare` | `5` (`GREATER_EQUAL`) | How the value of the statistic is compared with `value`. Enum `Comparison`. |
| 0.3.0 | `float` | `value` | `0.0` | The value to compare with, the goal of the condition. |

## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.0 | `bool` | `is_met(current: float)` |

- `is_met`: returns `true` if `current`, compared with `value` by `compare`, holds.

## Enumerations

- `enum Comparison`: how the statistic is compared with `value`, set in `compare`.
  - `EQUAL = 0`: the statistic equals `value`.
  - `NOT_EQUAL = 1`: the statistic differs from `value`.
  - `LESS_THAN = 2`: the statistic is lower than `value`.
  - `LESS_EQUAL = 3`: the statistic is lower than or equal to `value`.
  - `GREATER_THAN = 4`: the statistic is higher than `value`.
  - `GREATER_EQUAL = 5`: the statistic is higher than or equal to `value`. Default.

## Example

```gdscript
var cond := AchievementCondition.new()
cond.statistic = &"kills"
cond.compare = AchievementCondition.GREATER_EQUAL
cond.value = 500
print(cond.is_met(512))
```

```csharp
var cond = new AchievementCondition();
cond.Statistic = "kills";
cond.Compare = AchievementCondition.Comparison.GreaterEqual;
cond.Value = 500;
GD.Print(cond.IsMet(512));
```

```cpp
Ref<AchievementCondition> cond;
cond.instantiate();
cond->set_statistic("kills");
cond->set_compare(AchievementCondition::GREATER_EQUAL);
cond->set_value(500.0);
UtilityFunctions::print(cond->is_met(512.0));
```

## Guides

- [Achievements](Achievements)
- See also: [Class-Achievement](Class-Achievement)
- See also: [Class-AchievementsServer](Class-AchievementsServer)
