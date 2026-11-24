# Key bindings

`KeyBindingSettingsServer` (domain `key_bindings`, a `ListSettingsServer`) lets players rebind the `InputMap` actions of your game: keys, mouse buttons and joypad inputs per action, in numbered slots per device. It applies to the `InputMap` (events and deadzones) in the startup phase and gives back the project bindings on reset. Touch, MIDI and other event types of an action are never touched.

<!-- toc -->
**Contents**

1\. [Quick start](#quick-start)<br>
2\. [Values](#values)<br>
3\. [Methods worth knowing](#methods-worth-knowing)<br>
4\. [Signals](#signals)<br>
5\. [Storage](#storage)<br>
6\. [Notes](#notes)<br>
7\. [UI binding](#ui-binding)
<!-- /toc -->

## Quick start

Read, change, apply and save through the server. `rebind()` takes the device from the event; slots are numbered per device from 0. In C#, the methods of `SettingsServer` go through `Singleton`.

**GDScript**
```gdscript
KeyBindingSettingsServer.apply_mode = SettingsServer.APPLY_MODE_MANUAL  # optional, default applies at once
var jump := KeyBindingSettingsServer.get_binding(&"jump", KeyBinding.INPUT_DEVICE_KEYBOARD, 0)  # read
print(KeyBindingSettingsServer.get_event_label(jump))                   # "Space"
var event := InputEventKey.new()
event.physical_keycode = KEY_F
KeyBindingSettingsServer.rebind(&"jump", event, 0)                      # change (pending)
KeyBindingSettingsServer.apply()                                        # push to InputMap
KeyBindingSettingsServer.save()                                         # write now (autosave does it too)
```

**C#**
```csharp
KeyBindingSettingsServer.Singleton.ApplyMode = SettingsServer.ApplyModeEnum.Manual;
InputEvent jump = KeyBindingSettingsServer.GetBinding("jump", KeyBinding.InputDevice.Keyboard, 0);
GD.Print(KeyBindingSettingsServer.GetEventLabel(jump));
var ev = new InputEventKey { PhysicalKeycode = Key.F };
KeyBindingSettingsServer.Rebind("jump", ev, 0);
KeyBindingSettingsServer.Singleton.Apply();
KeyBindingSettingsServer.Singleton.Save();
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/input_event_key.hpp>
#include <godot_cpp/classes/key_binding.hpp>
#include <godot_cpp/classes/key_binding_settings_server.hpp>
using namespace godot;

KeyBindingSettingsServer *bindings = KeyBindingSettingsServer::get_singleton();
bindings->set_apply_mode(SettingsServer::APPLY_MODE_MANUAL);
Ref<InputEvent> jump = bindings->get_binding("jump", KeyBinding::INPUT_DEVICE_KEYBOARD, 0);
Ref<InputEventKey> event;
event.instantiate();
event->set_physical_keycode(KEY_F);
bindings->rebind("jump", event, 0);
bindings->apply();
bindings->save();
```

## Values

The stored list is `KeyBindingList.bindings`: one `KeyBinding` row per slot of an action (an action without a binding has one empty row that carries its deadzone). The names below are the properties of a row.

| Name | Type | Default | Applied to | Restart | Unsupported on |
|---|---|---|---|---|---|
| `action` | `String` | - | key of the row: the `InputMap` action | no | - |
| `device` | `KeyBinding.InputDevice` | `0` (keyboard) | with `slot`, which slot the event fills (keyboard, mouse, gamepad) | no | - |
| `slot` | `int` | `0` | index within the device | no | - |
| `event` | `String` | `""` (cleared) | `InputMap.action_add_event()`; text form, see below | no | touch, mouse motion, MIDI cannot be bound |
| `device_id` | `int` | `-1` (all devices) | `InputEvent.device` of the event | no | - |
| `deadzone` | `float`, 0 to 1 | `0.2` | `InputMap.action_set_deadzone()` | no | - |


## Methods worth knowing

| Method | Use |
|---|---|
| `get_binding(action, device, slot)`, `get_events(action)`, `get_slot_count()` | read bindings |
| `rebind(action, event, slot)`, `clear_binding(action, device, slot)` | change a slot; `rebind()` never touches other actions |
| `find_conflicts(event, ignore_action)` | actions that already use the event, so the game can ask, refuse or swap |
| `get_event_label(event)` | short UI text such as `Ctrl+S` or `Joypad A` |
| `get/set_action_deadzone()`, `get_action_names()`, `has_action()` | deadzone and managed actions |
| `reset_action(action)`, `reset_all()` | give back the project bindings |
| `is_value_supported(name)`, `apply()`, `revert()`, `reset_to_defaults()`, `reset_value()`, `save()` | from `SettingsServer`; in C# through `Singleton` |


## Signals

The signals of `SettingsServer`; the domain adds none.

| Signal | When it fires | Typical use |
|---|---|---|
| `value_changed(name, value)` | a pending value changed (in manual mode before it is applied) | update the control of that value |
| `applied(names)` | values were pushed to the engine, also when a canceled confirmation restores the old ones | refresh dependent UI |
| `reset()` | after `reset_to_defaults()` | reload all controls |
| `loaded()` | `load()` finished, also without a file | fill the menu at startup |
| `saved()` | `save()` wrote the file | show a "saved" hint |
| `read_from_engine_finished()` | `read_from_engine()` finished | resync the menu with the engine |
| `restart_required(names)` | a restart-flagged value differs from the one the engine started with | show a restart hint |
| `confirmation_requested(timeout_sec)`, `confirmation_finished(kept)` | `apply_with_confirmation()` started or ended | countdown dialog with keep and revert |


## Storage

| | |
|---|---|
| File | `user://settings/key_bindings.ini` |
| Format | `settings/storage/format`: INI (default), JSON, CSV (one row per event: `action,device,slot,event,device_id,deadzone`) |
| Project defaults | the `InputMap` of the project settings at startup (`reset_all()` restores it) |
| Related project settings | `settings/key_bindings/include_builtin_actions` (manage the built-in `ui_*` actions too) |

Events are stored as stable English text, so the file survives INI, JSON and CSV and can be edited by hand. `KeyBinding.event_to_text()` and `KeyBinding.text_to_event()` convert in both directions.

| Event | Text |
|---|---|
| key by keycode, physical keycode, key label | `Key:Ctrl+S`, `PhysicalKey:W`, `KeyLabel:Shift+A` |
| mouse button | `MouseButton:Left`, `MouseButton:Ctrl+WheelUp`, `MouseButton:Extra1` |
| joypad button | `JoypadButton:A`, `JoypadButton:LeftShoulder`, `JoypadButton:30` |
| joypad axis | `JoypadMotion:LeftX+`, `JoypadMotion:TriggerRight+`, `JoypadMotion:7-` |

Modifiers: `Ctrl`, `Alt`, `Shift`, `Meta`, `CmdOrCtrl` (Command on macOS, Ctrl elsewhere).

<!-- storage: per-domain path pending #15 -->

Other project settings: `settings/storage/format` (INI by default), `settings/storage/autosave` (default `true`, saves at the end of the frame after a change). All settings of the base: [Settings-Servers](Settings-Servers#project-settings).

## Notes

- Pressed keys are stored by physical keycode, so WASD stays in place on AZERTY; `get_event_label()` shows the key of the current layout (on Android, iOS and the Web the label of a physical key shows the US key).
- Joypads: `rebind()` stores device id `-1` (all pads), since ids change on reconnect. Set `KeyBinding.device_id` for local multiplayer.
- Since Godot 4.8 key events carry the keyboard device id 16. Events built in code with `device = 0` do not match keyboard bindings; use the event from `_input()` or set `device = 16`.
- New project actions keep their project bindings after a game update; saved actions the project no longer has are skipped with a warning. A cleared slot stays cleared after a restart.
- Not covered: a remapping UI (the game builds it), per-player profiles beyond `device_id`.

## UI binding

A rebind button waits for the next `_input()` event, checks `KeyBinding.get_event_device(event)` and `find_conflicts()`, then calls `rebind()`. Menus with Apply and Cancel, confirmation dialogs and option lists: [Settings-Servers](Settings-Servers#apply-modes-and-the-options-menu).

Classes: [KeyBindingSettingsServer](Class-KeyBindingSettingsServer), [KeyBinding](Class-KeyBinding), [KeyBindingList](Class-KeyBindingList), [SettingsServer](Class-SettingsServer), [ListSettingsServer](Class-ListSettingsServer).
Issue: #18
