# SubtitleLabel

> [!IMPORTANT]
> **CREATED IN:** [0.2.2](Whats-New-0.2.2)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#323](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/323) [#324](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/324) [!430](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/430)

**Inherits:** [RichTextLabel](https://docs.godotengine.org/en/stable/classes/class_richtextlabel.html) < [Control](https://docs.godotengine.org/en/stable/classes/class_control.html) < [CanvasItem](https://docs.godotengine.org/en/stable/classes/class_canvasitem.html) < [Node](Class-Node) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A ready-made subtitle line that shows the segments of a [SubtitlePlayer](Class-SubtitlePlayer) and follows the accessibility settings.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [auto_translate_mode](#auto_translate_mode)<br>
&emsp;4.2\. [bbcode_enabled](#bbcode_enabled)<br>
&emsp;4.3\. [fit_content](#fit_content)<br>
&emsp;4.4\. [follow_accessibility_settings](#follow_accessibility_settings)<br>
&emsp;4.5\. [font_size](#font_size)<br>
&emsp;4.6\. [horizontal_alignment](#horizontal_alignment)<br>
&emsp;4.7\. [mouse_filter](#mouse_filter)<br>
&emsp;4.8\. [player](#player)<br>
&emsp;4.9\. [preview_speaker](#preview_speaker)<br>
&emsp;4.10\. [preview_text](#preview_text)<br>
&emsp;4.11\. [show_speaker_names](#show_speaker_names)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [get_display_font_size](#get_display_font_size)<br>
&emsp;5.2\. [get_subtitle_text](#get_subtitle_text)<br>
&emsp;5.3\. [refresh](#refresh)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Description


Point `player` at a [SubtitlePlayer](Class-SubtitlePlayer) and the label shows the segments that are visible now, one line each, in the order they started. The text of each line is [`SubtitleServer.get_display_text()`](Class-SubtitleServer#get_display_text): translated through the subtitles channel when [`Subtitle.auto_translate`](Class-Subtitle#auto_translate) is enabled, and decorated by [`SubtitleSegment.kind`](Class-SubtitleSegment#kind) (`[Applause]`, music notes, italics for off-screen and narration). Dialog lines get the speaker's name in front (`show_speaker_names`) and the speaker's color ([`DialogueSpeaker.color`](Class-DialogueSpeaker#color) of the speaker with this id in [`SubtitleServer.speakers`](Class-SubtitleServer#speakers)).

With `follow_accessibility_settings`, the label shows nothing while [`AccessibilitySettings.subtitles_enabled`](Class-AccessibilitySettings#subtitles_enabled) is off, drops closed captions while [`AccessibilitySettings.captions_enabled`](Class-AccessibilitySettings#captions_enabled) is off, and its text size is `font_size` scaled by [`AccessibilitySettings.subtitle_scale`](Class-AccessibilitySettings#subtitle_scale) and [`AccessibilitySettings.font_size_factor`](Class-AccessibilitySettings#font_size_factor) (see [`AccessibilitySettingsServer.scale_subtitle_font_size()`](Class-AccessibilitySettingsServer#scale_subtitle_font_size)). [`SubtitleServer.captions_enabled`](Class-SubtitleServer#captions_enabled) set to `false` drops closed captions (sounds, reactions, music, lyrics), and [`SubtitleServer.enabled`](Class-SubtitleServer#enabled) set to `false` hides all lines. The label updates at once when any of these change, and when the locale of the `subtitles` channel changes (`TranslationServer.set_locale_for()`). The lines are translated only in the `subtitles` domain: [`Node.auto_translate_mode`](https://docs.godotengine.org/en/latest/classes/class_node.html#class-node-property-auto-translate-mode) is `Node.AUTO_TRANSLATE_MODE_DISABLED` and read-only.

With `Subtitle.auto_translate` enabled, speaker names are translated like the texts, in the domain `subtitles` with the context `speaker` (see [`SubtitleServer.get_display_speaker()`](Class-SubtitleServer#get_display_speaker)). In the editor the label shows a sample line while no real line is visible: `preview_speaker` and `preview_text`.

The label writes `RichTextLabel.text` itself: the text is not saved with the scene and is read-only in the Inspector. While the game runs, the label hides itself while no line is shown, so a background [StyleBox](https://docs.godotengine.org/en/stable/classes/class_stylebox.html) (theme item `normal`) disappears with the text; to hide subtitles yourself, hide a parent node. Style it like any [RichTextLabel](https://docs.godotengine.org/en/stable/classes/class_richtextlabel.html) (fonts, outline, shadow, background). [`SubtitleSegment.placement`](Class-SubtitleSegment#placement) is not applied: place the label where you want subtitles.



## Properties


| Version | Type | Name | Default |
|---|---|---|---|
| 0.2.2 | `Node.AutoTranslateMode` | [auto_translate_mode](#auto_translate_mode) | `2` |
| 0.2.2 | `bool` | [bbcode_enabled](#bbcode_enabled) | `true` |
| 0.2.2 | `bool` | [fit_content](#fit_content) | `true` |
| 0.2.2 | `bool` | [follow_accessibility_settings](#follow_accessibility_settings) | `true` |
| 0.2.2 | `int` | [font_size](#font_size) | `32` |
| 0.2.2 | `HorizontalAlignment` | [horizontal_alignment](#horizontal_alignment) | `1` |
| 0.2.2 | `Control.MouseFilter` | [mouse_filter](#mouse_filter) | `2` |
| 0.2.2 | `NodePath` | [player](#player) | `NodePath("")` |
| 0.3.0 | `StringName` | [preview_speaker](#preview_speaker) | `&"Speaker"` |
| 0.3.0 | `String` | [preview_text](#preview_text) | `"The subtitle line appears here."` |
| 0.2.2 | `bool` | [show_speaker_names](#show_speaker_names) | `true` |

## Methods


| Version | Return | Signature |
|---|---|---|
| 0.2.2 | `int` | [get_display_font_size](#get_display_font_size)() const |
| 0.2.2 | `String` | [get_subtitle_text](#get_subtitle_text)() const |
| 0.2.2 | `void` | [refresh](#refresh)() |

## Property Descriptions


### auto_translate_mode
`Node.AutoTranslateMode` **auto_translate_mode** = `2`
- `void set_auto_translate_mode(value: Node.AutoTranslateMode)`
- `Node.AutoTranslateMode get_auto_translate_mode()`

### bbcode_enabled
`bool` **bbcode_enabled** = `true`
- `void set_use_bbcode(value: bool)`
- `bool is_using_bbcode()`

### fit_content
`bool` **fit_content** = `true`
- `void set_fit_content(value: bool)`
- `bool is_fit_content_enabled()`

### follow_accessibility_settings
`bool` **follow_accessibility_settings** = `true`
- `void set_follow_accessibility_settings(value: bool)`
- `bool is_following_accessibility_settings()`

If `true`, the label follows [AccessibilitySettingsServer](Class-AccessibilitySettingsServer): it shows nothing while [`AccessibilitySettings.subtitles_enabled`](Class-AccessibilitySettings#subtitles_enabled) is off, drops closed captions while [`AccessibilitySettings.captions_enabled`](Class-AccessibilitySettings#captions_enabled) is off, and scales `font_size` with [`AccessibilitySettings.subtitle_scale`](Class-AccessibilitySettings#subtitle_scale) and [`AccessibilitySettings.font_size_factor`](Class-AccessibilitySettings#font_size_factor).

### font_size
`int` **font_size** = `32`
- `void set_font_size(value: int)`
- `int get_font_size()`

The base text size in pixels, before the accessibility scale. It applies to every font of the label (normal, bold, italics, mono) and is not a theme override.

### horizontal_alignment
`HorizontalAlignment` **horizontal_alignment** = `1`
- `void set_horizontal_alignment(value: HorizontalAlignment)`
- `HorizontalAlignment get_horizontal_alignment()`

### mouse_filter
`Control.MouseFilter` **mouse_filter** = `2`
- `void set_mouse_filter(value: Control.MouseFilter)`
- `Control.MouseFilter get_mouse_filter()`

### player
`NodePath` **player** = `NodePath("")`
- `void set_player(value: NodePath)`
- `NodePath get_player()`

The [SubtitlePlayer](Class-SubtitlePlayer) whose segments are shown. It is resolved when the label is ready, so the player can come later in the scene, and again when the label re-enters the tree or the player leaves it.

### preview_speaker
`StringName` **preview_speaker** = `&"Speaker"`
- `void set_preview_speaker(value: StringName)`
- `StringName get_preview_speaker()`

The speaker of the sample line that the label shows in the editor. It uses `show_speaker_names` and the color of the speaker with this id in [`SubtitleServer.speakers`](Class-SubtitleServer#speakers).

### preview_text
`String` **preview_text** = `"The subtitle line appears here."`
- `void set_preview_text(value: String)`
- `String get_preview_text()`

The text of the sample line that the label shows in the editor, so you can place and style the label without playing a subtitle. The preview is shown only in the editor and only while no real line is visible; a running game never shows it.

### show_speaker_names
`bool` **show_speaker_names** = `true`
- `void set_show_speaker_names(value: bool)`
- `bool is_showing_speaker_names()`

If `true`, a dialog line with a [`SubtitleSegment.speaker`](Class-SubtitleSegment#speaker) starts with the speaker's name and a colon, for example `Anna: Hello`. Closed captions never show a speaker.

## Method Descriptions


### get_display_font_size
`int` **get_display_font_size**() const

Returns the text size in use: `font_size`, scaled by [`AccessibilitySettingsServer.scale_subtitle_font_size()`](Class-AccessibilitySettingsServer#scale_subtitle_font_size) if `follow_accessibility_settings` is enabled.

### get_subtitle_text
`String` **get_subtitle_text**() const

Returns the BBCode of the lines to show now, the same text `refresh()` writes to `RichTextLabel.text`. Empty while no line is shown, the subtitles are disabled or `player` is not found.

### refresh
`void` **refresh**()

Rebuilds the text from the active segments of `player`. The label calls it on every segment change of the player, every change of the settings it follows ([AccessibilitySettingsServer](Class-AccessibilitySettingsServer), [`SubtitleServer.enabled`](Class-SubtitleServer#enabled), [`SubtitleServer.captions_enabled`](Class-SubtitleServer#captions_enabled)), a locale change and when the player leaves the tree. It also follows `SubtitleServer.speakers_changed`.

## Example

**GDScript**

```gdscript
func _ready():
    var label := SubtitleLabel.new()
    add_child(label)
    label.player = label.get_path_to($SubtitlePlayer)
    # Full width, 48 px above the bottom, growing upwards: long lines wrap and stay centered.
    label.set_anchors_and_offsets_preset(Control.PRESET_BOTTOM_WIDE, Control.PRESET_MODE_MINSIZE, 48)
    label.grow_vertical = Control.GROW_DIRECTION_BEGIN
```

**C#**

```csharp
public override void _Ready()
{
    var label = new SubtitleLabel();
    AddChild(label);
    label.Player = label.GetPathTo(GetNode("SubtitlePlayer"));
    // Full width, 48 px above the bottom, growing upwards: long lines wrap and stay centered.
    label.SetAnchorsAndOffsetsPreset(Control.LayoutPreset.BottomWide, Control.LayoutPresetMode.Minsize, 48);
    label.GrowVertical = Control.GrowDirection.Begin;
}
```

## Guides

- [Dialogue graphs](Dialogue-Graphs)
- [Dialogue speakers](Dialogue-Speakers)
- [Subtitle display](Subtitle-Display)
- [Subtitles](Subtitles)
