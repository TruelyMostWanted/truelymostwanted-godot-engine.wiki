# AchievementState

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#638](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/638) [!763](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/763)

Inherits: RefCounted

Read-only copy of the state of one achievement. See [Achievements](Achievements) for the guide.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description

- Returned by `AchievementsServer.get_state()` and `get_states()`.
- A snapshot: it does not follow later changes and changing it changes nothing in the server.

## Properties

| Version | Type | Name | Description |
|---|---|---|---|
| 0.3.0 | `StringName` | `id` | The full id of the achievement. |
| 0.3.0 | `bool` | `unlocked` | `true` if the achievement is unlocked. |
| 0.3.0 | `int` | `unlock_time` | Unix time in seconds of the unlock. `0` while locked. |
| 0.3.0 | `float` | `progress` | The met conditions divided by all conditions, from `0.0` to `1.0`. `1.0` when unlocked. |
| 0.3.0 | `bool` | `from_sync` | `true` if the achievement was unlocked by `AchievementsServer.sync_unlock()`. It lasts for the session only: it is not saved, so a loaded achievement reports `false`. |

## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.0 | `int` | `get_condition_count()` |
| 0.3.0 | `PackedFloat64Array` | `get_condition_progress(index: int)` |

- `get_condition_count`: returns the number of conditions of the achievement.
- `get_condition_progress`: returns `[current, goal]` of the condition `index`, as `AchievementsServer.get_condition_progress()`.

## Example

```gdscript
var state: AchievementState = AchievementsServer.get_state(&"slayer")
print("unlocked: ", state.unlocked, " at ", state.unlock_time)
```

```csharp
AchievementState state = AchievementsServer.GetState("slayer");
GD.Print("unlocked: ", state.Unlocked, " at ", state.UnlockTime);
```

```cpp
Ref<AchievementState> state = AchievementsServer::get_singleton()->get_state("slayer");
UtilityFunctions::print("unlocked: ", state->is_unlocked(), " at ", state->get_unlock_time());
```

## Guides

- [Achievements](Achievements)
- See also: [Class-AchievementsServer](Class-AchievementsServer)
