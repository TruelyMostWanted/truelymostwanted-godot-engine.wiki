# Statistics

Inherits: Resource

A set of `Statistic` definitions of a game, loaded into `StatisticsServer`. See [Statistics](Statistics) for the guide.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Example](#example)<br>
5\. [See also](#see-also)
<!-- /toc -->

## Description

- Groups the `Statistic`s of a game, a mod or a pack.
- Load it with `StatisticsServer.load_statistics()` or `add_statistics()`, or set it as `analytics/statistics/definitions`.
- A file `statistics.json` in a mounted pack is loaded with `analytics/statistics/auto_load_packs`.
- A non-empty `id` is added as a prefix to the ids of its entries (`id/local_id`), so packs do not clash.
- On the same full id the resource with the higher `priority` wins.

## Properties

| Type | Name | Default | Description |
|---|---|---|---|
| `StringName` | `id` | `&""` | The id of the resource, unique among the loaded ones, and the prefix of its entries. Empty: no prefix. |
| `int` | `priority` | `0` | On the same full id the resource with the higher priority wins; on equal priority the later loaded one. |
| `Statistic[]` | `entries` | `[]` | The Statistics of this resource. |

## Methods

| Return | Method |
|---|---|
| `StringName` | `get_prefixed_id(local_id: StringName) const` |
| `Error` | `parse_json(text: String)` |
| `String` | `to_json() const` |

- `get_prefixed_id`: returns `local_id` with the prefix `id`, or `local_id` itself if `id` is empty.
- `parse_json`: fills the resource from the JSON text of a `statistics.json`: `id`, `priority` and `entries`. Returns `ERR_PARSE_ERROR` for text that is no JSON object.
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

## See also

- [Statistics](Statistics)
- [Class-Statistic](Class-Statistic), [Class-StatisticsServer](Class-StatisticsServer)
