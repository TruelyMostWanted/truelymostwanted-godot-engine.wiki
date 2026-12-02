# Statistics

Games count things: kills, play time, distance, coins collected.
Achievements, save files and HUD labels read these numbers.
`StatisticsServer` keeps the values, saves them and reports every change, so the game does not need its own counters.

<!-- toc -->
**Contents**

1\. [Define a statistic](#define-a-statistic)<br>
2\. [Change values](#change-values)<br>
3\. [Read the state](#read-the-state)<br>
4\. [React to changes](#react-to-changes)<br>
5\. [Sync with a store](#sync-with-a-store)<br>
6\. [Saving](#saving)<br>
7\. [Controls](#controls)<br>
8\. [Platforms](#platforms)<br>
9\. [Errors and edge cases](#errors-and-edge-cases)<br>
10\. [What comes next](#what-comes-next)<br>
11\. [Measurements](#measurements)<br>
12\. [See also](#see-also)
<!-- /toc -->

## Define a statistic

- A statistic is a `Statistic` resource with an `id`. The `id` is unique and case-sensitive.
- Set `value_type` to `TYPE_INT` (default) or `TYPE_FLOAT`.
- Set `default_value`, `min_value`, `max_value`, `step` and `increment_only` as needed.
- `step` rounds every new value to a multiple (`0.01` for prices, `5` for stacks). `0` is no rounding.
- Register it once, for example in an autoload, before other code reads it.

Inspector:

- Create a `Statistic` resource in the FileSystem dock and save it as `.tres`.
- Fill in `id`, `display_name` and `description`.

GDScript:

```gdscript
var kills := Statistic.new()
kills.id = &"enemies_killed"
kills.display_name = "Enemies killed"
StatisticsServer.register_statistic(kills)
```

C#:

```csharp
var kills = new Statistic();
kills.Id = "enemies_killed";
kills.DisplayName = "Enemies killed";
StatisticsServer.RegisterStatistic(kills);
```

C++ (GDExtension):

```cpp
Ref<Statistic> kills;
kills.instantiate();
kills->set_id("enemies_killed");
kills->set_display_name("Enemies killed");
StatisticsServer::get_singleton()->register_statistic(kills);
```

- `register_statistic` returns `ERR_ALREADY_EXISTS` when another object has the same `id`. The same object again is OK.
- A value saved earlier for this `id` is applied at registration.
- `unregister_statistic` removes the statistic, but keeps its value in the save file.

See [Class-Statistic](Class-Statistic) for all properties.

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
StatisticsServer.add_value(&"enemies_killed")
StatisticsServer.set_value(&"meters", 3.25)
print(StatisticsServer.get_value(&"enemies_killed"))
```

C#:

```csharp
StatisticsServer.AddValue("enemies_killed");
StatisticsServer.SetValue("meters", 3.25);
GD.Print(StatisticsServer.GetValue("enemies_killed"));
```

C++ (GDExtension):

```cpp
StatisticsServer *stats = StatisticsServer::get_singleton();
stats->add_value("enemies_killed");
stats->set_value("meters", 3.25);
UtilityFunctions::print(stats->get_value("enemies_killed"));
```

Rules:

- Values clamp to `min_value` and `max_value`. Changing a limit or the type of a registered statistic clamps the stored value at once and emits `statistic_changed`.
- If the save file is unreadable, `save()` prints a warning and replaces it.
- `step` rounds a value before the limits clamp it.
- `INT` converts a float value by truncation, like `int()`.
- `INT` adds saturate at the 64-bit integer limits.
- `increment_only` refuses a lower value with `ERR_INVALID_PARAMETER` and prints an error.
- An unknown `id` prints an error and returns `ERR_DOES_NOT_EXIST`. The value does not change.
- A value that does not change emits no signal.

## Read the state

- `get_state(id)` returns a `StatisticState`: `id`, `value`, `changed_time` (Unix seconds), `from_sync`.
- `get_states()` returns all of them, for example to send them to a store.
- A state is a read-only copy. It does not follow later changes. The server keeps only compact values.
- `changed_time` is saved with the value (section `statistics_changed_time`) and restored on load, for a store sync. 0 means it never changed or an older file has no time.

```gdscript
var state: StatisticState = StatisticsServer.get_state(&"enemies_killed")
print(state.value, " ", state.changed_time, " ", state.from_sync)
```

```csharp
StatisticState state = StatisticsServer.GetState("enemies_killed");
GD.Print(state.Value, " ", state.ChangedTime, " ", state.FromSync);
```

```cpp
Ref<StatisticState> state = StatisticsServer::get_singleton()->get_state("enemies_killed");
UtilityFunctions::print(state->get_value(), " ", state->get_changed_time(), " ", state->is_from_sync());
```

## React to changes

- `statistic_changed(id, old_value, new_value, from_sync)` is emitted for each change of a value.
- `statistics_changed()` is emitted when a statistic is registered or unregistered.
- `loaded()` is emitted after `load()`.
- `saved()` is emitted after `save()`.

GDScript:

```gdscript
func _ready() -> void:
	StatisticsServer.statistic_changed.connect(_on_statistic_changed)

func _on_statistic_changed(id: StringName, old_value: Variant, new_value: Variant, from_sync: bool) -> void:
	print(id, ": ", old_value, " -> ", new_value)
```

C#:

```csharp
public override void _Ready()
{
	StatisticsServer.StatisticChanged += OnStatisticChanged;
}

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

## Saving

The save file is a `ConfigFile`. It has one section `[statistics]` with one key per `id`, for example `kills=12` and `meters=3.25`. The section `[statistics_changed_time]` has the Unix time of the last change per `id` (only for values that changed). Other sections in the file are kept.

Project settings:

| Setting | Default | Description |
|---|---|---|
| `application/achievements/save_path` | `user://achievements.cfg` | Save file. Empty uses the default. |
| `application/achievements/auto_save` | On Unlock | `On Unlock`, `Interval` or `Never`. |
| `application/achievements/auto_save_interval` | `60` | Seconds between saves with `Interval`. |

Auto save modes:

- `AUTO_SAVE_ON_UNLOCK`: saves when an achievement unlocks. Default. Achievements follow in a later issue. Changed statistic values alone are not saved mid-session; call `save()` after important changes or use `Interval`.
- `AUTO_SAVE_INTERVAL`: saves every `auto_save_interval` seconds.
- `AUTO_SAVE_NEVER`: never saves on its own. Call `save()` yourself.

When the game saves:

- A running game loads the file before its autoloads.
- A running game saves on quit, always.
- A running game saves on focus loss and on app pause, unless the mode is `Never`.
- The editor never saves or loads on its own. Call `load()` and `save()` yourself in the editor.

Profiles:

- Set `save_path` on `StatisticsServer` to use another file for a profile, for example `user://profile_2.cfg`.
- An empty `save_path` uses the project setting.
- Call `load()` after changing `save_path`.

GDScript:

```gdscript
StatisticsServer.save_path = "user://profile_2.cfg"
StatisticsServer.load()
```

C#:

```csharp
StatisticsServer.SavePath = "user://profile_2.cfg";
StatisticsServer.Load();
```

C++ (GDExtension):

```cpp
StatisticsServer::get_singleton()->set_save_path("user://profile_2.cfg");
StatisticsServer::get_singleton()->load();
```

- `save()` and `load()` return an `Error`.
- A missing file sets every value to its default, returns `ERR_FILE_NOT_FOUND` without a printed error, and still emits `loaded`.
- `is_dirty()` returns `true` when a value changed since the last save.

## Controls

- [Class-StatisticLabel](Class-StatisticLabel) shows one statistic as text.
- [Class-StatisticsView](Class-StatisticsView) shows all registered statistics in a read-only table.

Set `statistic` on a `StatisticLabel` to its `id`. The text is not stored in the scene. The label updates itself on changes, on `loaded()` and on translation changes.

- `format` default: `"{name}: {value}"`.
- `{name}` is the translated `display_name`, or the `id` when there is none.
- `{value}` is the value. It is empty when the `id` is not registered.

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
| Another object with the same `id` | `ERR_ALREADY_EXISTS` on registration. |
| Missing save file | Defaults, `ERR_FILE_NOT_FOUND`, no printed error. |

## What comes next

- Achievements use statistics as conditions; with `AUTO_SAVE_ON_UNLOCK` the file is saved when one unlocks ([issue #638](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/638)).

## Measurements

| Case | Expected | Measured |
|---|---|---|
| `add_value` on one of 1,000 registered statistics | < 5 us | 0.16-0.17 us |
| `add_value` with a connected `statistic_changed` listener | < 20 us | 0.32-0.33 us |
| Save + load of 1,000 statistics | < 10 ms | median of 5 runs 8.2 ms (7.7-8.6; save 1.2-2.0, load 5.9-6.7) |

Machine: AMD Ryzen 9 9900X, 62 GB RAM, Windows 11. Build: Windows editor build with Mono (`target=editor`), measured from GDScript (`Time.get_ticks_usec()`, 100,000 calls per case).

## See also

- [Class-Statistic](Class-Statistic)
- [Class-StatisticsServer](Class-StatisticsServer)
- [Class-StatisticLabel](Class-StatisticLabel)
- [Class-StatisticsView](Class-StatisticsView)
