# AudioStreamPad

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#929](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/929)

**Inherits:** [Pad](Class-Pad) < [Button](https://docs.godotengine.org/en/stable/classes/class_button.html) < [BaseButton](https://docs.godotengine.org/en/stable/classes/class_basebutton.html) < [Control](https://docs.godotengine.org/en/stable/classes/class_control.html)

A pad that plays sounds by name.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [bus](#bus)<br>
&emsp;5.2\. [max_polyphony](#max_polyphony)<br>
&emsp;5.3\. [sound_bank](#sound_bank)<br>
&emsp;5.4\. [sound_names](#sound_names)<br>
&emsp;5.5\. [velocity_sensitive](#velocity_sensitive)<br>
&emsp;5.6\. [volume_db](#volume_db)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [is_playing](#is_playing)<br>
&emsp;6.2\. [stop](#stop)<br>
7\. [Decisions](#decisions)<br>
8\. [Example](#example)<br>
9\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** plays one or more sounds of a [SoundBank](Class-SoundBank) when it is pressed, and stays lit while a loop plays.
- **Does not:** know keys and notes (that is [Pad](Class-Pad)), share the look with other pads (that is [PadConfig](Class-PadConfig)), hold the sounds (that is [SoundBank](Class-SoundBank)), or fade and queue (that is [AudioMixerServer](Class-AudioMixerServer) with [AudioCommand](Class-AudioCommand)).
- **Used by:** scenes with a soundboard and the user's scripts.
- **Data model:** [#1185](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1185), `AudioStreamPad`.

## Description

Use an `AudioStreamPad` for a drum pad, a jingle or background noise that goes on and off. Give it a `SoundBank` and the names to play. No script is needed. Text, color, key and MIDI note are set on the pad, or in a [PadConfig](Class-PadConfig) that several pads share. The sounds always stay on the pad.

- **One hit (`toggle_mode` off):** every press plays all names from the start. Hits overlap up to `max_polyphony`.
- **Loop (`toggle_mode` on):** the first press plays, the second stops. The pad goes out when the sound ends and emits `toggled(false)`. A pad with `button_pressed` on plays as soon as it is in the scene, unless it is disabled. A disabled pad does not start when it is enabled later. (decided by me, 2026-12-22)
- **Only one (`button_group`):** switching on one pad stops the others of the group. The lit one keeps playing if it is pressed again, unless `allow_unpress` is on.
- **Look:** box, tint and text color come from [Pad](Class-Pad#theme-properties). A `panel` that a theme sets for `Pad` holds here too.
- **Click of the theme:** it is not played by this pad.
- **Players:** every sound plays in an `AudioStreamPlayer` below the pad, an internal child with the name of the sound. If something else stops that player, the pad goes out too.

The sounds stop when the pad leaves the scene tree. A hidden pad goes on playing. In a paused tree they pause, as with every player. In the editor nothing plays. It works on all platforms and on the web, where sound starts after the first click.

The inspector shows a warning at the node in these cases:

| Warning | Why |
|---|---|
| No `sound_bank` or no name | The pad is silent. |
| A name that is not in the bank | Often a typing mistake. |
| A name that is in the bank, but has no sound | The entry in the bank is still empty. The pad does not play this name. |
| A sound that loops, with `toggle_mode` off | Nobody can stop it with the pad. |

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `StringName` | [bus](#bus) = `&"Master"` |
| 0.4.0 | `int` | [max_polyphony](#max_polyphony) = `4` |
| 0.4.0 | `SoundBank` | [sound_bank](#sound_bank) = `null` |
| 0.4.0 | `PackedStringArray` | [sound_names](#sound_names) = `PackedStringArray()` |
| 0.4.0 | `bool` | [velocity_sensitive](#velocity_sensitive) = `true` |
| 0.4.0 | `float` | [volume_db](#volume_db) = `0.0` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `bool` | [is_playing](#is_playing)() const |
| 0.4.0 | `void` | [stop](#stop)() |

## Property Descriptions

### bus
`StringName` **bus**

Audio bus of the pad. On invalid input: a bus that does not exist plays on "Master", as with `AudioStreamPlayer`.

### max_polyphony
`int` **max_polyphony**

How many hits can sound at the same time. One more stops the oldest. 1 cuts each hit off with the next. With `toggle_mode` it has no effect. On invalid input: less than 1 gives an error and the old value stays.

### sound_bank
`SoundBank` **sound_bank**

The file with the sounds. A new bank stops the pad. On invalid input: without a bank a press plays nothing and gives no error, `pressed` is still emitted.

### sound_names
`PackedStringArray` **sound_names**

Names in the bank. All play at once. For another sound on each press, put an `AudioStreamRandomizer` behind one name. The inspector offers the names of the bank. A change counts from the next press on.

On invalid input: a name that is not in the bank, or has no sound, gives an error on each press. The other names still play. An empty list plays nothing and gives no error. The editor shows a [warning](#description) at the node in all three cases.

### velocity_sensitive
`bool` **velocity_sensitive**

If on, a soft MIDI hit is quieter: half the strength is 6 dB less. A hit that still rings keeps its volume. If off, every hit has the same volume.

### volume_db
`float` **volume_db**

Volume of the pad in dB. A change is heard at once, also in hits that still ring. On invalid input: `NAN` gives an error and the old value stays.

## Method Descriptions

### is_playing
`bool` **is_playing**() const

Returns `true` while at least one sound of the pad plays, also while it is paused. There is no invalid input.

### stop
`void` **stop**()

Stops all sounds of the pad at once. A lit pad goes out and emits `toggled(false)`. If nothing plays, nothing happens. There is no invalid input.

## Decisions

| Question | Decision | Example |
|---|---|---|
| How does a script play a pad? | With `press()` of the button. It lights up and plays. (decided by the agent, 2026-12-19) | `kick.press()` |
| Why do all names play at once? | That needs no setting. Random and "one after the other" are in `AudioStreamRandomizer`. (decided by the agent, 2026-12-19) | `pad.sound_names = ["kick", "clap"]` |
| Why is there no loop setting? | The sound loops itself, and `toggle_mode` switches it. (decided by the agent, 2026-12-19) | `rain.toggle_mode = true` |
| Why 4 hits at once? | With 1, quick hits cut each other off. (decided by the agent, 2026-12-19) | `hihat.max_polyphony = 1` |
| Does it need #927? | No. If #927 comes, the players of pads can be in its list, named after their sounds. (decided by the agent, 2026-12-19) | `kick.is_playing()` |
| Does the editor warn about a name that is in the bank but has no sound? | Yes, before the game runs. (decided by me, 2026-12-23) | `The name "crash" has no sound in the bank "drums.tres".` |
| Where does the sound come from? | From the middle, as with `AudioStreamPlayer`. A pad is part of the screen, not of the world. (decided by the agent, 2026-12-19) | `pad.bus = &"Drums"` |

## Example

**GDScript**
```gdscript
var pad := AudioStreamPad.new()
pad.text = "Kick"
pad.color = Color.TOMATO
pad.midi_note = 36
pad.sound_bank = preload("res://audio/drums.tres")
pad.sound_names = ["drum_1"]
add_child(pad)
```

**C#**
```csharp
var pad = new AudioStreamPad
{
    Text = "Kick",
    Color = Colors.Tomato,
    MidiNote = 36,
    SoundBank = ResourceLoader.Load<SoundBank>(path: "res://audio/drums.tres"),
    SoundNames = ["drum_1"],
};
AddChild(node: pad);
```

## Guides

- [Soundboards](Soundboards)
