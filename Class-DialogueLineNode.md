# DialogueLineNode

**Inherits:** [FlowNode](Class-FlowNode) < [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A line of dialogue in a [FlowGraph](Class-FlowGraph): who speaks and what.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [speaker](#speaker)<br>
&emsp;5.2\. [speaker_name](#speaker_name)<br>
&emsp;5.3\. [subtitle](#subtitle)<br>
&emsp;5.4\. [text](#text)<br>
&emsp;5.5\. [translation_context](#translation_context)<br>
&emsp;5.6\. [voice](#voice)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [get_translated_speaker_name](#get_translated_speaker_name)<br>
&emsp;6.2\. [get_translated_text](#get_translated_text)
<!-- /toc -->

## Description

A [DialogueLineNode](Class-DialogueLineNode) holds one line of a dialogue: the [`speaker`](#speaker), the [`text`](#text) and optionally a [`voice`](#voice) recording and a [`subtitle`](#subtitle). It has the flow input `in` and the flow output `out`.

At runtime the node waits (`ENTER_RESULT_WAIT`). The game's dialogue UI shows the line when [`FlowGraphPlayback.node_waiting`](Class-FlowGraphPlayback#signals) reports it and calls [`FlowGraphPlayback.advance()`](Class-FlowGraphPlayback#advance) when the player continues. The engine has no dialogue UI node; the game builds its own. Because the waiting state lives in the playback, [`FlowGraphPlayback.set_state()`](Class-FlowGraphPlayback#set_state) shows the same line again after loading a savegame.

**Translation.** [`text`](#text) is either the sentence itself or a translation key such as `SHOP_HELLO` for a CSV translation. [`get_translated_text()`](#get_translated_text) translates it with [`Object.tr()`](https://docs.godotengine.org/en/stable/classes/class_object.html#class-object-method-tr) and [`translation_context`](#translation_context). The texts of a graph saved as `.tres`, `.res` or `.mmd` are collected by the POT generation of the project settings (Localization > POT Generation). Text with variables is formatted by the UI, for example with [`String.format()`](https://docs.godotengine.org/en/stable/classes/class_string.html#class-string-method-format) and the blackboard variables.

**GDScript**
```gdscript
func _on_node_waiting(node_id: int, node: FlowNode) -> void:
	if node is DialogueLineNode:
		name_label.text = node.get_translated_speaker_name()
		text_label.text = node.get_translated_text().format(playback.get_blackboard().get_variables())
		if node.voice:
			voice_player.stream = node.voice
			voice_player.play()

func _on_continue_pressed() -> void:
	playback.advance()
```

**C#**
```csharp
private void OnNodeWaiting(long nodeId, FlowNode node)
{
    if (node is DialogueLineNode line)
    {
        _nameLabel.Text = line.GetTranslatedSpeakerName();
        _textLabel.Text = line.GetTranslatedText();
    }
}

private void OnContinuePressed()
{
    _playback.Advance();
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

## Tutorials

- [Guide: Dialogue Graphs](Dialogue-Graphs)

## Properties

| Type | Name | Default |
|---|---|---|
| `StringName` | [speaker](#speaker) | `&""` |
| `String` | [speaker_name](#speaker_name) | `""` |
| `Subtitle` | [subtitle](#subtitle) | `null` |
| `String` | [text](#text) | `""` |
| `StringName` | [translation_context](#translation_context) | `&""` |
| [AudioStream](https://docs.godotengine.org/en/stable/classes/class_audiostream.html) | [voice](#voice) | `null` |

## Methods

| Return | Signature |
|---|---|
| `String` | [get_translated_speaker_name](#get_translated_speaker_name)() const |
| `String` | [get_translated_text](#get_translated_text)() const |

## Property Descriptions

### speaker

`StringName` **speaker** = `&""`
- `void set_speaker(value: StringName)`
- `StringName get_speaker()`

The id of the speaker for the game, for example to pick a portrait, a color or a voice bus. Not shown to the player; see [`speaker_name`](#speaker_name).

### speaker_name

`String` **speaker_name** = `""`
- `void set_speaker_name(value: String)`
- `String get_speaker_name()`

The name of the speaker as shown to the player. Translatable, see [`get_translated_speaker_name()`](#get_translated_speaker_name).

### subtitle

`Subtitle` **subtitle** = `null`
- `void set_subtitle(value: Subtitle)`
- `Subtitle get_subtitle()`

Optional subtitles for [`voice`](#voice), for example to show the line in sync with the recording.

### text

`String` **text** = `""`
- `void set_text(value: String)`
- `String get_text()`

The text of the line, or a translation key. An empty text is a configuration warning.

### translation_context

`StringName` **translation_context** = `&""`
- `void set_translation_context(value: StringName)`
- `StringName get_translation_context()`

The translation context of [`text`](#text) and [`speaker_name`](#speaker_name), for texts that are the same in the source language but need different translations.

### voice

[AudioStream](https://docs.godotengine.org/en/stable/classes/class_audiostream.html) **voice** = `null`
- `void set_voice(value: AudioStream)`
- `AudioStream get_voice()`

Optional voice recording of the line. The node does not play it; the dialogue UI does.

## Method Descriptions

### get_translated_speaker_name

`String` **get_translated_speaker_name**() const

Returns [`speaker_name`](#speaker_name) translated with [`translation_context`](#translation_context), or [`speaker`](#speaker) if [`speaker_name`](#speaker_name) is empty.

### get_translated_text

`String` **get_translated_text**() const

Returns [`text`](#text) translated with [`translation_context`](#translation_context) through [`Object.tr()`](https://docs.godotengine.org/en/stable/classes/class_object.html#class-object-method-tr). Returns [`text`](#text) unchanged if there is no translation for the current locale.
