# ToastServer

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#939](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/939)

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Queue of the short messages in the running game, such as "Game saved".

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Signals](#signals)<br>
&emsp;5.1\. [toast_closed(toast: `ToastMessage`, reason: `CloseReason`)](#toast_closedtoast-toastmessage-reason-closereason)<br>
&emsp;5.2\. [toast_repeated(toast: `ToastMessage`, count: `int`)](#toast_repeatedtoast-toastmessage-count-int)<br>
&emsp;5.3\. [toast_shown(toast: `ToastMessage`)](#toast_showntoast-toastmessage)<br>
6\. [Enumerations](#enumerations)<br>
&emsp;6.1\. [enum CloseReason](#enum-closereason)<br>
7\. [Property Descriptions](#property-descriptions)<br>
&emsp;7.1\. [default_duration](#default_duration)<br>
&emsp;7.2\. [max_waiting_count](#max_waiting_count)<br>
&emsp;7.3\. [paused](#paused)<br>
8\. [Method Descriptions](#method-descriptions)<br>
&emsp;8.1\. [close_all_toasts](#close_all_toasts)<br>
&emsp;8.2\. [close_toast](#close_toast)<br>
&emsp;8.3\. [get_repeat_count](#get_repeat_count)<br>
&emsp;8.4\. [get_shown_toasts](#get_shown_toasts)<br>
&emsp;8.5\. [get_waiting_toasts](#get_waiting_toasts)<br>
&emsp;8.6\. [push_text](#push_text)<br>
&emsp;8.7\. [push_toast](#push_toast)<br>
9\. [Decisions](#decisions)<br>
10\. [Example](#example)<br>
11\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** keeps the toasts in order, counts equal ones, and lets each one go when its time is over.
- **Does not:** draw anything (that is [ToastView](Class-ToastView)), hold the text and look of a message (that is [ToastMessage](Class-ToastMessage)), or show messages of the device ([#1115](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1115)).
- **Used by:** the user's scripts, [ToastView](Class-ToastView), [AchievementPopup](Class-AchievementPopup#planned-changes).
- **Data model:** [#1245](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1245), `ToastEntry`

## Description

A toast is a short message that goes away by itself. Send it from any script with [push_text](#push_text). A [ToastView](Class-ToastView) in your HUD shows it. The server has no node, so a change of the scene loses nothing.

- **Order:** the more important toast comes first, then the older one. New toasts show at the end of the frame.
- **Full:** `ToastView.max_visible_count` toasts are on the screen, the others wait. If a waiting toast is more important than a visible one, the oldest of the least important visible toasts goes back to the queue. It returns later for the rest of its time.
- **Equal toasts:** same title, text, kind, icon and color. The second one is not added. The first one counts up and starts its time again.
- **Too many:** if more than [max_waiting_count](#max_waiting_count) wait, the oldest of the least important ones is dropped.
- **Time:** real time, so a paused game and `Engine.time_scale` change nothing. It runs only while a visible `ToastView` is in the scene tree and [paused](#paused) is off. One long frame counts as 0.1 seconds at most, so a loading hitch does not swallow a toast.
- **No view:** toasts wait. After 3 seconds one warning in the console says that a `ToastView` is missing.
- **In the editor** nothing shows. A `@tool` script uses [EditorToaster](https://docs.godotengine.org/en/stable/classes/class_editortoaster.html).

Every method can be called from any thread. Signals always come on the main thread, at the end of the frame. It works the same on all platforms and on the web.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `TimeSpan` | [default_duration](#default_duration) = `TimeSpan(0, 0, 0, 4, 0)` |
| 0.4.0 | `int` | [max_waiting_count](#max_waiting_count) = `20` |
| 0.4.0 | `bool` | [paused](#paused) = `false` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `void` | [close_all_toasts](#close_all_toasts)() |
| 0.4.0 | `bool` | [close_toast](#close_toast)(toast: `ToastMessage`) |
| 0.4.0 | `int` | [get_repeat_count](#get_repeat_count)(toast: `ToastMessage`) const |
| 0.4.0 | `ToastMessage[]` | [get_shown_toasts](#get_shown_toasts)() const |
| 0.4.0 | `ToastMessage[]` | [get_waiting_toasts](#get_waiting_toasts)() const |
| 0.4.0 | `ToastMessage` | [push_text](#push_text)(text: `String`, kind: `ToastMessage.Kind` = 0) |
| 0.4.0 | `ToastMessage` | [push_toast](#push_toast)(toast: `ToastMessage`) |

## Signals

### toast_closed(toast: `ToastMessage`, reason: `CloseReason`)

Emitted when a toast leaves the queue for good, also when it never was on the screen. Keep the toasts here if your game has a list of old messages.

### toast_repeated(toast: `ToastMessage`, count: `int`)

Emitted when an equal toast was sent. `count` is the new number, at least 2. Several in one frame give one signal.

### toast_shown(toast: `ToastMessage`)

Emitted when a toast appears on the screen, also when it returns after it made room. Play your sound here.

## Enumerations

### enum CloseReason

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.4.0 | `CLOSE_REASON_EXPIRED` | 0 | Its time was over. |
| 0.4.0 | `CLOSE_REASON_PLAYER` | 1 | The player clicked or tapped it. |
| 0.4.0 | `CLOSE_REASON_SCRIPT` | 2 | [close_toast](#close_toast) or [close_all_toasts](#close_all_toasts). |
| 0.4.0 | `CLOSE_REASON_DROPPED` | 3 | Too many were waiting. |
| 0.4.0 | `CLOSE_REASON_MAX` | 4 | Number of values. |

## Property Descriptions

### default_duration
`TimeSpan` **default_duration** = `TimeSpan(0, 0, 0, 4, 0)`
- `void set_default_duration(value: TimeSpan)`
- `TimeSpan get_default_duration()`

How long a toast stays if its own `duration` is 0. The start value is the project setting `gui/toasts/default_duration`. A change counts for toasts that show later. On invalid input: zero or a negative duration gives an error and changes nothing.

### max_waiting_count
`int` **max_waiting_count** = `20`
- `void set_max_waiting_count(value: int)`
- `int get_max_waiting_count()`

So many toasts can wait. The visible ones do not count. With 0, a toast that finds no free place at the end of the frame is dropped. The start value is the project setting `gui/toasts/max_waiting_count`. A smaller number drops at once what is too much. On invalid input: a negative number gives an error and changes nothing.

### paused
`bool` **paused** = `false`
- `void set_paused(value: bool)`
- `bool is_paused()`

If `true`, no toast is on the screen and no time runs, for example during a cutscene. Sending still works. Afterwards the visible toasts come back for the rest of their time. No input is invalid.

## Method Descriptions

### close_all_toasts
`void` **close_all_toasts**()

Closes all visible and waiting toasts. Each gives [toast_closed](#toast_closedtoast-toastmessage-reason-closereason) with `CLOSE_REASON_SCRIPT`. Use it when the player goes back to the main menu. No input is invalid.

### close_toast
`bool` **close_toast**(toast: `ToastMessage`)

Closes one toast, visible or waiting, also one that stays. Returns `true` if it was in the queue. On invalid input: `false`, without an error, for `null` and for a toast that is already gone.

### get_repeat_count
`int` **get_repeat_count**(toast: `ToastMessage`) const

Returns how often the toast was sent, 1 at first. On invalid input: 0, without an error, for `null` and for a toast that is not in the queue.

### get_shown_toasts
`ToastMessage[]` **get_shown_toasts**() const

Returns the toasts on the screen, the oldest place first. While [paused](#paused) is on, these are the ones that come back. No input is invalid, the list is a copy.

### get_waiting_toasts
`ToastMessage[]` **get_waiting_toasts**() const

Returns the waiting toasts, the next one first. No input is invalid, the list is a copy.

### push_text
`ToastMessage` **push_text**(text: `String`, kind: `ToastMessage.Kind` = 0)

Sends a short text. Returns the new toast, so you can change it or close it later. If an equal one is in the queue, it returns that one.

On invalid input: an empty `text` or an unknown `kind` gives an error and `null`. Nothing is shown.

### push_toast
`ToastMessage` **push_toast**(toast: `ToastMessage`)

Sends a toast with title, icon, time and priority. Returns `toast`, or the equal one that is already in the queue. The same object again counts up too. The object is not copied: if you change it while it shows, the screen follows.

On invalid input: `null`, or a toast without text and title, gives an error and `null`. Nothing is shown.

## Decisions

| Question | Decision | Example |
|---|---|---|
| Why `push` and not `show`? | A toast may have to wait. `EditorToaster` uses the same word. (decided by the agent, 2026-12-20) | `push_text("Game saved")` |
| Why two methods? | The short one is the usual case. Title, icon and time would make it long. (decided by the agent, 2026-12-20) | `push_toast(preload("res://toasts/storage_full.tres"))` |
| Is a method `show_error()` missing? | No, the kind says it. One method is easier to find than four. (decided by the agent, 2026-12-20) | `push_text("Connection lost", ToastMessage.KIND_ERROR)` |
| Why does an equal toast give back the first one? | So that `close_toast()` always closes what is on the screen. (decided by the agent, 2026-12-20) | `ToastServer.close_toast(toast)` |
| Why project settings and properties? | The start value belongs to the project. A player option can change it while the game runs. (decided by the agent, 2026-12-20) | `ToastServer.default_duration = TimeSpan.from_seconds(8)` |
| Why does the limit of visible toasts not stand here? | It depends on the room on the screen, so it is in `ToastView`. (decided by the agent, 2026-12-20) | `$HUD/Toasts.max_visible_count = 2` |

## Example
**GDScript**
```gdscript
func save() -> void:
	ToastServer.push_text("Game saved", ToastMessage.KIND_SUCCESS)
```

**C#**
```csharp
public void Save()
{
    ToastServer.PushText(text: "Game saved", kind: ToastMessage.KindEnum.Success);
}
```

## Guides
- [Toasts](Toasts)
