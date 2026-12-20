# Statistic

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#638](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/638) [!763](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/763)

Inherits: Resource

A named number with a type, a default and limits. See [Statistics](Statistics) for the guide.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Enumerations](#enumerations)<br>
5\. [Example](#example)<br>
6\. [Guides](#guides)
<!-- /toc -->

## Description

- Put a `Statistic` into the `entries` of a `Statistics` resource and load that with `StatisticsServer.add_statistics()`.
- The `id` identifies the statistic. Set it before the statistic is loaded. A `Statistics.id` on its resource is added as a prefix: `resource_id/id`.
- The value lives in `StatisticsServer`, not in the resource.

## Properties

| Version | Type | Name | Default | Description |
|---|---|---|---|---|
| 0.3.0 | `StringName` | `id` | `&""` | Unique, case-sensitive identifier. Required. A `Statistics.id` adds a prefix: `resource_id/id`. |
| 0.3.0 | `String` | `display_name` | `""` | Name shown by the Controls. Translated by the Controls. |
| 0.3.0 | `String` | `description` | `""` | Text for the game or the editor. |
| 0.3.0 | `Statistic.Type` | `value_type` | `TYPE_INT` | `INT` or `FLOAT`. |
| 0.3.0 | `float` | `default_value` | `0.0` | Value after loading, after `reset_value()`, in the value type, clamped. |
| 0.3.0 | `float` | `min_value` | `-INF` | Lowest allowed value. |
| 0.3.0 | `float` | `max_value` | `INF` | Highest allowed value. |
| 0.3.0 | `float` | `step` | `0.0` | Rounds every new value to a multiple of `step`. `0`: no rounding (`INT` uses 1). Also the Inspector step. |
| 0.3.0 | `bool` | `increment_only` | `false` | Refuses lower values from `set_value()`. |

## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.0 | `Variant` | `get_typed_default()` |

- `get_typed_default()`: returns `default_value` in the type of `value_type`, clamped to the limits.

## Enumerations

- `enum Type`:
  - `TYPE_INT = 0`: whole numbers. Default.
  - `TYPE_FLOAT = 1`: decimal numbers.

## Example

```gdscript
var kills := Statistic.new()
kills.id = &"enemies_killed"
kills.display_name = "Enemies killed"
kills.value_type = Statistic.TYPE_INT
kills.min_value = 0
var statistics := Statistics.new()
statistics.entries = [kills]
StatisticsServer.add_statistics(statistics)
```

```csharp
var kills = new Statistic();
kills.Id = "enemies_killed";
kills.DisplayName = "Enemies killed";
kills.ValueType = Statistic.Type.Int;
kills.MinValue = 0;
var statistics = new Statistics();
statistics.Entries = new Godot.Collections.Array<Statistic> { kills };
StatisticsServer.AddStatistics(statistics);
```

```cpp
Ref<Statistic> kills;
kills.instantiate();
kills->set_id("enemies_killed");
kills->set_display_name("Enemies killed");
kills->set_value_type(Statistic::TYPE_INT);
kills->set_min_value(0);
Ref<Statistics> statistics;
statistics.instantiate();
Array entries;
entries.push_back(kills);
statistics->set_entries(entries);
StatisticsServer::get_singleton()->add_statistics(statistics);
```

Back to [Statistics](Statistics).

## Guides

- [Statistics](Statistics)
