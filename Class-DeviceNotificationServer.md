# DeviceNotificationServer

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟡 Planned<br>
> **FEATURES:** [#1115](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1115)

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Shows messages of the phone or the desktop, now or later, also while the game is closed.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Methods](#methods)<br>
4\. [Signals](#signals)<br>
&emsp;4.1\. [notification_opened(id: `String`)](#notification_openedid-string)<br>
&emsp;4.2\. [permission_answered(granted: `bool`)](#permission_answeredgranted-bool)<br>
5\. [Enumerations](#enumerations)<br>
&emsp;5.1\. [enum PermissionState](#enum-permissionstate)<br>
6\. [Constants](#constants)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [cancel_all_notifications](#cancel_all_notifications)<br>
&emsp;7.2\. [cancel_notification](#cancel_notification)<br>
&emsp;7.3\. [get_last_opened_id](#get_last_opened_id)<br>
&emsp;7.4\. [get_permission_state](#get_permission_state)<br>
&emsp;7.5\. [get_scheduled_ids](#get_scheduled_ids)<br>
&emsp;7.6\. [is_scheduling_supported](#is_scheduling_supported)<br>
&emsp;7.7\. [is_supported](#is_supported)<br>
&emsp;7.8\. [request_permission](#request_permission)<br>
&emsp;7.9\. [schedule_notification](#schedule_notification)<br>
&emsp;7.10\. [show_notification](#show_notification)<br>
8\. [Decisions](#decisions)<br>
9\. [Example](#example)<br>
10\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** gives a message to the system, now or for later, takes it back, and reports the tap.
- **Does not:**
  - show messages inside the running game (that is [ToastServer](Class-ToastServer)).
  - send notifications to nodes (that is [SceneNotificationServer](Class-SceneNotificationServer)).
  - report that the player left the game (that is [ApplicationServer](Class-ApplicationServer)).
- **Used by:** the user's scripts.
- **Data model:** #1723, `DeviceNotification`

## Description

An engine singleton, ready in every script. No node and no setting is needed. A message has a name that you choose, such as `farm/carrots`, a title and a text. The name finds the message again, also after the game was closed.

| Platform | [is_supported](#is_supported) | [is_scheduling_supported](#is_scheduling_supported) | Asks the player |
|---|---|---|---|
| Android | yes | yes | since Android 13 |
| iOS, visionOS | yes | yes | yes, once |
| Windows | yes | no | no, but the player can switch it off |
| macOS, Linux | no, until Godot has it | no | - |
| Web | no | no | - |
| Game started from the editor | yes | yes | plays the question, the answer is yes |

- **The game is open:** the message shows as always. Take it back if you do not want that.
- **Time:** Android may be up to an hour late, in battery saver more. It is never early. If the phone was off at that time, the message shows after the start.
- **Look and sound:** the ones of the system. A long text is cut by the system.
- **From the editor:** a planned message shows at once on Windows. On every system, one line in the Output says when it would come. It stays in the list until then. On macOS and Linux, a message for now prints a line too.
- **Never:** the editor itself, `@tool` scripts and a game without a window send nothing.
- **Threads:** call it on the main thread. Another thread gives an error, and nothing happens. Signals come on the main thread.

**Exporting for Android**

| In the export preset | Why |
|---|---|
| Permissions, `Post Notifications` | Without it, the player is never asked and the answer is "no". The log names the box. |
| Permissions, `Receive Boot Completed` | Without it, a restart of the phone holds planned messages back until the game is opened. |
| Launcher Icons, `Adaptive Monochrome 432 X 432` | The small icon of the message. Without it, it is the one of the template. |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `void` | [cancel_all_notifications](#cancel_all_notifications)() |
| 0.4.0 | `bool` | [cancel_notification](#cancel_notification)(id: `String`) |
| 0.4.0 | `String` | [get_last_opened_id](#get_last_opened_id)() const |
| 0.4.0 | `PermissionState` | [get_permission_state](#get_permission_state)() const |
| 0.4.0 | `PackedStringArray` | [get_scheduled_ids](#get_scheduled_ids)() const |
| 0.4.0 | `bool` | [is_scheduling_supported](#is_scheduling_supported)() const |
| 0.4.0 | `bool` | [is_supported](#is_supported)() const |
| 0.4.0 | `void` | [request_permission](#request_permission)() |
| 0.4.0 | `Error` | [schedule_notification](#schedule_notification)(id: `String`, title: `String`, text: `String`, delay: `TimeSpan`) |
| 0.4.0 | `Error` | [show_notification](#show_notification)(id: `String`, title: `String`, text: `String`) |

## Signals

### notification_opened(id: `String`)

Emitted when the player tapped a message, with its name. A phone brings the game to the front, or starts it. On Windows the signal comes only while the game runs, and the window stays where it is: call `get_window().grab_focus()`.

If the tap started the game, the signal comes at the end of the first frame. A function connected in `_ready()` of an autoload or the main scene hears it. Later than that, ask [get_last_opened_id](#get_last_opened_id).

### permission_answered(granted: `bool`)

Emitted once after each [request_permission](#request_permission), never in the same call. If the player was asked, it comes after the answer.

## Enumerations

### enum PermissionState

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.4.0 | `PERMISSION_STATE_NOT_ASKED` | 0 | The player was not asked yet. |
| 0.4.0 | `PERMISSION_STATE_GRANTED` | 1 | Messages may show. |
| 0.4.0 | `PERMISSION_STATE_DENIED` | 2 | The player said no or switched them off in the system. Also where [is_supported](#is_supported) is `false`. |

## Constants

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.4.0 | `MAX_SCHEDULED_NOTIFICATIONS` | 64 | So many messages can be planned at the same time. |

## Method Descriptions

### cancel_all_notifications
`void` **cancel_all_notifications**()

Takes back all planned messages and removes the ones that are still shown. No input is invalid. Where messages are not supported, nothing happens.

### cancel_notification
`bool` **cancel_notification**(id: `String`)

Takes back the planned message `id` and removes it if it is still shown. Returns `true` if it was planned and not shown yet, also when Android is late with it. Works also after the game was closed and opened again. On invalid input: `false`, without an error, for an empty or unknown name.

### get_last_opened_id
`String` **get_last_opened_id**() const

Returns the name of the message that was tapped last since the game started, also when that tap started it. Empty if there was none. No input is invalid.

### get_permission_state
`PermissionState` **get_permission_state**() const

Returns whether messages may show. Asks nobody. It can change while the game is in the background, so ask again before you plan. No input is invalid.

### get_scheduled_ids
`PackedStringArray` **get_scheduled_ids**() const

Returns the names of the planned messages, the next one first. A message leaves the list when its time is over. If Android shows it a little later, [cancel_notification](#cancel_notification) can still stop it. No input is invalid, the list is a copy.

### is_scheduling_supported
`bool` **is_scheduling_supported**() const

Returns `true` if messages can be planned here. See the table above. No input is invalid.

### is_supported
`bool` **is_supported**() const

Returns `true` if messages can be shown here. It says nothing about the permission. No input is invalid.

### request_permission
`void` **request_permission**()

Asks the player, if the system allows the question. The answer comes with [permission_answered](#permission_answeredgranted-bool). If the player has already answered, or nobody has to be asked, it comes without a dialog.

- While the dialog is open, another call waits for the same answer. The signal still comes once.
- On Android the dialog sends the game to the background for a moment, see [ApplicationServer](Class-ApplicationServer).
- No input is invalid. Where messages are not supported, the answer is `false`.

### schedule_notification
`Error` **schedule_notification**(id: `String`, title: `String`, text: `String`, delay: `TimeSpan`)

Plans a message that shows after `delay`, also while the game is closed. A planned message with the same `id` is replaced. The clock of the system counts, not `Engine.time_scale` or a paused game. The texts are stored as they are, so translate them before.

| Returns | When | In the console |
|---|---|---|
| `OK` | The message is planned. | - |
| `ERR_UNAVAILABLE` | Planning does not work here. | - |
| `ERR_UNAUTHORIZED` | The player was not asked yet or said no. | - |
| `ERR_INVALID_PARAMETER` | On invalid input: `id` or `title` is empty, or `delay` is zero or negative. | an error |
| `ERR_LIMIT_REACHED` | [MAX_SCHEDULED_NOTIFICATIONS](#constants) others are planned. | an error |

After an error nothing has changed. The first reason in the order input, platform, permission, limit counts. `text` may be empty.

### show_notification
`Error` **show_notification**(id: `String`, title: `String`, text: `String`)

Shows a message now. One that is shown or planned with the same `id` is replaced. The return values are the ones of [schedule_notification](#schedule_notification), without the limit. `OK` means that the system has taken it. A focus mode of the system can still hold it back.

On invalid input: an empty `id` or `title` gives an error and `ERR_INVALID_PARAMETER`. Nothing is shown.

## Decisions

| Question | Decision | Example |
|---|---|---|
| Why not `NotificationServer`? | That sounds like `_notification(what)`. This name says who shows the message. (decided by the agent, 2026-12-22) | `DeviceNotificationServer` |
| Why a name and not a number? | I choose it, and it is the same after a restart. The next call replaces the old message. (decided by the agent, 2026-12-22) | `cancel_notification("farm/carrots")` |
| Why `schedule`? | Android, Apple and Unity use the word. (decided by the agent, 2026-12-22) | `schedule_notification(...)` |
| Why `delay` and not a date? | "In four hours" is the usual case. A date minus now gives it too. (decided by the agent, 2026-12-22) | `ripe_at - DateTime.now()` |
| Why is "no permission" not printed? | It is the decision of the player, not a mistake. The return value says it. (decided by the agent, 2026-12-22) | `if error == ERR_UNAUTHORIZED:` |
| Why is there no call that opens the settings of the phone? | Not needed for the first version. A text in the game can say where it is. (decided by the agent, 2026-12-22) | `"Switch on messages in the settings"` |
| Why not `OS.request_permission()`? | It needs the name of Android's permission and does not know the one of iOS. It still works. (decided by the agent, 2026-12-22) | `request_permission()` |

## Example

**GDScript**
```gdscript
func plant_carrots() -> void:
	DeviceNotificationServer.request_permission()
	if await DeviceNotificationServer.permission_answered:
		DeviceNotificationServer.schedule_notification("farm/carrots", "Your carrots are ripe", "12 plants are waiting.", TimeSpan.from_hours(4))
```

**C#**
```csharp
public async void PlantCarrots()
{
    DeviceNotificationServer.RequestPermission();
    Variant[] answer = await ToSignal(source: DeviceNotificationServer.Singleton, signal: DeviceNotificationServerInstance.SignalName.PermissionAnswered);
    if (answer[0].AsBool())
    {
        DeviceNotificationServer.ScheduleNotification(id: "farm/carrots", title: "Your carrots are ripe", text: "12 plants are waiting.", delay: Godot.TimeSpan.FromHours(hours: 4));
    }
}
```

## Guides

- [Device Notifications](Device-Notifications)
