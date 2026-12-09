# Achievements

Inherits: Resource

A set of `Achievement` definitions of a game, loaded into `AchievementsServer`. See [Achievements](Achievements) for the guide.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Example](#example)<br>
5\. [See also](#see-also)
<!-- /toc -->

## Description

- Groups the `Achievement`s of a game, a mod or a pack.
- Load it with `AchievementsServer.load_achievements()` or `add_achievements()`, or set it as `analytics/achievements/definitions`.
- A file `achievements.json` in a mounted pack is loaded with `analytics/achievements/auto_load_packs`.
- A non-empty `id` is added as a prefix to the ids of its entries (`id/local_id`), so packs do not clash.
- On the same full id the resource with the higher `priority` wins.

## Properties

| Type | Name | Default | Description |
|---|---|---|---|
| `StringName` | `id` | `&""` | The id of the resource, unique among the loaded ones, and the prefix of its entries. Empty: no prefix. |
| `int` | `priority` | `0` | On the same full id the resource with the higher priority wins; on equal priority the later loaded one. |
| `Achievement[]` | `entries` | `[]` | The Achievements of this resource. |

## Methods

| Return | Method |
|---|---|
| `StringName` | `get_prefixed_id(local_id: StringName) const` |
| `Error` | `parse_json(text: String, base_dir: String = "")` |
| `String` | `to_json() const` |

- `get_prefixed_id`: returns `local_id` with the prefix `id`, or `local_id` itself if `id` is empty.
- `parse_json`: fills the resource from the JSON text of an `achievements.json`: `id`, `priority` and `entries`. Returns `ERR_PARSE_ERROR` for text that is no JSON object.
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

## See also

- [Achievements](Achievements)
- [Class-Achievement](Class-Achievement), [Class-AchievementsServer](Class-AchievementsServer)
