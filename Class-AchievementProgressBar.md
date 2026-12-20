# AchievementProgressBar

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#638](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/638) [!763](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/763)

Inherits: ProgressBar

Shows the progress of one achievement. See [Achievements](Achievements) for the guide.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Example](#example)<br>
4\. [Guides](#guides)
<!-- /toc -->

## Description

- With `condition_index` `-1`, the bar shows the met conditions of all conditions.
- Otherwise the bar shows the current value and the goal of one condition, as `AchievementsServer.get_condition_progress()`.
- Updates on the server signals, never per frame.

## Properties

| Version | Type | Name | Default | Description |
|---|---|---|---|---|
| 0.3.0 | `StringName` | `achievement` | `&""` | The full id of the achievement. |
| 0.3.0 | `int` | `condition_index` | `-1` | The condition to show, or `-1` for the met conditions of all conditions. |

## Example

```gdscript
var bar := AchievementProgressBar.new()
bar.achievement = &"slayer"
bar.condition_index = 0
add_child(bar)
```

```csharp
var bar = new AchievementProgressBar();
bar.Achievement = "slayer";
bar.ConditionIndex = 0;
AddChild(bar);
```

```cpp
AchievementProgressBar *bar = memnew(AchievementProgressBar);
bar->set_achievement("slayer");
bar->set_condition_index(0);
add_child(bar);
```

## Guides

- [Achievements](Achievements)
- See also: [Class-AchievementItem](Class-AchievementItem)
- See also: [Class-AchievementsServer](Class-AchievementsServer)
