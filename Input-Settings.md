# Input settings

`InputSettingsServer` (domain `input`) is a ready-made settings domain on the base of [Settings-Servers](Settings-Servers). It is an engine singleton, started automatically. It stores the classic input options of a game (sensitivity, invert axes, deadzone, vibration, toggle or hold) in `user://settings/input.ini`, and offers helpers that apply them. A change is applied at once and saved at the end of the frame (autosave).

No engine API reads "mouse sensitivity" or "invert Y", so these values are **game-side values**: the engine stores, validates, saves and signals them, and the game applies them through the helpers. `Input` itself is never changed, so the GUI and games that scale on their own are not affected. Three values do reach `Input` at once.

| Setting | Engine target |
|---|---|
| `keyboard_`/`mouse_`/`gamepad_` + `sensitivity` (0.01 to 10), `x_inverted`, `y_inverted` | none: `apply_to_vector()`, `apply_to_mouse_motion()`, `apply_to_stick()` |
| `mouse_smoothing` (0 to 0.95), `gamepad_deadzone` (0 to 0.95, radial) | none: `apply_to_mouse_motion()`, `apply_to_stick()` |
| `mouse_confined` | `Input.mouse_mode` through `set_mouse_captured()` |
| `vibration_enabled`, `vibration_strength` | none: `vibrate()` |
| `toggle_actions` (actions that toggle instead of hold) | none: `is_action_active()` |
| `first_player_device_id`, `allow_keyboard_for_current_player` | none: `is_player_event()` |
| `emulate_mouse_from_touch`, `emulate_touch_from_mouse`, `use_accumulated_input` | `Input`, at once |

<!-- toc -->
**Contents**

