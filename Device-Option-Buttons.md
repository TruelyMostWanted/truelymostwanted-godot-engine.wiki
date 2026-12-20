# Device Option Buttons

> [!IMPORTANT]
> **VERSION:** [0.3.1](Whats-New-0.3.1)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#500](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/500) [!774](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/774)

Ready-made menus for an options screen and for tools: the input device of the first player, the screen, the window resolution, the GPU, a window, an input action and a text-to-speech voice.

- Seven `OptionButton` classes, built like the [Audio Device Option Button](Audio-Device-Option-Button): a typed value, a `*_selected` signal and `apply_to_settings`.
- With `apply_to_settings = true` a choice goes into the [settings servers](Settings-Servers) (saved, applied on the next start) and the button follows them.
- Class reference: [Class-InputDeviceOptionButton](Class-InputDeviceOptionButton), [Class-ScreenOptionButton](Class-ScreenOptionButton), [Class-ResolutionOptionButton](Class-ResolutionOptionButton), [Class-GPUOptionButton](Class-GPUOptionButton), [Class-WindowOptionButton](Class-WindowOptionButton), [Class-InputActionOptionButton](Class-InputActionOptionButton), [Class-TTSVoiceOptionButton](Class-TTSVoiceOptionButton).

![The option buttons in a running scene: audio device, screen, resolution, GPU, window, input action, input device, voice (disabled: no voices) and locale](images/Device-Option-Buttons/option-buttons-running.png)

<!-- toc -->
**Contents**

