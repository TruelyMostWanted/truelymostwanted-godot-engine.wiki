# StatisticsView

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#638](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/638) [!763](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/763)

Inherits: DataTableGrid

Read-only table of all loaded statistics. See [Statistics](Statistics) for the guide.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Example](#example)<br>
4\. [Guides](#guides)
<!-- /toc -->

## Description

- Shows one row per loaded statistic, in the order of loading.
- Columns: `name` and `value`.
- Updates one cell on `statistic_changed`. Rebuilds on `statistics_loaded`, `statistics_unloaded` and `loaded`.
- Sorting and filtering of `DataTableGrid` work.
- The view fills `table` itself. `table` and `editable` are hidden.

## Properties

No own properties. Inherited `DataTableGrid` properties apply, except `table` and `editable`, which are hidden.

## Example

```gdscript
var view := StatisticsView.new()
add_child(view)
```

```csharp
var view = new StatisticsView();
AddChild(view);
```

```cpp
StatisticsView *view = memnew(StatisticsView);
add_child(view);
```

Back to [Statistics](Statistics).

## Guides

- [Statistics](Statistics)
