# PadConfig

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#929](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/929)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

The settings of a pad in a file: how it looks and what presses it.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [color](#color)<br>
&emsp;5.2\. [icon](#icon)<br>
&emsp;5.3\. [midi_channel](#midi_channel)<br>
&emsp;5.4\. [midi_note](#midi_note)<br>
&emsp;5.5\. [shortcut](#shortcut)<br>
&emsp;5.6\. [text](#text)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [get_translatable_strings](#get_translatable_strings)<br>
7\. [Decisions](#decisions)<br>
8\. [Example](#example)<br>
9\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** holds text, icon, color, shortcut, MIDI note and MIDI channel, so several pads can share them.
- **Does not:** say what a press does (that is the pad, such as [AudioStreamPad](Class-AudioStreamPad)), or react to a press (that is [Pad](Class-Pad)).
- **Used by:** [Pad](Class-Pad) and every class that extends it. [CallablePad](Class-CallablePad) and [EventPad](Class-EventPad).
- **Data model:** [#1185](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1185), `PadConfig`.

## Description

Use a `PadConfig` if the same pad is on several boards, or if many pads share a color. It is optional: a pad alone has all these settings itself. Set the file as `pad_config` of the pads.

- **What counts:** a value in the file wins over the value of the pad. A value that is empty in the file comes from the pad. So a file can set only a color, and every pad keeps its own text.
- **A change:** shows at once on all pads that use the file, in the game and in the editor. A change by a script stays in memory, the file on the disk is not written.
- **For one pad only:** "Make Unique" in the inspector, or `duplicate()` in a script. With `resource_local_to_scene` on, each copy of a scene gets its own settings.
- **The same key or note twice:** of two visible pads with the same shortcut only one is pressed. With the same MIDI note both are.

It works the same on all platforms and on the web. Change it from the main thread only.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `Color` | [color](#color) = `Color(0, 0, 0, 0)` |
| 0.4.0 | `Texture2D` | [icon](#icon) = `null` |
| 0.4.0 | `int` | [midi_channel](#midi_channel) = `-1` |
| 0.4.0 | `int` | [midi_note](#midi_note) = `-1` |
| 0.4.0 | `Shortcut` | [shortcut](#shortcut) = `null` |
| 0.4.0 | `String` | [text](#text) = `""` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `PackedStringArray[]` | [get_translatable_strings](#get_translatable_strings)() const |

## Property Descriptions

### color
`Color` **color**

Color of the pad, as [Pad.color](Class-Pad#color). With alpha 0 it is not set, and the pad uses its own color. There is no invalid input.

### icon
`Texture2D` **icon**

Picture of the pad, as `icon` of `Button`. If it is `null`, the pad uses its own icon. There is no invalid input.

### midi_channel
`int` **midi_channel**

MIDI channel from 0 to 15, as [Pad.midi_channel](Class-Pad#midi_channel). With -1 it is not set, and the channel of the pad counts. A file cannot say "any channel" to a pad that has a channel of its own. On invalid input: any other number gives an error and the old value stays.

### midi_note
`int` **midi_note**

MIDI note from 0 to 127, as [Pad.midi_note](Class-Pad#midi_note). With -1 it is not set, and the note of the pad counts. On invalid input: any other number gives an error and the old value stays.

### shortcut
`Shortcut` **shortcut**

Keys and gamepad buttons that press the pad, as `shortcut` of `BaseButton`. If it is `null`, the pad uses its own. On invalid input: a `Shortcut` without events presses nothing and gives no error. It still counts as set.

### text
`String` **text**

Text of the pad, as `text` of `Button`. If it is empty, the pad uses its own text. The pad translates it like its own, with its `auto_translate_mode`. There is no invalid input.

## Method Descriptions

### get_translatable_strings
`PackedStringArray[]` **get_translatable_strings**() const

Returns the text as one entry for the translation list, or an empty array without a text. The editor asks for it when the file is in the list under "Project Settings > Localization > POT Generation", as for [Subtitle](Class-Subtitle). A `PadConfig` that is saved inside a scene is not found there, so save it as a file of its own. There is no invalid input.

## Decisions

| Question | Decision | Example |
|---|---|---|
| Why is there no action in it? | One job per class. Every kind of pad can use the same file. (decided by the agent, 2026-12-20) | `pad.sound_names = ["rain"]` |
| Why text, icon and shortcut, when `Button` has them? | The same pad on two boards would be written twice. (decided by the agent, 2026-12-20) | `harbor_rain.pad_config = rain` |
| Why no `toggle_mode`? | It says what a press does. That stays on the pad. (decided by the agent, 2026-12-20) | `pad.toggle_mode = true` |
| Why no font, no size and no box? | The theme has them, for all pads at once. `color` tints the box of the theme. (decided by the agent, 2026-12-20) | `theme_type_variation` |
| Why can a value be empty? | So many pads share one color and keep their own texts. (decided by the agent, 2026-12-20) | `look.color = Color.TOMATO` |
| Why does alpha 0 mean "no color"? | A pad that nobody can see is no use. `ItemList` does the same with its background color. (decided by the agent, 2026-12-20) | `Color(0, 0, 0, 0)` |
| Why are the values not copied into the pad? | Then a change in the file would not reach the pad, and its own values would be lost. (decided by the agent, 2026-12-20) | `rain.color = Color.MIDNIGHT_BLUE` |
| Why no class for a board or a page? | A board is a scene with pads in a container. Another page is another scene. (decided by the agent, 2026-12-20) | `GridContainer` |
| Why `get_translatable_strings()`? | The translation list reads `.tres` files only through this method, as for `Subtitle`. Without it, the text would be missing there. (decided by the agent, 2026-12-20) | `rain.get_translatable_strings()` |

## Example

**GDScript**
```gdscript
var rain := PadConfig.new()
rain.text = "Rain"
rain.color = Color.STEEL_BLUE
rain.midi_note = 39

$Forest/Rain.pad_config = rain
$Harbor/Rain.pad_config = rain

rain.color = Color.MIDNIGHT_BLUE # Both pads change.
```

**C#**
```csharp
var rain = new PadConfig
{
    Text = "Rain",
    Color = Colors.SteelBlue,
    MidiNote = 39,
};

GetNode<Pad>(path: "Forest/Rain").PadConfig = rain;
GetNode<Pad>(path: "Harbor/Rain").PadConfig = rain;

rain.Color = Colors.MidnightBlue; // Both pads change.
```

## Guides

- [Soundboards](Soundboards)
