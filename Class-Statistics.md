# Statistics

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.1](Whats-New-0.3.1)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#638](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/638) [!763](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/763)

Inherits: Resource

A set of `Statistic` definitions of a game, loaded into `StatisticsServer`. See [Statistics](Statistics) for the guide.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description

- Groups the `Statistic`s of a game, a mod or a pack.
- Load it with `StatisticsServer.load_statistics()` or `add_statistics()`, or set it as `analytics/statistics/definitions`.
- A file `statistics.json` in a mounted pack is loaded with `analytics/statistics/auto_load_packs`.
- A non-empty `id` is added as a prefix to the ids of its entries (`id/local_id`), so packs do not clash.
- On the same full id the resource with the higher `priority` wins.

## Properties

| Version | Type | Name | Default | Description |
|---|---|---|---|---|
| 0.3.0 | `StringName` | `id` | `&""` | The id of the resource, unique among the loaded ones, and the prefix of its entries. Empty: no prefix. |
| 0.3.0 | `int` | `priority` | `0` | On the same full id the resource with the higher priority wins; on equal priority the later loaded one. |
| 0.3.0 | `Statistic[]` | `entries` | `[]` | The Statistics of this resource. |

## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.0 | `StringName` | `get_prefixed_id(local_id: StringName) const` |
| 0.3.0 | `Error` | `parse_json(text: String)` |
| 0.3.1 | `Error` | `set_from_data_table(table: DataTable)` |
| 0.3.1 | `DataTable` | `to_data_table() const` |
| 0.3.0 | `String` | `to_json() const` |

- `get_prefixed_id`: returns `local_id` with the prefix `id`, or `local_id` itself if `id` is empty.
- `parse_json`: fills the resource from the JSON text of a `statistics.json`: `id`, `priority` and `entries`. Returns `ERR_PARSE_ERROR` for text that is no JSON object.
- `set_from_data_table`: replaces `entries` with the rows of the table (columns as in `to_data_table`; `id` required). A row with the `id` of an existing `Statistic` updates it. Returns `ERR_INVALID_DATA` without a change for a missing `id` column, a doubled `id` or a `value_type` other than `int`/`float`.
- `to_data_table`: returns a copy as a table, one row per statistic: `id`, `display_name`, `description`, `value_type`, `default_value`, `min_value`, `max_value`, `step`, `increment_only`. An open limit has no cell. The Data Tables dock opens the resource through it.
- `to_json`: returns the resource as JSON text that `parse_json` reads back.

## Example

```gdscript
var statistics: Statistics = Statistics.new()
statistics.id = &"meatpack"
statistics.entries = [kills]
print(statistics.get_prefixed_id(&"kills"))
```

```csharp
Statistics statistics = new Statistics();
statistics.Id = "meatpack";
statistics.Entries = new Godot.Collections.Array<Statistic> { kills };
GD.Print(statistics.GetPrefixedId("kills"));
```

```cpp
Ref<Statistics> statistics;
statistics.instantiate();
statistics->set_id("meatpack");
statistics->set_entries(entries);
UtilityFunctions::print(statistics->get_prefixed_id("kills"));
```

## Guides

- [Statistics](Statistics)
- See also: [Class-Statistic](Class-Statistic)
- See also: [Class-StatisticsServer](Class-StatisticsServer)
