# AchievementItem

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#638](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/638) [!763](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/763)

Inherits: PanelContainer

Shows one achievement: icon, name, description, progress and unlock date. See [Achievements](Achievements) for the guide.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Theme Properties](#theme-properties)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description

- Shows the achievement `achievement` of `AchievementsServer`.
- Updates on the server signals, never per frame.
- A hidden locked achievement shows its `Achievement.hidden_text`.
- A locked achievement without `Achievement.icon_locked` shows its icon with the theme item `icon_locked_modulate`.

## Properties

| Version | Type | Name | Default | Description |
|---|---|---|---|---|
| 0.3.0 | `StringName` | `achievement` | `&""` | The full id of the achievement. |

## Theme Properties

| Version | Type | Name | Default | Description |
|---|---|---|---|---|
| 0.3.0 | `Color` | `description_color` | `Color(0.7, 0.7, 0.7, 1)` | The color of the description and of the unlock date. |
| 0.3.0 | `Color` | `icon_locked_modulate` | `Color(0.35, 0.35, 0.35, 1)` | The color the icon is multiplied with while locked and without `Achievement.icon_locked`. |
| 0.3.0 | `int` | `icon_size` | `64` | The width and height of the icon. |
| 0.3.0 | `int` | `separation` | `8` | The space between the icon and the text. |

The `panel` style box is inherited from `PanelContainer`; the default theme sets it.

## Example

```gdscript
var item := AchievementItem.new()
item.achievement = &"slayer"
add_child(item)
```

```csharp
var item = new AchievementItem();
item.Achievement = "slayer";
AddChild(item);
```

```cpp
AchievementItem *item = memnew(AchievementItem);
item->set_achievement("slayer");
add_child(item);
```

## Guides

- [Achievements](Achievements)
- See also: [Class-AchievementView](Class-AchievementView)
- See also: [Class-AchievementProgressBar](Class-AchievementProgressBar)
- See also: [Class-AchievementsServer](Class-AchievementsServer)
