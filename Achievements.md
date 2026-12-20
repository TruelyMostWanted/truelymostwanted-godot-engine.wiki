# Achievements

> [!IMPORTANT]
> **VERSION:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#638](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/638) [!660](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/660)

Games reward goals: the first kill, 100 kills, a level without dying.
An achievement unlocks when statistics reach a value, or when the game says so.
`AchievementsServer` holds the achievements of the game and of community packs, checks them when a statistic changes, saves the unlock state and reports every change, so a menu, a popup and a store backend all follow the same data.

It builds on [Statistics](Statistics): conditions read `StatisticsServer` values.

<!-- toc -->
**Contents**

1\. [Define achievements](#define-achievements)<br>
2\. [Load achievements](#load-achievements)<br>
3\. [Packs and ids](#packs-and-ids)<br>
4\. [Unlock and progress](#unlock-and-progress)<br>
5\. [Signals](#signals)<br>
6\. [Store sync](#store-sync)<br>
7\. [Edit in the Data Tables dock](#edit-in-the-data-tables-dock)<br>
8\. [Saving](#saving)<br>
9\. [Controls](#controls)<br>
10\. [Translation](#translation)<br>
11\. [Platforms](#platforms)<br>
12\. [Errors and edge cases](#errors-and-edge-cases)<br>
13\. [See also](#see-also)<br>
14\. [Measurements](#measurements)
<!-- /toc -->

## Define achievements

- An `Achievement` resource has an `id`, `display_name`, `description`, `icon` and a list of `AchievementCondition`s.
- A condition reads one statistic and compares it with `value`: `EQUAL`, `NOT_EQUAL`, `LESS_THAN`, `LESS_EQUAL`, `GREATER_THAN`, `GREATER_EQUAL` (enum `AchievementCondition.Comparison`).
- The condition names the statistic by its full id: the `id` of its `Statistics` resource, a `/` and the local id (`meatpack/meat_eaten`). A statistic that is not loaded never meets the condition.
- `match_mode` is `MATCH_ALL` (every condition, default) or `MATCH_ANY` (one is enough).
- An achievement without conditions unlocks only by code (`unlock()`).
- `hidden` shows `hidden_text` ("???") instead of name and description until it unlocks.
- `category` groups and `order` sorts the achievements in an `AchievementView`.
- `icon_locked` is shown while locked; without it the `icon` is shown darkened.

All achievements of a game, a mod or a pack live in an `Achievements` resource: its `entries`, its `id` (the prefix) and its `priority`. It holds no statistics: load them as a `Statistics` resource into `StatisticsServer`. No statistic is registered automatically.

## Load achievements

- `load_achievements(path)` reads a `.tres`, a `.res` or an `achievements.json`.
- `add_achievements(achievements)` adds a resource built in code.
- Saved unlocks apply, and conditions that already hold unlock when the resource is added.
- `unload_achievements(id)` removes the resource. The unlock state stays in the save file.
- `has_achievements(id)`, `get_achievements(id)` and `get_loaded_ids()` tell which resources are loaded.
- With `analytics/achievements/enabled`, a running game loads `analytics/achievements/definitions` (a `.tres`, `.res` or `achievements.json`) and the save file before its autoloads.

![Achievements section in Project Settings > General](https://raw.githubusercontent.com/wiki/TruelyMostWanted/truelymostwanted-godot-engine/images/Achievements/settings-general.png)

GDScript:

```gdscript
var kills: Statistic = Statistic.new()
kills.id = &"kills"
var condition: AchievementCondition = AchievementCondition.new()
condition.statistic = &"gd_example/kills"
condition.compare = AchievementCondition.GREATER_EQUAL
condition.value = 10
var slayer: Achievement = Achievement.new()
slayer.id = &"slayer"
slayer.display_name = "Slayer"
slayer.conditions = [condition]
var statistics: Statistics = Statistics.new()
statistics.id = &"gd_example"
statistics.entries = [kills]
var achievements: Achievements = Achievements.new()
achievements.id = &"gd_example"
achievements.entries = [slayer]
AchievementsServer.achievement_unlocked.connect(_on_achievement_unlocked)
StatisticsServer.add_statistics(statistics)
AchievementsServer.add_achievements(achievements)
```

C#:

```csharp
Statistic kills = new Statistic();
kills.Id = "kills";
AchievementCondition condition = new AchievementCondition();
condition.Statistic = "gd_example/kills";
condition.Compare = AchievementCondition.Comparison.GreaterEqual;
condition.Value = 10;
Achievement slayer = new Achievement();
slayer.Id = "slayer";
slayer.DisplayName = "Slayer";
slayer.Conditions = new Godot.Collections.Array<AchievementCondition> { condition };
Statistics statistics = new Statistics();
statistics.Id = "gd_example";
statistics.Entries = new Godot.Collections.Array<Statistic> { kills };
Achievements achievements = new Achievements();
achievements.Id = "gd_example";
achievements.Entries = new Godot.Collections.Array<Achievement> { slayer };
AchievementsServer.AchievementUnlocked += OnAchievementUnlocked;
StatisticsServer.AddStatistics(statistics);
AchievementsServer.AddAchievements(achievements);
```

C++ (GDExtension):

```cpp
Ref<Statistic> kills;
kills.instantiate();
kills->set_id("kills");
Ref<AchievementCondition> condition;
condition.instantiate();
condition->set_statistic("gd_example/kills");
condition->set_compare(AchievementCondition::GREATER_EQUAL);
condition->set_value(10.0);
Ref<Achievement> slayer;
slayer.instantiate();
slayer->set_id("slayer");
slayer->set_display_name("Slayer");
Array conditions;
conditions.push_back(condition);
slayer->set_conditions(conditions);
Ref<Statistics> statistics;
statistics.instantiate();
statistics->set_id("gd_example");
Array statistic_entries;
statistic_entries.push_back(kills);
statistics->set_entries(statistic_entries);
Ref<Achievements> achievements;
achievements.instantiate();
achievements->set_id("gd_example");
Array achievement_entries;
achievement_entries.push_back(slayer);
achievements->set_entries(achievement_entries);
AchievementsServer *server = AchievementsServer::get_singleton();
server->connect("achievement_unlocked", callable_mp(this, &MyGame::on_achievement_unlocked));
StatisticsServer::get_singleton()->add_statistics(statistics);
server->add_achievements(achievements);
```

Load from a file instead:

```gdscript
AchievementsServer.load_achievements("res://meatpack/achievements.json")
```

```csharp
AchievementsServer.LoadAchievements("res://meatpack/achievements.json");
```

```cpp
AchievementsServer::get_singleton()->load_achievements("res://meatpack/achievements.json");
```

## Packs and ids

- An `Achievements` resource with an `id` is a pack: the ids of its entries get the prefix `<id>/`. The pack `meatpack` with the achievement `meat_master` gives `meatpack/meat_master`.
- A resource without an `id` adds no prefix.
- A second resource with an `id` that is already loaded is refused (`ERR_ALREADY_EXISTS`).
- On the same full id the resource with the higher `priority` wins; on equal priority the one loaded later.
- Conditions use the full id of the statistic. The statistics can come from the same pack or from the game.

`achievements.json` has the property names of the resources:

```json
{
	"id": "meatpack",
	"priority": 0,
	"entries": [
		{
			"id": "meat_master",
			"display_name": "Meat master",
			"description": "Eat 50 pieces of meat.",
			"icon": "icons/meat.png",
			"category": "Food",
			"conditions": [ { "statistic": "meatpack/meat_eaten", "compare": "greater_equal", "value": 50 } ]
		}
	]
}
```

- `compare`: `equal`, `not_equal`, `less_than`, `less_equal`, `greater_than`, `greater_equal`. `match_mode`: `all`, `any`.
- Icon paths are relative to the JSON file or absolute (`res://`). `parse_json(text, base_dir)` takes the base directory.
- `Achievements.to_json()` writes this format, `parse_json(text, base_dir)` reads it. It returns `ERR_PARSE_ERROR` for text that is no JSON object.
- The statistics of the pack come in a `statistics.json` of the same pack (see [Statistics](Statistics)).

Load packs by hand, or let the engine do it:

- Default: the game calls `load_achievements()` for each pack it accepts.
- `analytics/achievements/auto_load_packs = true` (with `analytics/achievements/enabled`): when `PCKPackageServer` mounts a pack, every `achievements.json` in it is loaded; when the pack is unmounted, these `Achievements` are unloaded.

## Unlock and progress

- A change of a statistic checks only the achievements that read it. `AchievementsServer` also checks all when `StatisticsServer` emits `loaded` or `statistics_loaded`.
- `unlock(id)` unlocks by code. Unlocking twice sends no second signal.
- `is_unlocked(id)` and `get_unlock_time(id)` (Unix time) tell the state.
- `get_progress(id)` is met / total conditions (0.0 to 1.0; 1.0 when unlocked).
- `get_condition_progress(id, index)` returns `[current, goal]`, for example `[412, 500]`. A met condition reports the goal.
- `reset(id)` locks it again. Reset the statistics too, or the next change unlocks it again.

GDScript:

```gdscript
StatisticsServer.add_value(&"gd_example/kills", 4)
var progress: PackedFloat64Array = AchievementsServer.get_condition_progress(&"gd_example/slayer", 0)
print("progress: ", progress[0], " / ", progress[1])
var state: AchievementState = AchievementsServer.get_state(&"gd_example/slayer")
print("unlocked: ", state.unlocked, " at ", state.unlock_time)
```

C#:

```csharp
StatisticsServer.AddValue("gd_example/kills", 4);
double[] progress = AchievementsServer.GetConditionProgress("gd_example/slayer", 0);
GD.Print("progress: ", progress[0], " / ", progress[1]);
AchievementState state = AchievementsServer.GetState("gd_example/slayer");
GD.Print("unlocked: ", state.Unlocked, " at ", state.UnlockTime);
```

C++ (GDExtension):

```cpp
StatisticsServer::get_singleton()->add_value("gd_example/kills", 4);
PackedFloat64Array progress = AchievementsServer::get_singleton()->get_condition_progress("gd_example/slayer", 0);
Ref<AchievementState> state = AchievementsServer::get_singleton()->get_state("gd_example/slayer");
```

- `get_state(id)` returns an `AchievementState`, a read-only copy. `get_states()` returns all, for a store sync.

## Signals

| Signal | When |
|---|---|
| `achievement_unlocked(id, from_sync)` | An achievement unlocked. |
| `achievement_progress_changed(id)` | A statistic of a locked achievement changed. |
| `achievement_reset(id)` | `reset()` locked an achievement. |
| `achievements_loaded(id)` / `achievements_unloaded(id)` | An `Achievements` resource was loaded or unloaded. `id` is the id of the resource. |
| `loaded` / `saved` | The unlock state was read or written. |

`achievements_loaded` and `achievements_unloaded` replace the old `catalog_loaded` and `catalog_unloaded`.

## Store sync

- A store app (Steam, GOG, consoles) listens to `achievement_unlocked` and sends local unlocks to the store.
- Unlocks that come from the store go in through `sync_unlock(id, time)`. The signal then has `from_sync = true`, so the app does not send them back.
- An unlock caused by a synced statistic has `from_sync = false`: the app reports it; store unlocks do not mind a repeat.

## Edit in the Data Tables dock

Double-click an `Achievements` resource (`.tres`) in the FileSystem dock to edit all achievements as one table, one row per achievement. Columns: `id`, `display_name`, `description`, `icon`, `icon_locked` (`res://` paths), `hidden`, `hidden_text`, `category`, `order`, `match_mode` (`all` or `any`) and `conditions`.

The `conditions` cell is one text: `<statistic id> <op> <value>`, with `;` between conditions. `<op>` is one of `==`, `!=`, `<`, `<=`, `>`, `>=`. For example:

```
games_played >= 1; meatpack/kills > 10
```

![The Data Tables dock with an Achievements resource, one row per achievement](images/Achievements/data-tables-achievements.png)

- An empty cell means no conditions.
- A text that does not parse keeps the old conditions of that row and prints an error; the other cells are applied. The same holds for an icon path that does not load. In the Data Tables dock the cell shows the kept value again, and the status bar says why.
- A new achievement whose conditions do not parse is not added until the text parses; `set_from_data_table()` returns `ERR_PARSE_ERROR` and prints an error.
- A row with the `id` of an existing achievement updates it; a row without `id` is skipped, so new empty rows wait for their `id`; empty cells are empty texts; a `match_mode` other than `all` or `any` and a doubled `id` are refused. The dock reports an `id` that is in two rows as an issue.

```gdscript
var table: DataTable = achievements.to_data_table()
table.set_cell(0, table.find_column("conditions"), "kills >= 10; distance > 5000")
achievements.set_from_data_table(table)
```

```csharp
DataTable table = achievements.ToDataTable();
table.SetCell(0, table.FindColumn("conditions"), "kills >= 10; distance > 5000");
achievements.SetFromDataTable(table);
```

![After an edit of the conditions cell with a text that does not parse, the cell shows the kept value again and the status bar says that the edit was not applied](images/Achievements/data-tables-warning-cell.png)

![Two rows with the id "slayer": the second cell is marked and the status line says "1 issue: hover a marked cell"](images/Achievements/data-tables-duplicate-id.png)

## Saving

The unlock times have their own save file, `user://achievements.cfg` by default, section `achievements`. The server writes it whole. The statistics are saved in their own file by `StatisticsServer`.

In the Project Settings the settings sit under the group **Analytics**, with **Statistics** and **Achievements** as its categories. Before version 0.3.1 they were `achievements/*`; a `project.godot` with the old keys gets them moved once when it loads (an `analytics/achievements/*` key that is set to another value than its default wins). An exported `project.binary` is not migrated; export the game again after the editor moved the keys.

Project settings:

| Setting | Default | Description |
|---|---|---|
| `analytics/achievements/enabled` | `false` | A running game loads the definitions and the file, saves and loads packs as set below. |
| `analytics/achievements/definitions` | `""` | The `Achievements` resource of the game. |
| `analytics/achievements/states` | `user://achievements.cfg` | Save file. `AchievementsServer.save_path` overrides it. |
| `analytics/achievements/auto_save` | On Unlock | `On Unlock`, `Interval` or `Never`. |
| `analytics/achievements/auto_save_interval` | `60` | Seconds between saves with `Interval`. |
| `analytics/achievements/auto_load_packs` | `false` | Load the `achievements.json` of mounted packs. |

- `analytics/achievements/enabled` switches on the loading at start, the automatic saves and the pack hooks only. The calls from code work either way.
- Saved on quit, on focus loss and pause, every interval with `Interval`, and on every unlock with `On Unlock`.
- An unlock also saves the statistics file when `analytics/statistics/auto_save` is `On Unlock`.
- `save()` and `load()` do it by hand. Unlocks of packs that are not loaded stay in the file.
- Set `save_path` on `AchievementsServer` for a profile, then call `load()`.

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
| `Achievements` id already loaded | Error printed, `ERR_ALREADY_EXISTS`. |
| Condition on a statistic that is not loaded | Not met; its current value is 0. |
| Broken `achievements.json` | Error printed, the resource is not loaded. |
| Pack unloaded | Its achievements disappear; unlock state stays saved. |

## See also

- [Statistics](Statistics)
- [Class-Achievement](Class-Achievement), [Class-Achievements](Class-Achievements), [Class-AchievementCondition](Class-AchievementCondition), [Class-AchievementState](Class-AchievementState)
- [Class-AchievementsServer](Class-AchievementsServer)
- [Class-AchievementItem](Class-AchievementItem), [Class-AchievementView](Class-AchievementView), [Class-AchievementProgressBar](Class-AchievementProgressBar), [Class-AchievementPopup](Class-AchievementPopup)

## Measurements

| Case | Expected | Measured |
|---|---|---|
| `add_value` on a statistic read by 10 locked achievements | 1.027 us | 1.165 us |
| Load of 100 entries from `achievements.json` (parse + add + prefix copies) | 0.781 ms (baseline, achievements catalog) | 1.19 ms |

The load is a bit slower than the baseline: every entry is copied once for the id prefix, and the index is rebuilt.

Machine: AMD Ryzen 9 9900X, 62 GB RAM, Windows 11. Build: editor mono build (`tests=yes`, not release).
