# StatisticsServer

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#638](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/638) [!763](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/763)

Inherits: Object

Engine singleton that holds, changes and saves the values of the statistics of the loaded `Statistics` resources. See [Statistics](Statistics) for the guide.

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

- Holds one value per `Statistic` of the loaded `Statistics` resources.
- Converts every value to the type of its statistic and clamps it to the limits.
- Reports every change with `statistic_changed`.
- Saves the values as a `ConfigFile` (sections `statistics` and `statistics_changed_time`) at `save_path`. The file is written whole and belongs to this server alone.
- With `analytics/statistics/enabled`, a running game loads `analytics/statistics/definitions` and the file before its autoloads and saves on quit, on focus loss, on app pause and as set in `analytics/statistics/auto_save`. The editor never loads or saves on its own. The methods work without the setting.
- A `Statistics` resource with an `id` prefixes the ids of its statistics with `id/`. On the same full id the resource with the higher `priority` wins, on equal priority the later loaded one.
- Main thread only.

## Properties

| Version | Type | Name | Default | Description |
|---|---|---|---|---|
| 0.3.0 | `String` | `save_path` | `""` | Save file. Empty uses `analytics/statistics/values`. Web: must start with `user://`. |

## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.0 | `Error` | `add_statistics(statistics: Statistics)` |
| 0.3.0 | `Error` | `load_statistics(path: String)` |
| 0.3.0 | `Error` | `unload_statistics(id: StringName)` |
| 0.3.0 | `bool` | `has_statistics(id: StringName) const` |
| 0.3.0 | `Statistics` | `get_statistics(id: StringName) const` |
| 0.3.0 | `StringName[]` | `get_loaded_ids() const` |
| 0.3.0 | `bool` | `has_statistic(id: StringName) const` |
| 0.3.0 | `Statistic` | `get_statistic(id: StringName) const` |
| 0.3.0 | `StringName[]` | `get_statistic_ids() const` |
| 0.3.0 | `StatisticState` | `get_state(id: StringName) const` |
| 0.3.0 | `StatisticState[]` | `get_states() const` |
| 0.3.0 | `Error` | `set_value(id: StringName, value: Variant)` |
| 0.3.0 | `Error` | `add_value(id: StringName, amount: Variant = 1)` |
| 0.3.0 | `Error` | `subtract_value(id: StringName, amount: Variant = 1)` |
| 0.3.0 | `Error` | `raise_value(id: StringName, value: Variant)` |
| 0.3.0 | `Error` | `lower_value(id: StringName, value: Variant)` |
| 0.3.0 | `Variant` | `get_value(id: StringName) const` |
| 0.3.0 | `Error` | `reset_value(id: StringName)` |
| 0.3.0 | `Error` | `sync_value(id: StringName, value: Variant)` |
| 0.3.0 | `Error` | `save()` |
| 0.3.0 | `Error` | `load()` |
| 0.3.0 | `bool` | `is_dirty() const` |

- `add_statistics`: loads a `Statistics` resource and defines its statistics. Values already saved for these ids apply. Returns `ERR_ALREADY_EXISTS` if a resource with the same `id` is loaded, `ERR_INVALID_PARAMETER` for `null`. Emits `statistics_loaded`.
- `load_statistics`: loads a `Statistics` resource from `path` (`.tres`, `.res` or a `statistics.json`) and calls `add_statistics()`. Returns `ERR_FILE_UNRECOGNIZED` if the file is no `Statistics`.
- `unload_statistics`: unloads the resource with the id `id` and removes its definitions. The values stay in memory and in the save file and apply again when a resource defines them. Emits `statistics_unloaded`. Returns `ERR_DOES_NOT_EXIST` for an unknown id.
- `has_statistics`: `true` if a `Statistics` resource with the id `id` is loaded.
- `get_statistics`: returns the loaded `Statistics` resource with the id `id`, or `null`.
- `get_loaded_ids`: returns the ids of the loaded `Statistics` resources.
- `has_statistic`: `true` if a loaded resource defines a statistic with the full id `id`.
- `get_statistic`: returns the `Statistic` with the full id `id` (with the prefix of its resource), or `null`.
- `get_statistic_ids`: returns the full ids of all statistics of the loaded resources.
- `get_state`: returns a read-only copy of the state of `id` (`StatisticState`): value, time of the last change and whether it came from `sync_value()`. `null` for an unknown `id`.
- `get_states`: returns the states of all statistics, for example for a store sync.
- `set_value`: sets the value, converted and clamped. `increment_only` refuses a lower value with `ERR_INVALID_PARAMETER`. A value that is not a number returns `ERR_INVALID_PARAMETER`. Setting the current value again emits nothing.
- `add_value`: adds `amount`. Two `int`s stay an `int` and stop at the limits of `int`; otherwise the sum is a `float` converted to the type of the statistic. A negative amount of an `increment_only` statistic returns `ERR_INVALID_PARAMETER`.
- `subtract_value`: subtracts `amount`, converted and clamped like `set_value()`. `increment_only` refuses it. Emits `statistic_changed` only when the value changes.
- `raise_value`: sets `value` only if it is higher than the current one (best score). Otherwise nothing changes and nothing is emitted. Not `Statistic.max_value`, the limit.
- `lower_value`: sets `value` only if it is lower (fastest time). `increment_only` refuses it. Not `Statistic.min_value`, the limit.
- `get_value`: returns the value as `int` or `float`. Returns `null` and prints an error for an unknown `id`.
- `reset_value`: sets the default value. Ignores `increment_only`.
- `sync_value`: sets the value from a store. Clamps. Ignores `increment_only`. The signal has `from_sync = true`.
- `save`: writes all values to `save_path`, keeping the other sections of the file. Emits `saved`.
- `load`: loads the values from `save_path`. The file replaces every value: statistics that are not in it go back to their `default_value`. Values of ids that no loaded resource defines are kept and apply when a resource defines them. A missing file returns `ERR_FILE_NOT_FOUND` without a printed error. Emits `loaded`, also for a missing file.
- `is_dirty`: `true` when a value changed since the last `save()` or `load()`.

