# InputSettingsServer

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#19](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/19)

**Inherits:** [SettingsServer](Class-SettingsServer) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Settings server for input: sensitivity and inversion per device, deadzone, vibration, toggle actions and the input options of the engine.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Signals](#signals)<br>
&emsp;3.1\. [first_player_device_id_changed(device: `int`)](#first_player_device_id_changeddevice-int)<br>
&emsp;3.2\. [gamepad_deadzone_changed(deadzone: `float`)](#gamepad_deadzone_changeddeadzone-float)<br>
&emsp;3.3\. [gamepad_sensitivity_changed(sensitivity: `float`)](#gamepad_sensitivity_changedsensitivity-float)<br>
&emsp;3.4\. [gamepad_x_inverted_changed(inverted: `bool`)](#gamepad_x_inverted_changedinverted-bool)<br>
&emsp;3.5\. [gamepad_y_inverted_changed(inverted: `bool`)](#gamepad_y_inverted_changedinverted-bool)<br>
&emsp;3.6\. [keyboard_sensitivity_changed(sensitivity: `float`)](#keyboard_sensitivity_changedsensitivity-float)<br>
&emsp;3.7\. [keyboard_x_inverted_changed(inverted: `bool`)](#keyboard_x_inverted_changedinverted-bool)<br>
&emsp;3.8\. [keyboard_y_inverted_changed(inverted: `bool`)](#keyboard_y_inverted_changedinverted-bool)<br>
&emsp;3.9\. [mouse_sensitivity_changed(sensitivity: `float`)](#mouse_sensitivity_changedsensitivity-float)<br>
&emsp;3.10\. [mouse_smoothing_changed(smoothing: `float`)](#mouse_smoothing_changedsmoothing-float)<br>
&emsp;3.11\. [mouse_x_inverted_changed(inverted: `bool`)](#mouse_x_inverted_changedinverted-bool)<br>
&emsp;3.12\. [mouse_y_inverted_changed(inverted: `bool`)](#mouse_y_inverted_changedinverted-bool)<br>
&emsp;3.13\. [toggle_actions_changed(actions: `PackedStringArray`)](#toggle_actions_changedactions-packedstringarray)<br>
&emsp;3.14\. [vibration_enabled_changed(enabled: `bool`)](#vibration_enabled_changedenabled-bool)<br>
&emsp;3.15\. [vibration_strength_changed(strength: `float`)](#vibration_strength_changedstrength-float)<br>
4\. [Enumerations](#enumerations)<br>
&emsp;4.1\. [enum Device](#enum-device)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [apply_to_mouse_motion](#apply_to_mouse_motion)<br>
&emsp;5.2\. [apply_to_stick](#apply_to_stick)<br>
&emsp;5.3\. [apply_to_direction](#apply_to_direction)<br>
&emsp;5.4\. [get_first_player_device_id](#get_first_player_device_id)<br>
&emsp;5.5\. [get_gamepad_deadzone](#get_gamepad_deadzone)<br>
&emsp;5.6\. [get_look_direction](#get_look_direction)<br>
&emsp;5.7\. [get_mouse_smoothing](#get_mouse_smoothing)<br>
&emsp;5.8\. [get_sensitivity](#get_sensitivity)<br>
&emsp;5.9\. [get_toggle_actions](#get_toggle_actions)<br>
&emsp;5.10\. [get_vibration_strength](#get_vibration_strength)<br>
&emsp;5.11\. [is_action_active](#is_action_active)<br>
&emsp;5.12\. [is_emulating_mouse_from_touch](#is_emulating_mouse_from_touch)<br>
&emsp;5.13\. [is_emulating_touch_from_mouse](#is_emulating_touch_from_mouse)<br>
&emsp;5.14\. [is_keyboard_allowed_for_current_player](#is_keyboard_allowed_for_current_player)<br>
&emsp;5.15\. [is_mouse_confined](#is_mouse_confined)<br>
&emsp;5.16\. [is_player_event](#is_player_event)<br>
&emsp;5.17\. [is_toggle_action](#is_toggle_action)<br>
&emsp;5.18\. [is_using_accumulated_input](#is_using_accumulated_input)<br>
&emsp;5.19\. [is_vibration_enabled](#is_vibration_enabled)<br>
&emsp;5.20\. [is_x_inverted](#is_x_inverted)<br>
&emsp;5.21\. [is_y_inverted](#is_y_inverted)<br>
&emsp;5.22\. [reset_action_states](#reset_action_states)<br>
&emsp;5.23\. [reset_mouse_smoothing](#reset_mouse_smoothing)<br>
&emsp;5.24\. [set_allow_keyboard_for_current_player](#set_allow_keyboard_for_current_player)<br>
&emsp;5.25\. [set_emulate_mouse_from_touch](#set_emulate_mouse_from_touch)<br>
&emsp;5.26\. [set_emulate_touch_from_mouse](#set_emulate_touch_from_mouse)<br>
&emsp;5.27\. [set_first_player_device_id](#set_first_player_device_id)<br>
&emsp;5.28\. [set_gamepad_deadzone](#set_gamepad_deadzone)<br>
&emsp;5.29\. [set_mouse_captured](#set_mouse_captured)<br>
&emsp;5.30\. [set_mouse_confined](#set_mouse_confined)<br>
&emsp;5.31\. [set_mouse_smoothing](#set_mouse_smoothing)<br>
&emsp;5.32\. [set_sensitivity](#set_sensitivity)<br>
&emsp;5.33\. [set_toggle_actions](#set_toggle_actions)<br>
&emsp;5.34\. [set_use_accumulated_input](#set_use_accumulated_input)<br>
&emsp;5.35\. [set_vibration_enabled](#set_vibration_enabled)<br>
&emsp;5.36\. [set_vibration_strength](#set_vibration_strength)<br>
&emsp;5.37\. [set_x_inverted](#set_x_inverted)<br>
&emsp;5.38\. [set_y_inverted](#set_y_inverted)<br>
&emsp;5.39\. [vibrate](#vibrate)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Description

`InputSettingsServer` is the settings domain `"input"`: it stores the input options chosen by the player, loads them when the game starts and offers helpers that apply them. The settings resource is an [InputSettings](Class-InputSettings). The file is `user://settings/input.ini` by default; as a single record it is never stored as CSV.

Three values have an engine target and take effect at once: [`InputSettings.emulate_mouse_from_touch`](Class-InputSettings#emulate_mouse_from_touch), [`InputSettings.emulate_touch_from_mouse`](Class-InputSettings#emulate_touch_from_mouse) and [`InputSettings.use_accumulated_input`](Class-InputSettings#use_accumulated_input) (see [Input](https://docs.godotengine.org/en/stable/classes/class_input.html)). Their defaults are the values the engine has when the domain starts, so they follow the project settings.

All other values (sensitivity, inversion, deadzone, smoothing, vibration, toggle actions, first player) have no engine target (`SettingsServer.SETTING_FLAG_NO_ENGINE_TARGET`): no engine API reads them, and [Input](https://docs.godotengine.org/en/stable/classes/class_input.html) is never changed, so the GUI and games that scale on their own are not affected. The game applies them through the helpers of this class, which read the pending values, so a slider in an options menu takes effect while it is dragged. Connect to [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) to react to a change.



**Note:** In C#, the static class `InputSettingsServer` only has the methods of this class. The methods of [SettingsServer](Class-SettingsServer) are called through `InputSettingsServer.Singleton`.

**Note:** The events of the [InputMap](Class-InputMap) actions are not part of this domain, see [InputMapSettingsServer](Class-InputMapSettingsServer).

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `Vector2` | [apply_to_mouse_motion](#apply_to_mouse_motion)(relative: `Vector2`) |
| 0.1.0 | `Vector2` | [apply_to_stick](#apply_to_stick)(axis: `Vector2`) const |
| 0.1.0 | `Vector2` | [apply_to_direction](#apply_to_direction)(device: `Device`, vector: `Vector2`) const |
| 0.1.0 | `int` | [get_first_player_device_id](#get_first_player_device_id)() const |
| 0.1.0 | `float` | [get_gamepad_deadzone](#get_gamepad_deadzone)() const |
| 0.1.0 | `Vector2` | [get_look_direction](#get_look_direction)(event: `InputEvent`) |
| 0.1.0 | `float` | [get_mouse_smoothing](#get_mouse_smoothing)() const |
| 0.1.0 | `float` | [get_sensitivity](#get_sensitivity)(device: `Device`) const |
| 0.1.0 | `PackedStringArray` | [get_toggle_actions](#get_toggle_actions)() const |
| 0.1.0 | `float` | [get_vibration_strength](#get_vibration_strength)() const |
| 0.1.0 | `bool` | [is_action_active](#is_action_active)(action: `StringName`) |
| 0.1.0 | `bool` | [is_emulating_mouse_from_touch](#is_emulating_mouse_from_touch)() const |
| 0.1.0 | `bool` | [is_emulating_touch_from_mouse](#is_emulating_touch_from_mouse)() const |
| 0.1.0 | `bool` | [is_keyboard_allowed_for_current_player](#is_keyboard_allowed_for_current_player)() const |
| 0.1.0 | `bool` | [is_mouse_confined](#is_mouse_confined)() const |
| 0.1.0 | `bool` | [is_player_event](#is_player_event)(event: `InputEvent`) const |
| 0.1.0 | `bool` | [is_toggle_action](#is_toggle_action)(action: `StringName`) const |
| 0.1.0 | `bool` | [is_using_accumulated_input](#is_using_accumulated_input)() const |
| 0.1.0 | `bool` | [is_vibration_enabled](#is_vibration_enabled)() const |
| 0.1.0 | `bool` | [is_x_inverted](#is_x_inverted)(device: `Device`) const |
| 0.1.0 | `bool` | [is_y_inverted](#is_y_inverted)(device: `Device`) const |
| 0.1.0 | `void` | [reset_action_states](#reset_action_states)() |
| 0.1.0 | `void` | [reset_mouse_smoothing](#reset_mouse_smoothing)() |
| 0.1.0 | `void` | [set_allow_keyboard_for_current_player](#set_allow_keyboard_for_current_player)(allow: `bool`) |
| 0.1.0 | `void` | [set_emulate_mouse_from_touch](#set_emulate_mouse_from_touch)(emulate: `bool`) |
| 0.1.0 | `void` | [set_emulate_touch_from_mouse](#set_emulate_touch_from_mouse)(emulate: `bool`) |
| 0.1.0 | `void` | [set_first_player_device_id](#set_first_player_device_id)(device: `int`) |
| 0.1.0 | `void` | [set_gamepad_deadzone](#set_gamepad_deadzone)(deadzone: `float`) |
| 0.1.0 | `void` | [set_mouse_captured](#set_mouse_captured)(captured: `bool`) |
| 0.1.0 | `void` | [set_mouse_confined](#set_mouse_confined)(confined: `bool`) |
| 0.1.0 | `void` | [set_mouse_smoothing](#set_mouse_smoothing)(smoothing: `float`) |
| 0.1.0 | `void` | [set_sensitivity](#set_sensitivity)(device: `Device`, sensitivity: `float`) |
| 0.1.0 | `void` | [set_toggle_actions](#set_toggle_actions)(actions: `PackedStringArray`) |
| 0.1.0 | `void` | [set_use_accumulated_input](#set_use_accumulated_input)(enable: `bool`) |
| 0.1.0 | `void` | [set_vibration_enabled](#set_vibration_enabled)(enabled: `bool`) |
| 0.1.0 | `void` | [set_vibration_strength](#set_vibration_strength)(strength: `float`) |
| 0.1.0 | `void` | [set_x_inverted](#set_x_inverted)(device: `Device`, inverted: `bool`) |
| 0.1.0 | `void` | [set_y_inverted](#set_y_inverted)(device: `Device`, inverted: `bool`) |
| 0.1.0 | `void` | [vibrate](#vibrate)(device: `int`, weak_magnitude: `float`, strong_magnitude: `float`, duration: `float` = `0`) |

## Signals

### first_player_device_id_changed(device: `int`)

Emitted once when a changed [`InputSettings.first_player_device_id`](Class-InputSettings#first_player_device_id) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

### gamepad_deadzone_changed(deadzone: `float`)

Emitted once when a changed [`InputSettings.gamepad_deadzone`](Class-InputSettings#gamepad_deadzone) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

### gamepad_sensitivity_changed(sensitivity: `float`)

Emitted once when a changed [`InputSettings.gamepad_sensitivity`](Class-InputSettings#gamepad_sensitivity) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

### gamepad_x_inverted_changed(inverted: `bool`)

Emitted once when a changed [`InputSettings.gamepad_x_inverted`](Class-InputSettings#gamepad_x_inverted) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

### gamepad_y_inverted_changed(inverted: `bool`)

Emitted once when a changed [`InputSettings.gamepad_y_inverted`](Class-InputSettings#gamepad_y_inverted) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

### keyboard_sensitivity_changed(sensitivity: `float`)

Emitted once when a changed [`InputSettings.keyboard_sensitivity`](Class-InputSettings#keyboard_sensitivity) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

### keyboard_x_inverted_changed(inverted: `bool`)

Emitted once when a changed [`InputSettings.keyboard_x_inverted`](Class-InputSettings#keyboard_x_inverted) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

### keyboard_y_inverted_changed(inverted: `bool`)

Emitted once when a changed [`InputSettings.keyboard_y_inverted`](Class-InputSettings#keyboard_y_inverted) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

### mouse_sensitivity_changed(sensitivity: `float`)

Emitted once when a changed [`InputSettings.mouse_sensitivity`](Class-InputSettings#mouse_sensitivity) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

Use it if the game reads the mouse motion itself.

### mouse_smoothing_changed(smoothing: `float`)

Emitted once when a changed [`InputSettings.mouse_smoothing`](Class-InputSettings#mouse_smoothing) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

### mouse_x_inverted_changed(inverted: `bool`)

Emitted once when a changed [`InputSettings.mouse_x_inverted`](Class-InputSettings#mouse_x_inverted) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

### mouse_y_inverted_changed(inverted: `bool`)

Emitted once when a changed [`InputSettings.mouse_y_inverted`](Class-InputSettings#mouse_y_inverted) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

### toggle_actions_changed(actions: `PackedStringArray`)

Emitted once when a changed [`InputSettings.toggle_actions`](Class-InputSettings#toggle_actions) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

Use it to update the hold or toggle behavior of the actions.

### vibration_enabled_changed(enabled: `bool`)

Emitted once when a changed [`InputSettings.vibration_enabled`](Class-InputSettings#vibration_enabled) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

Use it to stop running vibrations.

### vibration_strength_changed(strength: `float`)

Emitted once when a changed [`InputSettings.vibration_strength`](Class-InputSettings#vibration_strength) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

## Enumerations

### enum Device

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.1.0 | `DEVICE_KEYBOARD` | 0 | The keyboard: [`InputSettings.keyboard_sensitivity`](Class-InputSettings#keyboard_sensitivity), [`InputSettings.keyboard_x_inverted`](Class-InputSettings#keyboard_x_inverted) and [`InputSettings.keyboard_y_inverted`](Class-InputSettings#keyboard_y_inverted). |
| 0.1.0 | `DEVICE_MOUSE` | 1 | The mouse: [`InputSettings.mouse_sensitivity`](Class-InputSettings#mouse_sensitivity), [`InputSettings.mouse_x_inverted`](Class-InputSettings#mouse_x_inverted) and [`InputSettings.mouse_y_inverted`](Class-InputSettings#mouse_y_inverted). |
| 0.1.0 | `DEVICE_GAMEPAD` | 2 | The look stick of a gamepad: [`InputSettings.gamepad_sensitivity`](Class-InputSettings#gamepad_sensitivity), [`InputSettings.gamepad_x_inverted`](Class-InputSettings#gamepad_x_inverted) and [`InputSettings.gamepad_y_inverted`](Class-InputSettings#gamepad_y_inverted). |
| 0.1.0 | `DEVICE_MAX` | 3 | The number of devices. |

## Method Descriptions

### apply_to_mouse_motion
`Vector2` **apply_to_mouse_motion**(relative: `Vector2`)

Returns `relative` (the motion of an [InputEventMouseMotion](https://docs.godotengine.org/en/stable/classes/class_inputeventmousemotion.html)) with the mouse sensitivity, inversion and smoothing applied. With [`InputSettings.mouse_smoothing`](Class-InputSettings#mouse_smoothing) above `0.0`, the result is blended with the previous result, so call it once per motion event; `reset_mouse_smoothing()` forgets the previous result.

### apply_to_stick
`Vector2` **apply_to_stick**(axis: `Vector2`) const

Returns the position of a stick with the radial deadzone, the gamepad sensitivity and the gamepad inversion applied. Inside [`InputSettings.gamepad_deadzone`](Class-InputSettings#gamepad_deadzone) the result is `Vector2.ZERO`; outside, the length is rescaled so that it starts at `0.0` at the edge of the deadzone and reaches `1.0` at full tilt, before the sensitivity is applied.

**GDScript**
```gdscript
var look = InputSettingsServer.apply_to_stick(Input.get_vector("look_left", "look_right", "look_up", "look_down", 0.0))
```

**C#**
```csharp
Vector2 look = InputSettingsServer.ApplyToStick(Input.GetVector("look_left", "look_right", "look_up", "look_down", 0.0f));
```

**Note:** Pass the raw stick position (deadzone `0.0`), otherwise the deadzone is applied twice.

### apply_to_direction
`Vector2` **apply_to_direction**(device: `Device`, vector: `Vector2`) const

Returns `vector` multiplied by the sensitivity of `device`, with its inverted axes negated. No deadzone and no smoothing.

### get_first_player_device_id
`int` **get_first_player_device_id**() const

Returns the pending value of [`InputSettings.first_player_device_id`](Class-InputSettings#first_player_device_id).

### get_gamepad_deadzone
`float` **get_gamepad_deadzone**() const

Returns the pending value of [`InputSettings.gamepad_deadzone`](Class-InputSettings#gamepad_deadzone).

### get_look_direction
`Vector2` **get_look_direction**(event: `InputEvent`)

Returns the look input of `event` with the settings applied: for an [InputEventMouseMotion](https://docs.godotengine.org/en/stable/classes/class_inputeventmousemotion.html), `apply_to_mouse_motion()` of its `InputEventMouseMotion.screen_relative`; for an [InputEventJoypadMotion](https://docs.godotengine.org/en/stable/classes/class_inputeventjoypadmotion.html) of the right stick, `apply_to_stick()` of the whole right stick of its device. Returns `Vector2.ZERO` for all other events.

**GDScript**
```gdscript
func _unhandled_input(event):
	var look = InputSettingsServer.get_look_direction(event)
	rotate_y(-look.x * 0.002)
	$Camera3D.rotate_x(-look.y * 0.002)
```

**C#**
```csharp
public override void _UnhandledInput(InputEvent @event)
{
    Vector2 look = InputSettingsServer.GetLookDirection(@event);
    RotateY(-look.X * 0.002f);
    GetNode<Camera3D>("Camera3D").RotateX(-look.Y * 0.002f);
}
```

**Note:** A joypad gives a position, not a motion: for smooth turning, read the stick every frame with `apply_to_stick()` instead.

### get_mouse_smoothing
`float` **get_mouse_smoothing**() const

Returns the pending value of [`InputSettings.mouse_smoothing`](Class-InputSettings#mouse_smoothing).

### get_sensitivity
`float` **get_sensitivity**(device: `Device`) const

Returns the pending sensitivity of `device`: [`InputSettings.keyboard_sensitivity`](Class-InputSettings#keyboard_sensitivity), [`InputSettings.mouse_sensitivity`](Class-InputSettings#mouse_sensitivity) or [`InputSettings.gamepad_sensitivity`](Class-InputSettings#gamepad_sensitivity).

### get_toggle_actions
`PackedStringArray` **get_toggle_actions**() const

Returns the pending value of [`InputSettings.toggle_actions`](Class-InputSettings#toggle_actions).

### get_vibration_strength
`float` **get_vibration_strength**() const

Returns the pending value of [`InputSettings.vibration_strength`](Class-InputSettings#vibration_strength).

### is_action_active
`bool` **is_action_active**(action: `StringName`)

Returns whether `action` is active. For an action in [`InputSettings.toggle_actions`](Class-InputSettings#toggle_actions), each press switches it on or off; for all other actions it is `Input.is_action_pressed()`. Call it every frame (from [`Node._process()`](https://docs.godotengine.org/en/latest/classes/class_node.html#class-node-private-method-process) or [`Node._physics_process()`](https://docs.godotengine.org/en/latest/classes/class_node.html#class-node-private-method-physics-process), not both) so that no press is missed; several calls in one frame return the same state.

### is_emulating_mouse_from_touch
`bool` **is_emulating_mouse_from_touch**() const

Returns the pending value of [`InputSettings.emulate_mouse_from_touch`](Class-InputSettings#emulate_mouse_from_touch).

### is_emulating_touch_from_mouse
`bool` **is_emulating_touch_from_mouse**() const

Returns the pending value of [`InputSettings.emulate_touch_from_mouse`](Class-InputSettings#emulate_touch_from_mouse).

### is_keyboard_allowed_for_current_player
`bool` **is_keyboard_allowed_for_current_player**() const

Returns the pending value of [`InputSettings.allow_keyboard_for_current_player`](Class-InputSettings#allow_keyboard_for_current_player).

### is_mouse_confined
`bool` **is_mouse_confined**() const

Returns the pending value of [`InputSettings.mouse_confined`](Class-InputSettings#mouse_confined).

### is_player_event
`bool` **is_player_event**(event: `InputEvent`) const

Returns whether `event` belongs to the first player: joypad events if their device is [`InputSettings.first_player_device_id`](Class-InputSettings#first_player_device_id) (or that is `-1`), [InputEventAction](https://docs.godotengine.org/en/stable/classes/class_inputeventaction.html) always, keyboard, mouse and touch events if [`InputSettings.allow_keyboard_for_current_player`](Class-InputSettings#allow_keyboard_for_current_player) is `true`.

### is_toggle_action
`bool` **is_toggle_action**(action: `StringName`) const

Returns whether `action` is in [`InputSettings.toggle_actions`](Class-InputSettings#toggle_actions).

### is_using_accumulated_input
`bool` **is_using_accumulated_input**() const

Returns the pending value of [`InputSettings.use_accumulated_input`](Class-InputSettings#use_accumulated_input).

### is_vibration_enabled
`bool` **is_vibration_enabled**() const

Returns the pending value of [`InputSettings.vibration_enabled`](Class-InputSettings#vibration_enabled).

### is_x_inverted
`bool` **is_x_inverted**(device: `Device`) const

Returns whether the horizontal axis of `device` is inverted.

### is_y_inverted
`bool` **is_y_inverted**(device: `Device`) const

Returns whether the vertical axis of `device` is inverted.

### reset_action_states
`void` **reset_action_states**()

Switches all toggle actions off, for example when a level starts or the player dies.

### reset_mouse_smoothing
`void` **reset_mouse_smoothing**()

Forgets the previous result of `apply_to_mouse_motion()`, for example after a teleport or when the mouse is captured again.

### set_allow_keyboard_for_current_player
`void` **set_allow_keyboard_for_current_player**(allow: `bool`)

Sets [`InputSettings.allow_keyboard_for_current_player`](Class-InputSettings#allow_keyboard_for_current_player).

### set_emulate_mouse_from_touch
`void` **set_emulate_mouse_from_touch**(emulate: `bool`)

Sets [`InputSettings.emulate_mouse_from_touch`](Class-InputSettings#emulate_mouse_from_touch). It takes effect at once.

### set_emulate_touch_from_mouse
`void` **set_emulate_touch_from_mouse**(emulate: `bool`)

Sets [`InputSettings.emulate_touch_from_mouse`](Class-InputSettings#emulate_touch_from_mouse). It takes effect at once.

### set_first_player_device_id
`void` **set_first_player_device_id**(device: `int`)

Sets [`InputSettings.first_player_device_id`](Class-InputSettings#first_player_device_id).

### set_gamepad_deadzone
`void` **set_gamepad_deadzone**(deadzone: `float`)

Sets [`InputSettings.gamepad_deadzone`](Class-InputSettings#gamepad_deadzone). The value is clamped to `0.0` to `0.95`.

### set_mouse_captured
`void` **set_mouse_captured**(captured: `bool`)

Sets `Input.mouse_mode`: `Input.MOUSE_MODE_CAPTURED` if `captured` is `true` (gameplay), otherwise `Input.MOUSE_MODE_CONFINED` if [`InputSettings.mouse_confined`](Class-InputSettings#mouse_confined) is `true` and `Input.MOUSE_MODE_VISIBLE` if not (menus). The mouse mode itself is not stored, because the game switches it all the time.

**Note:** On the Web, capturing the mouse needs a user gesture such as a click, and browsers do not support `Input.MOUSE_MODE_CONFINED`.

### set_mouse_confined
`void` **set_mouse_confined**(confined: `bool`)

Sets [`InputSettings.mouse_confined`](Class-InputSettings#mouse_confined). It takes effect at the next call of `set_mouse_captured()`.

### set_mouse_smoothing
`void` **set_mouse_smoothing**(smoothing: `float`)

Sets [`InputSettings.mouse_smoothing`](Class-InputSettings#mouse_smoothing). The value is clamped to `0.0` to `0.95`.

### set_sensitivity
`void` **set_sensitivity**(device: `Device`, sensitivity: `float`)

Sets the sensitivity of `device`. The value is clamped to `0.01` to `10.0`.

### set_toggle_actions
`void` **set_toggle_actions**(actions: `PackedStringArray`)

Sets [`InputSettings.toggle_actions`](Class-InputSettings#toggle_actions). Empty names and duplicates are removed, and all toggle actions are switched off.

### set_use_accumulated_input
`void` **set_use_accumulated_input**(enable: `bool`)

Sets [`InputSettings.use_accumulated_input`](Class-InputSettings#use_accumulated_input). It takes effect at once.

### set_vibration_enabled
`void` **set_vibration_enabled**(enabled: `bool`)

Sets [`InputSettings.vibration_enabled`](Class-InputSettings#vibration_enabled).

### set_vibration_strength
`void` **set_vibration_strength**(strength: `float`)

Sets [`InputSettings.vibration_strength`](Class-InputSettings#vibration_strength). The value is clamped to `0.0` to `1.0`.

### set_x_inverted
`void` **set_x_inverted**(device: `Device`, inverted: `bool`)

Sets whether the horizontal axis of `device` is inverted.

### set_y_inverted
`void` **set_y_inverted**(device: `Device`, inverted: `bool`)

Sets whether the vertical axis of `device` is inverted.

### vibrate
`void` **vibrate**(device: `int`, weak_magnitude: `float`, strong_magnitude: `float`, duration: `float` = `0`)

Starts a vibration of the joypad `device` with `Input.start_joy_vibration()`, with both magnitudes multiplied by [`InputSettings.vibration_strength`](Class-InputSettings#vibration_strength). Does nothing if [`InputSettings.vibration_enabled`](Class-InputSettings#vibration_enabled) is `false` or the strength is `0.0`.

**Note:** On the Web, joypad vibration depends on the browser.

## Example
**GDScript**

```gdscript
extends CharacterBody3D

func _ready():
	InputSettingsServer.set_mouse_captured(true)

func _unhandled_input(event):
	if event is InputEventMouseMotion:
		var look = InputSettingsServer.apply_to_mouse_motion(event.screen_relative)
		rotate_y(-look.x * 0.002)
		$Camera3D.rotate_x(-look.y * 0.002)

func _physics_process(delta):
	var stick = Input.get_vector("look_left", "look_right", "look_up", "look_down", 0.0)
	var look = InputSettingsServer.apply_to_stick(stick)
	rotate_y(-look.x * 3.0 * delta)
	var crouching = InputSettingsServer.is_action_active("crouch")
```

**C#**

```csharp
public partial class Player : CharacterBody3D
{
    public override void _Ready()
    {
        InputSettingsServer.SetMouseCaptured(true);
    }

    public override void _UnhandledInput(InputEvent @event)
    {
        if (@event is InputEventMouseMotion motion)
        {
            Vector2 look = InputSettingsServer.ApplyToMouseMotion(motion.ScreenRelative);
            RotateY(-look.X * 0.002f);
            GetNode<Camera3D>("Camera3D").RotateX(-look.Y * 0.002f);
        }
    }

    public override void _PhysicsProcess(double delta)
    {
        Vector2 stick = Input.GetVector("look_left", "look_right", "look_up", "look_down", 0.0f);
        Vector2 look = InputSettingsServer.ApplyToStick(stick);
        RotateY(-look.X * 3.0f * (float)delta);
        bool crouching = InputSettingsServer.IsActionActive("crouch");
    }
}
```

**C++ (GDExtension)**

```cpp
#include <godot_cpp/classes/input.hpp>
#include <godot_cpp/classes/input_event_mouse_motion.hpp>
#include <godot_cpp/classes/input_settings_server.hpp>

using namespace godot;

void Player::_ready() {
	InputSettingsServer::get_singleton()->set_mouse_captured(true);
}

void Player::_unhandled_input(const Ref<InputEvent> &p_event) {
	Vector2 look = InputSettingsServer::get_singleton()->get_look_direction(p_event);
	rotate_y(-look.x * 0.002f);
}

void Player::_physics_process(double p_delta) {
	InputSettingsServer *input_settings = InputSettingsServer::get_singleton();
	Vector2 stick = Input::get_singleton()->get_vector("look_left", "look_right", "look_up", "look_down", 0.0f);
	Vector2 look = input_settings->apply_to_stick(stick);
	rotate_y(-look.x * 3.0f * p_delta);
	bool crouching = input_settings->is_action_active("crouch");
}
```

## Guides

- [Guide: Input-Settings](Input-Settings)
- [Guide: Settings-Servers](Settings-Servers)

