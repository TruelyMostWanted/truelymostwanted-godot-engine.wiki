# AchievementsServer

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#638](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/638) [!763](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/763)

Inherits: Object

Engine singleton that holds the achievements of the loaded `Achievements` resources and their unlock state. See [Achievements](Achievements) for the guide.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Signals](#signals)<br>
5\. [Enumerations](#enumerations)<br>
6\. [Project settings](#project-settings)<br>
7\. [Example](#example)<br>
8\. [Guides](#guides)
<!-- /toc -->

## Description

- Works on top of `StatisticsServer`: when a statistic changes, only the achievements whose conditions read it are checked.
- Achievements come from `Achievements` resources. With `analytics/achievements/enabled`, a game loads `analytics/achievements/definitions` and the save file before its autoloads.
- Conditions name statistics by their full id. Those statistics must be loaded in `StatisticsServer`. On the same full id the resource with the higher `priority` wins.
- Unlock times are saved as the section `achievements` of their own file (`save_path`, default `user://achievements.cfg`), written whole, on quit, on focus loss and pause, and as set in `analytics/achievements/auto_save`.
- An unlock also saves the statistics file with `StatisticsServer.AUTO_SAVE_ON_UNLOCK`.
- With `analytics/achievements/auto_load_packs`, every `achievements.json` of a pack mounted by `PCKPackageServer` is loaded.
- A store backend listens to `achievement_unlocked` and reports store unlocks with `sync_unlock()`. Their signals have `from_sync = true`, so they are not sent back.
- Main thread only: calls from other threads print an error and do nothing.

## Properties

| Version | Type | Name | Default | Description |
|---|---|---|---|---|
| 0.3.0 | `String` | `save_path` | `""` | The file the unlock state is saved to and loaded from. Empty uses `analytics/achievements/states`. |

## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.0 | `Error` | `add_achievements(achievements: Achievements)` |
| 0.3.0 | `Error` | `load_achievements(path: String)` |
| 0.3.0 | `Error` | `unload_achievements(id: StringName)` |
| 0.3.0 | `bool` | `has_achievements(id: StringName) const` |
| 0.3.0 | `Achievements` | `get_achievements(id: StringName) const` |
| 0.3.0 | `StringName[]` | `get_loaded_ids() const` |
| 0.3.0 | `bool` | `has_achievement(id: StringName) const` |
| 0.3.0 | `Achievement` | `get_achievement(id: StringName) const` |
| 0.3.0 | `StringName[]` | `get_achievement_ids() const` |
| 0.3.0 | `Error` | `unlock(id: StringName)` |
| 0.3.0 | `Error` | `sync_unlock(id: StringName, time: int = 0)` |
| 0.3.0 | `Error` | `reset(id: StringName)` |
| 0.3.0 | `bool` | `is_unlocked(id: StringName) const` |
| 0.3.0 | `int` | `get_unlock_time(id: StringName) const` |
| 0.3.0 | `float` | `get_progress(id: StringName) const` |
| 0.3.0 | `PackedFloat64Array` | `get_condition_progress(id: StringName, index: int) const` |
| 0.3.0 | `AchievementState` | `get_state(id: StringName) const` |
| 0.3.0 | `AchievementState[]` | `get_states() const` |
| 0.3.0 | `Error` | `save()` |
| 0.3.0 | `Error` | `load()` |
| 0.3.0 | `bool` | `is_dirty() const` |

- `add_achievements`: loads an `Achievements` resource and defines its achievements. Saved unlocks apply and conditions that already hold unlock. Returns `ERR_ALREADY_EXISTS` if a resource with the same `id` is loaded. Emits `achievements_loaded`.
- `load_achievements`: loads an `Achievements` resource from `path` (`.tres`, `.res` or an `achievements.json`) and calls `add_achievements()`.
- `unload_achievements`: unloads the resource with the id `id`. The unlock state stays. Emits `achievements_unloaded`.
- `has_achievements`: `true` if an `Achievements` resource with the id `id` is loaded.
- `get_achievements`: returns the loaded `Achievements` resource with the id `id`, or `null`.
- `get_loaded_ids`: returns the ids of the loaded `Achievements` resources.
- `has_achievement`: `true` if a loaded resource defines the achievement.
- `get_achievement`: returns the definition of an achievement, or `null`.
- `get_achievement_ids`: returns the full ids of all achievements of the loaded resources.
- `unlock`: unlocks by code. Unlocking twice sends no second signal.
- `sync_unlock`: unlocks an achievement that a store reports, with its unlock `time` (Unix seconds; `0` is now). `achievement_unlocked` carries `from_sync = true`.
- `reset`: locks the achievement again and emits `achievement_reset`. If its statistic still meets the condition, it unlocks again (with a new `achievement_unlocked`) on the next change of that statistic, on the next load of the statistics and on the next `add_achievements()`. Reset its statistics too.
- `is_unlocked`: `true` if the achievement is unlocked. Also works for saved achievements whose resource is not loaded.
- `get_unlock_time`: returns the Unix time in seconds of the unlock, or `0` while locked.
- `get_progress`: returns the met conditions divided by all conditions, from `0.0` to `1.0`. `1.0` when unlocked. `0.0` for a locked achievement without conditions.
- `get_condition_progress`: returns `[current, goal]` of the condition `index`, such as `[412, 500]`. A met condition, or any condition of an unlocked achievement, reports the goal as current value.
- `get_state`: returns a read-only `AchievementState` copy, or `null` for an unknown id.
- `get_states`: returns the states of all achievements of the loaded resources, for example to sync them with a store.
- `save`: writes the unlock state to `save_path`.
- `load`: reads the unlock state from `save_path` and replaces the current one. Returns `ERR_FILE_NOT_FOUND` without an error message if the file does not exist.
- `is_dirty`: `true` if the unlock state changed since the last `save()` or `load()`.

## Signals

- `achievement_unlocked(id: StringName, from_sync: bool)`: an achievement unlocked. `from_sync` is `true` for `sync_unlock()`.
- `achievement_progress_changed(id: StringName)`: a statistic of a locked achievement changed.
- `achievement_reset(id: StringName)`: `reset()` locked an achievement.
- `achievements_loaded(id: StringName)`: the `Achievements` resource with the id `id` was loaded.
- `achievements_unloaded(id: StringName)`: the `Achievements` resource with the id `id` was unloaded.
- `loaded()`: emitted after `load()`.
- `saved()`: emitted after `save()`.

`achievements_loaded` and `achievements_unloaded` replace `catalog_loaded` and `catalog_unloaded`.

## Enumerations

- `enum AutoSave`: the mode of automatic saving, set in `analytics/achievements/auto_save`.
  - `AUTO_SAVE_ON_UNLOCK = 0`: saves when an achievement unlocks, besides quit, focus loss and pause. Default.
  - `AUTO_SAVE_INTERVAL = 1`: saves every `analytics/achievements/auto_save_interval` seconds when the state changed, besides quit, focus loss and pause.
  - `AUTO_SAVE_NEVER = 2`: saves only on `save()` and on quit.

## Project settings

| Setting | Default | Description |
|---|---|---|
| `analytics/achievements/enabled` | `false` | A running game loads the definitions and the file, saves and loads packs as set below. |
| `analytics/achievements/definitions` | `""` | The `Achievements` resource of the game (`.tres`, `.res` or `achievements.json`). |
| `analytics/achievements/states` | `user://achievements.cfg` | Save file. `save_path` overrides it. Web: must start with `user://`. |
| `analytics/achievements/auto_save` | On Unlock | `On Unlock`, `Interval` or `Never`. |
| `analytics/achievements/auto_save_interval` | `60` | Seconds between saves with `Interval`. |
| `analytics/achievements/auto_load_packs` | `false` | Load every `achievements.json` of a pack mounted by `PCKPackageServer`, unload it with the pack. |

## Example

```gdscript
AchievementsServer.achievement_unlocked.connect(_on_achievement_unlocked)
AchievementsServer.load_achievements("res://meatpack/achievements.json")
StatisticsServer.add_value(&"meatpack/kills", 4)
var progress: PackedFloat64Array = AchievementsServer.get_condition_progress(&"meatpack/slayer", 0)
print("progress: ", progress[0], " / ", progress[1])
```

```csharp
AchievementsServer.AchievementUnlocked += OnAchievementUnlocked;
AchievementsServer.LoadAchievements("res://meatpack/achievements.json");
StatisticsServer.AddValue("meatpack/kills", 4);
double[] progress = AchievementsServer.GetConditionProgress("meatpack/slayer", 0);
GD.Print("progress: ", progress[0], " / ", progress[1]);
```

```cpp
AchievementsServer *achievements = AchievementsServer::get_singleton();
achievements->connect("achievement_unlocked", callable_mp(this, &MyGame::on_achievement_unlocked));
achievements->load_achievements("res://meatpack/achievements.json");
StatisticsServer::get_singleton()->add_value("meatpack/kills", 4);
PackedFloat64Array progress = achievements->get_condition_progress("meatpack/slayer", 0);
```

## Guides

- [Achievements](Achievements)
- See also: [Class-Achievement](Class-Achievement)
- See also: [Class-Achievements](Class-Achievements)
- See also: [Class-AchievementCondition](Class-AchievementCondition)
- See also: [Class-AchievementState](Class-AchievementState)
- See also: [Class-AchievementItem](Class-AchievementItem)
- See also: [Class-AchievementView](Class-AchievementView)
- See also: [Class-AchievementProgressBar](Class-AchievementProgressBar)
- See also: [Class-AchievementPopup](Class-AchievementPopup)
