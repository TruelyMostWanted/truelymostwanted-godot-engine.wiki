# InputSettings

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#19](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/19)

**Inherits:** [Settings](Class-Settings) < [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Settings resource of [InputSettingsServer](Class-InputSettingsServer): sensitivity, inversion, deadzone, vibration, toggle actions and the input options of the engine.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Property Descriptions](#property-descriptions)<br>
&emsp;3.1\. [allow_keyboard_for_current_player](#allow_keyboard_for_current_player)<br>
&emsp;3.2\. [emulate_mouse_from_touch](#emulate_mouse_from_touch)<br>
&emsp;3.3\. [emulate_touch_from_mouse](#emulate_touch_from_mouse)<br>
&emsp;3.4\. [first_player_device_id](#first_player_device_id)<br>
&emsp;3.5\. [gamepad_deadzone](#gamepad_deadzone)<br>
&emsp;3.6\. [gamepad_sensitivity](#gamepad_sensitivity)<br>
&emsp;3.7\. [gamepad_x_inverted](#gamepad_x_inverted)<br>
&emsp;3.8\. [gamepad_y_inverted](#gamepad_y_inverted)<br>
&emsp;3.9\. [keyboard_sensitivity](#keyboard_sensitivity)<br>
&emsp;3.10\. [keyboard_x_inverted](#keyboard_x_inverted)<br>
&emsp;3.11\. [keyboard_y_inverted](#keyboard_y_inverted)<br>
&emsp;3.12\. [mouse_confined](#mouse_confined)<br>
&emsp;3.13\. [mouse_sensitivity](#mouse_sensitivity)<br>
&emsp;3.14\. [mouse_smoothing](#mouse_smoothing)<br>
&emsp;3.15\. [mouse_x_inverted](#mouse_x_inverted)<br>
&emsp;3.16\. [mouse_y_inverted](#mouse_y_inverted)<br>
&emsp;3.17\. [toggle_actions](#toggle_actions)<br>
&emsp;3.18\. [use_accumulated_input](#use_accumulated_input)<br>
&emsp;3.19\. [vibration_enabled](#vibration_enabled)<br>
&emsp;3.20\. [vibration_strength](#vibration_strength)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description

The data of the settings domain `"input"`. [InputSettingsServer](Class-InputSettingsServer) keeps three copies of it (defaults, applied and pending values, see [`SettingsServer.get_settings()`](Class-SettingsServer#get_settings)) and stores it in `user://settings/input.ini`. Change the values through [InputSettingsServer](Class-InputSettingsServer) or [`SettingsServer.set_value()`](Class-SettingsServer#set_value), not on the resource, so that they are validated and applied.

Only `emulate_mouse_from_touch`, `emulate_touch_from_mouse` and `use_accumulated_input` reach the engine ([Input](https://docs.godotengine.org/en/stable/classes/class_input.html)). All other values are game-side values: the engine stores them, and the game applies them through the helpers of [InputSettingsServer](Class-InputSettingsServer), for example [`InputSettingsServer.apply_to_mouse_motion()`](Class-InputSettingsServer#apply_to_mouse_motion).

It can also be used as the project defaults of the domain: save an `InputSettings` as a `.tres` file and name it in the project setting `settings/input/defaults`.

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `bool` | [allow_keyboard_for_current_player](#allow_keyboard_for_current_player) | `true` |
| 0.1.0 | `bool` | [emulate_mouse_from_touch](#emulate_mouse_from_touch) | `true` |
| 0.1.0 | `bool` | [emulate_touch_from_mouse](#emulate_touch_from_mouse) | `false` |
| 0.1.0 | `int` | [first_player_device_id](#first_player_device_id) | `-1` |
| 0.1.0 | `float` | [gamepad_deadzone](#gamepad_deadzone) | `0.2` |
| 0.1.0 | `float` | [gamepad_sensitivity](#gamepad_sensitivity) | `1.0` |
| 0.1.0 | `bool` | [gamepad_x_inverted](#gamepad_x_inverted) | `false` |
| 0.1.0 | `bool` | [gamepad_y_inverted](#gamepad_y_inverted) | `false` |
| 0.1.0 | `float` | [keyboard_sensitivity](#keyboard_sensitivity) | `1.0` |
| 0.1.0 | `bool` | [keyboard_x_inverted](#keyboard_x_inverted) | `false` |
| 0.1.0 | `bool` | [keyboard_y_inverted](#keyboard_y_inverted) | `false` |
| 0.1.0 | `bool` | [mouse_confined](#mouse_confined) | `false` |
| 0.1.0 | `float` | [mouse_sensitivity](#mouse_sensitivity) | `1.0` |
| 0.1.0 | `float` | [mouse_smoothing](#mouse_smoothing) | `0.0` |
| 0.1.0 | `bool` | [mouse_x_inverted](#mouse_x_inverted) | `false` |
| 0.1.0 | `bool` | [mouse_y_inverted](#mouse_y_inverted) | `false` |
| 0.1.0 | `PackedStringArray` | [toggle_actions](#toggle_actions) | `PackedStringArray()` |
| 0.1.0 | `bool` | [use_accumulated_input](#use_accumulated_input) | `true` |
| 0.1.0 | `bool` | [vibration_enabled](#vibration_enabled) | `true` |
| 0.1.0 | `float` | [vibration_strength](#vibration_strength) | `1.0` |

## Property Descriptions

### allow_keyboard_for_current_player
`bool` **allow_keyboard_for_current_player** = `true`
- `void set_allow_keyboard_for_current_player(value: bool)`
- `bool is_keyboard_allowed_for_current_player()`

If `true`, keyboard, mouse and touch events belong to the first player (see [`InputSettingsServer.is_player_event()`](Class-InputSettingsServer#is_player_event)). Turn it off when the first player uses a gamepad and another player uses the keyboard.

### emulate_mouse_from_touch
`bool` **emulate_mouse_from_touch** = `true`
- `void set_emulate_mouse_from_touch(value: bool)`
- `bool is_emulating_mouse_from_touch()`

If `true`, touch events also send mouse events (see `Input.emulate_mouse_from_touch`). The default is the value the engine has when the domain starts, which comes from `ProjectSettings.input_devices/pointing/emulate_mouse_from_touch`.

### emulate_touch_from_mouse
`bool` **emulate_touch_from_mouse** = `false`
- `void set_emulate_touch_from_mouse(value: bool)`
- `bool is_emulating_touch_from_mouse()`

If `true`, mouse events also send touch events (see `Input.emulate_touch_from_mouse`). The default is the value the engine has when the domain starts, which comes from `ProjectSettings.input_devices/pointing/emulate_touch_from_mouse`.

### first_player_device_id
`int` **first_player_device_id** = `-1`
- `void set_first_player_device_id(value: int)`
- `int get_first_player_device_id()`

The joypad device of the first player (see `InputEvent.device`), or `-1` for any joypad. Used by [`InputSettingsServer.is_player_event()`](Class-InputSettingsServer#is_player_event).

### gamepad_deadzone
`float` **gamepad_deadzone** = `0.2`
- `void set_gamepad_deadzone(value: float)`
- `float get_gamepad_deadzone()`

The radial deadzone of the look stick, from `0.0` to `0.95`. Used by [`InputSettingsServer.apply_to_stick()`](Class-InputSettingsServer#apply_to_stick).

### gamepad_sensitivity
`float` **gamepad_sensitivity** = `1.0`
- `void set_gamepad_sensitivity(value: float)`
- `float get_gamepad_sensitivity()`

The factor for the look stick of a gamepad, from `0.01` to `10.0`.

### gamepad_x_inverted
`bool` **gamepad_x_inverted** = `false`
- `void set_gamepad_x_inverted(value: bool)`
- `bool is_gamepad_x_inverted()`

If `true`, the horizontal look axis of a gamepad is inverted.

### gamepad_y_inverted
`bool` **gamepad_y_inverted** = `false`
- `void set_gamepad_y_inverted(value: bool)`
- `bool is_gamepad_y_inverted()`

If `true`, the vertical look axis of a gamepad is inverted.

### keyboard_sensitivity
`float` **keyboard_sensitivity** = `1.0`
- `void set_keyboard_sensitivity(value: float)`
- `float get_keyboard_sensitivity()`

The factor for looking or turning with keys, from `0.01` to `10.0`.

### keyboard_x_inverted
`bool` **keyboard_x_inverted** = `false`
- `void set_keyboard_x_inverted(value: bool)`
- `bool is_keyboard_x_inverted()`

If `true`, the horizontal look axis of the keyboard is inverted.

### keyboard_y_inverted
`bool` **keyboard_y_inverted** = `false`
- `void set_keyboard_y_inverted(value: bool)`
- `bool is_keyboard_y_inverted()`

If `true`, the vertical look axis of the keyboard is inverted.

### mouse_confined
`bool` **mouse_confined** = `false`
- `void set_mouse_confined(value: bool)`
- `bool is_mouse_confined()`

If `true`, the cursor stays inside the window while it is visible (see [`InputSettingsServer.set_mouse_captured()`](Class-InputSettingsServer#set_mouse_captured)).

### mouse_sensitivity
`float` **mouse_sensitivity** = `1.0`
- `void set_mouse_sensitivity(value: float)`
- `float get_mouse_sensitivity()`

The factor for mouse motion, from `0.01` to `10.0`.

### mouse_smoothing
`float` **mouse_smoothing** = `0.0`
- `void set_mouse_smoothing(value: float)`
- `float get_mouse_smoothing()`

How much [`InputSettingsServer.apply_to_mouse_motion()`](Class-InputSettingsServer#apply_to_mouse_motion) blends a motion with the previous one, from `0.0` (off) to `0.95`.

### mouse_x_inverted
`bool` **mouse_x_inverted** = `false`
- `void set_mouse_x_inverted(value: bool)`
- `bool is_mouse_x_inverted()`

If `true`, the horizontal mouse axis is inverted.

### mouse_y_inverted
`bool` **mouse_y_inverted** = `false`
- `void set_mouse_y_inverted(value: bool)`
- `bool is_mouse_y_inverted()`

If `true`, the vertical mouse axis is inverted.

### toggle_actions
`PackedStringArray` **toggle_actions** = `PackedStringArray()`
- `void set_toggle_actions(value: PackedStringArray)`
- `PackedStringArray get_toggle_actions()`

The input actions that toggle instead of being held, for example `"crouch"`, `"sprint"` or `"aim"`. Empty names and duplicates are removed. Used by [`InputSettingsServer.is_action_active()`](Class-InputSettingsServer#is_action_active).

### use_accumulated_input
`bool` **use_accumulated_input** = `true`
- `void set_use_accumulated_input(value: bool)`
- `bool is_using_accumulated_input()`

If `true`, similar input events in one frame are merged (see `Input.use_accumulated_input`).

### vibration_enabled
`bool` **vibration_enabled** = `true`
- `void set_vibration_enabled(value: bool)`
- `bool is_vibration_enabled()`

If `false`, [`InputSettingsServer.vibrate()`](Class-InputSettingsServer#vibrate) does nothing.

### vibration_strength
`float` **vibration_strength** = `1.0`
- `void set_vibration_strength(value: float)`
- `float get_vibration_strength()`

The factor for the magnitudes passed to [`InputSettingsServer.vibrate()`](Class-InputSettingsServer#vibrate), from `0.0` to `1.0`.

## Example
**GDScript**

```gdscript
var applied: InputSettings = InputSettingsServer.get_applied_settings()
print("Mouse sensitivity: ", applied.mouse_sensitivity, ", invert Y: ", applied.mouse_y_inverted)
```

**C#**

```csharp
var applied = (InputSettings)InputSettingsServer.Singleton.GetAppliedSettings();
GD.Print("Mouse sensitivity: ", applied.MouseSensitivity, ", invert Y: ", applied.MouseYInverted);
```

**C++ (GDExtension)**

```cpp
#include <godot_cpp/classes/input_settings.hpp>
#include <godot_cpp/classes/input_settings_server.hpp>

Ref<InputSettings> applied = InputSettingsServer::get_singleton()->get_applied_settings();
UtilityFunctions::print("Mouse sensitivity: ", applied->get_mouse_sensitivity(), ", invert Y: ", applied->is_mouse_y_inverted());
```

## Guides

- [Guide: Input-Settings](Input-Settings)
- [Guide: Settings-Servers](Settings-Servers)

