# Statistic

Inherits: Resource

A named number with a type, a default and limits. See [Statistics](Statistics) for the guide.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Enumerations](#enumerations)<br>
5\. [Example](#example)
<!-- /toc -->

## Description

- Register a `Statistic` with `StatisticsServer.register_statistic()`.
- The `id` identifies the statistic. Set it before registering.
- The value lives in `StatisticsServer`, not in the resource.

## Properties

| Type | Name | Default | Description |
|---|---|---|---|
| `StringName` | `id` | `&""` | Unique, case-sensitive identifier. Required. |
| `String` | `display_name` | `""` | Name shown by the Controls. Translated by the Controls. |
| `String` | `description` | `""` | Text for the game or the editor. |
| `Statistic.Type` | `value_type` | `TYPE_INT` | `INT` or `FLOAT`. |
| `float` | `default_value` | `0.0` | Value after `reset_value()`, in the value type, clamped. |
| `float` | `min_value` | `-INF` | Lowest allowed value. |
| `float` | `max_value` | `INF` | Highest allowed value. |
| `float` | `step` | `0.0` | Rounds every new value to a multiple of `step`. `0`: no rounding (`INT` uses 1). Also the Inspector step. |
| `bool` | `increment_only` | `false` | Refuses lower values from `set_value()`. |

## Methods

| Return | Method |
|---|---|
| `Variant` | `get_typed_default()` |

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
StatisticsServer.register_statistic(kills)
```

```csharp
var kills = new Statistic();
kills.Id = "enemies_killed";
kills.DisplayName = "Enemies killed";
kills.ValueType = Statistic.Type.Int;
kills.MinValue = 0;
StatisticsServer.RegisterStatistic(kills);
```

```cpp
Ref<Statistic> kills;
kills.instantiate();
kills->set_id("enemies_killed");
kills->set_display_name("Enemies killed");
kills->set_value_type(Statistic::TYPE_INT);
kills->set_min_value(0);
StatisticsServer::get_singleton()->register_statistic(kills);
```

Back to [Statistics](Statistics).
