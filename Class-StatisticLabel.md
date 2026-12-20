# StatisticLabel

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#638](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/638) [!763](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/763)

Inherits: Label

Label that shows one statistic from `StatisticsServer`. See [Statistics](Statistics) for the guide.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Format placeholders](#format-placeholders)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description

- Set `statistic` to the full id of a loaded statistic.
- The text is built from `format` and is not stored in the scene.
- Updates on `statistic_changed`, `statistics_loaded`, `statistics_unloaded`, `loaded` and translation changes.

## Properties

| Version | Type | Name | Default | Description |
|---|---|---|---|---|
| 0.3.0 | `StringName` | `statistic` | `&""` | The `Statistic.id` of the statistic to show. |
| 0.3.0 | `String` | `format` | `"{name}: {value}"` | Text template. |

## Format placeholders

- `{name}`: the translated `display_name`, or the `id` when there is none.
- `{value}`: the value. Empty when the `id` is not loaded.

## Example

```gdscript
var label := StatisticLabel.new()
label.statistic = &"enemies_killed"
label.format = "Kills: {value}"
add_child(label)
```

```csharp
var label = new StatisticLabel();
label.Statistic = "enemies_killed";
label.Format = "Kills: {value}";
AddChild(label);
```

```cpp
StatisticLabel *label = memnew(StatisticLabel);
label->set_statistic("enemies_killed");
label->set_format("Kills: {value}");
add_child(label);
```

Back to [Statistics](Statistics).

## Guides

- [Statistics](Statistics)
