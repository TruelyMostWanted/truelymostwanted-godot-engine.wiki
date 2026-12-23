# Window

> [!IMPORTANT]
> **CREATED IN:** Godot<br>
> **LAST UPDATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#944](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/944)

**Inherits:** [Viewport](https://docs.godotengine.org/en/stable/classes/class_viewport.html) < [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Base class for all windows, dialogs, and popups.

> This page lists only what this engine adds to `Window`. Everything else is described in the official [Window](https://docs.godotengine.org/en/stable/classes/class_window.html) class reference.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Signals](#signals)<br>
3\. [Decisions](#decisions)<br>
&emsp;3.1\. [Why does `restored` come before `maximized`?](#why-does-restored-come-before-maximized)<br>
&emsp;3.2\. [Is there a signal for fullscreen?](#is-there-a-signal-for-fullscreen)<br>
&emsp;3.3\. [What about a script that has a `minimized` of its own?](#what-about-a-script-that-has-a-minimized-of-its-own)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** says when this window is minimized, maximized and back again.
- **Does not:** say whether the whole game is in the background (that is [ApplicationServer](Class-ApplicationServer)).
- **Used by:** scripts, for example a title bar of my own.
- **Data model:** [#1046](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1046), `Window`
- **Guide:** [App in the background](App-In-Background)

## Signals

| Signal | Parameters |
|---|---|
| `maximized` | none |
| `minimized` | none |
| `restored` | none |

**`minimized`**: emitted when the window is minimized.

**`maximized`**: emitted when the window is maximized, also when a minimized window comes back maximized.

**`restored`**: emitted when the window comes back from minimized, and when it has its normal size again after maximized or fullscreen.

| The window was | It is now | Signals |
|---|---|---|
| any mode | minimized | `minimized` |
| minimized | windowed or fullscreen | `restored` |
| minimized | maximized | `restored`, then `maximized` |
| windowed or fullscreen | maximized | `maximized` |
| maximized or fullscreen | windowed | `restored` |
| windowed or maximized | fullscreen | none |

- It does not matter who changes the window: the player, the system or a script with `mode`.
- The signal comes shortly after the change, not inside the line that sets `mode`. `mode` has the new value then.
- No signal when the window opens, and none when `mode` gets the value it already has.
- All signals come on the main thread.

| Platform | Signals |
|---|---|
| Windows, Linux (X11) | all three |
| macOS | all three; maximized means the window fills the free part of the screen |
| Linux (Wayland) | `maximized` and `restored`. `minimized` only when the game minimizes the window itself, because Wayland does not tell |
| Android, iOS, web | none |

Windows inside another window (`gui_embed_subwindows`) send none, the game inside the editor neither.

## Decisions

### Why does `restored` come before `maximized`?

Whoever does something on `minimized` needs one sure way back. `restored` always comes after `minimized`.

```gdscript
get_window().minimized.connect(stop_preview)
get_window().restored.connect(start_preview)
```

### Is there a signal for fullscreen?

No. The game switches to fullscreen itself and knows it. `mode` answers it at any time.

```gdscript
if get_window().mode == Window.MODE_FULLSCREEN:
	hide_title_bar()
```

### What about a script that has a `minimized` of its own?

A script that extends `Window` and has a variable, function or signal named `minimized`, `maximized` or `restored` gets an error now. The name in the script has to change.

## Example

**GDScript**
```gdscript
func _ready() -> void:
	get_window().maximized.connect(show_restore_icon)
	get_window().restored.connect(show_maximize_icon)
```

**C#**
```csharp
public override void _Ready()
{
    GetWindow().Maximized += ShowRestoreIcon;
    GetWindow().Restored += ShowMaximizeIcon;
}

public override void _ExitTree()
{
    GetWindow().Maximized -= ShowRestoreIcon;
    GetWindow().Restored -= ShowMaximizeIcon;
}
```

**C++ (GDExtension)**
```cpp
void TitleBar::_ready() {
    get_window()->connect("maximized", callable_mp(this, &TitleBar::show_restore_icon));
    get_window()->connect("restored", callable_mp(this, &TitleBar::show_maximize_icon));
}
```

## Guides

- [App in the background](App-In-Background)
