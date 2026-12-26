# ToastView

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#939](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/939)

**Inherits:** [Control](https://docs.godotengine.org/en/stable/classes/class_control.html)

Shows the toasts of `ToastServer` as a stack inside its rectangle.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Theme Properties](#theme-properties)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [closable](#closable)<br>
&emsp;6.2\. [horizontal_alignment](#horizontal_alignment)<br>
&emsp;6.3\. [max_visible_count](#max_visible_count)<br>
&emsp;6.4\. [vertical_alignment](#vertical_alignment)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [_create_toast_control](#_create_toast_control)<br>
8\. [Decisions](#decisions)<br>
9\. [Example](#example)<br>
10\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** draws, moves and reads aloud the toasts, and lets the player close them.
- **Does not:** decide which toast comes next or how long it stays (that is [ToastServer](Class-ToastServer)), or hold the message (that is [ToastMessage](Class-ToastMessage)).
- **Used by:** the HUD of a game.
- **Data model:** [#1245](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1245). It keeps no data of its own.

## Description

Add it to your HUD, best in a `CanvasLayer`. Set its rectangle with anchors or a container, like every control. The sketches are in the mockup [#1244](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1244).

- **Start values:** it fills its parent, works in a paused game (`process_mode` is `PROCESS_MODE_ALWAYS`) and lets clicks through where no toast is.
- **Room:** toasts are as wide as the rectangle, at most `max_width`. If fewer fit than [max_visible_count](#max_visible_count), fewer show and the others wait. One always shows, also in a room that is too small. A warning in the scene dock says so.
- **Order:** the oldest toast is next to the edge, a new one comes at the other end, so nobody loses the line while reading. If one goes, the others move up to the edge.
- **Notch:** toasts stay in the safe area of the screen on Android, iOS and macOS.
- **Several views:** the one that became visible last shows the toasts. If it goes or hides, the one before takes over.
- **Mouse and touch:** see [closable](#closable). Toasts never take the focus of keyboard or gamepad.
- **Less motion:** if the player asked for it, toasts appear without sliding. See [AccessibilitySettings](Class-AccessibilitySettings#reduce_motion).
- **Reading aloud:** a screen reader says every new toast, an error at once. Without one, the player can switch on [speak_toasts](Class-AccessibilitySettings#planned-changes).
- **Right to left:** in such a language, icon, stripe and `horizontal_alignment` are mirrored, like a `Label`.
- **In the editor** it shows sample toasts. They are not saved and never in the game.

Like every control, use it only on the main thread. It works the same on all platforms. On the web the browser does not report a notch, so leave room there.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `bool` | [closable](#closable) = `true` |
| 0.4.0 | `HorizontalAlignment` | [horizontal_alignment](#horizontal_alignment) = `2` |
| 0.4.0 | `int` | [max_visible_count](#max_visible_count) = `3` |
| 0.4.0 | `VerticalAlignment` | [vertical_alignment](#vertical_alignment) = `0` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `Control` | [_create_toast_control](#_create_toast_control)(toast: `ToastMessage`) virtual |

## Theme Properties

The color tokens of [#938](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/938) can set the colors. Without tokens the defaults count.

| Version | Type | Name | Description |
|---|---|---|---|
| 0.4.0 | `Color` | info_color = `Color(0.55, 0.75, 1)` | Stripe and icon of `KIND_INFO`. Token: `info`. |
| 0.4.0 | `Color` | success_color = `Color(0.45, 0.85, 0.5)` | Stripe and icon of `KIND_SUCCESS`. Token: `ok`. |
| 0.4.0 | `Color` | warning_color = `Color(1, 0.85, 0.35)` | Stripe and icon of `KIND_WARNING`. Token: `caution`. |
| 0.4.0 | `Color` | error_color = `Color(1, 0.45, 0.45)` | Stripe and icon of `KIND_ERROR`. Token: `problem`. |
| 0.4.0 | `Color` | title_color = `Color(1, 1, 1)` | The title and the counter. Token: `text`. |
| 0.4.0 | `Color` | font_color = `Color(0.875, 0.875, 0.875)` | The text. Token: `text`. |
| 0.4.0 | `int` | max_width = `400` | Widest toast in pixels. 0 means as wide as the control. A negative number counts as 0. |
| 0.4.0 | `int` | max_text_lines = `3` | Lines of the text before the dots. A number below 1 counts as 1. |
| 0.4.0 | `int` | separation = `6` | Space between two toasts. A negative number counts as 0. |
| 0.4.0 | `int` | margin = `16` | Space to the edge of the control. A negative number counts as 0. |
| 0.4.0 | `int` | icon_size = `24` | Width and height of the icon. |
| 0.4.0 | `int` | stripe_width = `4` | Width of the colored stripe. 0 hides it. |
| 0.4.0 | `Font` | title_font, font = project font | Title and text. |
| 0.4.0 | `int` | title_font_size, font_size = project size | Title and text. |
| 0.4.0 | `Texture2D` | info, success, warning, error = icons of the default theme | Icon of each kind, in white. It takes the color of the kind. |
| 0.4.0 | `StyleBox` | panel = `StyleBoxFlat`, `Color(0.25, 0.25, 0.25)` | Background. Tokens: `bg_color` is `surface`, `border_color` is `border`. |

With high contrast, [AccessibilitySettingsServer](Class-AccessibilitySettingsServer) sets them from [AccessibilityColorScheme](Class-AccessibilityColorScheme): success is `ok`, warning `caution`, error `problem`, information `text`.

## Property Descriptions

### closable
`bool` **closable** = `true`
- `void set_closable(value: bool)`
- `bool is_closable()`

If `true`, a click or tap closes a toast, and no time runs while the mouse rests on one. If `false`, toasts ignore mouse and touch, so the click reaches the game behind them. No input is invalid.

### horizontal_alignment
`HorizontalAlignment` **horizontal_alignment** = `2`
- `void set_horizontal_alignment(value: HorizontalAlignment)`
- `HorizontalAlignment get_horizontal_alignment()`

Where the stack stands: left, center or right. `HORIZONTAL_ALIGNMENT_FILL` makes toasts as wide as the control, also above `max_width`. On invalid input: an unknown number gives an error and changes nothing.

### max_visible_count
`int` **max_visible_count** = `3`
- `void set_max_visible_count(value: int)`
- `int get_max_visible_count()`

So many toasts show at once, if they fit. If you lower it, the least important ones go back to the queue. On invalid input: a number below 1 gives an error and changes nothing. To show nothing, use [ToastServer.paused](Class-ToastServer#paused) or hide the view.

### vertical_alignment
`VerticalAlignment` **vertical_alignment** = `0`
- `void set_vertical_alignment(value: VerticalAlignment)`
- `VerticalAlignment get_vertical_alignment()`

Where the stack stands: top, center or bottom. The oldest toast is next to this edge, so new ones do not move it. In the center, the oldest one is on top. On invalid input: an unknown number gives an error and changes nothing. `VERTICAL_ALIGNMENT_FILL` counts as top.

## Method Descriptions

### _create_toast_control
`Control` **_create_toast_control**(toast: `ToastMessage`) virtual

Override it to show a toast with a scene of your own. It is called each time a toast appears. `ToastView` adds the control, moves it, lets the player close it and frees it. Return `null` for the usual look, for example for all kinds but one.

Your control updates itself: connect `changed` of the toast for a new text, and `ToastServer.toast_repeated` for the counter.

On invalid input: a control that already has a parent gives an error, and the usual look is taken.

```gdscript
extends ToastView

const CARROT_TOAST = preload("res://ui/carrot_toast.tscn")

func _create_toast_control(toast: ToastMessage) -> Control:
	if toast.kind != ToastMessage.KIND_INFO:
		return null
	var control := CARROT_TOAST.instantiate()
	control.get_node("Text").text = toast.text
	return control
```

```csharp
using Godot;

public partial class FarmToasts : ToastView
{
    private static readonly PackedScene CarrotToast = GD.Load<PackedScene>(path: "res://ui/carrot_toast.tscn");

    public override Control _CreateToastControl(ToastMessage toast)
    {
        if (toast.Kind != ToastMessage.KindEnum.Info)
        {
            return null;
        }
        var control = CarrotToast.Instantiate<Control>();
        control.GetNode<Label>(path: "Text").Text = toast.Text;
        return control;
    }
}
```

## Decisions

| Question | Decision | Example |
|---|---|---|
| Why is it called `ToastView`? | As `AchievementView` and `StatisticsView`: it shows what a server has. (decided by the agent, 2026-12-20) | `AchievementsServer`, `AchievementView` |
| Why no property `corner` as in `AchievementPopup`? | The rectangle gives the place, so it fits between the blocks of a HUD and below them on a phone. (decided by the agent, 2026-12-20) | `vertical_alignment = VERTICAL_ALIGNMENT_BOTTOM` |
| Why one switch for click and mouse? | Who wants clicks to reach the game wants both off. (decided by the agent, 2026-12-20) | `toasts.closable = false` |
| How does the player close a toast with a gamepad? | The game decides on a button. A toast that takes the focus would interrupt playing. (decided by the agent, 2026-12-20) | `ToastServer.close_all_toasts()` |
| Why a method for my own look, not a scene in the inspector? | Often only one kind looks different, and the scene needs its text. (decided by the agent, 2026-12-20) | `return null` keeps the usual look. |

## Example
**GDScript**
```gdscript
@onready var toasts: ToastView = $HUD/Toasts

func _ready() -> void:
	toasts.horizontal_alignment = HORIZONTAL_ALIGNMENT_CENTER
	toasts.max_visible_count = 2
```

**C#**
```csharp
public override void _Ready()
{
    var toasts = GetNode<ToastView>(path: "HUD/Toasts");
    toasts.HorizontalAlignment = HorizontalAlignment.Center;
    toasts.MaxVisibleCount = 2;
}
```

## Guides
- [Toasts](Toasts)
