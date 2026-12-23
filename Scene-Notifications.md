# Scene Notifications

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#1116](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1116)

`SceneNotificationServer` tells the nodes you choose that something happened. They react in `_notification(what)`. On this page night falls in a village: lamps go on, shops close, animals lie down. Every name is explained in [[Class-SceneNotificationServer]].

<!-- toc -->
**Contents**

1\. [When to use it](#when-to-use-it)<br>
2\. [Where you see it](#where-you-see-it)<br>
3\. [Data model and files](#data-model-and-files)<br>
4\. [Use it](#use-it)<br>
&emsp;4.1\. [1. Name your notifications](#1-name-your-notifications)<br>
&emsp;4.2\. [2. React in the lamp](#2-react-in-the-lamp)<br>
&emsp;4.3\. [3. Tell everyone](#3-tell-everyone)<br>
&emsp;4.4\. [4. Tell only some of them](#4-tell-only-some-of-them)<br>
&emsp;4.5\. [5. Spread it over several frames](#5-spread-it-over-several-frames)<br>
&emsp;4.6\. [6. Build a lamp at night](#6-build-a-lamp-at-night)<br>
&emsp;4.7\. [7. Save it or send it to other players](#7-save-it-or-send-it-to-other-players)<br>
&emsp;4.8\. [8. Find the lamp that stays dark](#8-find-the-lamp-that-stays-dark)<br>
&emsp;4.9\. [When something goes wrong](#when-something-goes-wrong)<br>
&emsp;4.10\. [C++ (GDExtension)](#c-gdextension)<br>
5\. [Example](#example)<br>
6\. [Further](#further)<br>
7\. [Measurements](#measurements)
<!-- /toc -->

## When to use it

| Your game | Take |
|---|---|
| One object follows another one that it knows | A signal |
| You want to send a value, or the receivers sign up themselves | `EventServer`, see [[Broadcast-Events]] |
| You call one method in a small group | `call_group()` |
| Many nodes react to one moment, chosen by place, group or class | `SceneNotificationServer` |
| Thousands of nodes react, and the frame stutters | `SceneNotificationServer` with `nodes_per_frame` |

## Where you see it

At seven in the evening the village hears `village/night`:

![Sketch of the village by day, while night is being told and at night](images/Scene-Notifications/game-village.png)

The tab "Scene Notifications" of the debugger shows who was told:

![Sketch of the Scene Notifications tab: recording, still spreading, filtered, filter without a hit, too many and empty](images/Scene-Notifications/debugger-scene-notifications.png)

In the editor, while night is still being told:

![The Scene Notifications tab while night is being told: 140 of 301 nodes](images/Scene-Notifications/debugger-tab.png)

## Data model and files

- A notification has a name and a number. The number is given out while the game runs.
- Nothing is saved.
- The example needs these nodes. `Sky` gets `sky.gd` and `Lamp1` gets `lamp.gd` from below. `Bakery` reacts in its own script, in the same way as the lamp:
  - `Village` (Node2D)
    - `Sky` (Node2D)
      - `NightMusic` (AudioStreamPlayer)
    - `Market` (Node2D)
      - `Lamp1` (PointLight2D)
      - `Bakery` (StaticBody2D), in the group `shops`

## Use it

### 1. Name your notifications

Write one script for the whole game. Each name stands here once. The same name always gives the same number.

**GDScript**
```gdscript
# village_notifications.gd
class_name VillageNotifications

static var DAY := SceneNotificationServer.register_notification(&"village/day")
static var NIGHT := SceneNotificationServer.register_notification(&"village/night")
```

**C#**
```csharp
// VillageNotifications.cs
using Godot;

public static class VillageNotifications
{
    public static readonly int Day = SceneNotificationServer.RegisterNotification(name: "village/day");
    public static readonly int Night = SceneNotificationServer.RegisterNotification(name: "village/night");
}
```

**C++ (GDExtension)**
```cpp
// village_notifications.hpp
#include <godot_cpp/classes/engine.hpp>
#include <godot_cpp/variant/string_name.hpp>

using namespace godot;

struct VillageNotifications {
	static Object *server() { return Engine::get_singleton()->get_singleton("SceneNotificationServer"); }
	static int get(const StringName &name) { return server()->call("register_notification", name); }
	static int day() { static const int number = get("village/day"); return number; }
	static int night() { static const int number = get("village/night"); return number; }
};
```

Write an addon? Put its name in front, such as `weather/rain`. Then no other addon has the same name.

### 2. React in the lamp

**GDScript**
```gdscript
# lamp.gd
extends PointLight2D

func _notification(what: int) -> void:
	if what == VillageNotifications.NIGHT:
		enabled = true
	elif what == VillageNotifications.DAY:
		enabled = false
```

**C#**
```csharp
// Lamp.cs
using Godot;

public partial class Lamp : PointLight2D
{
    public override void _Notification(int what)
    {
        if (what == VillageNotifications.Night)
            Enabled = true;
        else if (what == VillageNotifications.Day)
            Enabled = false;
    }
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/point_light2d.hpp>

class Lamp : public PointLight2D {
	GDCLASS(Lamp, PointLight2D)

protected:
	static void _bind_methods() {}

	void _notification(int p_what) {
		if (p_what == VillageNotifications::night()) {
			set_enabled(true);
		} else if (p_what == VillageNotifications::day()) {
			set_enabled(false);
		}
	}
};
```

The lamp signs up nowhere. The number is not a constant, so use `if` in C# and C++, not `switch`.

### 3. Tell everyone

**GDScript**
```gdscript
# sky.gd
extends Node2D

func sunset() -> void:
	var told := SceneNotificationServer.send_to_all(VillageNotifications.NIGHT)
	print(told, " nodes know that it is night")
```

**C#**
```csharp
// Sky.cs
using Godot;

public partial class Sky : Node2D
{
    public void Sunset()
    {
        int told = SceneNotificationServer.SendToAll(notification: VillageNotifications.Night);
        GD.Print(told, " nodes know that it is night");
    }
}
```

**C++ (GDExtension)**
```cpp
void Sky::sunset() {
	int told = VillageNotifications::server()->call("send_to_all", VillageNotifications::night());
	UtilityFunctions::print(told, " nodes know that it is night");
}
```

Only nodes that have `_notification` count. A tree without a script is not among them.

![Sketch of the script editor: give out the numbers, send, react, and the parameters inside the brackets](images/Scene-Notifications/script-editor.png)

### 4. Tell only some of them

![Sketch of the scene dock four times: everyone, a subtree, a group and a type, with the nodes that are told](images/Scene-Notifications/scene-targets.png)

In a script on `Village`:

**GDScript**
```gdscript
SceneNotificationServer.send_to_subtree($Market, VillageNotifications.NIGHT)
SceneNotificationServer.send_to_group(&"shops", VillageNotifications.NIGHT)
SceneNotificationServer.send_to_type("Animal", VillageNotifications.NIGHT)
```

**C#**
```csharp
Node market = GetNode(path: "Market");
SceneNotificationServer.SendToSubtree(root: market, notification: VillageNotifications.Night);
SceneNotificationServer.SendToGroup(group: "shops", notification: VillageNotifications.Night);
SceneNotificationServer.SendToType(type: "Animal", notification: VillageNotifications.Night);
```

**C++ (GDExtension)**
```cpp
Object *server = VillageNotifications::server();
server->call("send_to_subtree", get_node<Node>("Market"), VillageNotifications::night());
server->call("send_to_group", "shops", VillageNotifications::night());
server->call("send_to_type", "Animal", VillageNotifications::night());
```

`Animal` is your own class with `class_name Animal`, in C# with `[GlobalClass]`. Cows and cats that extend it are told too. An engine class such as `"PointLight2D"` works as well. Of these, only nodes with `_notification` are told.

### 5. Spread it over several frames

5,000 lamps that all start an animation make the frame stutter. Tell 100 nodes per frame, and start the night music after the last one:

**GDScript**
```gdscript
# sky.gd
extends Node2D

func _ready() -> void:
	SceneNotificationServer.notification_sent.connect(_on_notification_sent)

func sunset() -> void:
	SceneNotificationServer.send_to_all(VillageNotifications.NIGHT, 100)

func _on_notification_sent(notification: int, node_count: int) -> void:
	if notification == VillageNotifications.NIGHT:
		$NightMusic.play()
```

**C#**
```csharp
// Sky.cs
using Godot;

public partial class Sky : Node2D
{
    public override void _Ready()
    {
        SceneNotificationServer.NotificationSent += OnNotificationSent;
    }

    public override void _ExitTree()
    {
        SceneNotificationServer.NotificationSent -= OnNotificationSent;
    }

    public void Sunset()
    {
        SceneNotificationServer.SendToAll(notification: VillageNotifications.Night, nodesPerFrame: 100);
    }

    private void OnNotificationSent(long notification, long nodeCount)
    {
        if (notification == VillageNotifications.Night)
            GetNode<AudioStreamPlayer>(path: "NightMusic").Play();
    }
}
```

**C++ (GDExtension)**
```cpp
// Also needs <godot_cpp/classes/audio_stream_player.hpp>.
void Sky::_ready() {
	VillageNotifications::server()->connect("notification_sent", callable_mp(this, &Sky::_on_notification_sent));
}

void Sky::sunset() {
	VillageNotifications::server()->call("send_to_all", VillageNotifications::night(), 100);
}

void Sky::_on_notification_sent(int p_notification, int p_node_count) {
	if (p_notification == VillageNotifications::night()) {
		get_node<AudioStreamPlayer>("NightMusic")->play();
	}
}
```

- Day comes while night is still being spread? Every lamp hears night first and then day. None stays on.
- A lamp that is freed before its turn is skipped.
- In a paused game it goes on. The animation of a paused lamp waits by itself.

### 6. Build a lamp at night

A new lamp missed the notification. Let it ask for the state, here from an autoload `World` with a variable `is_night`:

**GDScript**
```gdscript
# lamp.gd
func _ready() -> void:
	enabled = World.is_night
```

**C#**
```csharp
// Lamp.cs
public override void _Ready()
{
    Enabled = GetNode(path: "/root/World").Get(property: "is_night").AsBool();
}
```

**C++ (GDExtension)**
```cpp
void Lamp::_ready() {
	set_enabled(get_node<Node>("/root/World")->get("is_night"));
}
```

### 7. Save it or send it to other players

The number can be another one in the next run and on another computer. The name stays the same:

**GDScript**
```gdscript
var text := SceneNotificationServer.get_notification_name(VillageNotifications.NIGHT)  # village/night
var number := SceneNotificationServer.register_notification(text)  # the number in this run
```

**C#**
```csharp
StringName text = SceneNotificationServer.GetNotificationName(notification: VillageNotifications.Night);  // village/night
int number = SceneNotificationServer.RegisterNotification(name: text);  // the number in this run
```

**C++ (GDExtension)**
```cpp
StringName text = VillageNotifications::server()->call("get_notification_name", VillageNotifications::night()); // village/night
int number = VillageNotifications::server()->call("register_notification", text); // the number in this run
```

Does the name come from a file or another player? Ask `has_notification()` first, then an unknown name does not become a new one.

### 8. Find the lamp that stays dark

1. Run the game and open the tab "Scene Notifications" of the debugger.
2. Press Record.
3. Select the line and look for the lamp in the list of nodes.
4. Press Record again to stop. Clear empties the list.

| You see | It means |
|---|---|
| No line | It was never sent. |
| A grey line with 0 nodes | Nobody was there to tell. |
| The lamp is in the list | It was told. Look into its `_notification`. |
| The lamp is not in the list | It was not chosen, came too late or has no `_notification`. With more than 200 nodes, send to a smaller part to see them all. |

### When something goes wrong

The game goes on in each case.

| What you do | What happens |
|---|---|
| Send a number that you wrote by hand | An error, nothing is sent. |
| Misspell a class in `send_to_type()` | An error with the name. |
| Misspell a group | 0 nodes, without an error. The debugger shows a grey line. |
| Send to a node outside the scene tree | An error, nothing is sent. |
| Two nodes answer each other without end | An error after 64 notifications inside each other. |

![Sketch of the errors in the debugger: unknown number, unknown class, node outside the scene tree and endless loop](images/Scene-Notifications/debugger-errors.png)

### C++ (GDExtension)

The C++ examples above reach the server with `call()` and `connect()`. godot-cpp knows `SceneNotificationServer` by name only if you regenerate `extension_api.json` with this engine. Register `Lamp` and `Sky` in your extension like any other class.

The test project builds the `Lamp` above as a GDExtension: [`native/src`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/unit-test-projects/scene-notifications/native/src).

## Example

To follow along, open the folder `scene-notifications/` of the [test project](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/scene-notifications): `scenes/example_gd.tscn` (and `example_cs.tscn`) runs the snippets of this page in order. Its small village has no animals and spreads one node per frame.

## Further

- Works on Windows, Linux, macOS, Android, iOS and the web, also without threads.
- From a thread, the nodes are told on the main thread at the end of the frame.
- The number also works with `notify_group()` and `propagate_notification()`. These do not spread and are not in the list.
- With `propagate_notification()`, a node cannot call `add_child()` on itself in `_notification`. With `send_to_subtree()` it can.
- Related: [[Broadcast-Events]], [[Toasts]]
- Issue: [#1116](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1116)

## Measurements

Ryzen 9 9900X, Windows 11, editor build with C# (engine `30359015e`, 2026-12-23).

10,000 nodes with `_notification`, three runs:

| Case | Expected | Measured |
|---|---|---|
| At once, `send_to_subtree()` against `propagate_notification()` | at most 2 times as long | 2.3 to 2.4 ms against 2.3 to 2.4 ms, median ratio 1.02 to 1.09, highest 1.19 |
| Spread, 500 nodes per frame, after the first frame | under 1 ms per frame | median 0.24 to 0.25 ms, highest 0.42 ms |

The editor during a flood of sendings (about 16 million with few nodes each, 190,000 with 200 paths each), mean time per editor frame, three runs. There is no fixed limit: the editor has to stay usable and to tell what it left out.

| Sendings | Tab | Record off (last run) | Record on |
|---|---|---|---|
| Few nodes each | hidden | 0.74 ms | 0.77 ms |
| Few nodes each | visible | 0.74 ms | 0.88 to 0.89 ms |
| 200 paths each | hidden | 0.65 ms | 0.81 to 0.82 ms |
| 200 paths each | visible | 0.65 ms | 0.94 to 0.95 ms |

In the last run the slowest frame took 25 ms. The tab kept the last 1,000 sendings and told how many it left out. The editor took 27 MB (few nodes) and 72 MB (200 paths each) more memory, the same in every run.
