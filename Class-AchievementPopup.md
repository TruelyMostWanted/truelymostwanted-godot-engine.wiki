# AchievementPopup

> [!IMPORTANT]
> **VERSION:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#638](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/638) [!657](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/657)

Inherits: PanelContainer

Shows unlocked achievements one after another. See [Achievements](Achievements) for the guide.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Planned changes](#planned-changes)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Theme Properties](#theme-properties)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [show_as_toast](#show_as_toast)<br>
7\. [Example](#example)<br>
8\. [See also](#see-also)
<!-- /toc -->

## Description

- Shows each `AchievementsServer.achievement_unlocked` signal as an `AchievementItem`.
- Shows it in a `corner` of its parent area for `duration` seconds, then the next one.
- Hidden while there is nothing to show (in a running game).
- Place it in a full-rect `Control` or a `CanvasLayer`, so its anchors can place it in the corner.

## Planned changes

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#939](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/939)

Achievements can come through the queue of [ToastServer](Class-ToastServer), so they never cover other messages.

Members: [show_as_toast](#show_as_toast).

```gdscript
$AchievementPopup.show_as_toast = true
```

```csharp
GetNode<AchievementPopup>(path: "AchievementPopup").ShowAsToast = true;
```

| Question | Decision |
|---|---|
| Why is it off by default? | Games that use the popup must look the same after an update. (decided by the agent, 2026-12-20) |

## Properties

| Version | Type | Name | Description |
|---|---|---|---|
| 0.3.0 | `Corner` | `corner` = `2` | The corner of the parent area the popup appears in. Enum `Corner`. |
| 0.3.0 | `float` | `duration` = `4.0` | The seconds each achievement is shown. |
| 0.3.0 | `Control.MouseFilter` | `mouse_filter` = `2` | Overrides `Control.mouse_filter`. |
| 0.4.0 | `bool` | `show_as_toast` = `false` | If `true`, achievements go to [ToastServer](Class-ToastServer) as toasts instead of this popup. |
| 0.3.0 | `bool` | `show_synced` = `false` | If `true`, unlocks from `AchievementsServer.sync_unlock()` are shown too. |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.3.0 | `void` | `show_achievement(id: StringName)` |
| 0.3.0 | `StringName` | `get_current_achievement()` |
| 0.3.0 | `int` | `get_queued_count()` |

- `show_achievement`: queues an achievement. It shows when the ones before it are done.
- `get_current_achievement`: returns the id of the achievement on screen, or an empty id.
- `get_queued_count`: returns the number of achievements that wait to be shown.

## Theme Properties

| Version | Type | Name | Description |
|---|---|---|---|
| 0.3.0 | `int` | `margin` = `16` | The distance to the corner. |

The `panel` style box is inherited from `PanelContainer`; the default theme sets it.

## Property Descriptions

### show_as_toast

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#939](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/939)

`bool` **show_as_toast** = `false`
- `void set_show_as_toast(value: bool)`
- `bool is_showing_as_toast()`

If `true`, the popup stays hidden and sends each achievement as a [ToastMessage](Class-ToastMessage): its name as title, its description as text, its icon, `KIND_SUCCESS` and the `duration` of the popup. A [ToastView](Class-ToastView) has to be in the scene tree. `corner` and `margin` are not used, and `get_current_achievement()` and `get_queued_count()` return an empty id and 0.

If you switch it on while achievements are in the queue of the popup, they move to `ToastServer`. If you switch it off, toasts that are already sent stay there. No input is invalid.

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
AddChild(node: layer);
var popup = new AchievementPopup();
popup.Duration = 6.0;
layer.AddChild(node: popup);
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
