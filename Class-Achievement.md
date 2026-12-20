# Achievement

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#638](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/638) [!763](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/763)

Inherits: Resource

Definition of one achievement: text, icons and the conditions that unlock it. See [Achievements](Achievements) for the guide.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Enumerations](#enumerations)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description

- An achievement of an `Achievements` resource.
- Unlocks when all or any of its `conditions` hold (`match_mode`), or by code with `AchievementsServer.unlock()`.
- Holds no state: `AchievementsServer` owns the unlock state.
- `display_name`, `description`, `hidden_text` and `category` are shown through `Object.tr()`, so they can be translation keys.

## Properties

| Version | Type | Name | Default | Description |
|---|---|---|---|---|
| 0.3.0 | `StringName` | `id` | `&""` | The id, unique in its `Achievements` resource. A resource with an id adds it as a prefix: `meatpack/meat_master`. |
| 0.3.0 | `String` | `display_name` | `""` | The name shown to the player. Empty: the id is shown. |
| 0.3.0 | `String` | `description` | `""` | The text that tells the player what to do. |
| 0.3.0 | `Texture2D` | `icon` | - | The icon. While locked and without `icon_locked`, it is shown darkened. |
| 0.3.0 | `Texture2D` | `icon_locked` | - | The icon while locked. Empty: `icon` is shown darkened. |
| 0.3.0 | `AchievementCondition[]` | `conditions` | `[]` | The conditions on statistics. Empty: the achievement unlocks only by code. |
| 0.3.0 | `int` | `match_mode` | `0` (`MATCH_ALL`) | Whether all or any of the `conditions` must hold. Enum `Match`. |
| 0.3.0 | `bool` | `hidden` | `false` | If `true`, a locked achievement shows `hidden_text` instead of its name and description. |
| 0.3.0 | `String` | `hidden_text` | `"???"` | The name of a `hidden` achievement while it is locked. |
| 0.3.0 | `String` | `category` | `""` | The group in an `AchievementView`. Empty: no group title. |
| 0.3.0 | `int` | `order` | `0` | The position in its `category` in an `AchievementView`. Lower first. |

## Enumerations

- `enum Match`: whether all or any condition must hold, set in `match_mode`.
  - `MATCH_ALL = 0`: every condition must hold. Default.
  - `MATCH_ANY = 1`: one condition is enough.

## Example

```gdscript
var slayer := Achievement.new()
slayer.id = &"slayer"
slayer.display_name = "Slayer"
var kills := AchievementCondition.new()
kills.statistic = &"kills"
kills.compare = AchievementCondition.GREATER_EQUAL
kills.value = 500
slayer.conditions = [kills]
```

```csharp
var slayer = new Achievement();
slayer.Id = "slayer";
slayer.DisplayName = "Slayer";
var kills = new AchievementCondition();
kills.Statistic = "kills";
kills.Compare = AchievementCondition.Comparison.GreaterEqual;
kills.Value = 500;
slayer.Conditions = new Godot.Collections.Array<AchievementCondition> { kills };
```

```cpp
Ref<Achievement> slayer;
slayer.instantiate();
slayer->set_id("slayer");
slayer->set_display_name("Slayer");
slayer->set_match_mode(Achievement::MATCH_ANY);
```

## Guides

- [Achievements](Achievements)
- See also: [Class-AchievementCondition](Class-AchievementCondition)
- See also: [Class-Achievements](Class-Achievements)
- See also: [Class-AchievementsServer](Class-AchievementsServer)
