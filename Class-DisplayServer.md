# DisplayServer

> [!IMPORTANT]
> **CREATED IN:** Godot<br>
> **LAST UPDATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#944](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/944) [#1115](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1115)

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A server interface for low-level window management.

> This page lists only what this engine adds to `DisplayServer`. Everything else is described in the official [DisplayServer](https://docs.godotengine.org/en/stable/classes/class_displayserver.html) class reference.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Enumerations](#enumerations)<br>
&emsp;2.1\. [enum WindowEvent](#enum-windowevent)<br>
3\. [Method Descriptions](#method-descriptions)<br>
&emsp;3.1\. [send_toast_notification](#send_toast_notification)<br>
4\. [Decisions](#decisions)<br>
&emsp;4.1\. [Why a new event?](#why-a-new-event)<br>
&emsp;4.2\. [Which call do I take?](#which-call-do-i-take)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** tells a window that the system has changed its mode.
- **Does not:** say what changed (that is [Window](Class-Window), with `minimized`, `maximized` and `restored`).
- **Used by:** `Window`. A script needs it only with `window_set_window_event_callback()`.

## Enumerations

### enum WindowEvent

Only the constant that this engine adds.

| Version | Constant of `WindowEvent` | Value | Meaning |
|---|---|---|---|
| 0.4.0 | `WINDOW_EVENT_MODE_CHANGED` | 10 | The mode of the window may have changed. Ask `window_get_mode()`. |

- Sent on Windows, macOS and Linux. Android, iOS and the web never send it.
- It can come when the mode is the same as before. `Window` compares, a callback of my own has to do that too.

## Method Descriptions

### send_toast_notification

Since 0.4.0: the form is Godot's. [DeviceNotificationServer](Class-DeviceNotificationServer) uses it on Windows.

| Member | Godot | This engine |
|---|---|---|
| `send_toast_notification()` on Windows | Keeps any entry of the start menu with the name of the game. After an update of the game, or after a run from the editor, it can belong to another version or program. | Corrects the entry if it belongs to another version or program. |

## Decisions

### Why a new event?

Windows, macOS and Linux tell the engine today that a window was minimized, but the engine does not pass it on. Asking every window in every frame would cost time on Linux.

```gdscript
func on_window_event(event: int) -> void:
	if event == DisplayServer.WINDOW_EVENT_MODE_CHANGED:
		print(DisplayServer.window_get_mode())
```

### Which call do I take?

`DeviceNotificationServer` for a game. `send_toast_notification()` if I need a picture and only build for Windows. (decided by the agent, 2026-12-22)

```gdscript
DeviceNotificationServer.show_notification("farm/market", "The market opens", "Sell your carrots.")
```

## Guides

- [App in the background](App-In-Background)
- [Device Notifications](Device-Notifications)
