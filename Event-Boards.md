# Event Boards

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#1239](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1239)

An event board is a set of colored pads that tell your game what happens, without knowing who reacts. This page builds one for a game master: a dragon with a roar and a text, and a storm that goes on and off. Every name is explained in [[Class-EventPad]], [[Class-NamedEvents]] and [[Class-NamedEvent]]. How events work is in [[Broadcast-Events]].

<!-- toc -->
**Contents**

1\. [When to use it](#when-to-use-it)<br>
2\. [Where you see it](#where-you-see-it)<br>
3\. [Data model and files](#data-model-and-files)<br>
4\. [Use it](#use-it)<br>
&emsp;4.1\. [1. Let somebody listen](#1-let-somebody-listen)<br>
&emsp;4.2\. [2. Add a pad](#2-add-a-pad)<br>
&emsp;4.3\. [3. Switch a storm on and off](#3-switch-a-storm-on-and-off)<br>
&emsp;4.4\. [4. Let only one be on](#4-let-only-one-be-on)<br>
&emsp;4.5\. [5. Use keys, fingers and MIDI](#5-use-keys-fingers-and-midi)<br>
&emsp;4.6\. [6. Ask which pad it was](#6-ask-which-pad-it-was)<br>
&emsp;4.7\. [7. Send the same events without a pad](#7-send-the-same-events-without-a-pad)<br>
&emsp;4.8\. [8. Press and switch from a script](#8-press-and-switch-from-a-script)<br>
&emsp;4.9\. [9. See what was sent](#9-see-what-was-sent)<br>
&emsp;4.10\. [When something goes wrong](#when-something-goes-wrong)<br>
&emsp;4.11\. [C++ (GDExtension)](#c-gdextension)<br>
5\. [Example](#example)<br>
6\. [Further](#further)<br>
7\. [Measurements](#measurements)
<!-- /toc -->

## When to use it

| You want | Take |
|---|---|
| A pad, and several objects react or nobody does | `EventPad` |
| A pad that calls one certain function | `CallablePad`, see [[Action-Boards]] |
| Pads that play sounds | `AudioStreamPad`, see [[Soundboards]] |
| An event that a designer picks, without a pad | `NamedEvent` in your own script |
| An event that your script knows | `EventServer.emit()` |

## Where you see it

![Sketch of an event board beside the game: before, after the dragon, and with a storm](images/Event-Boards/game-event-board.png)

<!-- chapter 3: screenshot images/Event-Boards/event-board.png -->

## Data model and files

- `dragon.tres` is a `NamedEvents` file: two events with their values. It is optional. Events that only one pad needs can stay in the scene.
- The scene holds the pads:
  - `EventBoard` (PanelContainer)
    - `Board` (GridContainer)
      - `Dragon`, `Storm`, `Calm`, `Battle` (EventPad)

## Use it

### 1. Let somebody listen

The spawner wants to know when a dragon appears. The value says how many. It does not have to know the board.

**GDScript**
```gdscript
# spawner.gd
extends Node2D

@export var dragon: PackedScene

func _ready() -> void:
	EventServer.add_listener(&"dragon/appears", _on_dragon_appears)

func _on_dragon_appears(sender: Object, event: StringName, payload: int) -> void:
	for i in payload:
		add_child(dragon.instantiate())
```

**C#**
```csharp
// Spawner.cs
using Godot;

public partial class Spawner : Node2D
{
    [Export] public PackedScene Dragon { get; set; }

    public override void _Ready()
    {
        var listener = Callable.From<GodotObject, StringName, int>(action: OnDragonAppears);
        EventServer.AddListener(@event: "dragon/appears", listener: listener);
    }

    private void OnDragonAppears(GodotObject sender, StringName eventName, int payload)
    {
        for (int i = 0; i < payload; i++)
        {
            AddChild(node: Dragon.Instantiate());
        }
    }
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/engine.hpp>
#include <godot_cpp/classes/node2d.hpp>
#include <godot_cpp/classes/packed_scene.hpp>

using namespace godot;

class Spawner : public Node2D {
	GDCLASS(Spawner, Node2D)

	Ref<PackedScene> dragon;

protected:
	static void _bind_methods() {
		ClassDB::bind_method(D_METHOD("set_dragon", "dragon"), &Spawner::set_dragon);
		ClassDB::bind_method(D_METHOD("get_dragon"), &Spawner::get_dragon);
		ADD_PROPERTY(PropertyInfo(Variant::OBJECT, "dragon", PROPERTY_HINT_RESOURCE_TYPE, "PackedScene"), "set_dragon", "get_dragon");
	}

public:
	void set_dragon(const Ref<PackedScene> &p_dragon) { dragon = p_dragon; }
	Ref<PackedScene> get_dragon() const { return dragon; }

	void _ready() override {
		Variant server = Engine::get_singleton()->call("get_singleton", "EventServer");
		server.call("add_listener", "dragon/appears", callable_mp(this, &Spawner::on_dragon_appears));
	}

	void on_dragon_appears(Object *sender, const StringName &event, int payload) {
		for (int i = 0; i < payload; i++) {
			add_child(dragon->instantiate());
		}
	}
};
```

The roar listens to the same event in its own script, and the text on the screen to `message/shown`.

Write the names into the project setting `application/events/declared_names` too. Then the inspector offers them, and the editor warns about a typo.

### 2. Add a pad

1. Add an `EventPad` to the scene. Write its text and pick a color.
2. Open the menu of "Events" and choose "New NamedEvents".
3. Add two elements, each a new `NamedEvent`.
4. Pick `dragon/appears` for the first. Click the pen beside "Payload", choose `int` and write 2.
5. Pick `message/shown` for the second, choose `String` and write "A dragon appears!".
6. Run the game and click on the pad. Dragons, roar and text come together.

![Sketch of the inspector: two events in a file, events for on and off, and the list of names](images/Event-Boards/inspector-event-pad.png)

To use the events on another board, choose "Save As..." in the menu of "Events" and name the file `dragon.tres`.

### 3. Switch a storm on and off

1. Turn on "Toggle Mode" of the pad.
2. Give "Events" the event `storm/started`.
3. Give "Events When Off" the event `storm/ended`.

The first press starts the storm, and the pad stays lit. The second ends it. Neither event needs a value.

### 4. Let only one be on

Calm and battle music should not play together. Give their pads the same `ButtonGroup` and turn on "Toggle Mode". Each one sends `music/changed` with its own text.

A press on "Battle" first switches "Calm" off, with its "Events When Off" if it has some. Then it sends `music/changed`. Another press on "Battle" sends nothing. If it should go off again, turn on "Allow Unpress" of the group.

"Calm" is on when the game starts, so turn on "Button Pressed" of its pad. It is lit and sends nothing: start your game with calm music.

### 5. Use keys, fingers and MIDI

Pads know them already. Set "Shortcut" for a key or a gamepad button, or "Midi Note" for a MIDI pad. [[Soundboards]] shows each step, also how the game opens MIDI and how pads share text and color in a file.

### 6. Ask which pad it was

The pad is the sender. This roar is louder for a harder MIDI hit:

**GDScript**
```gdscript
# roar.gd
extends AudioStreamPlayer

func _ready() -> void:
	EventServer.add_listener(&"dragon/appears", _on_dragon_appears)

func _on_dragon_appears(sender: Object, event: StringName, payload: int) -> void:
	var pad := sender as Pad
	volume_linear = pad.get_press_velocity() if pad else 1.0
	play()
```

**C#**
```csharp
// Roar.cs
using Godot;

public partial class Roar : AudioStreamPlayer
{
    public override void _Ready()
    {
        var listener = Callable.From<GodotObject, StringName, int>(action: OnDragonAppears);
        EventServer.AddListener(@event: "dragon/appears", listener: listener);
    }

    private void OnDragonAppears(GodotObject sender, StringName eventName, int payload)
    {
        VolumeLinear = sender is Pad pad ? pad.GetPressVelocity() : 1.0f;
        Play();
    }
}
```

**C++ (GDExtension)**
```cpp
// Roar extends AudioStreamPlayer and adds its listener in _ready(), as the spawner does.
void Roar::on_dragon_appears(Object *sender, const StringName &event, int payload) {
	const bool is_pad = sender && sender->is_class("Pad");
	set_volume_linear(is_pad ? (double)sender->call("get_press_velocity") : 1.0);
	play();
}
```

To hear only one pad, name it when you add the listener. Every other sender of `dragon/appears` is left out then:

**GDScript**
```gdscript
EventServer.add_listener(&"dragon/appears", _on_dragon_appears, dragon_pad)
```

**C#**
```csharp
EventServer.AddListener(@event: "dragon/appears", listener: listener, sender: dragonPad);
```

**C++ (GDExtension)**
```cpp
server.call("add_listener", "dragon/appears", callable_mp(this, &Spawner::on_dragon_appears), dragon_pad);
```

### 7. Send the same events without a pad

After five minutes, the dragon should come by itself. The file can do that, connected to a timer:

**GDScript**
```gdscript
@export var dragon: NamedEvents

func _ready() -> void:
	$Timer.timeout.connect(dragon.emit)
```

**C#**
```csharp
[Export] public NamedEvents Dragon { get; set; }

public override void _Ready()
{
    GetNode<Timer>(path: "Timer").Timeout += () => Dragon.Emit();
}
```

**C++ (GDExtension)**
```cpp
// Also needs <godot_cpp/classes/resource_loader.hpp> and <godot_cpp/classes/timer.hpp>.
// `dragon` is a member of type Ref<Resource>, so the file stays loaded.
void Encounter::_ready() {
	dragon = ResourceLoader::get_singleton()->load("res://events/dragon.tres");
	get_node<Timer>("Timer")->connect("timeout", Callable(dragon.ptr(), "emit"));
}
```

There is no sender then. In a script, `dragon.emit(self)` names one.

### 8. Press and switch from a script

`press()` presses a pad. When a saved game is loaded, the storm pad must be lit without sending anything:

**GDScript**
```gdscript
@export var storm: EventPad

func load_storm(is_on: bool) -> void:
	storm.set_pressed_no_signal(is_on)
```

**C#**
```csharp
[Export] public EventPad Storm { get; set; }

public void LoadStorm(bool isOn)
{
    Storm.SetPressedNoSignal(pressed: isOn);
}
```

**C++ (GDExtension)**
```cpp
// Also needs <godot_cpp/classes/button.hpp>.
void Encounter::load_storm(bool is_on) {
	get_node<Button>("Board/Storm")->set_pressed_no_signal(is_on);
}
```

`storm.button_pressed = true` switches it on with its events.

### 9. See what was sent

1. Run the game and open the tab "Events" of the debugger.
2. Press Record, then press a pad.
3. Each event stands there with the pad, its value and the number of listeners.

![Sketch of the debugger: the events of two pads, and the errors](images/Event-Boards/debugger-events.png)

### When something goes wrong

The game goes on in each case, and the other events of the pad still go out.

| What you see | Why |
|---|---|
| A yellow sign in the Scene dock | No events, an event without a name, a name that is not in the project's list, or "Events When Off" without "Toggle Mode". |
| Nothing happens, without an error | Nobody listens. The tab "Events" shows 0 listeners. Look for a typo, or for a listener that was freed. |
| A warning with "Did you mean" | The name is not in the project's list. |
| An error with the name of a function | This listener wants another type. Change the type of "Payload" or the one in the function. |
| The storm never ends | "Events When Off" is empty. |

![Sketch of the warnings in the Scene dock](images/Event-Boards/editor-warnings.png)

### C++ (GDExtension)

The C++ examples above reach `EventServer`, `NamedEvents` and the pads with `call()` and `connect()`. godot-cpp knows these classes by name only if you regenerate `extension_api.json` with this engine.

<!-- chapter 3: embed of the C++ example -->

## Example

The example project for this page is not published yet.

## Further

- Works on Windows, Linux, macOS, Android, iOS and the web, also without threads. MIDI does not work on iOS and Android.
- A list or a dictionary in "Payload" goes out as a copy. What a listener changes does not reach the file.
- A pad sends once per press. It cannot send for as long as it is held.
- Related: [[Broadcast-Events]], [[Action-Boards]], [[Soundboards]]
- Issue: [#1239](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1239)

## Measurements

| What | Expected | Measured |
|---|---|---|
| 100,000 presses of an `EventPad` with one event, against a `Button` whose script sends it | at most 1.2 times | 1.05 times (45.0 ms against 42.7 ms) |

Windows, without a window, medians.
