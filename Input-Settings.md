# Input settings

How input feels is a player choice: mouse sensitivity, inverted look, the gamepad deadzone, vibration, and whether "aim" is held or toggled. `InputSettingsServer` is a ready-made [settings server](Settings-Servers) that stores these values and gives your input code helpers that apply them. Which key does what is a separate domain: [Input Map Settings](Input-Map-Settings).

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Use the settings in a first-person camera](#use-the-settings-in-a-first-person-camera)<br>
3\. [Add sensitivity and invert options](#add-sensitivity-and-invert-options)<br>
4\. [React when the player changes the mouse sensitivity](#react-when-the-player-changes-the-mouse-sensitivity)<br>
5\. [Hold or toggle an action](#hold-or-toggle-an-action)<br>
6\. [Vibrate the gamepad](#vibrate-the-gamepad)<br>
7\. [Capture the mouse](#capture-the-mouse)<br>
8\. [Ship other defaults](#ship-other-defaults)<br>
9\. [Platforms](#platforms)<br>
10\. [Limitations](#limitations)
<!-- /toc -->

## How it works

`InputSettingsServer` (domain `input`) is an engine singleton. Most of its values are not pushed into `Input`, because Godot has no global sensitivity or deadzone; instead your code calls helpers such as `get_look_vector(event)` or `apply_to_stick(axis)`, which apply the current values. Three values are pushed to `Input` directly: `emulate_mouse_from_touch`, `emulate_touch_from_mouse` and `use_accumulated_input`. Sensitivity and inversion are stored per device: `DEVICE_KEYBOARD`, `DEVICE_MOUSE`, `DEVICE_GAMEPAD`.

Full API: [InputSettingsServer](Class-InputSettingsServer), [InputSettings](Class-InputSettings).

## Use the settings in a first-person camera

`get_look_vector(event)` returns the look input of a mouse motion or the right stick with sensitivity, inversion, smoothing and deadzone applied.

**GDScript**
```gdscript
func _unhandled_input(event: InputEvent) -> void:
	var look := InputSettingsServer.get_look_vector(event)
	rotate_y(-look.x * 0.002)
	$Camera3D.rotate_x(-look.y * 0.002)
```

**C#**
```csharp
public override void _UnhandledInput(InputEvent @event)
{
    Vector2 look = InputSettingsServer.GetLookVector(@event);
    RotateY(-look.X * 0.002f);
    GetNode<Camera3D>("Camera3D").RotateX(-look.Y * 0.002f);
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/input_settings_server.hpp>

void Player::_unhandled_input(const Ref<InputEvent> &p_event) {
	Vector2 look = InputSettingsServer::get_singleton()->get_look_vector(p_event);
	rotate_y(-look.x * 0.002);
	camera->rotate_x(-look.y * 0.002);
}
```

For your own input code, `apply_to_mouse_motion(relative)`, `apply_to_stick(axis)` and `apply_to_vector(device, vector)` do the same steps.

## Add sensitivity and invert options

**GDScript**
```gdscript
func _on_mouse_sensitivity_value_changed(value: float) -> void:
	InputSettingsServer.set_sensitivity(InputSettingsServer.DEVICE_MOUSE, value)

func _on_invert_y_toggled(on: bool) -> void:
	InputSettingsServer.set_y_inverted(InputSettingsServer.DEVICE_MOUSE, on)
```

**C#**
```csharp
private void OnMouseSensitivityValueChanged(double value) =>
    InputSettingsServer.SetSensitivity(InputSettingsServer.Device.Mouse, (float)value);

private void OnInvertYToggled(bool on) =>
    InputSettingsServer.SetYInverted(InputSettingsServer.Device.Mouse, on);
```

**C++ (GDExtension)**
```cpp
InputSettingsServer::get_singleton()->set_sensitivity(InputSettingsServer::DEVICE_MOUSE, value);
InputSettingsServer::get_singleton()->set_y_inverted(InputSettingsServer::DEVICE_MOUSE, true);
```

Sensitivity is clamped to 0.01 … 10, the deadzone (`set_gamepad_deadzone()`) to 0 … 0.95.

## React when the player changes the mouse sensitivity

Each value has a typed signal that is emitted when the new value is in use, for example `mouse_sensitivity_changed(sensitivity)`. Use it for a preview or a label.

**GDScript**
```gdscript
func _ready() -> void:
	InputSettingsServer.mouse_sensitivity_changed.connect(
			func(sensitivity): $SensitivityLabel.text = "%.2f" % sensitivity)
```

**C#**
```csharp
public override void _Ready()
{
    InputSettingsServer.Singleton.MouseSensitivityChanged +=
        sensitivity => GetNode<Label>("SensitivityLabel").Text = $"{sensitivity:0.00}";
}
```

**C++ (GDExtension)**
```cpp
InputSettingsServer::get_singleton()->connect("mouse_sensitivity_changed",
		callable_mp(this, &OptionsMenu::on_mouse_sensitivity_changed));
```

## Hold or toggle an action

Players who can't hold a button for long switch an action such as `aim` to toggle. Add it to the toggle actions and ask `is_action_active()` instead of `Input.is_action_pressed()`, once per frame.

**GDScript**
```gdscript
InputSettingsServer.set_toggle_actions(["aim", "crouch"])

func _physics_process(_delta: float) -> void:
	aiming = InputSettingsServer.is_action_active(&"aim")
```

**C#**
```csharp
InputSettingsServer.SetToggleActions(new[] { "aim", "crouch" });

public override void _PhysicsProcess(double delta)
{
    _aiming = InputSettingsServer.IsActionActive("aim");
}
```

**C++ (GDExtension)**
```cpp
InputSettingsServer::get_singleton()->set_toggle_actions(PackedStringArray({ "aim", "crouch" }));
aiming = InputSettingsServer::get_singleton()->is_action_active("aim");
```

`reset_action_states()` switches all toggles off, for example when the player dies.

## Vibrate the gamepad

`vibrate()` scales the strength by the player's `vibration_strength` and does nothing when vibration is off.

**GDScript**
```gdscript
InputSettingsServer.vibrate(0, 0.3, 0.8, 0.2) # Joypad 0, weak, strong, seconds.
```

**C#**
```csharp
InputSettingsServer.Vibrate(0, 0.3f, 0.8f, 0.2f);
```

**C++ (GDExtension)**
```cpp
InputSettingsServer::get_singleton()->vibrate(0, 0.3, 0.8, 0.2);
```

## Capture the mouse

`set_mouse_captured(true)` captures the mouse for gameplay; `false` shows it again for menus, confined to the window if the player chose `mouse_confined`. The mouse mode itself is not stored.

## Ship other defaults

Create an `InputSettings` resource, set the values in the Inspector, save it as `.tres` and add the project setting `settings/defaults/input` with its path.

![Inspector of an InputSettings resource](images/Input-Settings/insp-input-settings.png)

## Platforms

All platforms. Vibration depends on the OS and the browser; mouse confinement is not available in browsers, and capturing the mouse on the Web needs a click of the player first.

## Limitations

- A game that doesn't call the helpers sees raw input.
- One set of values for all players; `first_player_device_id` and `is_player_event()` only separate the first player.

Issues: #19, #173