1\. [Picking the input device](#picking-the-input-device)<br>
2\. [Picking the screen](#picking-the-screen)<br>
3\. [Picking the resolution](#picking-the-resolution)<br>
4\. [Picking the GPU](#picking-the-gpu)<br>
5\. [Picking a window](#picking-a-window)<br>
6\. [Picking an input action](#picking-an-input-action)<br>
7\. [Picking a voice](#picking-a-voice)<br>
8\. [Saving the choice](#saving-the-choice)<br>
9\. [Behaviour](#behaviour)<br>
10\. [Platforms](#platforms)<br>
11\. [Test project](#test-project)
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

![A window size that is not in the list, 1111 × 777, is shown as the selected entry "Custom (1111 × 777)"](images/Device-Option-Buttons/resolution-custom.png)

## Picking the GPU

- Entries: "Automatic" (`GPU_INDEX_AUTOMATIC` = -1), then the adapters of the Forward+ and Mobile renderers: `0: NVIDIA GeForce RTX 4070`.
- Godot picks the GPU once, while the game starts: the choice takes effect on the next start.
- With `apply_to_settings` the choice goes through `WindowSettingsServer.set_gpu_index()`, which stores the index and the adapter name (`WindowSettings.gpu_name`). Main reads the index once at start-up, before the RenderingDevice exists, like `--gpu-index` (which wins when both are set). Godot's Engine and RenderingDevice are unchanged: the adapter at that index is used for this start.
- After the DisplayServer is created, `WindowSettingsServer` compares the adapter in use (`RenderingDevice.get_device_name()`) with the stored name. The adapter order can change after a driver or hardware change; on a mismatch it prints a warning, sets `gpu_index` back to `-1` (automatic) and saves the settings, so the next start chooses automatically. An empty stored name (older saves) skips the check. Compatibility renderer and Web: no RenderingDevice, no check.
- The window settings report a new choice in `restart_required`, so the menu can say "Restart to use the new GPU".

```gdscript
var gpus := GPUOptionButton.new()
gpus.gpu_selected.connect(func(index: int) -> void: print("GPU from the next start: ", index))
add_child(gpus)
```

```csharp
var gpus = new GpuOptionButton();
gpus.GpuSelected += (index) => GD.Print("GPU from the next start: ", index);
AddChild(gpus);
```

```cpp
GPUOptionButton *gpus = memnew(GPUOptionButton);
gpus->connect("gpu_selected", callable_mp(this, &MyMenu::_on_gpu));
add_child(gpus);
```

## Picking a window

- Entries: the root window, then every `Window` node in the tree (popups are left out), by title or node name.
- The list follows windows that are added or removed, in the next frame. `get_selected_window()` returns the window.

```gdscript
var windows := WindowOptionButton.new()
windows.window_selected.connect(func(window: Window) -> void: print("Window: ", window.title))
add_child(windows)
```

```csharp
var windows = new WindowOptionButton();
windows.WindowSelected += (window) => GD.Print("Window: ", window.Title);
AddChild(windows);
```

```cpp
WindowOptionButton *windows = memnew(WindowOptionButton);
windows->connect("window_selected", callable_mp(this, &MyTool::_on_window));
add_child(windows);
```

## Picking an input action

- Entries: the actions of the `InputMap`; Godot's `ui_*` actions only with `show_builtin_actions`.
- Each entry shows the [input icon](Input-Icons) of the first event of its action, when a set has one.
- Added, removed or renamed actions show up in the next frame. Pair it with a rebind button in [Input Map Settings](Input-Map-Settings).

```gdscript
var actions := InputActionOptionButton.new()
actions.action_selected.connect(func(action: StringName) -> void: print("Rebind ", action))
add_child(actions)
```

```csharp
var actions = new InputActionOptionButton();
actions.ActionSelected += (action) => GD.Print("Rebind ", action);
AddChild(actions);
```

```cpp
InputActionOptionButton *actions = memnew(InputActionOptionButton);
actions->connect("action_selected", callable_mp(this, &MyMenu::_on_action));
add_child(actions);
```

## Picking a voice

- Entries: "Default" (an empty voice id), then the voices of `DisplayServer.tts_get_voices()` whose language starts with `voice_language`: `Microsoft Zira (en_US)`.
- The voice id works with `DisplayServer.tts_speak()` and a [TTS persona](Text-To-Speech).
- With `audio/general/text_to_speech` off, or without text-to-speech on the platform, only "Default" is listed and the button is disabled.

```gdscript
var voices := TTSVoiceOptionButton.new()
voices.voice_language = "en"
voices.voice_selected.connect(func(voice: String) -> void: print("Voice: ", voice))
add_child(voices)
```

```csharp
var voices = new TtsVoiceOptionButton();
voices.VoiceLanguage = "en";
voices.VoiceSelected += (voice) => GD.Print("Voice: ", voice);
AddChild(voices);
```

```cpp
TTSVoiceOptionButton *voices = memnew(TTSVoiceOptionButton);
voices->set_voice_language("en");
voices->connect("voice_selected", callable_mp(this, &MyMenu::_on_voice));
add_child(voices);
```

## Saving the choice

| Button | `apply_to_settings` writes | Follows |
|---|---|---|
| `InputDeviceOptionButton` | `InputSettings.first_player_device_id` | `first_player_device_id_changed` |
| `ScreenOptionButton` | `WindowSettings.screen` | `screen_changed` |
| `ResolutionOptionButton` | `WindowSettings.window_size` | `window_size_changed`, `screen_changed` |
| `GPUOptionButton` | `WindowSettings.gpu_index` (next start) | `gpu_index_changed` |

```gdscript
devices.apply_to_settings = true
```

## Behaviour

- The lists are built when a button enters the tree and each time its popup opens; the input device list also on `Input.joy_connection_changed`.
- A stored value the system does not report (unplugged gamepad, removed screen, missing GPU or voice) stays in the list.
- `WindowOptionButton`, `InputActionOptionButton` and `TTSVoiceOptionButton` only pick; they write no settings.
- Device 0 is the keyboard, the mouse and the first gamepad: the button keeps the entry the player picked; set from code, the gamepad entry wins.
- Gamepad entries show the [input icon](Input-Icons) of their family when one is set.
- In the editor the lists stay empty (items would be saved into the scene).

## Platforms

- Windows, Linux, macOS: all screens, gamepads and GPUs (Forward+ and Mobile).
- Web: one screen; no GPU list (the button shows only "Automatic"); text-to-speech voices of the browser; a gamepad shows up after its first button press; the resolution list only shows sizes, the browser decides the canvas.
- Android, iOS: one screen and a fixed window size; hide the resolution picker with `OS.has_feature("mobile")`.

## Test project

- [`device-option-buttons`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/device-option-buttons): `Example` and `Test` in GDScript and C#.