An unknown `id` prints an error and changes nothing.

## Signals

- `statistic_changed(id: StringName, old_value: Variant, new_value: Variant, from_sync: bool)`: a value changed. `from_sync` is `true` when the change came from `sync_value()`.
- `statistics_loaded(id: StringName)`: the `Statistics` resource with the id `id` was loaded.
- `statistics_unloaded(id: StringName)`: the `Statistics` resource with the id `id` was unloaded.
- `loaded()`: `load()` finished, also for a missing file.
- `saved()`: `save()` wrote the file.

`statistics_loaded` and `statistics_unloaded` replace `statistics_changed`.

## Enumerations

- `enum AutoSave`: the mode of automatic saving, set in `analytics/statistics/auto_save`.
  - `AUTO_SAVE_ON_UNLOCK = 0`: saves when an achievement unlocks, besides quit, focus loss and pause. Changed values alone are not saved between those events; use `AUTO_SAVE_INTERVAL` or call `save()` to protect them from a crash. Default.
  - `AUTO_SAVE_INTERVAL = 1`: saves every `analytics/statistics/auto_save_interval` seconds when a value changed, besides quit, focus loss and pause.
  - `AUTO_SAVE_NEVER = 2`: saves only on `save()` and on quit.

## Project settings

| Setting | Default | Description |
|---|---|---|
| `analytics/statistics/enabled` | `false` | A running game loads the definitions and the file, saves and loads packs as set below. |
| `analytics/statistics/definitions` | `""` | The `Statistics` resource of the game (`.tres`, `.res` or `statistics.json`). |
| `analytics/statistics/values` | `user://statistics.cfg` | Save file. `save_path` overrides it. |
| `analytics/statistics/auto_save` | On Unlock | `On Unlock`, `Interval` or `Never`. |
| `analytics/statistics/auto_save_interval` | `60` | Seconds between saves with `Interval`. |
| `analytics/statistics/auto_load_packs` | `false` | Load every `statistics.json` of a pack mounted by `PCKPackageServer`, unload it with the pack. |

The editor never saves on its own.

## Example

```gdscript
var kills := Statistic.new()
kills.id = &"enemies_killed"
var statistics := Statistics.new()
statistics.entries = [kills]
StatisticsServer.add_statistics(statistics)
StatisticsServer.add_value(&"enemies_killed")
StatisticsServer.statistic_changed.connect(_on_statistic_changed)
```

```csharp
var kills = new Statistic();
kills.Id = "enemies_killed";
var statistics = new Statistics();
statistics.Entries = new Godot.Collections.Array<Statistic> { kills };
StatisticsServer.AddStatistics(statistics);
StatisticsServer.AddValue("enemies_killed");
StatisticsServer.StatisticChanged += OnStatisticChanged;
```

```cpp
StatisticsServer *stats = StatisticsServer::get_singleton();
Ref<Statistic> kills;
kills.instantiate();
kills->set_id("enemies_killed");
Ref<Statistics> statistics;
statistics.instantiate();
Array entries;
entries.push_back(kills);
statistics->set_entries(entries);
stats->add_statistics(statistics);
stats->add_value("enemies_killed");
stats->connect("statistic_changed", callable_mp(this, &Game::on_statistic_changed));
```

Back to [Statistics](Statistics).

## Guides

- [Statistics](Statistics)
