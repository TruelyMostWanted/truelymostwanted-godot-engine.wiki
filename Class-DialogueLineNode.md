# DialogueLineNode

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.3.1](Whats-New-0.3.1)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#259](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/259)

**Inherits:** [FlowNode](https://docs.godotengine.org/en/stable/classes/class_flownode.html)

A line of dialogue in a [FlowGraph](https://docs.godotengine.org/en/stable/classes/class_flowgraph.html): who speaks, what, and how it is voiced.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Enumerations](#enumerations)<br>
&emsp;4.1\. [enum VoiceSource](#enum-voicesource)<br>
&emsp;4.2\. [enum AdvanceMode](#enum-advancemode)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [advance_delay](#advance_delay)<br>
&emsp;5.2\. [advance_mode](#advance_mode)<br>
&emsp;5.3\. [count_variable](#count_variable)<br>
&emsp;5.4\. [portrait_path](#portrait_path)<br>
&emsp;5.5\. [speaker](#speaker)<br>
&emsp;5.6\. [subtitle_path](#subtitle_path)<br>
&emsp;5.7\. [text](#text)<br>
&emsp;5.8\. [translation_context](#translation_context)<br>
&emsp;5.9\. [voice_path](#voice_path)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [get_translated_speaker_name](#get_translated_speaker_name)<br>
&emsp;6.2\. [get_translated_text](#get_translated_text)<br>
&emsp;6.3\. [get_voice_source](#get_voice_source)<br>
&emsp;6.4\. [load_subtitle](#load_subtitle)<br>
&emsp;6.5\. [load_voice](#load_voice)<br>
&emsp;6.6\. [to_subtitle](#to_subtitle)<br>
7\. [Example](#example)<br>
8\. [Guides](#guides)
<!-- /toc -->

## Description

A dialogue line node holds one line of a dialogue: the `speaker` (an id of `SubtitleServer.speakers`), the `text` and optionally a recorded voice (`voice_path`) and a portrait for this line (`portrait_path`). It has the flow input `in` and the flow output `out`.

At runtime the node waits (`FlowGraphPlayback.ENTER_RESULT_WAIT`). The game's dialogue UI shows the line when `FlowGraphPlayback.node_waiting` reports it and calls `FlowGraphPlayback.advance()` when the player continues. With `ADVANCE_MODE_AFTER_VOICE` the line continues by itself. Because the waiting state lives in the playback, `FlowGraphPlayback.set_state()` shows the same line again after loading a savegame.

**Voice.** `get_voice_source()` tells how the line is voiced: the recorded [AudioStream](https://docs.godotengine.org/en/stable/classes/class_audiostream.html) of `voice_path`, else the `DialogueSpeaker.tts_persona` of the speaker, else text only. Recorded audio always wins. The voice is a path and is loaded only when the line is shown (`load_voice()`), so a graph with many voiced lines stays small. A [FlowGraphPlayer](https://docs.godotengine.org/en/stable/classes/class_flowgraphplayer.html) voices waiting lines by itself: recorded voices on its `FlowGraphPlayer.voice_player`, text to speech through [TTSServer](https://docs.godotengine.org/en/stable/classes/class_ttsserver.html). Without a [FlowGraphPlayer](https://docs.godotengine.org/en/stable/classes/class_flowgraphplayer.html), the game voices lines on `FlowGraphPlayback.node_waiting`.

**Translation.** `text` is either the sentence itself or a translation key. `get_translated_text()` translates it in the `subtitles` locale channel (see `TranslationServer.set_locale_for()`), picks the plural form by `count_variable` and fills `{name}` placeholders from the blackboard and [TextInsertionServer](https://docs.godotengine.org/en/stable/classes/class_textinsertionserver.html). Project translations (Project Settings > Localization) are used too, for the `subtitles` locale. The texts of a graph saved as `.tres`, `.res` or `.mmd` are collected by the POT generation of the project settings (Localization > POT Generation), with a comment for translators that names the speaker, the voice file and the plural variable; a line with `count_variable` gets its text as plural id, so translators can write plural forms.

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.3.0 | `float` | [advance_delay](#advance_delay) | `0.0` |
| 0.3.0 | `AdvanceMode` | [advance_mode](#advance_mode) | `0` |
| 0.3.0 | `StringName` | [count_variable](#count_variable) | `&""` |
| 0.3.0 | `String` | [portrait_path](#portrait_path) | `""` |
| 0.1.0 | `StringName` | [speaker](#speaker) | `&""` |
| 0.3.1 | `String` | [subtitle_path](#subtitle_path) | `""` |
| 0.1.0 | `String` | [text](#text) | `""` |
| 0.1.0 | `StringName` | [translation_context](#translation_context) | `&""` |
| 0.3.0 | `String` | [voice_path](#voice_path) | `""` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `String` | [get_translated_speaker_name](#get_translated_speaker_name)() const |
| 0.1.0 | `String` | [get_translated_text](#get_translated_text)(blackboard: `FlowBlackboard` = `null`) const |
| 0.3.0 | `VoiceSource` | [get_voice_source](#get_voice_source)() const |
| 0.3.1 | `Subtitle` | [load_subtitle](#load_subtitle)() const |
| 0.3.0 | `AudioStream` | [load_voice](#load_voice)() const |
| 0.3.0 | `Subtitle` | [to_subtitle](#to_subtitle)(duration: `float` = `-1.0`) const |

## Enumerations

### enum VoiceSource

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.3.0 | `VOICE_SOURCE_NONE` | 0 | The line has no voice: text only. |
| 0.3.0 | `VOICE_SOURCE_STREAM` | 1 | The recorded [AudioStream](https://docs.godotengine.org/en/stable/classes/class_audiostream.html) of `voice_path`. |
| 0.3.0 | `VOICE_SOURCE_TTS` | 2 | Text to speech with the speaker's persona: `TTSServer.speak_with_persona()` with the speaker id. Without a speech engine on the platform the line stays text only. |
| 0.3.0 | `VOICE_SOURCE_MAX` | 3 | Represents the size of the `VoiceSource` enum. |

### enum AdvanceMode

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.3.0 | `ADVANCE_MODE_INPUT` | 0 | The line waits until the game calls `FlowGraphPlayback.advance()`. |
| 0.3.0 | `ADVANCE_MODE_AFTER_VOICE` | 1 | The line continues by itself `advance_delay` seconds after its voice ends (the stream's `finished` signal or `TTSServer.utterance_ended`); a line without voice waits `advance_delay`. The end of the voice is known only when a [FlowGraphPlayer](https://docs.godotengine.org/en/stable/classes/class_flowgraphplayer.html) voices the line; otherwise only `advance_delay` counts. A line without voice and with a delay of `0` continues on the next frame (the node shows a configuration warning, unless a `subtitle_path` file times the line). A looping voice never ends: the line then waits for `FlowGraphPlayback.advance()`. `FlowGraphPlayback.advance()` still continues at once. |
| 0.3.0 | `ADVANCE_MODE_MAX` | 2 | Represents the size of the `AdvanceMode` enum. |

## Property Descriptions

### advance_delay
`float` **advance_delay** = `0.0`
- `void set_advance_delay(value: float)`
- `float get_advance_delay()`

Seconds to wait after the voice ends before the line continues, with `ADVANCE_MODE_AFTER_VOICE`. A line without voice waits only this long. Not negative.

### advance_mode
`AdvanceMode` **advance_mode** = `0`
- `void set_advance_mode(value: AdvanceMode)`
- `AdvanceMode get_advance_mode()`

How the line continues. See `AdvanceMode`.

### count_variable
`StringName` **count_variable** = `&""`
- `void set_count_variable(value: StringName)`
- `StringName get_count_variable()`

The blackboard variable whose value picks the plural form of `text` (a key with plural forms in a [TextLocalizationCatalog](https://docs.godotengine.org/en/stable/classes/class_textlocalizationcatalog.html), or a plural message of a [Translation](https://docs.godotengine.org/en/stable/classes/class_translation.html)). If the blackboard has no such variable, the value of the [TextInsertionServer](https://docs.godotengine.org/en/stable/classes/class_textinsertionserver.html) placeholder of that name is used. Empty means no plural.

### portrait_path
`String` **portrait_path** = `""`
- `void set_portrait_path(value: String)`
- `String get_portrait_path()`

The portrait ([Texture2D](https://docs.godotengine.org/en/stable/classes/class_texture2d.html)) for this line, for example a facial expression. Empty means the speaker's `DialogueSpeaker.portrait_path`. A path, so portraits are loaded only when shown.

### speaker
`StringName` **speaker** = `&""`
- `void set_speaker(value: StringName)`
- `StringName get_speaker()`

The id of a [DialogueSpeaker](https://docs.godotengine.org/en/stable/classes/class_dialoguespeaker.html) in `SubtitleServer.speakers`: it gives the name, color, portrait and text-to-speech voice of the line. The Inspector suggests these ids.

### subtitle_path
`String` **subtitle_path** = `""`
- `void set_subtitle_path(value: String)`
- `String get_subtitle_path()`

A subtitle file (`.srt` or `.vtt`) for this line. Loaded only when the line is shown, like `voice_path`. Without a recorded voice, a [FlowGraphPlayer](https://docs.godotengine.org/en/stable/classes/class_flowgraphplayer.html) plays the file segment by segment on its own clock: the times of the file decide, and each segment is spoken with the `DialogueSpeaker.tts_persona` of its `SubtitleSegment.speaker` (the line's `speaker` if the segment has none). If speaking takes longer than the segment, the next segment waits for `TTSServer.utterance_ended`. The line ends after the last segment, then `advance_delay` applies. If the file cannot be loaded, an error is printed and the line is voiced as if it had no subtitle file. Without text to speech the file is shown as text only. A line with several speakers can therefore run from one text-only subtitle file. See `load_subtitle()` for the source order. In the editor, selecting a line without a recorded voice (also a text-to-speech line) opens this file in the Subtitles dock.

### text
`String` **text** = `""`
- `void set_text(value: String)`
- `String get_text()`

The text of the line, or a translation key. May contain `{name}` placeholders. An empty text is a configuration warning.

### translation_context
`StringName` **translation_context** = `&""`
- `void set_translation_context(value: StringName)`
- `StringName get_translation_context()`

The translation context of `text`, for texts that are the same in the source language but need different translations.

### voice_path
`String` **voice_path** = `""`
- `void set_voice_path(value: String)`
- `String get_voice_path()`

The recorded voice of the line (an [AudioStream](https://docs.godotengine.org/en/stable/classes/class_audiostream.html) file, saved as `uid://`). Loaded when the line is shown, see `load_voice()`. Its subtitles come from `AudioStream.subtitle_path` or a sidecar file. Empty means text-to-speech or text only, see `get_voice_source()`.

## Method Descriptions

### get_translated_speaker_name
`String` **get_translated_speaker_name**() const

Returns `DialogueSpeaker.get_translated_name()` of the speaker with the id `speaker` in `SubtitleServer.speakers`, or `speaker` itself if there is none.

### get_translated_text
`String` **get_translated_text**(blackboard: `FlowBlackboard` = `null`) const

Returns `text` translated with `translation_context` in the `subtitles` locale channel: Godot's [Translation](https://docs.godotengine.org/en/stable/classes/class_translation.html)s of the domain `subtitles` and the [TextLocalizationServer](https://docs.godotengine.org/en/stable/classes/class_textlocalizationserver.html) catalogs of that channel. If they have no message for it, the project translations of the main domain (Project Settings > Localization, for example PO files made from the POT) are read for the `subtitles` locale, then for the fallback locale. If `count_variable` is set, the plural form for its value is used. `{name}` placeholders are filled from the variables of `blackboard` first, then from [TextInsertionServer](https://docs.godotengine.org/en/stable/classes/class_textinsertionserver.html). Returns `text` with its placeholders filled if there is no translation.

**GDScript**
```gdscript
# Catalog key "DLG_COINS": "You found {coins} coin." / "You found {coins} coins."
line.text = "DLG_COINS"
line.count_variable = &"coins"
blackboard.set_variable(&"coins", 3)
print(line.get_translated_text(blackboard)) # You found 3 coins.
```

**C#**
```csharp
line.Text = "DLG_COINS";
line.CountVariable = "coins";
blackboard.SetVariable("coins", 3);
GD.Print(line.GetTranslatedText(blackboard)); // You found 3 coins.
```

### get_voice_source
`VoiceSource` **get_voice_source**() const

Returns how the line is voiced, in this order: `VOICE_SOURCE_STREAM` if `voice_path` is set, `VOICE_SOURCE_TTS` if the speaker in `SubtitleServer.speakers` has a `DialogueSpeaker.tts_persona`, otherwise `VOICE_SOURCE_NONE`.

### load_subtitle
`Subtitle` **load_subtitle**() const

Returns the subtitle of the line. The source order is: the subtitle of the voice (`AudioStream.subtitle_path` or a sidecar file next to the voice), then `subtitle_path`, then `to_subtitle()`. A file that cannot be loaded is skipped.

### load_voice
`AudioStream` **load_voice**() const

Loads the [AudioStream](https://docs.godotengine.org/en/stable/classes/class_audiostream.html) of `voice_path`, or returns `null` if it is empty. The file of the `audio` locale is loaded when a [ResourceLocalizationServer](https://docs.godotengine.org/en/stable/classes/class_resourcelocalizationserver.html) catalog lists one for the path.

### to_subtitle
`Subtitle` **to_subtitle**(duration: `float` = `-1.0`) const

Returns a new [Subtitle](https://docs.godotengine.org/en/stable/classes/class_subtitle.html) with one `SubtitleSegment.KIND_DIALOG` segment from `0` to `duration` seconds, with `text`, `translation_context` and `speaker`. A negative `duration` is the length of the voice (`load_voice()`), or `0` without one. The text is the raw key or sentence and `Subtitle.auto_translate` is enabled: [SubtitleServer](https://docs.godotengine.org/en/stable/classes/class_subtitleserver.html) translates it in the `subtitles` channel when it is shown, and a saved subtitle file keeps the source text. Placeholders and plural forms are not applied; use `get_translated_text()` for them. Use it to show a text-to-speech line, which has no timed subtitle file, in a [SubtitleLabel](https://docs.godotengine.org/en/stable/classes/class_subtitlelabel.html).

## Example

**GDScript**
```gdscript
func _on_node_waiting(node_id: int, node: FlowNode) -> void:
	if node is DialogueLineNode:
		name_label.text = node.get_translated_speaker_name()
		if not node.portrait_path.is_empty():
			portrait.texture = load(node.portrait_path)
		text_label.text = node.get_translated_text(flow_player.get_playback().get_blackboard())

func _on_continue_pressed() -> void:
	flow_player.get_playback().advance()
```

**C#**
```csharp
private void OnNodeWaiting(long nodeId, FlowNode node)
{
	if (node is DialogueLineNode line)
	{
		_nameLabel.Text = line.GetTranslatedSpeakerName();
		_textLabel.Text = line.GetTranslatedText(_flowPlayer.GetPlayback().GetBlackboard());
	}
}

private void OnContinuePressed()
{
	_flowPlayer.GetPlayback().Advance();
}
```

**C++ (GDExtension)**
```cpp
void Dialogue::_on_node_waiting(int p_node_id, const Ref<FlowNode> &p_node) {
	Ref<DialogueLineNode> line = p_node;
	if (line.is_valid()) {
		name_label->set_text(line->get_translated_speaker_name());
		text_label->set_text(line->get_translated_text());
	}
}

void Dialogue::_on_continue_pressed() {
	playback->advance();
}
```

## Guides

- [Guide: Dialogue Graphs](Dialogue-Graphs)
