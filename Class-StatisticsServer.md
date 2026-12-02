# StatisticsServer

Inherits: Object

Engine singleton that registers statistics, stores their values and saves them. See [Statistics](Statistics) for the guide.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Signals](#signals)<br>
5\. [Enumerations](#enumerations)<br>
6\. [Project settings](#project-settings)<br>
7\. [Example](#example)
<!-- /toc -->

## Description

- Registers `Statistic` resources by `id`.
- Stores the value of each statistic and clamps it to the limits.
- Saves and loads the values in a `ConfigFile`.
- Reports every change with `statistic_changed`.
- Main thread only.

## Properties

| Type | Name | Default | Description |
|---|---|---|---|
| `String` | `save_path` | `""` | Save file. Empty uses `application/achievements/save_path`. Web: must start with `user://`. |

## Methods

| Return | Method |
|---|---|
| `Error` | `register_statistic(statistic: Statistic)` |
| `Error` | `unregister_statistic(id: StringName)` |
| `bool` | `has_statistic(id: StringName)` |
| `Statistic` | `get_statistic(id: StringName)` |
| `Array[StringName]` | `get_statistic_ids()` |
| `StatisticState` | `get_state(id: StringName)` |
| `Array[StatisticState]` | `get_states()` |
| `Error` | `set_value(id: StringName, value: Variant)` |
| `Error` | `add_value(id: StringName, amount: Variant = 1)` |
| `Error` | `subtract_value(id: StringName, amount: Variant = 1)` |
| `Error` | `raise_value(id: StringName, value: Variant)` |
| `Error` | `lower_value(id: StringName, value: Variant)` |
| `Variant` | `get_value(id: StringName)` |
| `Error` | `reset_value(id: StringName)` |
| `Error` | `sync_value(id: StringName, value: Variant)` |
| `Error` | `save()` |
| `Error` | `load()` |
| `bool` | `is_dirty()` |

- `register_statistic`: `id` must be set. The same object again returns `OK`. Another object with the same `id` returns `ERR_ALREADY_EXISTS`. A value saved earlier for this `id` is applied.
- `unregister_statistic`: the value stays in the save file and is applied again on the next registration.
- `has_statistic`: `true` when the `id` is registered.
- `get_statistic`: returns the registered `Statistic`, or `null`.
- `get_statistic_ids`: returns the ids in registration order.
- `set_value`: sets the value. `increment_only` refuses a lower value with `ERR_INVALID_PARAMETER`.
- `add_value`: adds `amount` to the value. `INT` adds saturate at the 64-bit limits.
- `subtract_value`: subtracts `amount` from the value. `increment_only` refuses it like a lower `set_value`.
- `raise_value`: sets `value` only if it is higher than the current one (best score). Not `Statistic.max_value`, the limit.
- `lower_value`: sets `value` only if it is lower (fastest time). `increment_only` refuses it. Not `Statistic.min_value`, the limit.
- `get_state`: returns a read-only copy of the state of `id` (`StatisticState`), `null` for an unknown `id`.
- `get_states`: returns the states of all registered statistics, for example for a store sync.
- `get_value`: returns the value as `int` or `float`. Returns `null` for an unknown `id`.
- `reset_value`: sets the default value. Ignores `increment_only`.
- `sync_value`: sets the value from a store. Clamps. Ignores `increment_only`. The signal has `from_sync = true`.
- `save`: writes the file. Returns an `Error`.
- `load`: reads the file. A missing file sets every value to its default and returns `ERR_FILE_NOT_FOUND` without a printed error.
- `is_dirty`: `true` when a value changed since the last save.

An unknown `id` prints an error and returns `ERR_DOES_NOT_EXIST`. A non-number value returns `ERR_INVALID_PARAMETER`. A value that does not change emits no signal.

## Signals

- `statistic_changed(id: StringName, old_value: Variant, new_value: Variant, from_sync: bool)`: a value changed.
- `statistics_changed()`: a statistic was registered or unregistered.
- `loaded()`: `load()` finished, also for a missing file.
- `saved()`: `save()` finished.

## Enumerations

- `enum AutoSave`: the mode of automatic saving, set in `application/achievements/auto_save`.
  - `AUTO_SAVE_ON_UNLOCK = 0`: saves when an achievement unlocks. Default.
  - `AUTO_SAVE_INTERVAL = 1`: saves every `application/achievements/auto_save_interval` seconds.
  - `AUTO_SAVE_NEVER = 2`: never saves on its own.

## Project settings

| Setting | Default | Description |
|---|---|---|
| `application/achievements/save_path` | `user://achievements.cfg` | Save file. |
| `application/achievements/auto_save` | On Unlock | `On Unlock`, `Interval` or `Never`. |
| `application/achievements/auto_save_interval` | `60` | Seconds between saves with `Interval`. |

The editor never saves on its own.

## Example

```gdscript
var kills := Statistic.new()
kills.id = &"enemies_killed"
StatisticsServer.register_statistic(kills)
StatisticsServer.add_value(&"enemies_killed")
StatisticsServer.statistic_changed.connect(_on_statistic_changed)
```

```csharp
var kills = new Statistic();
kills.Id = "enemies_killed";
StatisticsServer.RegisterStatistic(kills);
StatisticsServer.AddValue("enemies_killed");
StatisticsServer.StatisticChanged += OnStatisticChanged;
```

```cpp
StatisticsServer *stats = StatisticsServer::get_singleton();
Ref<Statistic> kills;
kills.instantiate();
kills->set_id("enemies_killed");
stats->register_statistic(kills);
stats->add_value("enemies_killed");
stats->connect("statistic_changed", callable_mp(this, &Game::on_statistic_changed));
```

Back to [Statistics](Statistics).
