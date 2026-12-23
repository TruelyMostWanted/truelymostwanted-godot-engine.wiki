# SceneNotificationServer

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#1116](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1116)

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Singleton that gives each notification its own number and sends it to the nodes you choose.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Methods](#methods)<br>
4\. [Signals](#signals)<br>
&emsp;4.1\. [notification_sent(notification: `int`, node_count: `int`)](#notification_sentnotification-int-node_count-int)<br>
5\. [Constants](#constants)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [get_notification_name](#get_notification_name)<br>
&emsp;6.2\. [has_notification](#has_notification)<br>
&emsp;6.3\. [register_notification](#register_notification)<br>
&emsp;6.4\. [send_to_all](#send_to_all)<br>
&emsp;6.5\. [send_to_group](#send_to_group)<br>
&emsp;6.6\. [send_to_subtree](#send_to_subtree)<br>
&emsp;6.7\. [send_to_type](#send_to_type)<br>
7\. [Decisions](#decisions)<br>
8\. [Example](#example)<br>
9\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** gives out numbers for your own notifications and sends them to nodes of the scene tree.
- **Does not:** carry a value or tell objects that signed up (that is [EventServer](Class-EventServer)), or show messages to the player (that is [ToastServer](Class-ToastServer)).
- **Used by:** your scripts, extensions and the "Scene Notifications" tab of the debugger.
- **Data model:** [#1438](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1438), `SceneNotificationSending`.

## Description

A notification is only a number that a node gets in `_notification(what)`. Use `SceneNotificationServer` if many nodes should react to the same moment, such as nightfall, and you choose them by their place in the scene tree, their group or their class. The nodes do not sign up.

An event goes with a value to everyone who signed up, a notification goes without a value to the nodes you choose. If you need a value, take [EventServer](Class-EventServer).

- **Who is told:** nodes whose script has `_notification`, and nodes whose class comes from a C++ extension. Other nodes cannot react and do not count.
- **Order:** parents before children, in a group in the order of the scene tree. Every node gets the notifications in the order in which you sent them, also while one is still being spread.
- **Chosen at the call:** a node that is freed or leaves the scene tree before its turn is skipped. A node that comes later does not get it, so let it ask for the state in `_ready()`.
- **In `_notification`:** you may add, remove and free nodes, and send again. A notification that you send there runs at once.
- **Paused game:** notifications arrive as usual, and spreading goes on. Use `can_process()` if a node should wait.
- **In the editor:** for `@tool` scripts, the scene tree is the whole editor. Send to the subtree of the edited scene there.

The number also works with Godot's own `notify_group()` and `propagate_notification()`. These calls do not spread and are not in the list of the debugger.

Every method can be called from any thread. Nodes are always told on the main thread. It works the same on all platforms and on the web.


## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `StringName` | [get_notification_name](#get_notification_name)(notification: `int`) const |
| 0.4.0 | `bool` | [has_notification](#has_notification)(name: `StringName`) const |
| 0.4.0 | `int` | [register_notification](#register_notification)(name: `StringName`) |
| 0.4.0 | `int` | [send_to_all](#send_to_all)(notification: `int`, nodes_per_frame: `int` = 0) |
| 0.4.0 | `int` | [send_to_group](#send_to_group)(group: `StringName`, notification: `int`, nodes_per_frame: `int` = 0) |
| 0.4.0 | `int` | [send_to_subtree](#send_to_subtree)(root: `Node`, notification: `int`, nodes_per_frame: `int` = 0) |
| 0.4.0 | `int` | [send_to_type](#send_to_type)(type: `String`, notification: `int`, nodes_per_frame: `int` = 0) |

## Signals

### notification_sent(notification: `int`, node_count: `int`)

Emitted after the last node was told, for each `send_to_` call that chose nodes or found none. `node_count` is the number of nodes that got it. It is smaller than the number that the call returned if nodes were freed meanwhile. A call that gave an error or was refused because of `MAX_SEND_DEPTH` does not emit it.

## Constants

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.4.0 | `FIRST_NOTIFICATION` | 1000000000 | The first number that is given out. Godot's own numbers end at 10000. Do not write numbers from here on by hand. |
| 0.4.0 | `MAX_SEND_DEPTH` | 64 | So many notifications can run inside each other, when nodes send again in `_notification`. The next one is an error. From then on nothing more is sent until the outermost one has returned, so nodes that answer each other without end cannot stop the game. |

## Method Descriptions

### get_notification_name
`StringName` **get_notification_name**(notification: `int`) const

Returns the name of a number, for a log, a save file or a network message. On invalid input: an empty name, without an error, also for Godot's own numbers.

### has_notification
`bool` **has_notification**(name: `StringName`) const

Returns `true` if `register_notification()` was called with `name`. On invalid input: `false`, without an error.

### register_notification
`int` **register_notification**(name: `StringName`)

Returns the number of `name`. A new name gets the next free number, a known one the same number as before. So every script may call it. In an addon, put its name in front, such as `weather/rain`.

The number is valid until the game ends and can be another one in the next run. Save and send the name instead.

On invalid input: an empty name gives an error and -1.

### send_to_all
`int` **send_to_all**(notification: `int`, nodes_per_frame: `int` = 0)

Tells every node in the scene tree. Returns how many nodes were chosen.

With `nodes_per_frame` at 0, all are told before the call returns. With a larger value, the first ones are told at once and the next ones in each following frame. If another notification is still being spread, this one waits until that is done.

From another thread it returns 0 at once. The nodes are chosen and told on the main thread at the end of the frame.

On invalid input: a number that does not come from `register_notification()`, or a negative `nodes_per_frame`, gives an error and 0. Nothing is sent. The same if `MAX_SEND_DEPTH` is reached or the game runs without a `SceneTree`. After `MAX_SEND_DEPTH` was reached, every call returns 0 without a further error, until the outermost call has returned. No node to tell gives 0, without an error.

### send_to_group
`int` **send_to_group**(group: `StringName`, notification: `int`, nodes_per_frame: `int` = 0)

As [send_to_all](#send_to_all), but only the nodes in `group`.

On invalid input: an empty `group` gives an error and 0. A group without nodes gives 0, without an error.

### send_to_subtree
`int` **send_to_subtree**(root: `Node`, notification: `int`, nodes_per_frame: `int` = 0)

As [send_to_all](#send_to_all), but only `root` and everything below it.

On invalid input: `null` or a node outside the scene tree gives an error and 0. From another thread, nothing is sent if `root` was freed before the end of the frame.

### send_to_type
`int` **send_to_type**(type: `String`, notification: `int`, nodes_per_frame: `int` = 0)

As [send_to_all](#send_to_all), but only nodes of `type` and of everything that extends it. `type` is an engine class, a `class_name`, a C# class with `[GlobalClass]` or the path of a script, as in `Node.find_children()`.

On invalid input: an empty or unknown `type` gives an error and 0.

## Decisions

| Question | Decision | Example |
|---|---|---|
| Why is `what` an `int` and not an enum? | One number means different things in different classes, and games and addons add names at run time. An enum would also break existing `_Notification(int what)` code. (decided by me, 2026-12-20) | 41 is `NOTIFICATION_MOUSE_ENTER` in `Control` and `NOTIFICATION_ENTER_WORLD` in `Node3D`. |
| Why do the methods take the number and not the name? | It stands in a variable. The script editor completes it, and a typo is an error while writing. (decided by the agent, 2026-12-20) | `send_to_all(VillageNotifications.NIGHT)` |
| Is the same name twice an error? | No, it is the way to find the number again. (decided by the agent, 2026-12-20) | Lamp and shop both register `village/night`. |
| Why four methods and not one with a target? | Each takes exactly what it needs, and completion lists them together. (decided by the agent, 2026-12-20) | `send_to_group(&"shops", NIGHT)` |
| Why does the target come first? | As in `notify_group(group, notification)`. (decided by the agent, 2026-12-20) | `send_to_type("Animal", NIGHT)` |
| May I send `NOTIFICATION_READY` or another number of Godot? | No, that is an error. `propagate_notification()` does it. (decided by the agent, 2026-12-20) | `propagate_notification(NOTIFICATION_TRANSLATION_CHANGED)` |
| What if day comes while night is still being spread? | Each node hears night first and then day. (decided by the agent, 2026-12-20) | No lamp stays on. |
| Why not `NotificationServer`? | That sounds like messages of the phone or on the screen. This one is about nodes. (decided by the agent, 2026-12-20) | The device gets its own feature, [#1115](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1115). |
| Can I take a name back? | No. A script could still hold the number. (decided by the agent, 2026-12-20) | Names cost next to nothing. |

## Example
**GDScript**
```gdscript
# village_notifications.gd
class_name VillageNotifications

static var NIGHT := SceneNotificationServer.register_notification(&"village/night")
```

```gdscript
# lamp.gd
extends PointLight2D

func _notification(what: int) -> void:
	if what == VillageNotifications.NIGHT:
		enabled = true
```

```gdscript
# sky.gd
func sunset() -> void:
	SceneNotificationServer.send_to_all(VillageNotifications.NIGHT)
```

**C#**
```csharp
// VillageNotifications.cs
using Godot;

public static class VillageNotifications
{
    public static readonly int Night = SceneNotificationServer.RegisterNotification(name: "village/night");
}
```

```csharp
// Lamp.cs
using Godot;

public partial class Lamp : PointLight2D
{
    public override void _Notification(int what)
    {
        if (what == VillageNotifications.Night)
            Enabled = true;
    }
}
```

```csharp
// Sky.cs
public void Sunset()
{
    SceneNotificationServer.SendToAll(notification: VillageNotifications.Night);
}
```
## Guides

- [Scene-Notifications](Scene-Notifications)
