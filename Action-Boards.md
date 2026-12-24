# Action Boards

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#955](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/955)

An action board is a set of colored pads that call functions of your game, like a Stream Deck. This page builds one for an arena: start the next wave, give gold, and switch fog and weather. Every name is explained in [[Class-CallablePad]], [[Class-Pad]] and [[Class-NamedCalls]]. The functions by name come from the [[Callable-Server]].

<!-- toc -->
**Contents**

1\. [When to use it](#when-to-use-it)<br>
2\. [Where you see it](#where-you-see-it)<br>
3\. [Data model and files](#data-model-and-files)<br>
4\. [Use it](#use-it)<br>
&emsp;4.1\. [1. Give your functions a name](#1-give-your-functions-a-name)<br>
&emsp;4.2\. [2. Add a pad](#2-add-a-pad)<br>
&emsp;4.3\. [3. Switch fog on and off](#3-switch-fog-on-and-off)<br>
&emsp;4.4\. [4. Let only one be on](#4-let-only-one-be-on)<br>
&emsp;4.5\. [5. Use keys, fingers and MIDI](#5-use-keys-fingers-and-midi)<br>
&emsp;4.6\. [6. Ask who was pressed](#6-ask-who-was-pressed)<br>
&emsp;4.7\. [7. Build a board in a script](#7-build-a-board-in-a-script)<br>
&emsp;4.8\. [8. Press and switch from a script](#8-press-and-switch-from-a-script)<br>
&emsp;4.9\. [When something goes wrong](#when-something-goes-wrong)<br>
&emsp;4.10\. [C++ (GDExtension)](#c-gdextension)<br>
5\. [Example](#example)<br>
6\. [Further](#further)<br>
7\. [Measurements](#measurements)
<!-- /toc -->

## When to use it

| You want | Take |
|---|---|
| Colored pads that call functions, by mouse, finger, key, gamepad or MIDI | `CallablePad` |
| A plain button that calls functions | `CallableButton` |
| Pads that play sounds | `AudioStreamPad`, see [[Soundboards]] |
| A button that calls one function in the same scene | The signal `pressed` |

## Where you see it

![Screenshot of the example board in a game: at the start with sun lit, and with fog and rain on](images/Action-Boards/action-board.png)

The sixth pad, "Big wave", is made by the script of step 7.

## Data model and files

- `next_wave.tres` is a `NamedCalls` file: two calls with their values. It is optional. Calls that only one pad needs can stay in the scene.
- The scene holds the pads:
  - `ActionBoard` (PanelContainer)
    - `Board` (GridContainer)
      - `NextWave`, `Gold`, `Fog`, `Sun`, `Rain` (CallablePad)

## Use it

### 1. Give your functions a name

The game tells the `CallableServer` which function has which name. The board does not have to know the arena.

**GDScript**
```gdscript
# arena.gd
extends Node

func _ready() -> void:
	CallableServer.register_callable(&"arena/heal_all", heal_all)
	CallableServer.register_callable(&"arena/start_wave", start_wave)

func heal_all() -> void:
	get_tree().call_group(&"players", &"heal")

func start_wave(enemies: int) -> void:
	print("Wave with ", enemies, " enemies")
```

**C#**
```csharp
// Arena.cs
using Godot;

public partial class Arena : Node
{
    public override void _Ready()
    {
        CallableServer.RegisterCallable(name: "arena/heal_all", callable: Callable.From(action: HealAll));
        CallableServer.RegisterCallable(name: "arena/start_wave", callable: Callable.From<int>(action: StartWave));
    }

    private void HealAll()
    {
        GetTree().CallGroup(group: "players", method: "heal");
    }

    private void StartWave(int enemies)
    {
        GD.Print($"Wave with {enemies} enemies");
    }
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/engine.hpp>
#include <godot_cpp/classes/node.hpp>
#include <godot_cpp/classes/scene_tree.hpp>
#include <godot_cpp/variant/utility_functions.hpp>

using namespace godot;

class Arena : public Node {
	GDCLASS(Arena, Node)

protected:
	static void _bind_methods() {}

public:
	void _ready() override {
		Variant server = Engine::get_singleton()->call("get_singleton", "CallableServer");
		server.call("register_callable", "arena/heal_all", callable_mp(this, &Arena::heal_all));
		server.call("register_callable", "arena/start_wave", callable_mp(this, &Arena::start_wave));
	}

	void heal_all() {
		get_tree()->call_group("players", "heal");
	}

	void start_wave(int enemies) {
		UtilityFunctions::print("Wave with ", enemies, " enemies");
	}
};
```

When the arena is freed, its names are gone by themselves.

Write the names into the project setting `application/callables/declared_names` too. Then the inspector offers them, and the editor warns about a typo.

### 2. Add a pad

1. Add a `CallablePad` to the scene. Write its text and pick a color.
2. Open the menu of "Calls" and choose "New NamedCalls".
3. Add two elements, each a new `NamedCall`.
4. Pick `arena/heal_all` for the first. Pick `arena/start_wave` for the second, and add the number 2 to its "Arguments".
5. Run the game and click on the pad. Both functions run, from top to bottom.

![Sketch of the inspector: two calls in a file, calls for on and off, and the list of names](images/Action-Boards/inspector-callable-pad.png)

To use the calls on another board, choose "Save As..." in the menu of "Calls" and name the file `next_wave.tres`.

### 3. Switch fog on and off

1. Turn on "Toggle Mode" of the pad.
2. Give "Calls" the call `weather/set_fog` with the value `true`.
3. Give "Calls When Off" the same call with `false`.

The first press turns the fog on, and the pad stays lit. The second turns it off.

### 4. Let only one be on

Sun and rain should not be on together. Give their pads the same `ButtonGroup` and turn on "Toggle Mode". Each one calls `weather/set` with its own text.

A press on "Rain" first switches "Sun" off, with its "Calls When Off" if it has some. Then it calls `weather/set` with "rain". Another press on "Rain" does nothing. If it should go off again, turn on "Allow Unpress" of the group.

"Sun" is on when the game starts, so turn on "Button Pressed" of its pad. It is lit and calls nothing: start your game with sun.

### 5. Use keys, fingers and MIDI

Pads know them already. Set "Shortcut" for a key or a gamepad button, or "Midi Note" for a MIDI pad. Several fingers press several pads. [[Soundboards]] shows each step, also how the game opens MIDI.

To use the same pad on several boards, put its text, color and key into a [[Class-PadConfig]]. The calls always stay on the pad.

### 6. Ask who was pressed

Turn on "Append Source" of a call, and the function gets the pad as its last value. This one makes a bigger wave for a harder MIDI hit:

**GDScript**
```gdscript
func start_wave(enemies: int, source: Object) -> void:
	var pad := source as Pad
	if pad:
		enemies = ceili(enemies * pad.get_press_velocity())
	print("Wave with ", enemies, " enemies")
```

**C#**
```csharp
private void StartWave(int enemies, GodotObject source)
{
    if (source is Pad pad)
    {
        enemies = Mathf.CeilToInt(s: enemies * pad.GetPressVelocity());
    }
    GD.Print($"Wave with {enemies} enemies");
}
```

**C++ (GDExtension)**
```cpp
void Arena::start_wave(int enemies, Object *source) {
	if (source && source->is_class("Pad")) {
		enemies = Math::ceil(enemies * (double)source->call("get_press_velocity"));
	}
	UtilityFunctions::print("Wave with ", enemies, " enemies");
}
```

Mouse, finger and key count as a full hit.

### 7. Build a board in a script

This board makes one pad per file:

**GDScript**
```gdscript
# board.gd
extends GridContainer

@export var actions: Dictionary[String, NamedCalls]

func _ready() -> void:
	for title in actions:
		var pad := CallablePad.new()
		pad.text = title
		pad.color = Color.from_hsv(randf(), 0.7, 0.9)
		pad.calls = actions[title]
		add_child(pad)
```

**C#**
```csharp
// Board.cs
using Godot;

public partial class Board : GridContainer
{
    [Export] public Godot.Collections.Dictionary<string, NamedCalls> Actions { get; set; } = new();

    public override void _Ready()
    {
        foreach ((string title, NamedCalls calls) in Actions)
        {
            AddChild(node: new CallablePad
            {
                Text = title,
                Color = Color.FromHsv(hue: GD.Randf(), saturation: 0.7f, value: 0.9f),
                Calls = calls,
            });
        }
    }
}
```

**C++ (GDExtension)**
```cpp
// Also needs <godot_cpp/classes/button.hpp> and <godot_cpp/classes/class_db_singleton.hpp>.
void Board::_ready() {
	const Array titles = actions.keys();
	for (int i = 0; i < titles.size(); i++) {
		Button *pad = Object::cast_to<Button>(ClassDBSingleton::get_singleton()->instantiate("CallablePad"));
		pad->set_text(titles[i]);
		pad->set("color", Color::from_hsv(UtilityFunctions::randf(), 0.7, 0.9));
		pad->set("calls", actions[titles[i]]);
		add_child(pad);
	}
}
```

### 8. Press and switch from a script

A bell in the arena starts the wave too. When a saved game is loaded, the fog pad must be lit without calling anything:

**GDScript**
```gdscript
@export var next_wave: CallablePad
@export var fog: CallablePad

func _on_bell_rang() -> void:
	next_wave.press()

func load_fog(is_on: bool) -> void:
	fog.set_pressed_no_signal(is_on)
```

**C#**
```csharp
[Export] public CallablePad NextWave { get; set; }
[Export] public CallablePad Fog { get; set; }

private void OnBellRang()
{
    NextWave.Press();
}

public void LoadFog(bool isOn)
{
    Fog.SetPressedNoSignal(pressed: isOn);
}
```

**C++ (GDExtension)**
```cpp
void Arena::on_bell_rang() {
	get_node<Button>("Board/NextWave")->press();
}

void Arena::load_fog(bool is_on) {
	get_node<Button>("Board/Fog")->set_pressed_no_signal(is_on);
}
```

`fog.button_pressed = true` switches it on with its calls.

### When something goes wrong

The game goes on in each case, and the other calls of the pad still run.

| What you see | Why |
|---|---|
| A yellow sign in the Scene dock | No calls, a call without a name, a name that is not in the project's list, or "Calls When Off" without "Toggle Mode". |
| A warning with the name, only once | No function has this name, or its object was freed. Look for a typo. |
| An error with the name of the function | The call has too many, too few or wrong values. With "Append Source" on, there is one more. |
| Nothing at all | The pad has no calls, or the warning came earlier. |
| "Fog" turns on again instead of off | "Calls When Off" has the value `true` too. |

![Screenshot of the Scene dock: yellow signs at four of the five pads](images/Action-Boards/editor-warnings.png)

![Sketch of the messages in the debugger: no such function, wrong number, wrong type and no name](images/Action-Boards/debugger-messages.png)

### C++ (GDExtension)

The C++ examples above use `call()` and `set()` for `CallableServer` and `CallablePad`. godot-cpp knows these classes by name only if you regenerate `extension_api.json` with this engine. Register `Arena` and `Board` in your extension like any other class.

## Example

In GDScript and C#: [`minimal-test-projects/action-boards`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/action-boards). Its function for step 6 has a name of its own, `arena/start_big_wave`, so that "Next wave" stays as in step 1.

## Further

- Works on Windows, Linux, macOS, Android, iOS and the web, also without threads. MIDI does not work on iOS and Android.
- A pad acts once per press. It cannot act for as long as it is held.
- For testers only: leave the board out of the release with `OS.is_debug_build()`.
- Related: [[Callable-Server]], [[Soundboards]], [[Class-CallableButton]]
- Issue: [#955](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/955)

## Measurements

| What | Expected | Measured |
|---|---|---|
| 100,000 presses of a `CallablePad` with one call, against a `CallableButton` | at most 1.2 times | 0.89, 1.13, 1.11, 1.06 and 1.09 times |

Five runs without a window, Windows editor build of commit `9c5d9c9b8c`, AMD Ryzen 9 9900X, other programs running.
