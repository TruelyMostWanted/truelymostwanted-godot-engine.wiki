# AchievementsServer

Inherits: Object

Engine singleton that holds the achievements of the loaded catalogs and their unlock state. See [Achievements](Achievements) for the guide.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Signals](#signals)<br>
4\. [Example](#example)<br>
5\. [See also](#see-also)
<!-- /toc -->

## Description

- Works on top of `StatisticsServer`: when a statistic changes, only the achievements whose conditions read it are checked.
- Achievements come from `AchievementCatalog`s. A game loads the catalog of `application/achievements/catalog` and the save file before its autoloads.
- Unlock times are saved as the section `achievements` of the statistics save file (`StatisticsServer.save_path`).
- Saves on quit, on focus loss and pause, and as set in `application/achievements/auto_save`.
- With `application/achievements/auto_load_packs`, every `achievements.json` of a pack mounted by `PCKPackageServer` is loaded.
- A store backend listens to `achievement_unlocked` and reports store unlocks with `sync_unlock()`. Their signals have `from_sync = true`, so they are not sent back.
- Main thread only: calls from other threads print an error and do nothing.
- Unlocks are saved with the statistics, as set in `application/achievements/auto_save` and `auto_save_interval`.

## Methods

| Return | Method |
|---|---|
| `Error` | `add_catalog(catalog: AchievementCatalog)` |
| `Error` | `load_catalog(path: String)` |
| `Error` | `unload_catalog(id: StringName)` |
| `bool` | `has_catalog(id: StringName)` |
| `AchievementCatalog` | `get_catalog(id: StringName)` |
| `StringName[]` | `get_catalog_ids()` |
| `bool` | `has_achievement(id: StringName)` |
| `Achievement` | `get_achievement(id: StringName)` |
| `StringName[]` | `get_achievement_ids()` |
| `Error` | `unlock(id: StringName)` |
| `Error` | `sync_unlock(id: StringName, time: int = 0)` |
| `Error` | `reset(id: StringName)` |
| `bool` | `is_unlocked(id: StringName)` |
| `int` | `get_unlock_time(id: StringName)` |
| `float` | `get_progress(id: StringName)` |
| `PackedFloat64Array` | `get_condition_progress(id: StringName, index: int)` |
| `AchievementState` | `get_state(id: StringName)` |
| `AchievementState[]` | `get_states()` |
| `Error` | `save()` |
| `Error` | `load()` |
| `bool` | `is_dirty()` |

- `add_catalog`: registers the statistics of the catalog, adds its achievements and unlocks those whose conditions already hold. Returns `ERR_ALREADY_EXISTS` if a catalog with the same `id` is loaded.
- `load_catalog`: loads a catalog file, a resource (`.tres`, `.res`) or an `achievements.json`, and adds it as `add_catalog()`.
- `unload_catalog`: removes a catalog, its achievements and the statistics it registered. The unlock state and the statistic values stay in the save file.
- `has_catalog`: `true` if a catalog with this `id` is loaded.
- `get_catalog`: returns a loaded catalog, or `null`.
- `get_catalog_ids`: returns the ids of the loaded catalogs. The game catalog has an empty id.
- `has_achievement`: `true` if a loaded catalog defines the achievement.
- `get_achievement`: returns the definition of an achievement, or `null`.
- `get_achievement_ids`: returns the full ids of all achievements of the loaded catalogs.
- `unlock`: unlocks by code. Unlocking twice sends no second signal.
- `sync_unlock`: unlocks an achievement that a store reports, with its unlock `time` (Unix seconds; `0` is now). `achievement_unlocked` carries `from_sync = true`.
- `reset`: locks the achievement again and emits `achievement_reset`. If its statistic still meets the condition, it unlocks again (with a new `achievement_unlocked`) on the next change of that statistic, on the next load of the statistics and on the next `add_catalog()`. Reset its statistics too.
- `is_unlocked`: `true` if the achievement is unlocked. Also works for saved achievements whose catalog is not loaded.
- `get_unlock_time`: returns the Unix time in seconds of the unlock, or `0` while locked.
- `get_progress`: returns the met conditions divided by all conditions, from `0.0` to `1.0`. `1.0` when unlocked. `0.0` for a locked achievement without conditions.
- `get_condition_progress`: returns `[current, goal]` of the condition `index`, such as `[412, 500]`. A met condition, or any condition of an unlocked achievement, reports the goal as current value.
- `get_state`: returns a read-only `AchievementState` copy, or `null` for an unknown id.
- `get_states`: returns the states of all achievements of the loaded catalogs, for example to sync them with a store.
- `save`: writes the unlock state into the statistics save file. The other sections of the file stay.
- `load`: reads the unlock state from the statistics save file and replaces the current one. Returns `ERR_FILE_NOT_FOUND` without an error message if the file does not exist.
- `is_dirty`: `true` if the unlock state changed since the last `save()` or `load()`.

## Signals

- `achievement_unlocked(id: StringName, from_sync: bool)`: an achievement unlocked. `from_sync` is `true` for `sync_unlock()`.
- `achievement_progress_changed(id: StringName)`: a statistic of a locked achievement changed.
- `achievement_reset(id: StringName)`: `reset()` locked an achievement.
- `catalog_loaded(id: StringName)`: a catalog was added.
- `catalog_unloaded(id: StringName)`: a catalog was removed.
- `loaded()`: emitted after `load()`.
- `saved()`: emitted after `save()`.

## Example

```gdscript
AchievementsServer.achievement_unlocked.connect(_on_achievement_unlocked)
AchievementsServer.load_catalog("res://meatpack/achievements.json")
StatisticsServer.add_value(&"kills", 4)
var progress: PackedFloat64Array = AchievementsServer.get_condition_progress(&"slayer", 0)
print("progress: ", progress[0], " / ", progress[1])
```

```csharp
AchievementsServer.AchievementUnlocked += OnAchievementUnlocked;
AchievementsServer.LoadCatalog("res://meatpack/achievements.json");
StatisticsServer.AddValue("kills", 4);
double[] progress = AchievementsServer.GetConditionProgress("slayer", 0);
GD.Print("progress: ", progress[0], " / ", progress[1]);
```

```cpp
AchievementsServer *achievements = AchievementsServer::get_singleton();
achievements->connect("achievement_unlocked", callable_mp(this, &MyGame::on_achievement_unlocked));
achievements->load_catalog("res://meatpack/achievements.json");
StatisticsServer::get_singleton()->add_value("kills", 4);
PackedFloat64Array progress = achievements->get_condition_progress("slayer", 0);
```

## See also

- [Achievements](Achievements)
- [Class-Achievement](Class-Achievement), [Class-AchievementCondition](Class-AchievementCondition), [Class-AchievementCatalog](Class-AchievementCatalog), [Class-AchievementState](Class-AchievementState)
- [Class-AchievementItem](Class-AchievementItem), [Class-AchievementView](Class-AchievementView), [Class-AchievementProgressBar](Class-AchievementProgressBar), [Class-AchievementPopup](Class-AchievementPopup)
