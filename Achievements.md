# Achievements

Games reward goals: the first kill, 100 kills, a level without dying.
An achievement unlocks when statistics reach a value, or when the game says so.
`AchievementsServer` holds the achievements of the game and of community packs, checks them when a statistic changes, saves the unlock state and reports every change, so a menu, a popup and a store backend all follow the same data.

It builds on [Statistics](Statistics): conditions read `StatisticsServer` values.

<!-- toc -->
**Contents**

1\. [Define achievements](#define-achievements)<br>
2\. [The game catalog in the Project Settings](#the-game-catalog-in-the-project-settings)<br>
3\. [Load catalogs in code](#load-catalogs-in-code)<br>
4\. [Packs and ids](#packs-and-ids)<br>
5\. [Unlock and progress](#unlock-and-progress)<br>
6\. [Signals](#signals)<br>
7\. [Store sync](#store-sync)<br>
8\. [Saving](#saving)<br>
9\. [Controls](#controls)<br>
10\. [Translation](#translation)<br>
11\. [Platforms](#platforms)<br>
12\. [Errors and edge cases](#errors-and-edge-cases)<br>
13\. [Measurements](#measurements)<br>
14\. [See also](#see-also)
<!-- /toc -->

## Define achievements

- An `Achievement` resource has an `id`, `display_name`, `description`, `icon` and a list of `AchievementCondition`s.
- A condition reads one statistic and compares it with `value`: `EQUAL`, `NOT_EQUAL`, `LESS_THAN`, `LESS_EQUAL`, `GREATER_THAN`, `GREATER_EQUAL` (enum `AchievementCondition.Comparison`).
- `match_mode` is `MATCH_ALL` (every condition, default) or `MATCH_ANY` (one is enough).
- An achievement without conditions unlocks only by code (`unlock()`).
- `hidden` shows `hidden_text` ("???") instead of name and description until it unlocks.
- `category` groups and `order` sorts the achievements in an `AchievementView`.
- `icon_locked` is shown while locked; without it the `icon` is shown darkened.

All definitions of the game live in one `AchievementCatalog`: its `statistics` and its `achievements`.

## The game catalog in the Project Settings

- Open **Project > Project Settings > Achievements**.
- **Create...** makes a new catalog file (`.tres` or `achievements.json`); **Browse...** chooses an existing one.
- The path goes to `application/achievements/catalog`. A game loads it at start, before the autoloads.
- The Inspector below edits the catalog: add statistics and achievements, and the conditions inline. Every change is saved to the file.

![Achievements tab in the Project Settings](https://raw.githubusercontent.com/wiki/TruelyMostWanted/truelymostwanted-godot-engine/images/Achievements/settings-tab.png)

## Load catalogs in code

GDScript:

```gdscript
AchievementsServer.achievement_unlocked.connect(_on_achievement_unlocked)
AchievementsServer.load_catalog("res://meatpack/achievements.json")
```

C#:

```csharp
AchievementsServer.AchievementUnlocked += OnAchievementUnlocked;
AchievementsServer.LoadCatalog("res://meatpack/achievements.json");
```

C++ (GDExtension):

```cpp
AchievementsServer *achievements = AchievementsServer::get_singleton();
achievements->connect("achievement_unlocked", callable_mp(this, &MyGame::on_achievement_unlocked));
achievements->load_catalog("res://meatpack/achievements.json");
```

- `load_catalog(path)` reads a `.tres`/`.res` catalog or an `achievements.json`.
- `add_catalog(catalog)` adds a catalog built in code.
- The statistics of a catalog are registered in `StatisticsServer`. A statistic that is already registered stays as it is.
- Saved statistic values may already meet the conditions: they unlock when the catalog is added.
- `unload_catalog(id)` removes a catalog and unregisters its statistics. Unlock state and statistic values stay in the save file.

## Packs and ids

- A catalog with an `id` is a pack: its ids get the prefix `<id>/`. The pack `meatpack` with the achievement `meat_master` gives `meatpack/meat_master`.
- The game catalog has no `id` and no prefix.
- A condition names a statistic of its own catalog (it gets the prefix) or any other registered statistic, for example one of the game.
- A second catalog with an `id` that is already loaded is refused (`ERR_ALREADY_EXISTS`).
- On equal full ids the catalog with the higher `priority` wins; on equal priority the one loaded later.

`achievements.json` has the property names of the resources:

```json
{
	"id": "meatpack",
	"priority": 0,
	"statistics": [
		{ "id": "meat_eaten", "display_name": "Meat eaten", "value_type": "int" }
	],
	"achievements": [
		{
			"id": "meat_master",
			"display_name": "Meat master",
			"description": "Eat 50 pieces of meat.",
			"icon": "icons/meat.png",
			"category": "Food",
			"conditions": [ { "statistic": "meat_eaten", "compare": "greater_equal", "value": 50 } ]
		}
	]
}
```

- `compare`: `equal`, `not_equal`, `less_than`, `less_equal`, `greater_than`, `greater_equal`. `match_mode`: `all`, `any`. `value_type`: `int`, `float`.
- Icon paths are relative to the JSON file or absolute (`res://`).
- `AchievementCatalog.to_json()` writes this format, `parse_json(text)` reads it.

Load packs by hand, or let the engine do it:

- Default: the game calls `load_catalog()` for each pack it accepts.
- `application/achievements/auto_load_packs = true`: when `PCKPackageServer` mounts a pack, every `achievements.json` in it is loaded; when the pack is unmounted, its catalogs are unloaded.

## Unlock and progress

- A change of a statistic checks only the achievements that read it.
- `unlock(id)` unlocks by code. Unlocking twice sends no second signal.
- `is_unlocked(id)` and `get_unlock_time(id)` (Unix time) tell the state.
- `get_progress(id)` is met / total conditions (0.0 to 1.0; 1.0 when unlocked).
- `get_condition_progress(id, index)` returns `[current, goal]`, for example `[412, 500]`. A met condition reports the goal.
- `reset(id)` locks it again. Reset the statistics too, or the next change unlocks it again.

GDScript:

```gdscript
StatisticsServer.add_value(&"kills", 4)
var progress: PackedFloat64Array = AchievementsServer.get_condition_progress(&"slayer", 0)
print("progress: ", progress[0], " / ", progress[1])
var state: AchievementState = AchievementsServer.get_state(&"slayer")
print("unlocked: ", state.unlocked, " at ", state.unlock_time)
```

C#:

```csharp
StatisticsServer.AddValue("kills", 4);
double[] progress = AchievementsServer.GetConditionProgress("slayer", 0);
GD.Print("progress: ", progress[0], " / ", progress[1]);
AchievementState state = AchievementsServer.GetState("slayer");
GD.Print("unlocked: ", state.Unlocked, " at ", state.UnlockTime);
```

C++ (GDExtension):

```cpp
StatisticsServer::get_singleton()->add_value("kills", 4);
PackedFloat64Array progress = AchievementsServer::get_singleton()->get_condition_progress("slayer", 0);
Ref<AchievementState> state = AchievementsServer::get_singleton()->get_state("slayer");
```

- `get_state(id)` returns an `AchievementState`, a read-only copy. `get_states()` returns all, for a store sync.

## Signals

| Signal | When |
|---|---|
| `achievement_unlocked(id, from_sync)` | An achievement unlocked. |
| `achievement_progress_changed(id)` | A statistic of a locked achievement changed. |
| `achievement_reset(id)` | `reset()` locked an achievement. |
| `catalog_loaded(id)` / `catalog_unloaded(id)` | A catalog was added or removed. |
| `loaded` / `saved` | The unlock state was read or written. |

## Store sync

- A store app (Steam, GOG, consoles) listens to `achievement_unlocked` and sends local unlocks to the store.
- Unlocks that come from the store go in through `sync_unlock(id, time)`. The signal then has `from_sync = true`, so the app does not send them back.
- An unlock caused by a synced statistic has `from_sync = false`: the app reports it; store unlocks do not mind a repeat.

## Saving

- The unlock times are saved in the statistics save file (`application/achievements/save_path`, default `user://achievements.cfg`), section `achievements`.
- Saved together with the statistics: on quit, on focus loss and pause, every interval with `Interval`, and on every unlock with `On Unlock` (setting `application/achievements/auto_save`).
- `save()` and `load()` do it by hand. Unlocks of packs that are not loaded stay in the file.

## Controls

| Control | Shows |
|---|---|
| `AchievementItem` | One achievement: icon, name, description, progress bar, unlock date. |
| `AchievementView` | All achievements as items, a title per `category`, sorted by `order`; `filter`: all, unlocked, locked. |
| `AchievementProgressBar` | Progress of one achievement; `condition_index` -1 is met / total, otherwise current / goal of that condition. |
| `AchievementPopup` | Each unlock for `duration` seconds in a `corner`, one after another. Synced unlocks only with `show_synced`. |

- They update from the server signals, never per frame.
- Theme items: `AchievementItem` (`panel`, `icon_size`, `separation`, `icon_locked_modulate`, `description_color`), `AchievementView` (`separation`), `AchievementPopup` (`panel`, `margin`).
- Put the `AchievementPopup` into a full-rect Control or a `CanvasLayer`, so its anchors can place it in the corner.

![AchievementItem, AchievementProgressBar, AchievementView and an AchievementPopup](https://raw.githubusercontent.com/wiki/TruelyMostWanted/truelymostwanted-godot-engine/images/Achievements/controls-popup.png)

## Translation

- `display_name`, `description`, `hidden_text` and `category` are translation keys: the Controls show them through `tr()`, which reads `TextLocalizationServer` catalogs.
- `icon` and `icon_locked` load through `ResourceLoader`, so `ResourceLocalizationServer` gives the localized texture.

## Platforms

- All platforms.
- Web: the save file must be in `user://`; packs only from the PCK or `user://`.
- Main thread only.

## Errors and edge cases

| Situation | Result |
|---|---|
| Unknown achievement id | Error printed, `ERR_DOES_NOT_EXIST`, no change. `is_unlocked` is `false`. |
| Catalog id already loaded | Error printed, `ERR_ALREADY_EXISTS`. |
| Condition on a statistic that is not registered | Not met; its current value is 0. |
| Broken `achievements.json` | Error printed, the catalog is not loaded. |
| Pack unloaded | Its achievements disappear; unlock state and values stay saved. |

## Measurements

| Case | Expected | Measured |
|---|---|---|
| `add_value` on a statistic without achievements, 110 achievements on other statistics | < 5 us | 0.24 us |
| `add_value` on a statistic read by 10 locked achievements | < 20 us | 1.03 us |
| `load_catalog` of 100 entries (50 statistics + 50 achievements, `achievements.json`) | < 10 ms | 0.78 ms (best of 20) |

Machine: AMD Ryzen 9 9900X, 62 GB RAM, Windows 11. Build: Windows editor build with Mono (`target=editor`), measured in C++ (`OS::get_ticks_usec()`, 100,000 calls per `add_value` case).

## See also

- [Statistics](Statistics)
- [Class-Achievement](Class-Achievement), [Class-AchievementCondition](Class-AchievementCondition), [Class-AchievementCatalog](Class-AchievementCatalog), [Class-AchievementState](Class-AchievementState)
- [Class-AchievementsServer](Class-AchievementsServer)
- [Class-AchievementItem](Class-AchievementItem), [Class-AchievementView](Class-AchievementView), [Class-AchievementProgressBar](Class-AchievementProgressBar), [Class-AchievementPopup](Class-AchievementPopup)
