# Achievements

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.1](Whats-New-0.3.1)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#638](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/638) [!763](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/763)

Inherits: Resource

A set of `Achievement` definitions of a game, loaded into `AchievementsServer`. See [Achievements](Achievements) for the guide.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description

- Groups the `Achievement`s of a game, a mod or a pack.
- Load it with `AchievementsServer.load_achievements()` or `add_achievements()`, or set it as `analytics/achievements/definitions`.
- A file `achievements.json` in a mounted pack is loaded with `analytics/achievements/auto_load_packs`.
- A non-empty `id` is added as a prefix to the ids of its entries (`id/local_id`), so packs do not clash.
- On the same full id the resource with the higher `priority` wins.

## Properties

| Version | Type | Name | Default | Description |
|---|---|---|---|---|
| 0.3.0 | `StringName` | `id` | `&""` | The id of the resource, unique among the loaded ones, and the prefix of its entries. Empty: no prefix. |
| 0.3.0 | `int` | `priority` | `0` | On the same full id the resource with the higher priority wins; on equal priority the later loaded one. |
| 0.3.0 | `Achievement[]` | `entries` | `[]` | The Achievements of this resource. |

## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.0 | `StringName` | `get_prefixed_id(local_id: StringName) const` |
| 0.3.0 | `Error` | `parse_json(text: String, base_dir: String = "")` |
| 0.3.1 | `Error` | `set_from_data_table(table: DataTable)` |
| 0.3.1 | `DataTable` | `to_data_table() const` |
| 0.3.0 | `String` | `to_json() const` |

- `get_prefixed_id`: returns `local_id` with the prefix `id`, or `local_id` itself if `id` is empty.
- `parse_json`: fills the resource from the JSON text of an `achievements.json`: `id`, `priority` and `entries`. Returns `ERR_PARSE_ERROR` for text that is no JSON object.
- `set_from_data_table`: replaces `entries` with the rows of the table (`id` required). `conditions` is text, `<statistic id> <op> <value>` with `;` between conditions and `==`, `!=`, `<`, `<=`, `>`, `>=`. A condition text or icon that cannot be read keeps the old value of that cell and the result is `ERR_PARSE_ERROR`; a missing `id` column, a doubled `id` or a bad `match_mode` returns `ERR_INVALID_DATA` without a change.
- `to_data_table`: returns a copy as a table, one row per achievement: `id`, `display_name`, `description`, `icon`, `icon_locked`, `hidden`, `hidden_text`, `category`, `order`, `match_mode`, `conditions`. The Data Tables dock opens the resource through it.
- `to_json`: returns the resource as JSON text that `parse_json` reads back.

## Example

```gdscript
var achievements: Achievements = Achievements.new()
achievements.id = &"meatpack"
achievements.entries = [slayer]
print(achievements.get_prefixed_id(&"slayer"))
```

```csharp
Achievements achievements = new Achievements();
achievements.Id = "meatpack";
achievements.Entries = new Godot.Collections.Array<Achievement> { slayer };
GD.Print(achievements.GetPrefixedId("slayer"));
```

```cpp
Ref<Achievements> achievements;
achievements.instantiate();
achievements->set_id("meatpack");
achievements->set_entries(entries);
UtilityFunctions::print(achievements->get_prefixed_id("slayer"));
```

## Guides

- [Achievements](Achievements)
- See also: [Class-Achievement](Class-Achievement)
- See also: [Class-AchievementsServer](Class-AchievementsServer)
