# Pad

> **Status:** 🟡 Planned · Contract: [#1184](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1184) · Version: 0.4.0

**Inherits:** [Button](https://docs.godotengine.org/en/stable/classes/class_button.html) < [BaseButton](https://docs.godotengine.org/en/stable/classes/class_basebutton.html) < [Control](https://docs.godotengine.org/en/stable/classes/class_control.html)

A colored button that reacts on press, also to a MIDI note.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Tutorials](#tutorials)<br>
4\. [Properties](#properties)<br>
5\. [Methods](#methods)<br>
6\. [Constants](#constants)<br>
7\. [Property Descriptions](#property-descriptions)<br>
&emsp;7.1\. [action_mode](#action_mode)<br>
&emsp;7.2\. [color](#color)<br>
&emsp;7.3\. [midi_channel](#midi_channel)<br>
&emsp;7.4\. [midi_note](#midi_note)<br>
&emsp;7.5\. [pad_config](#pad_config)<br>
8\. [Method Descriptions](#method-descriptions)<br>
&emsp;8.1\. [get_press_velocity](#get_press_velocity)<br>
9\. [Open Names](#open-names)<br>
10\. [Decisions](#decisions)
<!-- /toc -->

## Responsibility

- **Does:** turns a press by mouse, finger, key, gamepad or MIDI note into one press with a strength, and shows a color.
- **Does not:** hold settings for several pads (that is [PadConfig](Class-PadConfig)), play sounds (that is [AudioStreamPad](Class-AudioStreamPad)) or run calls from a resource (that is [CallableButton](Class-CallableButton)).
- **Used by:** [AudioStreamPad](Class-AudioStreamPad), the user's scripts and own pads. Planned: `CallablePad` (#955) and `EventPad` (#1239).
- **Data model:** [#1185](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1185), `Pad`.

## Description

Use a `Pad` for a board of colored buttons, such as a drum machine or a skill bar. It works like every `Button`, with the signals `pressed` and `toggled`. For an own kind of pad, extend it and override `_pressed()`.

- **On press:** `action_mode` is `ACTION_MODE_BUTTON_PRESS` by default. Several fingers can press several pads at once.
- **Key and gamepad:** set `shortcut`, as for every button. A held key presses once. If two pads have the same key, only one is pressed.
- **MIDI:** set `midi_note` and call `OS.open_midi_inputs()` once when the game starts. A pad never opens MIDI itself. All pads with the note are pressed. A note that ends does nothing.
- **Light:** a key, a gamepad button, a MIDI note or `press()` lights the pad for a moment, if `shortcut_feedback` is on. The time is the project setting `gui/timers/button_shortcut_feedback_highlight_time`.
- **Hidden or disabled:** the pad does not react to keys and notes. Pages of pads can share them.
- **Settings in a file:** set `pad_config`, if several pads share a look or the same pad is on several boards. Without it, the pad uses its own values. The table at [pad_config](#pad_config) says which value counts.

In the editor, a pad does not react to MIDI. It works on all platforms and on the web. MIDI works on Windows, Linux, macOS and in browsers with Web MIDI, not on iOS and Android. As every `Control`, use it from the main thread.

**GDScript**
```gdscript
class_name LightPad
extends Pad

@export var light: PointLight2D

func _ready() -> void:
	color = Color.ORANGE
	midi_note = 36

func _pressed() -> void:
	light.energy = get_press_velocity()
```

**C#**
```csharp
[GlobalClass]
public partial class LightPad : Pad
{
    [Export] public PointLight2D Light { get; set; }

    public override void _Ready()
    {
        Color = Colors.Orange;
        MidiNote = 36;
    }

    public override void _Pressed()
    {
        Light.Energy = GetPressVelocity();
    }
}
```

## Tutorials

- [Soundboards](Soundboards)

## Properties

| Type | Name | Default |
|---|---|---|
| `ActionMode` | [action_mode](#action_mode) | `0` (overrides `BaseButton`) |
| `Color` | [color](#color) | `Color(0.45, 0.45, 0.5, 1)` |
| `int` | [midi_channel](#midi_channel) | `-1` |
| `int` | [midi_note](#midi_note) | `-1` |
| `PadConfig` | [pad_config](#pad_config) | `null` |

## Methods

| Return | Signature |
|---|---|
| `float` | [get_press_velocity](#get_press_velocity)() const |

## Constants

| Constant | Value | Description |
|---|---|---|
| `MIDI_CHANNEL_ANY` | -1 | The pad listens to all channels. |
| `MIDI_NOTE_NONE` | -1 | The pad does not listen to MIDI. |

## Property Descriptions

### action_mode
`ActionMode` **action_mode**

The property of `BaseButton`, with another default: a pad reacts on press, a button when it is released. Keys and MIDI notes always react on press. On invalid input: as in `BaseButton`.

### color
`Color` **color**

Color of the pad. The boxes of the theme type `Pad` are gray and take this color: darker at rest, full while pressed or switched on. Text and icon are black or white, whichever reads better. A font color set on the pad itself wins. A color in `pad_config` counts instead of this one.

On invalid input: there is none. With an alpha below 1, the pad is see-through.

### midi_channel
`int` **midi_channel**

Channel of the note, from 0 to 15, or `MIDI_CHANNEL_ANY`. Most devices count from 1, so their channel 10 is 9 here. A channel in `pad_config` counts instead of this one. On invalid input: any other number gives an error and the old value stays.

### midi_note
`int` **midi_note**

MIDI note that presses the pad, from 0 to 127, or `MIDI_NOTE_NONE`. The inspector shows the names too, 60 is C4. Some devices call the same note C3. A note in `pad_config` counts instead of this one. On invalid input: any other number gives an error and the old value stays.

### pad_config
`PadConfig` **pad_config**

Optional file with text, icon, color, shortcut, MIDI note and MIDI channel. Several pads can share it. A change in the file shows at once on all of them, also in the editor.

| Case | What counts |
|---|---|
| The file sets a value | The value of the file. The field of the pad is gray in the inspector. |
| The file leaves it empty | The own value of the pad. |
| A script sets `text` while the file has a text | The text of the file. The new one is stored and counts as soon as the file has none. |
| `pad_config` is `null` | The own values of the pad. |

The file never changes the own values of the pad. `text`, `icon`, `shortcut`, `color`, `midi_note` and `midi_channel` always return the own values, and only those are saved in the scene. To read what the file says, ask the file: `pad.pad_config.text`. A new file does not press or release the pad.

On invalid input: there is none, a file without any value changes nothing.

## Method Descriptions

### get_press_velocity
`float` **get_press_velocity**() const

Returns how hard the last press was, above 0.0 and up to 1.0. Only MIDI has a strength. Mouse, finger, key, gamepad and `press()` give 1.0. Before the first press it is 1.0. The value is set before `_pressed()` and the signal `pressed`. There is no invalid input.

## Open Names

- `Pad`: the name from #929. One alternative: `PadButton`, longer, but nobody thinks of a gamepad.
- `get_press_velocity()`: MIDI calls it velocity. One alternative: `get_press_strength()`, as `Input.get_action_strength()`.
- `pad_config`: like `label_settings` of `Label`. One alternative: `config`, shorter, but own pads often have a variable with that name.

## Decisions

| Question | Decision | Example |
|---|---|---|
| Why a `Button` and not a new `Control`? | Text, icon, focus, groups and shortcuts are there already. (decided by the agent, 2026-12-19) | `pad.button_group = moods` |
| Why no own signal? | `pressed` is there. The strength is asked when somebody needs it. (decided by the agent, 2026-12-19) | `pad.pressed.connect(_on_hit)` |
| Why no list of notes? | One pad, one note, as on the device. A second pad can take the same note. (decided by the agent, 2026-12-19) | `pad.midi_note = 36` |
| Why does the game open MIDI? | The browser asks the player, and Windows takes the device from other programs. The game knows the right moment. (decided by the agent, 2026-12-19) | `OS.open_midi_inputs()` |
| Pad and file set the same value. Which wins? | The file. Who sets a file wants to see it. (decided by the agent, 2026-12-20) | `pad.pad_config = rain` |
| Why not MIDI in `Shortcut`? | That changes the input of the whole engine. It is an idea of its own. (decided by the agent, 2026-12-19) | `pad.midi_note = 36` |
| Why no field for a key? | `shortcut` of the button does it, also for gamepads. (decided by the agent, 2026-12-19) | `pad.shortcut = kick_key` |
| Why are the settings on the pad too? | One pad alone needs no second file. (decided by the agent, 2026-12-20) | `pad.color = Color.TOMATO` |
| Why does `text` not return the text of the file? | It would be saved into the scene and stay there when the file changes. (decided by the agent, 2026-12-20) | `pad.pad_config.text` |