1\. [Quick start](#quick-start)<br>
2\. [Options menu](#options-menu)<br>
3\. [Behavior](#behavior)<br>
4\. [Platforms](#platforms)<br>
5\. [Limitations](#limitations)
<!-- /toc -->

## Quick start

A first-person camera that respects the player's options: mouse look, stick look and a crouch that toggles or holds.

**GDScript**
```gdscript
extends CharacterBody3D


func _ready():
	InputSettingsServer.set_mouse_captured(true)


func _unhandled_input(event):
	var look := InputSettingsServer.get_look_vector(event) # Mouse motion; zero for other events.
	rotate_y(-look.x * 0.002)
	$Camera3D.rotate_x(-look.y * 0.002)


func _physics_process(delta):
	var stick := Input.get_vector("look_left", "look_right", "look_up", "look_down", 0.0)
	var look := InputSettingsServer.apply_to_stick(stick) # Deadzone, sensitivity, inversion.
	rotate_y(-look.x * 3.0 * delta)
	var crouching := InputSettingsServer.is_action_active("crouch") # Toggle or hold, as the player chose.
	if Input.is_action_just_pressed("jump"):
		InputSettingsServer.vibrate(0, 0.3, 0.6, 0.1) # Scaled by vibration_strength, nothing if off.
```

**C#**
```csharp
using Godot;

public partial class Player : CharacterBody3D
{
    public override void _Ready()
    {
        InputSettingsServer.SetMouseCaptured(true);
    }

    public override void _UnhandledInput(InputEvent @event)
    {
        Vector2 look = InputSettingsServer.GetLookVector(@event);
        RotateY(-look.X * 0.002f);
        GetNode<Camera3D>("Camera3D").RotateX(-look.Y * 0.002f);
    }

    public override void _PhysicsProcess(double delta)
    {
        Vector2 stick = Input.GetVector("look_left", "look_right", "look_up", "look_down", 0.0f);
        Vector2 look = InputSettingsServer.ApplyToStick(stick);
        RotateY(-look.X * 3.0f * (float)delta);
        bool crouching = InputSettingsServer.IsActionActive("crouch");
        if (Input.IsActionJustPressed("jump"))
        {
            InputSettingsServer.Vibrate(0, 0.3f, 0.6f, 0.1f);
        }
    }
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/input.hpp>
#include <godot_cpp/classes/input_settings_server.hpp>

using namespace godot;

void Player::_unhandled_input(const Ref<InputEvent> &p_event) {
	Vector2 look = InputSettingsServer::get_singleton()->get_look_vector(p_event);
	rotate_y(-look.x * 0.002f);
}

void Player::_physics_process(double p_delta) {
	InputSettingsServer *input_settings = InputSettingsServer::get_singleton();
	Vector2 stick = Input::get_singleton()->get_vector("look_left", "look_right", "look_up", "look_down", 0.0f);
	rotate_y(-input_settings->apply_to_stick(stick).x * 3.0f * p_delta);
	bool crouching = input_settings->is_action_active("crouch");
}
```

Pass the raw stick (deadzone `0.0` in `get_vector()`), otherwise the deadzone is applied twice. In C#, the static class `InputSettingsServer` has the methods of this domain; the methods of `SettingsServer` (`Save()`, `ResetToDefaults()`, `ValueChanged`, ...) are on `InputSettingsServer.Singleton`.

## Options menu

**GDScript**
```gdscript
func _ready():
	$MouseSensitivity.value = InputSettingsServer.get_sensitivity(InputSettingsServer.DEVICE_MOUSE)
	$MouseSensitivity.value_changed.connect(func(value): InputSettingsServer.set_sensitivity(InputSettingsServer.DEVICE_MOUSE, value))
	$InvertY.button_pressed = InputSettingsServer.is_y_inverted(InputSettingsServer.DEVICE_MOUSE)
	$InvertY.toggled.connect(func(on): InputSettingsServer.set_y_inverted(InputSettingsServer.DEVICE_MOUSE, on))
	$ToggleCrouch.toggled.connect(_on_toggle_crouch)


func _on_toggle_crouch(on):
	var actions := InputSettingsServer.get_toggle_actions()
	if on and not actions.has("crouch"):
		actions.append("crouch")
	elif not on:
		actions.erase("crouch")
	InputSettingsServer.set_toggle_actions(actions)
```

The helpers read the pending values, so a slider takes effect while it is dragged. Out-of-range values are clamped; `toggle_actions` drops empty names and duplicates.

## Behavior

- **When applied:** `APPLY_PHASE_SERVERS`, after `Main::setup2()` has set the touch emulation from the project settings. The defaults of the three `Input` options are the values the engine has at that point, so they follow the project settings.
- **Mouse:** `get_look_vector()` uses `InputEventMouseMotion.screen_relative` (independent of the stretch mode). Smoothing blends each result with the previous one; call `apply_to_mouse_motion()` once per event and `reset_mouse_smoothing()` after a teleport.
- **Gamepad:** `apply_to_stick()` uses a radial deadzone and rescales the rest to 0..1 before the sensitivity. `get_look_vector()` of a right-stick event reads the whole right stick of that device.
- **Toggle or hold:** `is_action_active()` returns `Input.is_action_pressed()` for hold actions; a toggle action flips on each press. Call it every frame from `_process()` or `_physics_process()` (not both); several calls in one frame return the same state. `reset_action_states()` switches all toggles off.
- **Mouse mode:** not stored, because games switch it all the time. `set_mouse_captured(true)` captures the mouse in gameplay; `set_mouse_captured(false)` shows it, confined to the window if `mouse_confined` is on.
- **Storage:** single record, INI or JSON, never CSV; only values that differ from the defaults are written, for example `mouse_y_inverted=true`. Project defaults: `settings/defaults/input` (an `InputSettings` `.tres`).

## Platforms

| Platform | Notes |
|---|---|
| Windows, Linux, macOS | everything |
| Android, iOS | the touch emulation options matter most here; mouse values are stored but unused without a mouse; gamepad vibration where the OS supports it |
| Web | everything is stored (IndexedDB through `user://`); capturing the mouse needs a user gesture (pointer lock); browsers do not support `MOUSE_MODE_CONFINED`; gamepad vibration depends on the browser |

The helpers are a few float operations per call, no allocations, no threads.

## Limitations

- No key bindings (see the issue on input remapping), no per-player settings for local multiplayer beyond `first_player_device_id`.
- The values are not applied inside `Input`: a game that does not call the helpers sees raw input.
- Main thread only, like every settings server.

Classes: [InputSettingsServer](Class-InputSettingsServer), [InputSettings](Class-InputSettings), [SettingsServer](Class-SettingsServer).
Issue: #19
