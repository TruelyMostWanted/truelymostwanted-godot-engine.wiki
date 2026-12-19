# Soundboards

> **Status:** 🟡 Planned · Docs: [##1187](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/#1187) · Version: 0.4.0

A soundboard is a set of colored pads that play sounds by mouse, finger, key, gamepad or MIDI. This page builds a drum kit and a board with background noise for a game master. Every name is explained in [[Class-AudioStreamPad]], [[Class-Pad]] and [[Class-SoundBank]].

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
&emsp;4.6\. [6. Build a board from the bank](#6-build-a-board-from-the-bank)<br>
&emsp;4.7\. [7. Play a sound without a pad](#7-play-a-sound-without-a-pad)<br>
&emsp;4.8\. [8. Make your own pad](#8-make-your-own-pad)<br>
&emsp;4.9\. [When something goes wrong](#when-something-goes-wrong)<br>
&emsp;4.10\. [C++ (GDExtension)](#c-gdextension)<br>
5\. [Example](#example)<br>
6\. [Further](#further)<br>
7\. [Measurements](#measurements)
<!-- /toc -->

## When to use it

| You want | Take |
|---|---|
| Pads that play sounds and loops | `AudioStreamPad` |
| A pad that does something else | Your own class that extends `Pad` |
| Pads with fades and queues, or a board that players write as a file | [[Audio-Commands]] |
| A click sound for menu buttons | A theme |

## Where you see it

![Sketch of four boards: a drum kit, a board for a game master, a phone with two fingers and a board with two pages](images/Soundboards/game-soundboards.png)

A pad at rest is dark. It gets its full color while it is pressed or while its loop plays:

![Sketch of a pad in four colors: at rest, mouse over, pressed, on, focus and disabled](images/Soundboards/pad-states.png)

<!-- chapter 3: screenshot images/Soundboards/drum-kit.png -->

## Data model and files

- `drums.tres` is a `SoundBank`: it maps names to sounds.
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

### 6. Build a board from the bank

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

### 7. Play a sound without a pad

The scripts of the game can use the same bank. `sfx` is a channel of your [mixer](Audio-Mixer):

```gdscript
AudioMixerServer.play_one_shot(&"sfx", bank.sounds[&"drum_1"])
```

```csharp
AudioMixerServer.PlayOneShot(channel: "sfx", stream: Bank.Sounds["drum_1"]);
```

To press a pad from a script, call `press()`. It lights up and plays.

### 8. Make your own pad

Extend `Pad` and override `_pressed()`. Color, keys and MIDI are there already. This one sets a light, brighter for a harder hit:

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

### When something goes wrong

The game goes on in each case.

| What you see | Why |
|---|---|
| An error with the name of a sound | The name is not in the bank, or has no sound there. |
| The pad is silent, without an error | It has no bank or no name. The Scene dock shows a warning. |
| MIDI does nothing | `OS.open_midi_inputs()` is missing, or on Windows another program uses the device. |
| A loop does not stop | "Toggle Mode" is off. Call `stop()`, and turn it on. |
| The pad plays too late | Lower "Output Latency" in the project settings, under Audio > Driver. |

![Sketch of the errors in the debugger: a wrong name, a name without a sound, a wrong note and no MIDI on this system](images/Soundboards/debugger-errors.png)

### C++ (GDExtension)

<!-- chapter 3: example with a class that extends Pad -->

## Example

<!-- chapter 3: link to the folder soundboards in the test project -->

## Further

- Pads work on Windows, Linux, macOS, Android, iOS and the web, also without threads.
- MIDI works on Windows, Linux, macOS and in browsers with Web MIDI. The browser asks the player first. iOS and Android have no MIDI in Godot.
- On the web, sound starts after the first click. An `AudioStreamRandomizer` starts later there than a plain sound.
- Hidden pads do not react, so pages of pads can share keys and notes.
- Related: [[Audio-Mixer]], [[Audio-Commands]], [[Audio-Player-Fades-And-Playlists]], [[Class-CallableButton]]
- Issue: #929

## Measurements

<!-- chapter 3: 16 pads in one frame against 16 calls of AudioStreamPlayer.play() -->
