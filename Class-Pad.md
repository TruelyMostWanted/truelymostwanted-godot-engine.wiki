# Pad

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#929](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/929)

**Inherits:** [Button](https://docs.godotengine.org/en/stable/classes/class_button.html) < [BaseButton](https://docs.godotengine.org/en/stable/classes/class_basebutton.html) < [Control](https://docs.godotengine.org/en/stable/classes/class_control.html)

A colored button that reacts on press, also to a MIDI note.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Constants](#constants)<br>
6\. [Theme Properties](#theme-properties)<br>
7\. [Property Descriptions](#property-descriptions)<br>
&emsp;7.1\. [action_mode](#action_mode)<br>
&emsp;7.2\. [color](#color)<br>
&emsp;7.3\. [midi_channel](#midi_channel)<br>
&emsp;7.4\. [midi_note](#midi_note)<br>
&emsp;7.5\. [pad_config](#pad_config)<br>
8\. [Method Descriptions](#method-descriptions)<br>
&emsp;8.1\. [get_press_velocity](#get_press_velocity)<br>
9\. [Decisions](#decisions)<br>
10\. [Example](#example)<br>
11\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** turns a press by mouse, finger, key, gamepad or MIDI note into one press with a strength, and draws the look of every pad.
- **Does not:** hold settings for several pads (that is [PadConfig](Class-PadConfig)), play sounds (that is [AudioStreamPad](Class-AudioStreamPad)) or run calls from a resource (that is [CallableButton](Class-CallableButton)).
- **Used by:** [AudioStreamPad](Class-AudioStreamPad), the user's scripts and own pads. [CallablePad](Class-CallablePad) and [EventPad](Class-EventPad).
- **Data model:** [#1185](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1185), `Pad`.

## Description

Use a `Pad` for a board of colored buttons, such as a drum machine or a skill bar. It works like every `Button`, with the signals `pressed` and `toggled`. For an own kind of pad, extend it and override `_pressed()`.

- **On press:** `action_mode` is `ACTION_MODE_BUTTON_PRESS` by default. Several fingers can press several pads at once.
- **Key and gamepad:** set `shortcut`, as for every button. A held key presses once. If two pads have the same key, only one is pressed.
- **MIDI:** set `midi_note` and call `OS.open_midi_inputs()` once when the game starts. A pad never opens MIDI itself. All pads with the note are pressed. A note that ends does nothing.
- **Light:** a key, a gamepad button, a MIDI note or `press()` lights the pad for a moment, if `shortcut_feedback` is on. The time is the project setting `gui/timers/button_shortcut_feedback_highlight_time`.
- **Look:** one box, `panel`, for all states, tinted with `color`. Set it in the theme for all pads or on one pad, see [Theme Properties](#theme-properties). Classes that extend `Pad` draw nothing themselves.
- **Hidden or disabled:** the pad does not react to keys and notes. Pages of pads can share them.
- **Settings in a file:** set `pad_config`, if several pads share a look or the same pad is on several boards. Without it, the pad uses its own values. The table at [pad_config](#pad_config) says which value counts.

In the editor, a pad does not react to MIDI. It works on all platforms and on the web. MIDI works on Windows, Linux, macOS and in browsers with Web MIDI, not on iOS and Android. As every `Control`, use it from the main thread.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `ActionMode` | [action_mode](#action_mode) = `0` (overrides `BaseButton`) |
| 0.4.0 | `Color` | [color](#color) = `Color(0.45, 0.45, 0.5, 1)` |
| 0.4.0 | `int` | [midi_channel](#midi_channel) = `-1` |
| 0.4.0 | `int` | [midi_note](#midi_note) = `-1` |
| 0.4.0 | `PadConfig` | [pad_config](#pad_config) = `null` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `float` | [get_press_velocity](#get_press_velocity)() const |

## Constants

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.4.0 | `MIDI_CHANNEL_ANY` | -1 | The pad listens to all channels. |
| 0.4.0 | `MIDI_NOTE_NONE` | -1 | The pad does not listen to MIDI. |

## Theme Properties

| Version | Type | Name | Description |
|---|---|---|---|
| 0.4.0 | `StyleBox` | panel = white `StyleBoxFlat` with a border of 2 pixels | Box of the pad in every state, tinted with its color. |

Set it in a theme for the type `Pad`, then it holds for every kind of pad. Or set it on one pad, under "Theme Overrides > Styles". The theme properties of `Button` work too. A box for a single state wins over `panel` in this state and is drawn as it is, without tint:

| State | Tint of `panel` | Box that wins |
|---|---|---|
| At rest | 55 % of the color | `normal` |
| Mouse over | 72 % of the color | `hover` |
| Pressed or on | the full color, for the border 55 % closer to white | `pressed` |
| Pressed or on, mouse over | as pressed | `hover_pressed`, then `pressed` |
| Disabled | as at rest, but only 40 % opaque | `disabled` |

- **Which boxes win:** those set on the pad, or in a theme for `Pad`, for a class that extends it, or for the `theme_type_variation` of the pad. A box that a theme sets for `Button` does not count, it is for normal buttons.
- **Right-to-left text:** a `_mirrored` box, such as `normal_mirrored`, goes before the one without. There is no mirrored `panel`.
- **Focus:** the box `focus` is drawn on top, without tint, as on every button. It does not take the corners of `panel`. For a round pad, set a round `focus` for `Pad` too.
- **Kinds of boxes:** the tint multiplies the colors of the box. So take white or light gray for a `StyleBoxFlat`, and a light picture for a `StyleBoxTexture`. Only `StyleBoxFlat` has the lighter border. A `StyleBoxLine` is a tinted line. A `StyleBoxEmpty` shows only text and icon. A `StyleBox` with an own `_draw()` is drawn without tint.
- **Text and icon on `panel`:** black or white, whichever reads better. A picture counts as white. A font or icon color wins if it is set in the same places as a box that wins.
- **Text and icon elsewhere:** on the box of a single state, on a `StyleBoxEmpty` and with `flat` on, they have the colors of the theme, as on a button.
- **Size:** the content margins of the box that is drawn count. If the boxes have different margins, turn on `align_to_largest_stylebox`, as for a button.

On invalid input: there is none. If a theme has no `panel`, the default one is used.

## Property Descriptions

### action_mode
`ActionMode` **action_mode**

The property of `BaseButton`, with another default: a pad reacts on press, a button when it is released. Keys and MIDI notes always react on press. On invalid input: as in `BaseButton`.

### color
`Color` **color**

Color of the pad. It tints the box `panel` of the theme: darker at rest, full while pressed or switched on. Text and icon are black or white, whichever reads better. [Theme Properties](#theme-properties) says what else can be set. A color in `pad_config` counts instead of this one.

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
| How do I style a pad? | With one box `panel` for all states, tinted with `color`. (decided by me, 2026-12-20) | `theme.set_stylebox("panel", "Pad", box)` |
| Do the boxes of `Button` still work? | Yes. A box for a single state wins there, without tint. (decided by me, 2026-12-20) | `add_theme_stylebox_override("pressed", box)` |
| Which class draws it? | Only `Pad`, so all kinds of pads look the same. (decided by me, 2026-12-20) | `AudioStreamPad` |
| Why does `Button/normal` of my theme not count? | Nearly every theme has it. `panel` would never be seen. (decided by the agent, 2026-12-20) | `theme.set_stylebox("normal", "Pad", box)` |
| Why does the text not turn black or white on an own box? | The pad cannot know how the box looks. The font color is yours then too. (decided by the agent, 2026-12-20) | `font_pressed_color` |

## Example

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

## Guides

- [Soundboards](Soundboards)
