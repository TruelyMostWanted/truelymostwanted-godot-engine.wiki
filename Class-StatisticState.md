# StatisticState

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#638](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/638) [!763](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/763)

Inherits: RefCounted

Read-only copy of the state of one `Statistic`. See [Statistics](Statistics) for the guide.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Example](#example)<br>
4\. [Guides](#guides)
<!-- /toc -->

## Description

- Returned by `StatisticsServer.get_state()` and `get_states()`.
- A snapshot: it does not follow later changes and changing it changes nothing in the server.

## Properties

| Version | Type | Name | Description |
|---|---|---|---|
| 0.3.0 | `StringName` | `id` | The id of the statistic. |
| 0.3.0 | `Variant` | `value` | The value, `int` or `float`. |
| 0.3.0 | `int` | `changed_time` | Unix time in seconds of the last change. Saved and restored with the save file. 0 if unknown (older file). |
| 0.3.0 | `bool` | `from_sync` | `true` if the last change came from `sync_value()`. |

## Example

```gdscript
var state = StatisticsServer.get_state(&"enemies_killed")
print(state.value, " at ", Time.get_datetime_string_from_unix_time(state.changed_time))
```

```csharp
StatisticState state = StatisticsServer.GetState("enemies_killed");
GD.Print(state.Value, " at ", Time.GetDatetimeStringFromUnixTime(state.ChangedTime));
```

```cpp
Ref<StatisticState> state = StatisticsServer::get_singleton()->get_state("enemies_killed");
UtilityFunctions::print(state->get_value(), " at ", state->get_changed_time());
```

## Guides

- No guide yet.
