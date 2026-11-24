# Input settings

`InputSettingsServer` (domain `input`) covers how input feels: sensitivity and axis inversion per device (keyboard, mouse, gamepad), gamepad deadzone, mouse smoothing, vibration, toggle-or-hold actions, first-player device and the input options of the engine. Three values are pushed to `Input` (`emulate_mouse_from_touch`, `emulate_touch_from_mouse`, `use_accumulated_input`); the rest is read by helpers such as `get_look_vector()`, `apply_to_stick()` and `is_action_active()` that your game calls. Applied in `APPLY_PHASE_SERVERS`.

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

Read, change, apply and save through the server, then use the helpers in your input code. In C#, the methods of `SettingsServer` go through `Singleton`.

**GDScript**
```gdscript
InputSettingsServer.apply_mode = SettingsServer.APPLY_MODE_MANUAL  # optional, default applies at once
print(InputSettingsServer.get_sensitivity(InputSettingsServer.DEVICE_MOUSE))  # read
InputSettingsServer.set_sensitivity(InputSettingsServer.DEVICE_MOUSE, 1.5)    # change (pending)
InputSettingsServer.set_y_inverted(InputSettingsServer.DEVICE_MOUSE, true)
InputSettingsServer.apply()
InputSettingsServer.save()
# In the game: settings applied to raw input.
var look := InputSettingsServer.get_look_vector(event)
```

**C#**
```csharp
InputSettingsServer.Singleton.ApplyMode = SettingsServer.ApplyModeEnum.Manual;
GD.Print(InputSettingsServer.GetSensitivity(InputSettingsServer.Device.Mouse));
InputSettingsServer.SetSensitivity(InputSettingsServer.Device.Mouse, 1.5f);
InputSettingsServer.SetYInverted(InputSettingsServer.Device.Mouse, true);
InputSettingsServer.Singleton.Apply();
InputSettingsServer.Singleton.Save();
Vector2 look = InputSettingsServer.GetLookVector(@event);
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/input_settings_server.hpp>
using namespace godot;

InputSettingsServer *input = InputSettingsServer::get_singleton();
input->set_apply_mode(SettingsServer::APPLY_MODE_MANUAL);
input->set_sensitivity(InputSettingsServer::DEVICE_MOUSE, 1.5);
input->set_y_inverted(InputSettingsServer::DEVICE_MOUSE, true);
input->apply();
input->save();
Vector2 look = input->get_look_vector(p_event);
```

## Values

One record, `InputSettings`. `<device>` is `keyboard`, `mouse` or `gamepad`.

| Name | Type | Default | Applied to | Restart | Unsupported on |
|---|---|---|---|---|---|
| `<device>_sensitivity` | `float`, 0.01 to 10 | `1.0` | helpers (`apply_to_vector()`, `get_look_vector()`) | no | mouse values unused without a mouse |
| `<device>_x_inverted`, `<device>_y_inverted` | `bool` | `false` | helpers | no | - |
| `gamepad_deadzone` | `float`, 0 to 0.95 | `0.2` | `apply_to_stick()` | no | - |
| `mouse_smoothing` | `float`, 0 to 0.95 | `0.0` | `apply_to_mouse_motion()` | no | - |
| `vibration_enabled` | `bool` | `true` | `vibrate()` | no | where the OS has no rumble |
| `vibration_strength` | `float`, 0 to 1 | `1.0` | `vibrate()` | no | browser-dependent on the Web |
| `toggle_actions` | `PackedStringArray` | `[]` | `is_action_active()` | no | - |
| `first_player_device_id` | `int` | `-1` (any joypad) | `is_player_event()` | no | - |
| `allow_keyboard_for_current_player` | `bool` | `true` | `is_player_event()` | no | - |
| `mouse_confined` | `bool` | `false` | `set_mouse_captured(false)` shows the mouse confined | no | `MOUSE_MODE_CONFINED` not in browsers |
| `emulate_mouse_from_touch` | `bool` | project setting | `Input.emulate_mouse_from_touch` | no | - |
| `emulate_touch_from_mouse` | `bool` | project setting | `Input.emulate_touch_from_mouse` | no | - |
| `use_accumulated_input` | `bool` | `true` | `Input.use_accumulated_input` | no | - |


## Methods worth knowing

| Method | Use |
|---|---|
| `get_look_vector(event)` | mouse motion or right stick with all settings applied |
| `apply_to_mouse_motion(relative)`, `apply_to_stick(axis)`, `apply_to_vector(device, vector)` | the same steps for your own input code |
| `get/set_sensitivity(device)`, `is/set_x_inverted(device)`, `is/set_y_inverted(device)` | per device (`DEVICE_KEYBOARD`, `DEVICE_MOUSE`, `DEVICE_GAMEPAD`) |
| `is_action_active(action)`, `is_toggle_action()`, `reset_action_states()` | toggle or hold (call once per frame) |
| `vibrate(device, weak, strong, duration)` | rumble scaled by `vibration_strength` |
| `is_player_event(event)` | whether an event belongs to the first player |
| `set_mouse_captured(captured)` | capture the mouse in gameplay, show it (confined if set) in menus; not stored |
| `reset_mouse_smoothing()` | after a teleport or when the mouse is captured again |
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
| File | `user://settings/input.ini` |
| Format | one record: INI (default), JSON, XML or TOML, never CSV |
| Project defaults | `settings/defaults/input` (`InputSettings` `.tres`); the three `Input` options default to the project settings |

Only values that differ from the defaults are written, for example `mouse_y_inverted=true`.

<!-- storage: per-domain path pending #15 -->

Other project settings: `settings/storage/format` (INI by default), `settings/storage/autosave` (default `true`, saves at the end of the frame after a change). All settings of the base: [Settings-Servers](Settings-Servers#project-settings).

## Notes

- The values are not applied inside `Input`: a game that does not call the helpers sees raw input.
- Mouse mode is not stored, because games switch it all the time. On the Web, capturing the mouse needs a user gesture.
- Key bindings are a separate domain: [Key-Bindings](Key-Bindings).
- Not covered: per-player settings for local multiplayer beyond `first_player_device_id`.

## UI binding

Sliders and check boxes call the typed setters. Menus with Apply and Cancel, confirmation dialogs and option lists: [Settings-Servers](Settings-Servers#apply-modes-and-the-options-menu).

Classes: [InputSettingsServer](Class-InputSettingsServer), [InputSettings](Class-InputSettings), [SettingsServer](Class-SettingsServer).
Issue: #19
