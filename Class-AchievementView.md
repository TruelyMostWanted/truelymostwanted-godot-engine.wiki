# AchievementView

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#638](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/638) [!763](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/763)

Inherits: ScrollContainer

Lists all achievements, grouped by category. See [Achievements](Achievements) for the guide.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Enumerations](#enumerations)<br>
4\. [Theme Properties](#theme-properties)<br>
5\. [Example](#example)<br>
6\. [Guides](#guides)
<!-- /toc -->

## Description

- Shows every achievement of `AchievementsServer` as an `AchievementItem`.
- A title per `Achievement.category`, sorted by `Achievement.order`.
- Rebuilds when `Achievements` resources are loaded or unloaded.
- With a `filter`, also rebuilds on unlocks and resets.

## Properties

| Version | Type | Name | Default | Description |
|---|---|---|---|---|
| 0.3.0 | `int` | `filter` | `0` (`FILTER_ALL`) | Which achievements are listed. Enum `FilterMode`. |
| 0.3.0 | `int` | `horizontal_scroll_mode` | `0` | Overrides `ScrollContainer.horizontal_scroll_mode`. |

## Enumerations

- `enum FilterMode`: which achievements are listed, set in `filter`.
  - `FILTER_ALL = 0`: all achievements. Default.
  - `FILTER_UNLOCKED = 1`: only unlocked achievements.
  - `FILTER_LOCKED = 2`: only locked achievements.

## Theme Properties

| Version | Type | Name | Default | Description |
|---|---|---|---|---|
| 0.3.0 | `int` | `separation` | `4` | The space between the rows. |

## Example

```gdscript
var view := AchievementView.new()
view.filter = AchievementView.FILTER_LOCKED
add_child(view)
```

```csharp
var view = new AchievementView();
view.Filter = AchievementView.FilterMode.Locked;
AddChild(view);
```

```cpp
AchievementView *view = memnew(AchievementView);
view->set_filter(AchievementView::FILTER_LOCKED);
add_child(view);
```

## Guides

- [Achievements](Achievements)
- See also: [Class-AchievementItem](Class-AchievementItem)
- See also: [Class-AchievementsServer](Class-AchievementsServer)
