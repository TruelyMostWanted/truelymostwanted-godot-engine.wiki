# Audio Bus Mute Button

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#953](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/953)

A button that turns the sound of one audio bus off and on and shows its state. This page builds an audio menu with a slider and a mute button per bus. Related: [[Audio-Bus-Slider]], [[Audio-Bus-Settings]], [[Class-AudioBusMuteButton]].

<!-- toc -->
**Contents**

1\. [Where you see it](#where-you-see-it)<br>
2\. [Data model and files](#data-model-and-files)<br>
3\. [Use it](#use-it)<br>
&emsp;3.1\. [1. One button for all sound](#1-one-button-for-all-sound)<br>
&emsp;3.2\. [2. A button next to a slider](#2-a-button-next-to-a-slider)<br>
&emsp;3.3\. [3. React to a click](#3-react-to-a-click)<br>
&emsp;3.4\. [4. A key for it](#4-a-key-for-it)<br>
&emsp;3.5\. [5. Own pictures and touch](#5-own-pictures-and-touch)<br>
&emsp;3.6\. [6. Do not save it](#6-do-not-save-it)<br>
&emsp;3.7\. [When something goes wrong](#when-something-goes-wrong)<br>
&emsp;3.8\. [C++ (GDExtension)](#c-gdextension)<br>
4\. [Example](#example)<br>
5\. [Further](#further)
<!-- /toc -->

## Where you see it

Next to the slider of a bus, or alone in a corner of the game:

The audio menu of the test project, with the bus Music muted:

![Audio menu with three sliders and mute buttons, Music muted, and one mute button alone in the corner](images/Audio-Bus-Mute-Button/audio-menu.png)

## Data model and files

- The scene saves only the name of the bus and if the choice is kept.
- The choice of the player is in `user://settings/audio_bus.ini`, see [Audio Bus Settings](Audio-Bus-Settings).
- The example needs the buses `Music` and `Effects` in the **Audio** dock, and this scene:
  - `AudioMenu` (VBoxContainer) with the script below
    - `Music` (HBoxContainer)
      - `Title` (Label), `Volume` (AudioBusHSlider), `Mute` (AudioBusMuteButton)
    - `Effects` (HBoxContainer) with the same three nodes

## Use it

### 1. One button for all sound

Add an `AudioBusMuteButton` to any scene and run it. It mutes "Master", and no script is needed. The player's choice is back after a restart.

### 2. A button next to a slider

In the inspector, set `bus_name` of `Volume` and `Mute` to the same bus. The list shows the buses of the project. If the bus does not exist, the scene dock shows a warning:

![The inspector with the list of buses, and the warning in the scene dock for a bus that does not exist](images/Audio-Bus-Mute-Button/final-inspector-mute-button.png)

Or set both in a script. With `mute_on_zero`, the slider mutes the bus at 0, and the button shows it.

**GDScript**
```gdscript
extends VBoxContainer

func _ready() -> void:
	$Music/Volume.bus_name = &"Music"
	$Music/Volume.mute_on_zero = true
	$Music/Mute.bus_name = &"Music"
```

**C#**
```csharp
using Godot;

public partial class AudioMenu : VBoxContainer
{
    public override void _Ready()
    {
        var volume = GetNode<AudioBusHSlider>(path: "Music/Volume");
        volume.BusName = "Music";
        volume.MuteOnZero = true;
        GetNode<AudioBusMuteButton>(path: "Music/Mute").BusName = "Music";
    }
}
```

**C++ (GDExtension)**
```cpp
void AudioMenu::_ready() {
	Slider *volume = get_node<Slider>("Music/Volume");
	volume->set("bus_name", StringName("Music"));
	volume->set("mute_on_zero", true);
	get_node<Button>("Music/Mute")->set("bus_name", StringName("Music"));
}
```

Mute the music and unmute it again: the slider has not moved, and the music is as loud as before. If the slider is at 0, unmuting alone changes nothing you can hear. The player has to move the slider.

### 3. React to a click

`toggled` tells you what the player did, for example to show a hint:

**GDScript**
```gdscript
func _ready() -> void:
	$Music/Mute.toggled.connect(_on_music_toggled)

func _on_music_toggled(muted: bool) -> void:
	$Music/Title.text = "Music (off)" if muted else "Music"
```

**C#**
```csharp
public override void _Ready()
{
    GetNode<AudioBusMuteButton>(path: "Music/Mute").Toggled += OnMusicToggled;
}

private void OnMusicToggled(bool muted)
{
    GetNode<Label>(path: "Music/Title").Text = muted ? "Music (off)" : "Music";
}
```

**C++ (GDExtension)**
```cpp
void AudioMenu::_ready() {
	get_node<Button>("Music/Mute")->connect("toggled", callable_mp(this, &AudioMenu::_on_music_toggled));
}

void AudioMenu::_on_music_toggled(bool p_muted) {
	get_node<Label>("Music/Title")->set_text(p_muted ? "Music (off)" : "Music");
}
```

A change from outside, such as a slider at 0, changes the picture but emits nothing. `button_pressed` always tells you the state.

### 4. A key for it

Every button in Godot has a `shortcut`. With M, the player mutes the music without the mouse:

**GDScript**
```gdscript
func _ready() -> void:
	var key := InputEventKey.new()
	key.keycode = KEY_M
	var shortcut := Shortcut.new()
	shortcut.events = [key]
	$Music/Mute.shortcut = shortcut
```

**C#**
```csharp
public override void _Ready()
{
    var key = new InputEventKey();
    key.Keycode = Key.M;
    var shortcut = new Shortcut();
    shortcut.Events = new Godot.Collections.Array { key };
    GetNode<AudioBusMuteButton>(path: "Music/Mute").Shortcut = shortcut;
}
```

**C++ (GDExtension)**
```cpp
void AudioMenu::_ready() {
	Ref<InputEventKey> key;
	key.instantiate();
	key->set_keycode(KEY_M);
	Array events;
	events.push_back(key);
	Ref<Shortcut> shortcut;
	shortcut.instantiate();
	shortcut->set_events(events);
	get_node<Button>("Music/Mute")->set_shortcut(shortcut);
}
```

### 5. Own pictures and touch

Set the theme icons `muted` and `unmuted`, for one button as here or in the theme of the game. Take two shapes, not only two colors, so color-blind players see the difference. For a finger, make the button 44 x 44 px:

**GDScript**
```gdscript
func _ready() -> void:
	var mute: AudioBusMuteButton = $Music/Mute
	mute.add_theme_icon_override("muted", preload("res://ui/note_off.svg"))
	mute.add_theme_icon_override("unmuted", preload("res://ui/note_on.svg"))
	mute.custom_minimum_size = Vector2(44, 44)
	mute.expand_icon = true
```

**C#**
```csharp
public override void _Ready()
{
    var mute = GetNode<AudioBusMuteButton>(path: "Music/Mute");
    mute.AddThemeIconOverride(name: "muted", texture: GD.Load<Texture2D>(path: "res://ui/note_off.svg"));
    mute.AddThemeIconOverride(name: "unmuted", texture: GD.Load<Texture2D>(path: "res://ui/note_on.svg"));
    mute.CustomMinimumSize = new Vector2(x: 44, y: 44);
    mute.ExpandIcon = true;
}
```

**C++ (GDExtension)**
```cpp
void AudioMenu::_ready() {
	Ref<Texture2D> note_off = ResourceLoader::get_singleton()->load("res://ui/note_off.svg");
	Ref<Texture2D> note_on = ResourceLoader::get_singleton()->load("res://ui/note_on.svg");
	Button *mute = get_node<Button>("Music/Mute");
	mute->add_theme_icon_override("muted", note_off);
	mute->add_theme_icon_override("unmuted", note_on);
	mute->set_custom_minimum_size(Vector2(44, 44));
	mute->set_expand_icon(true);
}
```

![Every state of the button, in two rows](images/Audio-Bus-Mute-Button/final-mute-button-states.png)

- **First row, enlarged:** sound on, muted, mouse over, focused, disabled with sound on, disabled and muted.
- **Second row:** the normal size, with a text, 44 x 44 px for touch, with own pictures. Each once with sound on and once muted.

A screen reader says "Mute Music" and if the button is on. With your own text or `accessibility_name`, it says that instead.

### 6. Do not save it

For a button that counts only until the game ends, such as in a cutscene, set `store` to `false`.

**GDScript**
```gdscript
$Music/Mute.store = false
```

**C#**
```csharp
GetNode<AudioBusMuteButton>(path: "Music/Mute").Store = false;
```

**C++ (GDExtension)**
```cpp
get_node<Button>("Music/Mute")->set("store", false);
```

In a menu with Apply and Cancel, keep `store` on. The button shows the new choice at once, the sound changes with Apply, and Cancel takes it back. See [Audio Bus Settings](Audio-Bus-Settings#using-the-api).

### When something goes wrong

| What you see | Why |
|---|---|
| 'The project has no audio bus "Musik".' in the scene dock | The bus was renamed, removed or misspelled. |
| 'There is no audio bus "Musik", so the button "Mute" does nothing.' in the console | The same, while the game runs. |
| The button shows sound on, but you hear nothing | The volume is 0, "Master" is muted, or "Mute Game" is on in the editor. |
| The choice is gone after a restart | `store` is off, the bus is not a player bus, or `settings/audio_bus/store_mute` is off. |
| The button does nothing in the editor | That is right. It would mute the editor's own buses. |

### C++ (GDExtension)

The C++ examples above reach `bus_name`, `mute_on_zero` and `store` with `set()` and use the nodes as `Button` and `Slider`. godot-cpp knows `AudioBusMuteButton` and `AudioBusHSlider` by name only if you regenerate `extension_api.json` with this engine. Register `AudioMenu` in your extension like any other class.

## Example

In GDScript and C#: [`minimal-test-projects/audio-bus-mute-button`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/audio-bus-mute-button)

The audio menu from above with three buses, and one mute button alone in the corner.

## Further

- Works on Windows, Linux, macOS, Android, iOS and the web.
- The button mutes one bus. For a group of sounds, send them to one bus first.
- Issue: [#953](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/953)
