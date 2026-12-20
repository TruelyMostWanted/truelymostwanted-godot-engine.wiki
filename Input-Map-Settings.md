# Input Map Settings

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#18](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/18) [#172](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/172) [#191](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/191) [!131](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/131) [!175](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/175) [!179](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/179) and 2 more

The player's key, mouse and gamepad bindings, stored in `user://` and applied to the `InputMap` before the first scene runs. `InputMapSettingsServer` is the [settings server](Settings-Servers) for them; sensitivity, inversion and vibration are [Input Settings](Input-Settings).

A ready-made action menu: `InputActionOptionButton` in [Device Option Buttons](Device-Option-Buttons).

To follow along, open the folder `input-map-settings/` of the [test project](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/input-map-settings): `scenes/example_gd.tscn` (and `example_cs.tscn`) runs the snippets of this page in order, and `resources/` holds the example data (`default_bindings.tres`, `gamepad_axis_event.tres`, `interact_action.tres`, `jump_action.tres`, `player_actions.tres`, `settings_action.tres`, `settings_event_row.tres`, `settings_row.tres`).

<!-- toc -->
**Contents**

1\. [The input map](#the-input-map)<br>
2\. [Project settings](#project-settings)<br>
3\. [The settings resource](#the-settings-resource)<br>
4\. [The file](#the-file)<br>
5\. [Text form of an event](#text-form-of-an-event)<br>
6\. [Using the API](#using-the-api)<br>
7\. [A rebind button](#a-rebind-button)<br>
&emsp;7.1\. [Ask before taking a key away](#ask-before-taking-a-key-away)<br>
&emsp;7.2\. [Local co-op](#local-co-op)<br>
&emsp;7.3\. [Good to know](#good-to-know)<br>
8\. [Further](#further)
<!-- /toc -->

## The input map

Define your actions in **Project Settings > Input Map** as usual. The actions `jump`, `fire` and `interact` used on this page must exist there; the examples read them from the Input Map. These bindings are the defaults: a reset gives them back to the player.

![Project Settings, Input Map with the actions jump, fire and interact](images/Input-Map-Settings/ps-input-map.png)

The `InputMap` keeps its actions in two layers: **BuiltIn** for Godot's `ui_*` actions ("Show Built-in Actions") and **Custom** for yours. `InputMap.get_input_actions(layer)` returns a layer as an `InputActions` resource.

## Project settings

**Project Settings > Settings > General** sets the folder and the default format of all settings files (see [Settings Servers](Settings-Servers)). Under **Input Map**, **Save Mode** picks the actions the player may rebind: **Custom Only** (the default) or **All**, which adds the `ui_*` actions for menu navigation. **File Name** and **Override Format** give the bindings their own file name or format, for example CSV with one row per action.

![Project Settings, Settings > Input Map](images/Input-Map-Settings/ps-settings-input-map.png)

## The settings resource

The server keeps the player's bindings as an `InputActions` with one `InputAction` per action: its name, deadzone and events. A binding is addressed by action, device (keyboard, mouse or gamepad) and slot, the n-th event of that device, so a menu column "Keyboard 2" is slot 1.

To build such a resource by hand, for example `jump_action.tres` in the test project folder `input-map-settings/resources/`, create a new `InputAction`, pick `jump` in **Action** (it suggests the actions of the project's Input Map) and press **Read from Input Map** below the **InputAction** header of the inspector. It copies the deadzone and the events of that action from **Project Settings > Input Map** into the resource, as one undo step. After **Read from Input Map**, `jump_action.tres` has the deadzone 0.2 and the two events of the project's `jump` action:

![Inspector of jump_action.tres: the Read from Input Map button, Action jump, Deadzone 0.2 and Events with two entries](images/Input-Map-Settings/insp-input-action-jump.png)

Without an action name, or with a name the Input Map doesn't have, the editor shows a warning and changes nothing. **Events** is an ordinary typed array: add, remove and reorder events like in any other array.

A pressed key is stored by its physical position, so W stays on the same key with an AZERTY layout.

## The file

After the [API example](#using-the-api) below, `user://settings/input_map.ini` holds, for example, one block per action and one per event, with named fields (format version 3):

```ini
[root]
$type=InputMapSettingsActions
$format_version=1
metadata/settings_version=3
[root/actions/0]
action=jump
deadzone=0.2
layer=Custom
[root/actions/0/input_events/0]
device=Keyboard
input=W
modifiers=
key_mode=Physical
device_id=Any
[root/actions/0/input_events/1]
device=Gamepad
input=B
modifiers=
key_mode=Physical
device_id=Any
[root/actions/1]
action=fire
deadzone=0.2
layer=Custom
[root/actions/1/input_events/0]
device=Mouse
input=Left
modifiers=
key_mode=Physical
device_id=Any
[root/actions/1/input_events/1]
device=Gamepad
input=RightTrigger
modifiers=
key_mode=Physical
device_id=Any
```

Files written with the old type names `InputMapSettingsRows` and `InputMapSettings` (version 2) still load.

- `layer`: `Custom` or `BuiltIn` (the `ui_*` actions, only with **Save Mode** **All**).
- `device`: `Keyboard`, `Mouse`, `Gamepad`.
- `input`: the key, button or axis: `W`, `Colon`, `Plus`, `Left`, `WheelUp`, `A`, `LeftStickPress`, `LeftStickLeft`, `RightTrigger` (a gamepad axis has its direction in the name).
- `modifiers`: `Ctrl+Shift`, `CmdOrCtrl`, ... (keyboard and mouse only).
- `key_mode`: `Physical` (key position), `Label` (key code of the layout) or `Printed` (printed character); keyboard only.
- `device_id`: `Any` or the number of one gamepad.

JSON, YAML, TOML and XML nest the events the same way. CSV has one row per event:

```csv
action,index,device,input,modifiers,key_mode,device_id,deadzone
jump,0,Keyboard,W,,Physical,Any,0.2
jump,1,Gamepad,B,,Physical,Any,0.2
fire,0,Mouse,Left,,Physical,Any,0.2
fire,1,Keyboard,F,Ctrl+Shift,Physical,Any,0.2
fire,2,Gamepad,RightTrigger,,Physical,Any,0.2
```

Actions you add in a later update keep their project bindings; stored actions the project no longer has are skipped with a warning. Files of the older versions (one `bindings` text per action) are still read and written in the new form on the next save.

## Text form of an event

`InputAction.event_to_text()`, `InputAction.text_to_event()` and `InputMapSettingsServer.events_to_text()`/`text_to_events()` use one line per event:

```
[Device<N>:]<Type>:[<Modifiers>+]<Input>
```

- `Keyboard:W`: the key at the W position (physical, the usual choice).
- `KeyboardLabel:W` / `KeyboardPrinted:A`: the key with this code on the layout / that prints this character.
- `Keyboard:Ctrl+Shift+S`: modifiers in the order `CmdOrCtrl`, `Ctrl`, `Alt`, `Shift`, `Meta` (any order is read).
- `Keyboard:CmdOrCtrl+Z`: Command on macOS, Ctrl elsewhere.
- `Keyboard:Colon`, `Keyboard:Shift+Semicolon`, `Keyboard:Ctrl+Plus`: key names, never characters, so `:` and `+` stay separators.
- `Keyboard:Shift`: a modifier alone is the key itself.
- `Mouse:Ctrl+Left`, `Mouse:WheelUp`: a mouse button.
- `Gamepad:A`, `Gamepad:LeftShoulder`, `Gamepad:LeftStickPress`: a gamepad button, every pad (`A` is the bottom button).
- `GamepadAxis:LeftStickLeft`, `GamepadAxis:RightTrigger`: a stick direction or a trigger: `Left/Right/Up/Down` for `LeftStick` and `RightStick`, `LeftTrigger`, `RightTrigger`.
- `Device3:Gamepad:A`, `Device3:GamepadAxis:LeftStickLeft`: only gamepad 3.

Not valid: `Gamepad:Ctrl+A` (no modifiers on a gamepad), `Device:Gamepad:A`, `DeviceX:Gamepad:A`, `Keyboard:`, `Keyboard:Ctrl+`, `GamepadAxis:LeftStickX-`. The older names (`PhysicalKey:`, `Key:`, `MouseButton:`, `JoypadButton:`, `JoypadMotion:LeftX-`, the `@3` suffix) are still read; only the new names are written.

## Using the API

Each change reaches the `InputMap` at once and is saved at the end of the frame; with `apply_mode = APPLY_MODE_MANUAL`, changes wait for `apply()`. In C#, `Apply()`, `Save()` and `Load()` of the base class go through `Singleton`. The C++ examples use `call()`, because godot-cpp only has classes for this engine's own types if you regenerate `extension_api.json` with it; they are not compiled for this page.

**GDScript**
```gdscript
extends Node

func _ready() -> void:
	var input_map := InputMapSettingsServer

	# Set: binds an event to a slot of its device, applied to the InputMap at once.
	var w_key := InputEventKey.new()
	w_key.physical_keycode = KEY_W
	input_map.rebind(&"jump", w_key, 0)  # Keyboard slot 0: W instead of Space.
	input_map.rebind(&"jump", InputAction.text_to_event("Gamepad:B"), 0)  # The text form of an event.
	input_map.clear_event(&"interact", InputAction.INPUT_DEVICE_GAMEPAD, 0)

	# Get: the event of one slot, and a label for the UI.
	var event := input_map.get_event(&"jump", InputAction.INPUT_DEVICE_KEYBOARD, 0)
	print(input_map.get_event_label(event))  # W
	print(InputMap.action_has_event(&"jump", event))  # true

	# reset_action() gives one action the bindings of the project back.
	input_map.reset_action(&"fire")

	# In APPLY_MODE_MANUAL, changes wait for apply().
	input_map.apply()
	# Autosave writes the file at the end of the frame; save() writes it now.
	input_map.save()
	# load() reads the file into the pending values; apply() pushes them to the InputMap.
	input_map.load()
	input_map.apply()
```
**C#**
```csharp
using Godot;

public partial class InputMapOptions : Node
{
    public override void _Ready()
    {
        // Set: binds an event to a slot of its device, applied to the InputMap at once.
        var wKey = new InputEventKey { PhysicalKeycode = Key.W };
        InputMapSettingsServer.Rebind("jump", wKey, 0); // Keyboard slot 0: W instead of Space.
        InputMapSettingsServer.Rebind("jump", InputAction.TextToEvent("Gamepad:B"), 0); // The text form of an event.
        InputMapSettingsServer.ClearEvent("interact", InputAction.InputDevice.Gamepad, 0);

        // Get: the event of one slot, and a label for the UI.
        InputEvent ev = InputMapSettingsServer.GetEvent("jump", InputAction.InputDevice.Keyboard, 0);
        GD.Print(InputMapSettingsServer.GetEventLabel(ev)); // W
        GD.Print(InputMap.ActionHasEvent("jump", ev)); // True

        // ResetAction() gives one action the bindings of the project back.
        InputMapSettingsServer.ResetAction("fire");

        // Methods of the base class SettingsServer go through Singleton.
        // In APPLY_MODE_MANUAL, changes wait for Apply().
        InputMapSettingsServer.Singleton.Apply();
        // Autosave writes the file at the end of the frame; Save() writes it now.
        InputMapSettingsServer.Singleton.Save();
        // Load() reads the file into the pending values; Apply() pushes them to the InputMap.
        InputMapSettingsServer.Singleton.Load();
        InputMapSettingsServer.Singleton.Apply();
    }
}
```
**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/engine.hpp>
#include <godot_cpp/classes/input_event_key.hpp>
#include <godot_cpp/classes/input_map.hpp>
#include <godot_cpp/classes/node.hpp>
#include <godot_cpp/variant/utility_functions.hpp>

using namespace godot;

class InputMapOptions : public Node {
	GDCLASS(InputMapOptions, Node)

protected:
	static void _bind_methods() {}

public:
	void _ready() override {
		Object *input_map = Engine::get_singleton()->get_singleton("InputMapSettingsServer");
		const int KEYBOARD = 0, GAMEPAD = 2; // InputAction::INPUT_DEVICE_KEYBOARD, INPUT_DEVICE_GAMEPAD

		// Set: binds an event to a slot of its device, applied to the InputMap at once.
		Ref<InputEventKey> w_key;
		w_key.instantiate();
		w_key->set_physical_keycode(KEY_W);
		input_map->call("rebind", StringName("jump"), w_key, 0); // Keyboard slot 0: W instead of Space.
		Array pad_b = input_map->call("text_to_events", "Gamepad:B"); // The text form of an event.
		input_map->call("rebind", StringName("jump"), pad_b[0], 0);
		input_map->call("clear_event", StringName("interact"), GAMEPAD, 0);

		// Get: the event of one slot, and a label for the UI.
		Ref<InputEvent> event = input_map->call("get_event", StringName("jump"), KEYBOARD, 0);
		String label = input_map->call("get_event_label", event);
		UtilityFunctions::print(label, " ", InputMap::get_singleton()->action_has_event("jump", event)); // W true

		// reset_action() gives one action the bindings of the project back.
		input_map->call("reset_action", StringName("fire"));

		// In APPLY_MODE_MANUAL, changes wait for apply().
		input_map->call("apply");
		// Autosave writes the file at the end of the frame; save() writes it now.
		input_map->call("save");
		// load() reads the file into the pending values; apply() pushes them to the InputMap.
		input_map->call("load");
		input_map->call("apply");
	}
};
```
Output:

```text
W
true
```

## A rebind button

The button shows one binding of an action, for example the "Keyboard 1" column of the jump row. Clicked, it shows "Press a key...", and the next key, mouse button, joypad button or stick move becomes the new binding. An [InputActionRebinder](Class-InputActionRebinder) does the work:

- It ignores what is not meant as a binding: mouse motion, released keys, key repeat (echo), small stick moves and a modifier key on its own. **Ctrl** followed by **S** gives `Ctrl+S`; **Shift** pressed and released alone gives `Shift`.
- It stores the input like the settings file does (`Keyboard:Ctrl+S`, `GamepadAxis:LeftStickUp`), so the binding the player sees is the binding that comes back after a restart.
- If another action already uses the input, `conflict_mode` decides: **swap** the two bindings (below), **ask** the player, **reject** and wait for another key, or **allow** both.
- It writes through `InputMapSettingsServer`. The server emits `action_events_changed(action)` for every action whose bindings changed, also for the other action of a swap, a reset or a loaded file. Every button listens to that signal, so the whole menu stays up to date.

There is no fixed cancel key, because Escape can be a binding too. The button cancels after five seconds without input.

1. Add a `Button` per action and column to your options menu.
2. Attach the script below.
3. Set **Action**, **Device Filter** and **Event Index** in the Inspector: "Keyboard 1" is `Keyboard Mouse` with index 0, "Keyboard 2" index 1, "Gamepad" is `Gamepad` with index 0.

**GDScript**
```gdscript
class_name RebindButton
extends Button

## The action this button rebinds and the column it shows.
@export var action: StringName = &"jump"
@export var device_filter := InputActionRebinder.DEVICE_KEYBOARD_MOUSE
@export var event_index := 0
## Seconds without input until the button gives up.
@export var timeout := 5.0

var rebinder := InputActionRebinder.new()
var _timer: SceneTreeTimer

func _ready() -> void:
	rebinder.device_filter = device_filter
	rebinder.conflict_mode = InputActionRebinder.CONFLICT_SWAP
	rebinder.started.connect(_on_started)
	rebinder.canceled.connect(_on_finished.unbind(2))
	rebinder.completed.connect(_on_finished.unbind(3))
	pressed.connect(func(): rebinder.begin(action, event_index))
	# Also fires for the other action of a swap, a reset and a loaded file.
	InputMapSettingsServer.action_events_changed.connect(_on_action_events_changed)
	_update_text()

func _input(event: InputEvent) -> void:
	# While the button waits, the input belongs to it: no other control or action sees it.
	if rebinder.update(event):
		get_viewport().set_input_as_handled()

func _on_started(_action: StringName, _index: int) -> void:
	text = "Press a key..."
	_timer = get_tree().create_timer(timeout)
	_timer.timeout.connect(_on_timeout.bind(_timer))

func _on_timeout(timer: SceneTreeTimer) -> void:
	if timer == _timer:
		rebinder.cancel()

func _on_finished() -> void:
	_timer = null
	_update_text()
	InputMapSettingsServer.save()

func _on_action_events_changed(changed: StringName) -> void:
	if changed == action and not rebinder.is_active():
		_update_text()

func _update_text() -> void:
	var event := _event_in_column()
	text = InputMapSettingsServer.get_event_label(event) if event else "-"

func _event_in_column() -> InputEvent:
	# The event_index-th event of the action in this column, counted like the rebinder counts.
	var index := 0
	for event in InputMapSettingsServer.get_events(action):
		var is_pad := InputAction.get_event_device(event) == InputAction.INPUT_DEVICE_GAMEPAD
		if device_filter == InputActionRebinder.DEVICE_KEYBOARD_MOUSE and is_pad:
			continue
		if device_filter == InputActionRebinder.DEVICE_GAMEPAD and not is_pad:
			continue
		if index == event_index:
			return event
		index += 1
	return null
```
**C#**

The enums of the rebinder are named like its properties, so C# calls them `DeviceFilterEnum` and `ConflictModeEnum`.

```csharp
using Godot;

[GlobalClass]
public partial class RebindButton : Button
{
    /// <summary>The action this button rebinds and the column it shows.</summary>
    [Export] public StringName Action { get; set; } = "jump";
    [Export] public InputActionRebinder.DeviceFilterEnum DeviceFilter { get; set; } = InputActionRebinder.DeviceFilterEnum.KeyboardMouse;
    [Export] public int EventIndex { get; set; }
    /// <summary>Seconds without input until the button gives up.</summary>
    [Export] public double Timeout { get; set; } = 5.0;

    private readonly InputActionRebinder _rebinder = new();
    private SceneTreeTimer _timer;

    public override void _Ready()
    {
        _rebinder.DeviceFilter = DeviceFilter;
        _rebinder.ConflictMode = InputActionRebinder.ConflictModeEnum.Swap;
        _rebinder.Started += OnStarted;
        _rebinder.Canceled += (action, index) => OnFinished();
        _rebinder.Completed += (action, index, @event) => OnFinished();
        Pressed += () => _rebinder.Begin(Action, EventIndex);
        // Also fires for the other action of a swap, a reset and a loaded file.
        InputMapSettingsServer.ActionEventsChanged += OnActionEventsChanged;
        UpdateText();
    }

    public override void _ExitTree()
    {
        InputMapSettingsServer.ActionEventsChanged -= OnActionEventsChanged;
    }

    public override void _Input(InputEvent @event)
    {
        // While the button waits, the input belongs to it: no other control or action sees it.
        if (_rebinder.Update(@event))
        {
            GetViewport().SetInputAsHandled();
        }
    }

    private void OnStarted(StringName action, long index)
    {
        Text = "Press a key...";
        SceneTreeTimer timer = GetTree().CreateTimer(Timeout);
        _timer = timer;
        timer.Timeout += () =>
        {
            if (_timer == timer)
            {
                _rebinder.Cancel();
            }
        };
    }

    private void OnFinished()
    {
        _timer = null;
        UpdateText();
        InputMapSettingsServer.Singleton.Save();
    }

    private void OnActionEventsChanged(StringName changed)
    {
        if (changed == Action && !_rebinder.IsActive())
        {
            UpdateText();
        }
    }

    private void UpdateText()
    {
        InputEvent ev = EventInColumn();
        Text = ev != null ? InputMapSettingsServer.GetEventLabel(ev) : "-";
    }

    private InputEvent EventInColumn()
    {
        // The EventIndex-th event of the action in this column, counted like the rebinder counts.
        int index = 0;
        foreach (InputEvent ev in InputMapSettingsServer.GetEvents(Action))
        {
            bool isPad = InputAction.GetEventDevice(ev) == InputAction.InputDevice.Gamepad;
            if (DeviceFilter == InputActionRebinder.DeviceFilterEnum.KeyboardMouse && isPad)
            {
                continue;
            }
            if (DeviceFilter == InputActionRebinder.DeviceFilterEnum.Gamepad && !isPad)
            {
                continue;
            }
            if (index == EventIndex)
            {
                return ev;
            }
            index++;
        }
        return null;
    }
}
```
**C++ (GDExtension)**

Register it with `GDREGISTER_RUNTIME_CLASS(RebindButton);`, so that it runs in the game and not in the editor. The engine classes of this fork are reached by name; the timeout is left out for brevity.

```cpp
#include <godot_cpp/classes/button.hpp>
#include <godot_cpp/classes/engine.hpp>
#include <godot_cpp/classes/input_event.hpp>
#include <godot_cpp/classes/ref_counted.hpp>
#include <godot_cpp/classes/viewport.hpp>
#include <godot_cpp/core/class_db.hpp>
#include <godot_cpp/variant/callable_method_pointer.hpp>

using namespace godot;

class RebindButton : public Button {
	GDCLASS(RebindButton, Button)

	// The action this button rebinds and the column it shows.
	StringName action = "jump";
	int device_filter = 1; // InputActionRebinder::DEVICE_KEYBOARD_MOUSE
	int event_index = 0;
	Object *input_map = nullptr;
	Ref<RefCounted> rebinder;

protected:
	static void _bind_methods() {
		ClassDB::bind_method(D_METHOD("set_action", "action"), &RebindButton::set_action);
		ClassDB::bind_method(D_METHOD("get_action"), &RebindButton::get_action);
		ADD_PROPERTY(PropertyInfo(Variant::STRING_NAME, "action"), "set_action", "get_action");
	}

public:
	void set_action(const StringName &p_action) { action = p_action; }
	StringName get_action() const { return action; }

	void _ready() override {
		input_map = Engine::get_singleton()->get_singleton("InputMapSettingsServer");
		rebinder = ClassDB::instantiate("InputActionRebinder");
		rebinder->set("device_filter", device_filter);
		rebinder->set("conflict_mode", 2); // CONFLICT_SWAP
		rebinder->connect("started", callable_mp(this, &RebindButton::on_started));
		rebinder->connect("canceled", callable_mp(this, &RebindButton::on_canceled));
		rebinder->connect("completed", callable_mp(this, &RebindButton::on_completed));
		connect("pressed", callable_mp(this, &RebindButton::on_pressed));
		// Also fires for the other action of a swap, a reset and a loaded file.
		input_map->connect("action_events_changed", callable_mp(this, &RebindButton::on_action_events_changed));
		update_text();
	}

	void _input(const Ref<InputEvent> &p_event) override {
		// While the button waits, the input belongs to it: no other control or action sees it.
		if (bool(rebinder->call("update", p_event))) {
			get_viewport()->set_input_as_handled();
		}
	}

	void on_pressed() { rebinder->call("begin", action, event_index); }
	void on_started(const StringName &p_action, int p_index) { set_text("Press a key..."); }
	void on_canceled(const StringName &p_action, int p_index) { update_text(); }
	void on_completed(const StringName &p_action, int p_index, const Ref<InputEvent> &p_event) {
		update_text();
		input_map->call("save");
	}

	void on_action_events_changed(const StringName &p_changed) {
		if (p_changed == action && !bool(rebinder->call("is_active"))) {
			update_text();
		}
	}

	void update_text() {
		// The event_index-th event of the action in this column, counted like the rebinder counts.
		TypedArray<InputEvent> events = input_map->call("get_events", action);
		int index = 0;
		for (int i = 0; i < events.size(); i++) {
			Ref<InputEvent> event = events[i];
			bool is_pad = int(ClassDB::class_call_static("InputAction", "get_event_device", event)) == 2; // INPUT_DEVICE_GAMEPAD
			if ((device_filter == 1 && is_pad) || (device_filter == 2 && !is_pad)) {
				continue;
			}
			if (index++ == event_index) {
				set_text(String(input_map->call("get_event_label", event)));
				return;
			}
		}
		set_text("-");
	}
};
```

A **Reset** button calls `reset_all()` (or `reset_action()` for one row); the buttons update through `action_events_changed`.

### Ask before taking a key away

With `CONFLICT_ASK` (the default) the rebinder stops at a conflict and emits `conflict(source_action, source_event_index, dest_action, dest_event_index)`. Show a question, then call `resolve_conflict_swap()`, `resolve_conflict_allow()` or `cancel()`. `get_conflict_event()` gives the input for the text. Until then, `update()` takes no input. In the button above, replace `CONFLICT_SWAP` and connect:

**GDScript**
```gdscript
@onready var dialog: ConfirmationDialog = $"../SwapDialog"

func _ready() -> void:
	# ...as above, with rebinder.conflict_mode = InputActionRebinder.CONFLICT_ASK
	rebinder.conflict.connect(_on_conflict)
	dialog.confirmed.connect(func(): rebinder.resolve_conflict_swap())
	dialog.canceled.connect(func(): rebinder.cancel())

func _on_conflict(_source: StringName, _source_index: int, other: StringName, _other_index: int) -> void:
	var key := InputMapSettingsServer.get_event_label(rebinder.get_conflict_event())
	dialog.dialog_text = "%s is already used by %s. Swap the two?" % [key, other]
	dialog.popup_centered()
```
**C#**
```csharp
private ConfirmationDialog _dialog;

public override void _Ready()
{
    // ...as above, with _rebinder.ConflictMode = InputActionRebinder.ConflictModeEnum.Ask
    _dialog = GetNode<ConfirmationDialog>("../SwapDialog");
    _rebinder.Conflict += OnConflict;
    _dialog.Confirmed += () => _rebinder.ResolveConflictSwap();
    _dialog.Canceled += () => _rebinder.Cancel();
}

private void OnConflict(StringName source, long sourceIndex, StringName other, long otherIndex)
{
    string key = InputMapSettingsServer.GetEventLabel(_rebinder.GetConflictEvent());
    _dialog.DialogText = $"{key} is already used by {other}. Swap the two?";
    _dialog.PopupCentered();
}
```
**C++ (GDExtension)**
```cpp
// In _ready(), with rebinder->set("conflict_mode", 0); // CONFLICT_ASK
dialog = get_node<ConfirmationDialog>("../SwapDialog");
rebinder->connect("conflict", callable_mp(this, &RebindButton::on_conflict));
dialog->connect("confirmed", callable_mp(this, &RebindButton::on_swap_confirmed));
dialog->connect("canceled", callable_mp(this, &RebindButton::on_swap_canceled));

void on_conflict(const StringName &p_source, int p_source_index, const StringName &p_other, int p_other_index) {
	String key = input_map->call("get_event_label", rebinder->call("get_conflict_event"));
	dialog->set_text(vformat("%s is already used by %s. Swap the two?", key, p_other));
	dialog->popup_centered();
}
void on_swap_confirmed() { rebinder->call("resolve_conflict_swap"); }
void on_swap_canceled() { rebinder->call("cancel"); }
```

### Local co-op

Every rebinder is its own object, so each player's menu can wait at the same time. Give each one `device_filter = DEVICE_GAMEPAD` and the player's pad in `gamepad_device`; the binding itself is stored for every pad, because the id of a pad changes when it is reconnected.

### Good to know

- Built-in `ui_*` actions count as conflicts too (Space and Enter press focused buttons). List the ones you don't mind in `ignored_actions`. They can't be swapped while `save_mode` is `SAVE_MODE_CUSTOM_ONLY`; then a swap is refused like `CONFLICT_REJECT`.
- Web: keys the browser keeps (for example **Ctrl+W**, **F5**) never reach the game and can't be bound. Mobile: only gamepads and hardware keyboards give bindable input.

## Further

- [Settings Servers](Settings-Servers): [Apply and Cancel buttons](Settings-Servers#add-apply-and-cancel-buttons), [other file formats](Settings-Servers#choose-where-and-in-which-format-settings-are-stored), [failed loads](Settings-Servers#react-when-a-file-cant-be-loaded-or-saved).
- Class reference: [InputMapSettingsServer](Class-InputMapSettingsServer), [InputActionRebinder](Class-InputActionRebinder), [InputActions](Class-InputActions), [InputAction](Class-InputAction) (all text forms of events), [InputMap](Class-InputMap), [RecordSettingsServer](Class-RecordSettingsServer).
- [Input Settings](Input-Settings): sensitivity, inversion, deadzone, vibration, hold or toggle.
- Platforms: all. Key labels follow the keyboard layout on Windows, Linux and macOS; elsewhere they show the US key. Touch and MIDI events stay as the project defines them.

Issues: #18, #172, #191, #193
