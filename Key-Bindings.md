# Key bindings

`KeyBindingSettingsServer` (domain `key_bindings`) lets players rebind the `InputMap` actions of your game. It stores keys, mouse buttons and joypad inputs per action in `user://settings/key_bindings.ini`, applies them at startup and gives back the project bindings on reset. A change applies at once and is saved at the end of the frame. It is a settings domain on the base of [Settings Servers](Settings-Servers).

<!-- toc -->
**Contents**

1\. [Quick start](#quick-start)<br>
2\. [Event text](#event-text)<br>
3\. [Key events and device ids](#key-events-and-device-ids)<br>
4\. [Behavior](#behavior)<br>
5\. [Platforms](#platforms)<br>
6\. [Limitations](#limitations)
<!-- /toc -->

## Quick start

An options menu: a button per action waits for the next input. If another action already uses it, the game asks the player (here: the old binding is cleared; `find_conflicts()` returns the actions so you can show a prompt, refuse or swap instead).

**GDScript**
```gdscript
extends Control

var waiting_action := &""
var waiting_slot := 0


func _ready():
	var jump := KeyBindingSettingsServer.get_binding(&"jump", KeyBinding.INPUT_DEVICE_KEYBOARD, 0)
	$JumpKey.text = KeyBindingSettingsServer.get_event_label(jump) if jump else "-"
	$JumpKey.pressed.connect(func(): waiting_action = &"jump"; waiting_slot = 0)
	$ResetAll.pressed.connect(KeyBindingSettingsServer.reset_all)


func _input(event):
	if waiting_action.is_empty() or not event.is_pressed():
		return
	var device := KeyBinding.get_event_device(event)
	if device == KeyBinding.INPUT_DEVICE_MAX:
		return # Mouse motion, touch, ...
	get_viewport().set_input_as_handled()
	for other in KeyBindingSettingsServer.find_conflicts(event, waiting_action):
		KeyBindingSettingsServer.clear_binding(other, device, 0) # Or refuse, or swap.
	KeyBindingSettingsServer.rebind(waiting_action, event, waiting_slot)
	$JumpKey.text = KeyBindingSettingsServer.get_event_label(event)
	waiting_action = &""
```

**C#**
```csharp
using Godot;

public partial class RebindMenu : Control
{
    private StringName _waitingAction = "";
    private int _waitingSlot = 0;

    public override void _Ready()
    {
        InputEvent jump = KeyBindingSettingsServer.GetBinding("jump", KeyBinding.InputDevice.Keyboard, 0);
        GetNode<Button>("JumpKey").Text = jump != null ? KeyBindingSettingsServer.GetEventLabel(jump) : "-";
        GetNode<Button>("JumpKey").Pressed += () => { _waitingAction = "jump"; _waitingSlot = 0; };
        GetNode<Button>("ResetAll").Pressed += KeyBindingSettingsServer.ResetAll;
    }

    public override void _Input(InputEvent @event)
    {
        if (_waitingAction.IsEmpty || !@event.IsPressed())
        {
            return;
        }
        KeyBinding.InputDevice device = KeyBinding.GetEventDevice(@event);
        if (device == KeyBinding.InputDevice.Max)
        {
            return;
        }
        GetViewport().SetInputAsHandled();
        foreach (string other in KeyBindingSettingsServer.FindConflicts(@event, _waitingAction))
        {
            KeyBindingSettingsServer.ClearBinding(other, device, 0);
        }
        KeyBindingSettingsServer.Rebind(_waitingAction, @event, _waitingSlot);
        GetNode<Button>("JumpKey").Text = KeyBindingSettingsServer.GetEventLabel(@event);
        _waitingAction = "";
    }
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/key_binding.hpp>
#include <godot_cpp/classes/key_binding_settings_server.hpp>

using namespace godot;

void RebindMenu::_input(const Ref<InputEvent> &p_event) {
	KeyBinding::InputDevice device = KeyBinding::get_event_device(p_event);
	if (waiting_action.is_empty() || !p_event->is_pressed() || device == KeyBinding::INPUT_DEVICE_MAX) {
		return;
	}
	KeyBindingSettingsServer *bindings = KeyBindingSettingsServer::get_singleton();
	for (const String &other : bindings->find_conflicts(p_event, waiting_action)) {
		bindings->clear_binding(other, device, 0);
	}
	bindings->rebind(waiting_action, p_event, waiting_slot);
	waiting_action = StringName();
}
```

In C#, the static class `KeyBindingSettingsServer` has the methods of this domain; the methods of `SettingsServer` (`Save()`, `Revert()`, `ValueChanged`, ...) are on `KeyBindingSettingsServer.Singleton`.

## Event text

Every event is stored as stable English text, so the file can be read and edited by hand and survives INI, JSON and CSV. `KeyBinding.event_to_text()` and `KeyBinding.text_to_event()` convert in both directions.

| Event | Text |
|---|---|
| key by keycode, physical keycode, key label | `Key:Ctrl+S`, `PhysicalKey:W`, `KeyLabel:Shift+A` |
| mouse button | `MouseButton:Left`, `MouseButton:Ctrl+WheelUp`, `MouseButton:Extra1` |
| joypad button | `JoypadButton:A`, `JoypadButton:LeftShoulder`, `JoypadButton:30` |
| joypad axis | `JoypadMotion:LeftX+`, `JoypadMotion:TriggerRight+`, `JoypadMotion:7-` |

Modifiers: `Ctrl`, `Alt`, `Shift`, `Meta`, `CmdOrCtrl` (Command on macOS, Ctrl elsewhere). With `settings/storage/format = ResourceTextSerializer.FORMAT_CSV` the file has one row per event: `action,device,slot,event,device_id,deadzone`.

## Key events and device ids

Since Godot 4.8 key events carry the keyboard device id (16). Events you build in code with `device = 0` do not match keyboard bindings; set `device = 16` or use the event from `_input()`.

## Behavior

- **Defaults:** the `InputMap` of the project settings at startup. `reset_action()` and `reset_all()` give them back. Built-in `ui_*` actions are only managed with `settings/key_bindings/include_builtin_actions`.
- **Slots:** per action and device (keyboard, mouse, gamepad), numbered from 0. `rebind()` takes the device from the event. A cleared slot stays cleared after a restart.
- **Keyboard layouts:** a pressed key is stored by its physical keycode, so WASD stays in place on AZERTY. `get_event_label()` shows the key of the current layout (`Z` for the physical `W` on AZERTY).
- **Joypads:** `rebind()` stores device `-1` (all pads), since pad ids change on reconnect. Set `KeyBinding.device_id` for local multiplayer.
- **Conflicts:** `rebind()` never changes other actions; `find_conflicts()` lists them, the game decides.
- **Game updates:** new project actions keep their project bindings; saved actions that the project no longer has are skipped with a warning. Touch, MIDI and other event types of an action are never touched.

## Platforms

| Platform | Notes |
|---|---|
| Windows, Linux, macOS | everything; labels follow the keyboard layout |
| Android, iOS | everything; labels of physical keys show the US key |
| Web | everything, single-threaded; the file lives in `user://` (IndexedDB, synced after the autosave); labels show the US key |

Applying touches only `InputMap`: a few dozen events, no threads, no allocations per frame.

## Limitations

- No remapping UI (the game builds it), no per-player profiles beyond `KeyBinding.device_id`.
- Mouse motion, touch gestures and MIDI can't be bound.
- Main thread only, like every settings server.

Classes: [KeyBindingSettingsServer](Class-KeyBindingSettingsServer), [KeyBinding](Class-KeyBinding), [KeyBindingList](Class-KeyBindingList), [SettingsServer](Class-SettingsServer).
Issue: #18
