# AudioBusMuteButton

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#953](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/953)

**Inherits:** [Button](https://docs.godotengine.org/en/stable/classes/class_button.html)

A button that mutes and unmutes one audio bus and shows if it is muted.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Theme Properties](#theme-properties)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [bus_name](#bus_name)<br>
&emsp;5.2\. [store](#store)<br>
6\. [Decisions](#decisions)<br>
7\. [Example](#example)<br>
8\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** mutes one audio bus with a click and shows the state of that bus.
- **Does not:** change the volume (that is [AudioBusHSlider](Class-AudioBusHSlider)), save the settings file (that is [AudioBusSettingsServer](Class-AudioBusSettingsServer)), or show the "Mute Game" switch of the editor.
- **Used by:** audio menus, the HUD of a game, the user's scripts.
- **Data model:** [#1358](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1358), model `AudioBusMuteButton`

## Description

Put it next to an audio bus slider, or alone into a corner of the game. Without any setting it mutes "Master", so all sound. The sketches are in the mockup [#1357](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1357).

- **State:** the button is pressed while the bus is muted, so `button_pressed` is `true`.
- **Changes from outside:** the button looks at the bus once per frame, also while the game is paused. It follows a slider, a second button, a script and a new bus layout.
- **Signal:** `toggled` is emitted for a click and when a script sets `button_pressed`. A change from outside emits nothing. To hear every saved change, use `bus_mute_changed` of [AudioBusSettingsServer](Class-AudioBusSettingsServer).
- **Script:** `button_pressed = true` works like a click and mutes the bus. `set_pressed_no_signal()` changes only the picture, and the next frame takes it back.
- **Volume:** it never changes. Unmuted, the bus is as loud as before. At volume 0 you hear nothing, muted or not.
- **Apply and Cancel:** with `APPLY_MODE_MANUAL` in [AudioBusSettingsServer](Class-AudioBusSettingsServer), the button shows the new choice at once, and the sound changes with `apply()`. After `revert()` the button shows the old state.
- **Missing bus:** the scene dock shows a warning. In the game, a click gives an error in the console and mutes nothing, and the button goes back to sound on. `toggled` is emitted all the same. If the bus comes back, the button works again.
- **Renamed bus:** the button does not follow the new name, it counts as missing.
- **Editor:** the button changes no bus and always shows sound on. The pressed state is not in the inspector and not in the scene file.
- **Icon:** the button sets `icon` by itself. An own one is replaced at the next change, so use the theme icons `muted` and `unmuted`. With `expand_icon` they grow with the button.
- **Toggle mode:** leave `toggle_mode` on. Off, it unmutes the bus once, and after that the button neither mutes nor shows the state. Leave `button_group` empty, the other buttons of a group would unmute the bus.
- **Input:** as in every `Button`: mouse, touch, Enter, Space, gamepad A, and a key of your choice in `shortcut`.
- **Screen reader:** reads the text, else the tooltip, else "Mute" and the name of the bus, such as "Mute Music", and if the button is on. `accessibility_name` changes it. All of it goes through the translations of the game.

Like every control in the scene tree, use it only on the main thread. From another thread, use `call_deferred()`. It works the same on all platforms and on the web.

**GDScript**

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `StringName` | [bus_name](#bus_name) = `&"Master"` |
| 0.4.0 | `bool` | [store](#store) = `true` |

## Theme Properties

| Version | Type | Name | Description |
|---|---|---|---|
| 0.4.0 | `Texture2D` | muted = speaker with a cross | Picture while the bus is muted. |
| 0.4.0 | `Texture2D` | unmuted = speaker with waves | Picture while the bus is not muted. |

Boxes, colors and the frame of the focus come from `Button`. A disabled button draws the same picture in grey.

## Property Descriptions

### bus_name
`StringName` **bus_name** = `&"Master"`
- `void set_bus_name(value: StringName)`
- `StringName get_bus_name()`

The bus that the button mutes. The inspector offers the buses of the project. A new name does not change the old bus, and the button shows the state of the new one. On invalid input: an empty name or a bus that does not exist gives a warning in the scene dock, and a click gives an error in the console and mutes nothing.

### store
`bool` **store** = `true`
- `void set_store(value: bool)`
- `bool is_store()`

If `true`, the choice of the player goes through [AudioBusSettingsServer](Class-AudioBusSettingsServer) and is back after a restart. If `false`, only `AudioServer` changes and nothing is saved. No input is invalid: for a bus that is not a player bus, or with the project setting `settings/audio_bus/store_mute` off, `true` works like `false`.

## Decisions

| Question | Decision | Example |
|---|---|---|
| What is the class called? | Like the slider, with the job in the name. (decided by the agent, 2026-12-20) | `AudioBusHSlider`, `AudioBusMuteButton` |
| Why is "Master" the default, and empty at the slider? | A mute button alone is for all sound. The slider needs the empty name for a plain slider in the editor. (decided by the agent, 2026-12-20) | `add_child(AudioBusMuteButton.new())` mutes everything. |
| Is there a `muted` property? | No, `button_pressed` is that already. (decided by the agent, 2026-12-20) | `if $Mute.button_pressed:` |
| Is there a `toggle_mute()` as at the slider? | No. Set `button_pressed`, or give the button a `shortcut`. (decided by the agent, 2026-12-20) | `$Mute.button_pressed = not $Mute.button_pressed` |
| Why no signal for changes from outside? | A signal that answers the script's own change easily runs in circles. (decided by the agent, 2026-12-20) | `AudioServer.set_bus_mute(0, true)`: new picture, no `toggled`. |
| What are the theme icons called? | `muted` and `unmuted`, as `checked` and `unchecked`. (decided by the agent, 2026-12-20) | `mute.add_theme_icon_override("muted", my_picture)` |

## Example

```gdscript
func _ready() -> void:
	var mute := AudioBusMuteButton.new()
	mute.bus_name = &"Music"
	mute.toggled.connect(_on_mute_toggled)
	add_child(mute)

func _on_mute_toggled(muted: bool) -> void:
	print(muted)  # true after the first click
```

**C#**
```csharp
public override void _Ready()
{
    var mute = new AudioBusMuteButton();
    mute.BusName = "Music";
    mute.Toggled += OnMuteToggled;
    AddChild(node: mute);
}

private void OnMuteToggled(bool muted)
{
    GD.Print(muted);  // True after the first click
}
```

## Guides

- [Audio-Bus-Mute-Button](Audio-Bus-Mute-Button)
