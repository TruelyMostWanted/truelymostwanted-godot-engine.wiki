# AchievementPopup

Inherits: PanelContainer

Shows unlocked achievements one after another. See [Achievements](Achievements) for the guide.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Theme Properties](#theme-properties)<br>
5\. [Example](#example)<br>
6\. [See also](#see-also)
<!-- /toc -->

## Description

- Shows each `AchievementsServer.achievement_unlocked` signal as an `AchievementItem`.
- Shows it in a `corner` of its parent area for `duration` seconds, then the next one.
- Hidden while there is nothing to show (in a running game).
- Place it in a full-rect `Control` or a `CanvasLayer`, so its anchors can place it in the corner.

## Properties

| Type | Name | Default | Description |
|---|---|---|---|
| `Corner` | `corner` | `2` | The corner of the parent area the popup appears in. Enum `Corner`. |
| `float` | `duration` | `4.0` | The seconds each achievement is shown. |
| `Control.MouseFilter` | `mouse_filter` | `2` | Overrides `Control.mouse_filter`. |
| `bool` | `show_synced` | `false` | If `true`, unlocks from `AchievementsServer.sync_unlock()` are shown too. |

## Methods

| Return | Method |
|---|---|
| `void` | `show_achievement(id: StringName)` |
| `StringName` | `get_current_achievement()` |
| `int` | `get_queued_count()` |

- `show_achievement`: queues an achievement. It shows when the ones before it are done.
- `get_current_achievement`: returns the id of the achievement on screen, or an empty id.
- `get_queued_count`: returns the number of achievements that wait to be shown.

## Theme Properties

| Type | Name | Default | Description |
|---|---|---|---|
| `int` | `margin` | `16` | The distance to the corner. |

The `panel` style box is inherited from `PanelContainer`; the default theme sets it.

## Example

```gdscript
var layer := CanvasLayer.new()
add_child(layer)
var popup := AchievementPopup.new()
popup.duration = 6.0
layer.add_child(popup)
```

```csharp
var layer = new CanvasLayer();
AddChild(layer);
var popup = new AchievementPopup();
popup.Duration = 6.0;
layer.AddChild(popup);
```

```cpp
CanvasLayer *layer = memnew(CanvasLayer);
add_child(layer);
AchievementPopup *popup = memnew(AchievementPopup);
popup->set_duration(6.0);
layer->add_child(popup);
```

## See also

- [Achievements](Achievements)
- [Class-AchievementItem](Class-AchievementItem), [Class-AchievementsServer](Class-AchievementsServer)
