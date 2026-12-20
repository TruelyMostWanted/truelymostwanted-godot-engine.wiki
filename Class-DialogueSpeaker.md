# DialogueSpeaker

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#483](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/483) [!501](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/501) [!496](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/496)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Who speaks a dialogue line or a subtitle: name, portrait, color and text-to-speech voice.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [color](#color)<br>
&emsp;4.2\. [display_name](#display_name)<br>
&emsp;4.3\. [id](#id)<br>
&emsp;4.4\. [portrait_path](#portrait_path)<br>
&emsp;4.5\. [tts_persona](#tts_persona)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [get_translated_name](#get_translated_name)<br>
&emsp;5.2\. [load_portrait](#load_portrait)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Description

A `DialogueSpeaker` describes one speaker of a game. Lines refer to it by `id`: [`DialogueLineNode.speaker`](Class-DialogueLineNode#speaker), [`SubtitleSegment.speaker`](Class-SubtitleSegment#speaker) (subtitle files carry it as text, for example the SubRip name tag `ANNA: Hello` or the WebVTT voice tag `<v Anna>`) and [SubtitleLabel](Class-SubtitleLabel) all use the same id. Ids compare without case, so `ANNA:`, `<v Anna>` and `anna` name the same speaker.

The speakers of a project are collected in a [DialogueSpeakers](Class-DialogueSpeakers) resource, set in the project setting `audio/subtitles/speakers` and available as [`SubtitleServer.speakers`](Class-SubtitleServer#speakers). A disguised speaker ("???") is a speaker of its own with another id.

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.3.0 | `Color` | [color](#color) | `Color(0, 0, 0, 0)` |
| 0.3.0 | `String` | [display_name](#display_name) | `""` |
| 0.3.0 | `StringName` | [id](#id) | `&""` |
| 0.3.0 | `String` | [portrait_path](#portrait_path) | `""` |
| 0.3.0 | [TTSPersona](Class-TTSPersona) | [tts_persona](#tts_persona) | |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.3.0 | `String` | [get_translated_name](#get_translated_name)() const |
| 0.3.0 | `Texture2D` | [load_portrait](#load_portrait)() const |

## Property Descriptions

### color
`Color` **color** = `Color(0, 0, 0, 0)`
- `void set_color(value: Color)`
- `Color get_color()`

The color of the speaker's lines in [SubtitleLabel](Class-SubtitleLabel) and in your own dialogue UI. A color with alpha `0` (the default) means "no color of its own": the label keeps its theme's text color. Any visible color, white included, is applied.

### display_name
`String` **display_name** = `""`
- `void set_display_name(value: String)`
- `String get_display_name()`

The name shown to the player: a translation key or a plain name, translated by `get_translated_name()`. If empty, `id` is shown. [`DialogueSpeakers.get_translatable_strings()`](Class-DialogueSpeakers#get_translatable_strings) adds it to POT files with the context `"speaker"`.

### id
`StringName` **id** = `&""`
- `void set_id(value: StringName)`
- `StringName get_id()`

The key of the speaker: used by `DialogueLineNode.speaker`, `SubtitleSegment.speaker` and [SubtitleLabel](Class-SubtitleLabel), and as the persona name at [TTSServer](Class-TTSServer) (as written). Lookups ignore case (`ANNA` finds `anna`); the id is kept as written. Must be unique within a [DialogueSpeakers](Class-DialogueSpeakers), ignoring case, and must not contain `,` or `:` (see [`DialogueSpeakers.validate()`](Class-DialogueSpeakers#validate)).

### portrait_path
`String` **portrait_path** = `""`
- `void set_portrait_path(value: String)`
- `String get_portrait_path()`

The path (`uid://` or `res://`) of the speaker's portrait. A path instead of a texture, so a list of speakers keeps no textures in memory and portraits can be localized by `ResourceLocalizationServer`. Load it with `load_portrait()`.

### tts_persona
[TTSPersona](Class-TTSPersona) **tts_persona**
- `void set_tts_persona(value: TTSPersona)`
- `TTSPersona get_tts_persona()`

The text-to-speech voice of the speaker, for lines without a recorded voice. [SubtitleServer](Class-SubtitleServer) registers a copy at [TTSServer](Class-TTSServer) under `id`, so [`TTSServer.speak_with_persona()`](Class-TTSServer#speak_with_persona) with the speaker id uses it, and the player can change it per speaker ([TTSPersonaSettingsServer](Class-TTSPersonaSettingsServer)). The persona's own `TTSPersona.persona_name` is not used. If `null`, the speaker has no voice of its own.

## Method Descriptions

### get_translated_name
`String` **get_translated_name**() const

Returns `display_name` (or `id` if it is empty) translated in the translation domain `"subtitles"` with the context `"speaker"`, so the name follows the subtitles language (`TranslationServer.set_locale_for()`) like the spoken text. Without a translation, the name is returned unchanged.

### load_portrait
`Texture2D` **load_portrait**() const

Loads the texture of `portrait_path` (from the resource cache if it is loaded already) and returns it, or `null` if the path is empty or the file is not a `Texture2D`.

## Example

**GDScript**
```gdscript
var anna = DialogueSpeaker.new()
anna.id = &"anna"
anna.display_name = "SPEAKER_ANNA" # A translation key or a plain name.
anna.portrait_path = "res://portraits/anna.png"
anna.color = Color.CORAL
anna.tts_persona = load("res://voices/anna.tres")

var speakers = DialogueSpeakers.new()
speakers.add_speaker(anna)
SubtitleServer.speakers = speakers

$Name.text = anna.get_translated_name()
$Portrait.texture = anna.load_portrait()
TTSServer.speak_with_persona("Hello!", anna.id)
```

**C#**
```csharp
var anna = new DialogueSpeaker();
anna.Id = "anna";
anna.DisplayName = "SPEAKER_ANNA"; // A translation key or a plain name.
anna.PortraitPath = "res://portraits/anna.png";
anna.Color = Colors.Coral;
anna.TtsPersona = GD.Load<TtsPersona>("res://voices/anna.tres");

var speakers = new DialogueSpeakers();
speakers.AddSpeaker(anna);
SubtitleServer.Speakers = speakers;

GetNode<Label>("Name").Text = anna.GetTranslatedName();
GetNode<TextureRect>("Portrait").Texture = anna.LoadPortrait();
TtsServer.SpeakWithPersona("Hello!", anna.Id);
```

**C++ (GDExtension)**
```cpp
Ref<DialogueSpeaker> anna;
anna.instantiate();
anna->set_id("anna");
anna->set_display_name("SPEAKER_ANNA");
anna->set_portrait_path("res://portraits/anna.png");
anna->set_color(Color(1, 0.5, 0.31));
anna->set_tts_persona(ResourceLoader::get_singleton()->load("res://voices/anna.tres"));

Ref<DialogueSpeakers> speakers;
speakers.instantiate();
speakers->add_speaker(anna);
SubtitleServer::get_singleton()->set_speakers(speakers);

String name = anna->get_translated_name();
Ref<Texture2D> portrait = anna->load_portrait();
TTSServer::get_singleton()->speak_with_persona("Hello!", anna->get_id());
```

## Guides

- [Dialogue graphs](Dialogue-Graphs)
- [Dialogue speakers](Dialogue-Speakers)
