# Statistics

> [!IMPORTANT]
> **VERSION:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#638](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/638) [!660](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/660)

Games count things: kills, play time, distance, coins collected.
Achievements, save files and HUD labels read these numbers.
`StatisticsServer` keeps the values, saves them and reports every change, so the game does not need its own counters.

<!-- toc -->
**Contents**

1\. [Define a statistic](#define-a-statistic)<br>
2\. [Load statistics](#load-statistics)<br>
3\. [Packs and ids](#packs-and-ids)<br>
4\. [Change values](#change-values)<br>
5\. [Read the state](#read-the-state)<br>
6\. [React to changes](#react-to-changes)<br>
7\. [Sync with a store](#sync-with-a-store)<br>
8\. [Edit in the Data Tables dock](#edit-in-the-data-tables-dock)<br>
9\. [Saving](#saving)<br>
10\. [Controls](#controls)<br>
11\. [Platforms](#platforms)<br>
12\. [Errors and edge cases](#errors-and-edge-cases)<br>
13\. [See also](#see-also)<br>
14\. [Measurements](#measurements)
<!-- /toc -->

## Define a statistic

- A statistic is a `Statistic` resource with an `id`. The `id` is unique and case-sensitive.
- Statistics live in a `Statistics` resource: its `entries` are the `Statistic`s, its `id` is the prefix of their ids, its `priority` decides clashes.
- Set `value_type` to `TYPE_INT` (default) or `TYPE_FLOAT`.
- Set `default_value`, `min_value`, `max_value`, `step` and `increment_only` as needed.
- `step` rounds every new value to a multiple (`0.01` for prices, `5` for stacks). `0` is no rounding.

Inspector:

- Create a `Statistics` resource in the FileSystem dock and save it as `.tres`.
- Add `Statistic` entries and fill in `id`, `display_name` and `description`.

![Inspector of a Statistic: id, display name, description, value type, default, minimum, maximum, step and increment only](images/Statistics/inspector.png)

GDScript:

```gdscript
var kills: Statistic = Statistic.new()
kills.id = &"kills"
kills.display_name = "Enemies killed"
var statistics: Statistics = Statistics.new()
statistics.entries.append(kills)
StatisticsServer.add_statistics(statistics)
```

C#:

```csharp
Statistic kills = new Statistic();
kills.Id = "kills";
kills.DisplayName = "Enemies killed";
Statistics statistics = new Statistics();
statistics.Entries.Add(kills);
StatisticsServer.AddStatistics(statistics);
```

C++ (GDExtension):

```cpp
Ref<Statistic> kills;
kills.instantiate();
kills->set_id("kills");
kills->set_display_name("Enemies killed");
Ref<Statistics> statistics;
statistics.instantiate();
Array entries;
entries.push_back(kills);
statistics->set_entries(entries);
StatisticsServer::get_singleton()->add_statistics(statistics);
```

- Nothing registers a statistic on its own. Load a `Statistics` resource before other code reads or changes its values.
- `add_statistics` returns `ERR_ALREADY_EXISTS` when a resource with the same `id` is loaded, and `ERR_INVALID_PARAMETER` for `null`.
- A value saved earlier for a full id is applied when a resource defines it.

See [Class-Statistic](Class-Statistic) and [Class-Statistics](Class-Statistics) for all properties.

## Load statistics

- `load_statistics(path)` reads a `.tres`, a `.res` or a `statistics.json` and adds it. It returns `ERR_FILE_UNRECOGNIZED` if the file is no `Statistics`.
- `add_statistics(statistics)` adds a resource built in code.
- `unload_statistics(id)` removes the definitions of a resource. The values stay in memory and in the save file and apply again when a resource defines them.
- `has_statistics(id)`, `get_statistics(id)` and `get_loaded_ids()` tell which resources are loaded.
- `has_statistic(id)`, `get_statistic(id)` and `get_statistic_ids()` work with the full ids of the entries.

In the Project Settings the settings sit under the group **Analytics**, with **Statistics** and **Achievements** as its categories. Before version 0.3.1 they were `statistics/*`; a `project.godot` with the old keys gets them moved once when it loads (an `analytics/statistics/*` key that is set to another value than its default wins). An exported `project.binary` is not migrated; export the game again after the editor moved the keys.

Project settings:

- With `analytics/statistics/enabled`, a running game loads `analytics/statistics/definitions` (a `.tres`, `.res` or `statistics.json`) and the save file before its autoloads.
- Without it, the calls from code work as well. The server does nothing on its own.

![Project Settings, Analytics > Statistics: Enabled, Definitions, Values, Auto Save, Auto Save Interval and Auto Load Packs](images/Statistics/project-settings.png)

GDScript:

```gdscript
StatisticsServer.statistics_loaded.connect(_on_statistics_loaded)
StatisticsServer.load_statistics("res://meatpack/statistics.json")
```

C#:

```csharp
StatisticsServer.StatisticsLoaded += OnStatisticsLoaded;
StatisticsServer.LoadStatistics("res://meatpack/statistics.json");
```

C++ (GDExtension):

```cpp
StatisticsServer *stats = StatisticsServer::get_singleton();
stats->connect("statistics_loaded", callable_mp(this, &MyGame::on_statistics_loaded));
stats->load_statistics("res://meatpack/statistics.json");
```

## Packs and ids

- A `Statistics` resource with an `id` is a pack: the ids of its entries get the prefix `<id>/`. The resource `meatpack` with the statistic `meat_eaten` gives `meatpack/meat_eaten`.
- A resource without an `id` adds no prefix.
- `Statistics.get_prefixed_id(local_id)` returns the full id.
- Every method of the server and every `AchievementCondition` uses the full id.
- On the same full id the resource with the higher `priority` wins; on equal priority the one loaded later.

`statistics.json` has the property names of the resources:

```json
{
	"id": "meatpack",
	"priority": 0,
	"entries": [
		{ "id": "meat_eaten", "display_name": "Meat eaten", "value_type": "int" }
	]
}
```

- `value_type`: `int`, `float`.
- `Statistics.to_json()` writes this format, `parse_json(text)` reads it. It returns `ERR_PARSE_ERROR` for text that is no JSON object.

Load packs by hand, or let the engine do it:

- Default: the game calls `load_statistics()` for each pack it accepts.
- `analytics/statistics/auto_load_packs = true` (with `analytics/statistics/enabled`): when `PCKPackageServer` mounts a pack, every `statistics.json` in it is loaded; when the pack is unmounted, these `Statistics` are unloaded.

## Change values

- `set_value(id, value)` sets the value.
- `add_value(id, amount = 1)` adds to the value.
- `subtract_value(id, amount = 1)` subtracts from the value. `increment_only` refuses it.
- `raise_value(id, value)` sets the value only if it is higher, for a best score.
- `lower_value(id, value)` sets the value only if it is lower, for a fastest time.
- `reset_value(id)` sets the default value. It ignores `increment_only`.
- `get_value(id)` returns the value as `int` or `float`.

GDScript:

```gdscript
StatisticsServer.add_value(&"kills")
StatisticsServer.add_value(&"kills", 2)
var value: Variant = StatisticsServer.get_value(&"kills")
print("kills: ", value)
```

C#:

```csharp
StatisticsServer.AddValue("kills");
StatisticsServer.AddValue("kills", 2);
Variant value = StatisticsServer.GetValue("kills");
GD.Print("kills: ", value);
```

C++ (GDExtension):

```cpp
StatisticsServer *stats = StatisticsServer::get_singleton();
stats->add_value("kills");
stats->add_value("kills", 2);
UtilityFunctions::print("kills: ", stats->get_value("kills"));
```

Rules:

- Values clamp to `min_value` and `max_value`.
- `step` rounds a value before the limits clamp it.
- `INT` converts a float value by truncation, like `int()`.
- `INT` adds saturate at the 64-bit integer limits.
- `increment_only` refuses a lower value with `ERR_INVALID_PARAMETER` and prints an error.
- An unknown `id` prints an error and returns `ERR_DOES_NOT_EXIST`. The value does not change.
- A value that does not change emits no signal.

## Read the state

- `get_state(id)` returns a `StatisticState`: `id`, `value`, `changed_time` (Unix seconds), `from_sync`.
- `get_states()` returns all of them, for example to send them to a store.
- A state is a read-only copy. It does not follow later changes.
- `changed_time` is saved with the value (section `statistics_changed_time`) and restored on load, for a store sync. 0 means it never changed or an older file has no time.

```gdscript
var state: StatisticState = StatisticsServer.get_state(&"kills")
print("state: ", state.value, " changed at ", state.changed_time)
```

```csharp
StatisticState state = StatisticsServer.GetState("kills");
GD.Print("state: ", state.Value, " changed at ", state.ChangedTime);
```

```cpp
Ref<StatisticState> state = StatisticsServer::get_singleton()->get_state("kills");
UtilityFunctions::print("state: ", state->get_value(), " changed at ", state->get_changed_time());
```

## React to changes

| Signal | When |
|---|---|
| `statistic_changed(id, old_value, new_value, from_sync)` | The value of a statistic changed. |
| `statistics_loaded(id)` / `statistics_unloaded(id)` | A `Statistics` resource was loaded or unloaded. `id` is the id of the resource. |
| `loaded()` | After `load()`, also for a missing file. |
| `saved()` | After `save()`. |

`statistics_loaded` and `statistics_unloaded` replace the old `statistics_changed` signal.

GDScript:

```gdscript
StatisticsServer.statistic_changed.connect(_on_statistic_changed)

func _on_statistic_changed(id: StringName, old_value: Variant, new_value: Variant, from_sync: bool) -> void:
	print(id, ": ", old_value, " -> ", new_value)
```

C#:

```csharp
StatisticsServer.StatisticChanged += OnStatisticChanged;

private void OnStatisticChanged(StringName id, Variant oldValue, Variant newValue, bool fromSync)
{
	GD.Print(id, ": ", oldValue, " -> ", newValue);
}
```

C++ (GDExtension):

```cpp
StatisticsServer::get_singleton()->connect("statistic_changed", callable_mp(this, &Game::on_statistic_changed));
```

## Sync with a store

Use `sync_value` when a store (a server, a platform service) delivers the value.

- `sync_value(id, value)` clamps the value and ignores `increment_only`.
- The `statistic_changed` signal has `from_sync = true`, so listeners can skip the upload back to the store.

GDScript:

```gdscript
func _on_store_value(id: StringName, value: float) -> void:
	StatisticsServer.sync_value(id, value)
```

C#:

```csharp
private void OnStoreValue(StringName id, double value)
{
	StatisticsServer.SyncValue(id, value);
}
```

C++ (GDExtension):

```cpp
StatisticsServer::get_singleton()->sync_value(id, value);
```

## Edit in the Data Tables dock

Double-click a `Statistics` resource (`.tres`) in the FileSystem dock to edit all statistics as one table, one row per statistic. The Inspector stays the place for a single entry.

| Column | Meaning |
|---|---|
| `id`, `display_name`, `description` | Text. Rows without `id` are skipped; two rows with the same `id` are refused. |
| `value_type` | `int` or `float`. |
| `default_value`, `min_value`, `max_value`, `step` | Numbers. An empty `min_value` or `max_value` is no limit. |
| `increment_only` | Boolean. |

The same works from code with `to_data_table()` and `set_from_data_table()`. A row with the `id` of an existing statistic updates that statistic. The runtime values (`user://statistics.cfg`) are not part of the table.

```gdscript
var table: DataTable = statistics.to_data_table()
table.set_cell(0, table.find_column("max_value"), 100.0)
statistics.set_from_data_table(table)
```

```csharp
DataTable table = statistics.ToDataTable();
table.SetCell(0, table.FindColumn("max_value"), 100.0);
statistics.SetFromDataTable(table);
```

![The Data Tables dock with a Statistics resource, one row per statistic](images/Statistics/data-tables-statistics.png)

## Saving

The statistics have their own save file, `user://statistics.cfg` by default. The server writes it whole and nobody else writes into it. It is a `ConfigFile` with the section `[statistics]` (one key per full id, for example `kills=12`) and the section `[statistics_changed_time]` (Unix time of the last change per id, only for values that changed).

Project settings:

| Setting | Default | Description |
|---|---|---|
| `analytics/statistics/enabled` | `false` | A running game loads the definitions and the file, saves and loads packs as set below. |
| `analytics/statistics/definitions` | `""` | The `Statistics` resource of the game. |
| `analytics/statistics/values` | `user://statistics.cfg` | Save file. `StatisticsServer.save_path` overrides it. |
| `analytics/statistics/auto_save` | On Unlock | `On Unlock`, `Interval` or `Never`. |
| `analytics/statistics/auto_save_interval` | `60` | Seconds between saves with `Interval`. |
| `analytics/statistics/auto_load_packs` | `false` | Load the `statistics.json` of mounted packs. |

`analytics/statistics/enabled` switches on the loading at start, the automatic saves and the pack hooks only. The calls from code work either way.

Auto save modes:

- `AUTO_SAVE_ON_UNLOCK`: saves when an achievement unlocks. Default. Changed statistic values alone are not saved mid-session; call `save()` after important changes or use `Interval`.
- `AUTO_SAVE_INTERVAL`: saves every `auto_save_interval` seconds when a value changed.
- `AUTO_SAVE_NEVER`: saves only on `save()` and on quit.

When the game saves:

- A running game loads the file before its autoloads.
- A running game saves on quit, always.
- A running game saves on focus loss and on app pause, unless the mode is `Never`.
- The editor never saves or loads on its own. Call `load()` and `save()` yourself in the editor.

Profiles:

- Set `save_path` on `StatisticsServer` to use another file for a profile, for example `user://profile_2.cfg`.
- An empty `save_path` uses `analytics/statistics/values`.
- Call `load()` after changing `save_path`.

GDScript:

```gdscript
StatisticsServer.save_path = "user://profile_2.cfg"
var error: Error = StatisticsServer.save()
print("save: ", error_string(error))
error = StatisticsServer.load()
print("load: ", error_string(error))
```

C#:

```csharp
StatisticsServer.SavePath = "user://profile_2.cfg";
Error error = StatisticsServer.Save();
GD.Print("save: ", error);
error = StatisticsServer.Load();
GD.Print("load: ", error);
```

C++ (GDExtension):

```cpp
StatisticsServer *stats = StatisticsServer::get_singleton();
stats->set_save_path("user://profile_2.cfg");
stats->save();
stats->load();
```

- `save()` and `load()` return an `Error`.
- `load()` replaces every value: statistics that are not in the file go back to their `default_value`. Values of ids that no loaded resource defines are kept.
- A missing file returns `ERR_FILE_NOT_FOUND` without a printed error, and still emits `loaded`.
- `is_dirty()` returns `true` when a value changed since the last save.

## Controls

- [Class-StatisticLabel](Class-StatisticLabel) shows one statistic as text.
- [Class-StatisticsView](Class-StatisticsView) shows all loaded statistics in a read-only table.

Set `statistic` on a `StatisticLabel` to its full id. The text is not stored in the scene. The label updates itself on `statistic_changed`, `statistics_loaded`, `statistics_unloaded`, `loaded()` and on translation changes.

- `format` default: `"{name}: {value}"`.
- `{name}` is the translated `display_name`, or the `id` when there is none.
- `{value}` is the value. It is empty when the `id` is not loaded.

## Platforms

- Windows, Linux, macOS, Android and iOS: the default save path works.
- Web: `save_path` must start with `user://`. Files outside `user://` do not work.
- Web: the game saves on canvas focus loss. The web export has no `visibilitychange` hook, so a tab switch does not save by itself. Call `save()` yourself when needed.
- Use the main thread only. Calls from other threads are not supported.

## Errors and edge cases

| Situation | Result |
|---|---|
| Unknown `id` | Error printed, `ERR_DOES_NOT_EXIST`, no change. `get_value` returns `null`. |
| Value is not a number | `ERR_INVALID_PARAMETER`. |
| Lower value with `increment_only` | `ERR_INVALID_PARAMETER`, error printed. |
| `Statistics` with an `id` that is loaded | `ERR_ALREADY_EXISTS` on `add_statistics`. |
| Missing save file | Defaults, `ERR_FILE_NOT_FOUND`, no printed error. |

## See also

- [Achievements](Achievements)
- [Class-Statistic](Class-Statistic), [Class-Statistics](Class-Statistics)
- [Class-StatisticsServer](Class-StatisticsServer)
- [Class-StatisticLabel](Class-StatisticLabel)
- [Class-StatisticsView](Class-StatisticsView)

## Measurements

| Case | Expected | Measured |
|---|---|---|
| `add_value` on a statistic without achievements, 110 achievements on other statistics | 0.241 us (baseline of #652) | 0.175 us |
| Load of 100 entries from `statistics.json` (parse + add + prefix copies) | 0.781 ms (baseline, achievements catalog) | 1.09 ms |

The load is a bit slower than the baseline: every entry is copied once for the id prefix, and the index is rebuilt.

Machine: AMD Ryzen 9 9900X, 62 GB RAM, Windows 11. Build: editor mono build (`tests=yes`, not release).
