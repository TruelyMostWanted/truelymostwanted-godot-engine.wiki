# Device Option Buttons

Ready-made menus for an options screen: the input device of the first player, the screen, the window resolution and the graphics preset.

- Four `OptionButton` classes, built like the [Audio Device Option Button](Audio-Device-Option-Button): a typed value, a `*_selected` signal and `apply_to_settings`.
- With `apply_to_settings = true` a choice goes into the [settings servers](Settings-Servers) (saved, applied on the next start) and the button follows them.
- Class reference: [Class-InputDeviceOptionButton](Class-InputDeviceOptionButton), [Class-ScreenOptionButton](Class-ScreenOptionButton), [Class-ResolutionOptionButton](Class-ResolutionOptionButton), [Class-GraphicsPresetOptionButton](Class-GraphicsPresetOptionButton).

<!-- toc -->
**Contents**

1\. [Picking the input device](#picking-the-input-device)<br>
2\. [Picking the screen](#picking-the-screen)<br>
3\. [Picking the resolution](#picking-the-resolution)<br>
4\. [Picking the graphics preset](#picking-the-graphics-preset)<br>
5\. [Saving the choice](#saving-the-choice)<br>
6\. [Behaviour](#behaviour)<br>
7\. [Platforms](#platforms)<br>
8\. [Test project](#test-project)
<!-- /toc -->

## Picking the input device

- Entries: "Any device" (`DEVICE_ANY` = -1), "Keyboard", "Mouse", then the connected gamepads.
- `show_any`, `show_keyboard`, `show_mouse`, `show_joypads` hide a kind.
- Keyboard and mouse are one entry each with device 0, as `InputEvent` reports them.

**GDScript**
```gdscript
var devices := InputDeviceOptionButton.new()
devices.show_mouse = false
devices.device_selected.connect(func(device: int) -> void: print("Player 1 device: ", device))
add_child(devices)
```

**C#**
```csharp
var devices = new InputDeviceOptionButton();
devices.ShowMouse = false;
devices.DeviceSelected += (device) => GD.Print("Player 1 device: ", device);
AddChild(devices);
```

**C++ (GDExtension)**
```cpp
InputDeviceOptionButton *devices = memnew(InputDeviceOptionButton);
devices->set_show_mouse(false);
devices->connect("device_selected", callable_mp(this, &MyMenu::_on_device));
add_child(devices);
```

## Picking the screen

- Entries: "Primary" (`DisplayServer.SCREEN_PRIMARY`), then `1: 2560 × 1440 @ 144 Hz` and so on.

```gdscript
var screens := ScreenOptionButton.new()
screens.screen_selected.connect(func(screen: int) -> void: print("Screen: ", screen))
add_child(screens)
```

```csharp
var screens = new ScreenOptionButton();
screens.ScreenSelected += (screen) => GD.Print("Screen: ", screen);
AddChild(screens);
```

```cpp
ScreenOptionButton *screens = memnew(ScreenOptionButton);
screens->connect("screen_selected", callable_mp(this, &MyMenu::_on_screen));
add_child(screens);
```

## Picking the resolution

- `resolutions` empty: a built-in list of 16:9 and 16:10 sizes from 1280 × 720 to 3840 × 2160.
- Sizes larger than `screen` are hidden; `include_current` adds the current window size.
- Phones and tablets have a fixed window size: hide the button there.

```gdscript
var sizes := ResolutionOptionButton.new()
sizes.resolution_selected.connect(func(size: Vector2i) -> void: print("Window size: ", size))
add_child(sizes)
if OS.has_feature("mobile"):
	sizes.hide()
```

```csharp
var sizes = new ResolutionOptionButton();
sizes.ResolutionSelected += (size) => GD.Print("Window size: ", size);
AddChild(sizes);
if (OS.HasFeature("mobile"))
{
    sizes.Hide();
}
```

```cpp
ResolutionOptionButton *sizes = memnew(ResolutionOptionButton);
sizes->connect("resolution_selected", callable_mp(this, &MyMenu::_on_resolution));
add_child(sizes);
```

## Picking the graphics preset

- Entries: the presets of [Graphics Presets](Graphics-Presets), then "Custom".

```gdscript
var presets := GraphicsPresetOptionButton.new()
presets.preset_selected.connect(func(preset: String) -> void: print("Preset: ", preset))
add_child(presets)
```

```csharp
var presets = new GraphicsPresetOptionButton();
presets.PresetSelected += (preset) => GD.Print("Preset: ", preset);
AddChild(presets);
```

```cpp
GraphicsPresetOptionButton *presets = memnew(GraphicsPresetOptionButton);
presets->connect("preset_selected", callable_mp(this, &MyMenu::_on_preset));
add_child(presets);
```

## Saving the choice

| Button | `apply_to_settings` writes | Follows |
|---|---|---|
| `InputDeviceOptionButton` | `InputSettingsServer.first_player_device_id` | `first_player_device_id_changed` |
| `ScreenOptionButton` | `WindowSettingsServer.screen` | `screen_changed` |
| `ResolutionOptionButton` | `WindowSettingsServer.window_size` | `window_size_changed`, `screen_changed` |
| `GraphicsPresetOptionButton` | `GraphicsPresetSettingsServer.apply_preset()` ("Custom" applies nothing) | `preset_changed` |

```gdscript
devices.apply_to_settings = true
```

## Behaviour

- The lists are built when a button enters the tree and each time its popup opens; the input device list also on `Input.joy_connection_changed`.
- A stored value the system does not report (unplugged gamepad, removed screen, deleted preset) stays in the list.
- Device 0 is the keyboard, the mouse and the first gamepad: the button keeps the entry the player picked; set from code, the gamepad entry wins.
- Gamepad entries show the [input icon](Input-Icons) of their family when one is set.
- In the editor the lists stay empty (items would be saved into the scene).

## Platforms

- Windows, Linux, macOS: all screens and gamepads.
- Web: one screen; a gamepad shows up after its first button press; the resolution list only shows sizes, the browser decides the canvas.
- Android, iOS: one screen and a fixed window size; hide the resolution picker with `OS.has_feature("mobile")`.

## Test project

- [`device-option-buttons`](https://github.com/TruelyMostWanted/godot-custom-build-project/tree/main/guides/device-option-buttons): `Example` and `Test` in GDScript and C#.
