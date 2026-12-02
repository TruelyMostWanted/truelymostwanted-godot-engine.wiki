# AchievementCatalog

Inherits: Resource

The statistics and achievements of a game or of a community pack. See [Achievements](Achievements) for the guide.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Example](#example)<br>
5\. [See also](#see-also)
<!-- /toc -->

## Description

- Holds `Statistic` and `Achievement` definitions.
- Loaded with `AchievementsServer.load_catalog()` or added with `AchievementsServer.add_catalog()`.
- The game catalog is set in `application/achievements/catalog` (Project Settings).
- A catalog is a resource file (`.tres`) or an `achievements.json` with the property names.
- A catalog with an `id` is a pack: its statistic and achievement ids get the prefix `<id>/`.

## Properties

| Type | Name | Default | Description |
|---|---|---|---|
| `StringName` | `id` | `&""` | Empty for the game catalog. The prefix of the ids of a pack, such as `meatpack`. Two loaded catalogs cannot share an id. |
| `int` | `priority` | `0` | On equal full ids, the achievement of the catalog with the higher priority wins. On equal priority, the catalog loaded later wins. |
| `Statistic[]` | `statistics` | `[]` | The statistics of the catalog. `AchievementsServer` registers them in `StatisticsServer` with the prefix. A statistic that is already registered stays as it is. |
| `Achievement[]` | `achievements` | `[]` | The achievements of the catalog. |

## Methods

| Return | Method |
|---|---|
| `StringName` | `get_prefixed_id(local_id: StringName)` |
| `int` | `parse_json(text: String, base_dir: String = "")` |
| `String` | `to_json()` |

- `get_prefixed_id`: returns `<id>/<local_id>`, or `local_id` if `id` is empty.
- `parse_json`: replaces the content with the text of an `achievements.json`. Icon paths are relative to `base_dir` or absolute. Returns an error and changes nothing if the text is not a JSON object. An achievement with a condition that is not an object or has an unknown `compare` is skipped with an error, so it never unlocks on fewer conditions.
- `to_json`: returns the content as the text of an `achievements.json`. Icons are written as their resource paths. Open limits of statistics are left out.

## Example

```gdscript
var catalog := AchievementCatalog.new()
catalog.id = &"meatpack"
print(catalog.get_prefixed_id(&"meat_master"))
AchievementsServer.add_catalog(catalog)
```

```csharp
var catalog = new AchievementCatalog();
catalog.Id = "meatpack";
GD.Print(catalog.GetPrefixedId("meat_master"));
AchievementsServer.AddCatalog(catalog);
```

```cpp
Ref<AchievementCatalog> catalog;
catalog.instantiate();
catalog->set_id("meatpack");
UtilityFunctions::print(catalog->get_prefixed_id("meat_master"));
AchievementsServer::get_singleton()->add_catalog(catalog);
```

## See also

- [Achievements](Achievements)
- [Class-Achievement](Class-Achievement), [Class-AchievementsServer](Class-AchievementsServer)
