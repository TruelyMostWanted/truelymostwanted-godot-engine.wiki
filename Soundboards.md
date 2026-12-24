# Soundboards

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#929](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/929)

A soundboard is a set of colored pads that play sounds by mouse, finger, key, gamepad or MIDI. This page builds a drum kit and a board with background noise for a game master. Every name is explained in [[Class-AudioStreamPad]], [[Class-Pad]], [[Class-PadConfig]] and [[Class-SoundBank]].

<!-- toc -->
**Contents**

1\. [When to use it](#when-to-use-it)<br>
2\. [Where you see it](#where-you-see-it)<br>
3\. [Data model and files](#data-model-and-files)<br>
4\. [Use it](#use-it)<br>
&emsp;4.1\. [1. Name the sounds](#1-name-the-sounds)<br>
&emsp;4.2\. [2. Add a pad](#2-add-a-pad)<br>
&emsp;4.3\. [3. Play it with keys](#3-play-it-with-keys)<br>
&emsp;4.4\. [4. Play it with MIDI](#4-play-it-with-midi)<br>
&emsp;4.5\. [5. Switch loops on and off](#5-switch-loops-on-and-off)<br>
&emsp;4.6\. [6. Share the settings in a file](#6-share-the-settings-in-a-file)<br>
&emsp;4.7\. [7. Build a board from the bank](#7-build-a-board-from-the-bank)<br>
&emsp;4.8\. [8. Play a sound without a pad](#8-play-a-sound-without-a-pad)<br>
&emsp;4.9\. [9. Make your own pad](#9-make-your-own-pad)<br>
&emsp;4.10\. [10. Give all pads your own look](#10-give-all-pads-your-own-look)<br>
&emsp;4.11\. [When something goes wrong](#when-something-goes-wrong)<br>
&emsp;4.12\. [C++ (GDExtension)](#c-gdextension)<br>
5\. [Example](#example)<br>
6\. [Further](#further)<br>
7\. [Measurements](#measurements)
<!-- /toc -->

## When to use it

| You want | Take |
|---|---|
| Pads that play sounds and loops | `AudioStreamPad` |
| The same pad on several boards, or one color for many pads | `PadConfig` |
| A pad that does something else | Your own class that extends `Pad` |
| Pads with fades and queues, or a board that players write as a file | [[Audio-Commands]] |
| A click sound for menu buttons | A theme |

## Where you see it

![Sketch of four boards: a drum kit, a board for a game master, a phone with two fingers and a board with two pages](images/Soundboards/game-soundboards.png)

A pad at rest is dark. It gets its full color while it is pressed or while its loop plays:

![Sketch of a pad in four colors: at rest, mouse over, pressed, on, focus and disabled](images/Soundboards/pad-states.png)

![Screenshot of eight pads in a game: the upper four are at rest, the lower four are on](images/Soundboards/pads-on.png)

## Data model and files

- `drums.tres` is a `SoundBank`: it maps names to sounds.
- `rain.tres` is a `PadConfig`: the settings of one pad. It is optional, see [step 6](#6-share-the-settings-in-a-file).
- The scene holds the pads. Each one has the bank and one or more names.
  - `Soundboard` (PanelContainer)
    - `Board` (GridContainer)
      - `Kick`, `Snare`, `Rain` (AudioStreamPad)

## Use it

### 1. Name the sounds

1. Create a new resource `SoundBank` in the FileSystem dock and save it as `res://audio/drums.tres`.
2. Add one entry per sound: the name on the left, the sound on the right.

![Sketch of the sound bank in the inspector, and of pads with warnings in the Scene dock](images/Soundboards/editor-bank-and-warnings.png)

### 2. Add a pad

1. Add an `AudioStreamPad` to the scene. Write its text and pick a color.
2. Set "Sound Bank" to `drums.tres`.
3. Add an element to "Sound Names" and pick `drum_1` from the list.
4. Run the scene and click on the pad.

![Sketch of the inspector of a pad: filled in, the list of names and the list of MIDI notes](images/Soundboards/inspector-audio-stream-pad.png)

With two names, such as `drum_1` and `drum_2`, the pad plays both at once. For another sound on each press, put an `AudioStreamRandomizer` into the bank and use its name.

Duplicate the pad for the other sounds. To give many pads the same bank, select them all and set it once.

### 3. Play it with keys

Set "Shortcut" of the pad, as for every button: a new `Shortcut` with one `InputEventKey`. A gamepad button works the same way.

Enter and Space press the button that has the focus. Take other keys for pads, or set "Focus Mode" to "None".

### 4. Play it with MIDI

Open MIDI once when the game starts, for example in an autoload. Until you do, no note arrives. Phones have no MIDI in Godot, so the script leaves them out:

**GDScript**
```gdscript
# midi.gd
extends Node

func _ready() -> void:
	if not OS.has_feature("mobile"):
		OS.open_midi_inputs()

func _input(event: InputEvent) -> void:
	if event is InputEventMIDI and event.message == MIDI_MESSAGE_NOTE_ON:
		print("Note ", event.pitch, ", channel ", event.channel)
```

**C#**
```csharp
// Midi.cs
using Godot;

public partial class Midi : Node
{
    public override void _Ready()
    {
        if (!OS.HasFeature(tagName: "mobile"))
        {
            OS.OpenMidiInputs();
        }
    }

    public override void _Input(InputEvent @event)
    {
        if (@event is InputEventMidi midi && midi.Message == MidiMessage.NoteOn)
        {
            GD.Print($"Note {midi.Pitch}, channel {midi.Channel}");
        }
    }
}
```

Hit the pads of your device and read the notes in the output. Then set "Midi Note" of each pad. "Midi Channel" can stay on "Any".

A soft hit is quieter than a hard one. Turn off "Velocity Sensitive" if your device hits unevenly.

### 5. Switch loops on and off

Rain should go on until the second press:

1. Turn on "Loop" in the import settings of the sound.
2. Turn on "Toggle Mode" of the pad.

Forest, cave and tavern should not play at the same time. Give their pads the same `ButtonGroup`, with "Allow Unpress" on. Now a new one stops the one before, and a second press makes it quiet.

This button makes the whole board quiet. Put the pads into the node group "pads" first:

```gdscript
func _on_silence_pressed() -> void:
	get_tree().call_group(&"pads", &"stop")
```

```csharp
private void OnSilencePressed()
{
    GetTree().CallGroup(group: "pads", method: AudioStreamPad.MethodName.Stop);
}
```

### 6. Share the settings in a file

Rain is on the board for the forest and on the one for the harbor. Its text, color and key should stand in one place:

1. Create a new resource `PadConfig` in the FileSystem dock and save it as `res://pads/rain.tres`.
2. Set "Text" to "Rain", pick a color, and set "Shortcut" or "Midi Note".
3. Set "Pad Config" of both pads to `rain.tres`. Sounds and "Toggle Mode" stay on the pad.

![Sketch of a pad config in the inspector, of a pad that uses it, of two boards with the same pad and of three pads with one color](images/Soundboards/inspector-pad-config.png)

Change the color in the file, and both pads follow at once.

A file does not have to set everything. For a drum kit in one color, set only "Color" and "Midi Channel" in `drum_look.tres`, select all pads and give them the file. Each pad keeps its own text, key and note.

- If the file and the pad both set a value, the file wins. The field of the pad is gray then.
- If a script writes into the text, for example a countdown, leave "Text" of the file empty.
- To change one pad only, open the menu of "Pad Config" and choose "Make Unique".
- To translate the text, add the file under "Project Settings > Localization > Template Generation".

A script can change all pads of a file too, here when the night begins:

```gdscript
var rain: PadConfig = load("res://pads/rain.tres")

func _on_night_started() -> void:
	rain.color = Color.MIDNIGHT_BLUE
```

```csharp
private PadConfig _rain = ResourceLoader.Load<PadConfig>(path: "res://pads/rain.tres");

private void OnNightStarted()
{
    _rain.Color = Colors.MidnightBlue;
}
```

### 7. Build a board from the bank

A script can make one pad for each name:

```gdscript
# board.gd
extends GridContainer

@export var bank: SoundBank

func _ready() -> void:
	for sound_name in bank.sounds:
		var pad := AudioStreamPad.new()
		pad.text = sound_name
		pad.color = Color.from_hsv(randf(), 0.7, 0.9)
		pad.sound_bank = bank
		pad.sound_names = [sound_name]
		add_child(pad)
```

```csharp
// Board.cs
using Godot;

public partial class Board : GridContainer
{
    [Export] public SoundBank Bank { get; set; }

    public override void _Ready()
    {
        foreach (StringName soundName in Bank.Sounds.Keys)
        {
            AddChild(node: new AudioStreamPad
            {
                Text = soundName,
                Color = Color.FromHsv(hue: GD.Randf(), saturation: 0.7f, value: 0.9f),
                SoundBank = Bank,
                SoundNames = [soundName],
            });
        }
    }
}
```

### 8. Play a sound without a pad

The scripts of the game can use the same bank. `sfx` is a channel of your [mixer](Audio-Mixer):

```gdscript
AudioMixerServer.play_one_shot(&"sfx", bank.sounds[&"drum_1"])
```

```csharp
AudioMixerServer.PlayOneShot(channel: "sfx", stream: Bank.Sounds["drum_1"]);
```

To press a pad from a script, call `press()`. It lights up and plays.

### 9. Make your own pad

Extend `Pad` and override `_pressed()`. Color, keys, MIDI and the settings in a file are there already. This one sets a light, brighter for a harder hit:

```gdscript
class_name LightPad
extends Pad

@export var light: PointLight2D

func _pressed() -> void:
	light.energy = get_press_velocity()
```

```csharp
using Godot;

[GlobalClass]
public partial class LightPad : Pad
{
    [Export] public PointLight2D Light { get; set; }

    public override void _Pressed()
    {
        Light.Energy = GetPressVelocity();
    }
}
```

### 10. Give all pads your own look

All pads should be round. Each one keeps its own color:

1. Open the theme of your project and add the type `Pad`. If you have none, create a `Theme` and set it on the node "Soundboard".
2. Add a `StyleBoxFlat` as "panel". Make its background and its border white, the border 2 pixels wide, and set the corners to 20.
3. Run the scene. Every pad has the round box, tinted with its color: darker at rest, full while it plays.

![Sketch of the box panel in the theme editor, of the same box on one pad in the inspector, and of the boards in the game](images/Soundboards/inspector-pad-panel.png)

For one pad only, set "Panel" under "Theme Overrides > Styles" of that pad. With a picture, take a light one in a `StyleBoxTexture`, because the color can only make it darker. The frame of the focus is a box of its own, "focus". Make it round too if your pads are round.

![Sketch of pads with the default box, a round box, a picture, an own box for pressed and no box, each in all states](images/Soundboards/pad-boxes.png)

A script can do it too. This one makes all pads below the node "Soundboard" round, and gives the pad "Kick" a black box while it is pressed:

**GDScript**
```gdscript
# round_pads.gd
extends PanelContainer

@export var kick: Pad

func _ready() -> void:
	theme = Theme.new()
	theme.set_stylebox("panel", "Pad", _make_box(Color.WHITE))
	kick.add_theme_stylebox_override("pressed", _make_box(Color.BLACK))

func _make_box(background: Color) -> StyleBoxFlat:
	var box := StyleBoxFlat.new()
	box.bg_color = background
	box.border_color = Color.WHITE
	box.set_border_width_all(2)
	box.set_corner_radius_all(20)
	box.set_content_margin_all(12)
	return box
```

**C#**
```csharp
// RoundPads.cs
using Godot;

public partial class RoundPads : PanelContainer
{
    [Export] public Pad Kick { get; set; }

    public override void _Ready()
    {
        Theme = new Theme();
        Theme.SetStylebox(name: "panel", themeType: "Pad", texture: MakeBox(background: Colors.White));
        Kick.AddThemeStyleboxOverride(name: "pressed", stylebox: MakeBox(background: Colors.Black));
    }

    private static StyleBoxFlat MakeBox(Color background)
    {
        var box = new StyleBoxFlat { BgColor = background, BorderColor = Colors.White };
        box.SetBorderWidthAll(width: 2);
        box.SetCornerRadiusAll(radius: 20);
        box.SetContentMarginAll(offset: 12);
        return box;
    }
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/button.hpp>
#include <godot_cpp/classes/panel_container.hpp>
#include <godot_cpp/classes/style_box_flat.hpp>
#include <godot_cpp/classes/theme.hpp>

using namespace godot;

class RoundPads : public PanelContainer {
	GDCLASS(RoundPads, PanelContainer)

	static Ref<StyleBoxFlat> make_box(const Color &background) {
		Ref<StyleBoxFlat> box;
		box.instantiate();
		box->set_bg_color(background);
		box->set_border_color(Color("white"));
		box->set_border_width_all(2);
		box->set_corner_radius_all(20);
		box->set_content_margin_all(12);
		return box;
	}

protected:
	static void _bind_methods() {}

public:
	void _ready() override {
		Ref<Theme> look;
		look.instantiate();
		look->set_stylebox("panel", "Pad", make_box(Color("white")));
		set_theme(look);

		Button *kick = get_node<Button>("Board/Kick");
		kick->add_theme_stylebox_override("pressed", make_box(Color("black")));
	}
};
```

The black box is not tinted, because it is for one state only. The other states of "Kick" still show the round box in its color. Text on the black box has the font color of the theme, which is light. For a light box, set "font_pressed_color" too.

### When something goes wrong

The game goes on in each case.

| What you see | Why |
|---|---|
| An error with the name of a sound | The name is not in the bank, or has no sound there. The Scene dock shows a warning. |
| The pad is silent, without an error | It has no bank or no name. The Scene dock shows a warning. |
| MIDI does nothing | `OS.open_midi_inputs()` is missing, or on Windows another program uses the device. |
| A loop does not stop | "Toggle Mode" is off. Call `stop()`, and turn it on. |
| A new text or color of the pad does not show | Its `PadConfig` sets the same value. Change it there, or empty it there. |
| Boxes that the theme sets for `Button` do not show on pads | They are for normal buttons. Set them for the type `Pad`. |
| A pad with an own box stays dark | The box or its picture is dark. Take a white or light one, the color makes it darker. |
| Other pads change too | They share the `PadConfig`. Choose "Make Unique" in the menu of "Pad Config". |
| The pad plays too late | Lower "Output Latency" in the project settings, under Audio > Driver. |

![Sketch of the errors in the debugger: a wrong name, a name without a sound, a wrong note and no MIDI on this system](images/Soundboards/debugger-errors.png)

### C++ (GDExtension)

The C++ example of step 10 needs only classes of Godot, because a pad is a `Button` and `Pad` is the name of a type in the theme. Register `RoundPads` in your extension like any other class.

## Example

In GDScript and C#: [`minimal-test-projects/soundboards`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/soundboards)

## Further

- Pads work on Windows, Linux, macOS, Android, iOS and the web, also without threads.
- MIDI works on Windows, Linux, macOS and in browsers with Web MIDI. The browser asks the player first. iOS and Android have no MIDI in Godot.
- On the web, sound starts after the first click. An `AudioStreamRandomizer` starts later there than a plain sound.
- Hidden pads do not react, so pages of pads can share keys and notes.
- Related: [[Audio-Mixer]], [[Audio-Commands]], [[Audio-Player-Fades-And-Playlists]], [[Class-CallableButton]]
- Issue: #929

## Measurements

AMD Ryzen 9 9900X, Windows 11, Mono editor, debug build. Five runs, the median counts.

| What | Expected | Measured |
|---|---|---|
| 16 pads pressed in one frame against 16 calls of `AudioStreamPlayer.play()` | at most 1.5 times | 1.41 times |
| Files read by a press | 0 | 0 |
