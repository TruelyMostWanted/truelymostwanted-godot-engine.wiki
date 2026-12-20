# DialogueSpeakers

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#483](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/483) [!501](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/501) [!496](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/496)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

The speakers of a game, found by their id.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [speakers](#speakers)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [add_speaker](#add_speaker)<br>
&emsp;5.2\. [get_ids](#get_ids)<br>
&emsp;5.3\. [get_speaker](#get_speaker)<br>
&emsp;5.4\. [get_translatable_strings](#get_translatable_strings)<br>
&emsp;5.5\. [has_speaker](#has_speaker)<br>
&emsp;5.6\. [remove_speaker](#remove_speaker)<br>
&emsp;5.7\. [validate](#validate)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Description

A list of [DialogueSpeaker](Class-DialogueSpeaker)s. Dialogue lines, subtitle segments and subtitle files name their speaker by a text id; this list resolves the id to the speaker's name, portrait, color and voice.

Save it as a `.tres` file and set its path in the project setting `audio/subtitles/speakers`: the engine loads it into [`SubtitleServer.speakers`](Class-SubtitleServer#speakers) at startup and registers the speakers' TTS personas at [TTSServer](Class-TTSServer). Changing a speaker emits `changed` of the list.

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.3.0 | [DialogueSpeaker](Class-DialogueSpeaker)`[]` | [speakers](#speakers) | `[]` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.3.0 | `void` | [add_speaker](#add_speaker)(speaker: `DialogueSpeaker`) |
| 0.3.0 | `PackedStringArray` | [get_ids](#get_ids)() const |
| 0.3.0 | `DialogueSpeaker` | [get_speaker](#get_speaker)(id: `StringName`) const |
| 0.3.0 | `PackedStringArray[]` | [get_translatable_strings](#get_translatable_strings)() const |
| 0.3.0 | `bool` | [has_speaker](#has_speaker)(id: `StringName`) const |
| 0.3.0 | `void` | [remove_speaker](#remove_speaker)(id: `StringName`) |
| 0.3.0 | `PackedStringArray` | [validate](#validate)() const |

## Property Descriptions

### speakers
[DialogueSpeaker](Class-DialogueSpeaker)`[]` **speakers** = `[]`
- `void set_speakers(value: Array[DialogueSpeaker])`
- `Array[DialogueSpeaker] get_speakers()`

The speakers. The ids should be unique: `get_speaker()` returns the first match.

## Method Descriptions

### add_speaker
`void` **add_speaker**(speaker: `DialogueSpeaker`)

Adds `speaker` at the end of `speakers`. Fails if it is `null` or already in the list.

### get_ids
`PackedStringArray` **get_ids**() const

Returns the ids of the speakers as written, in list order, each once (ignoring case), without empty ids. The Inspector suggests them for speaker properties.

### get_speaker
`DialogueSpeaker` **get_speaker**(id: `StringName`) const

Returns the first speaker whose id matches `id` ignoring case (`"ANNA"` finds `anna`), or `null` if there is none or `id` is empty.

### get_translatable_strings
`PackedStringArray[]` **get_translatable_strings**() const

Returns the entries for POT generation: one per speaker, `[name, "speaker", "", "Speaker name (id)"]`, where the name is `DialogueSpeaker.display_name` or the id if it is empty. The context `"speaker"` is the one [`DialogueSpeaker.get_translated_name()`](Class-DialogueSpeaker#get_translated_name) translates with. The editor uses it for `DialogueSpeakers` files added to the POT generation list (**Project Settings > Localization > POT Generation**).

### has_speaker
`bool` **has_speaker**(id: `StringName`) const

Returns `true` if a speaker has the id `id`, ignoring case.

### remove_speaker
`void` **remove_speaker**(id: `StringName`)

Removes the first speaker with the id `id` (ignoring case). Does nothing if there is none.

### validate
`PackedStringArray` **validate**() const

Returns one message per problem: an empty slot, a speaker without an id, an id with `,` or `:` (they separate the Inspector's suggestions), or an id used by two speakers (ignoring case). Returns an empty array if the list is valid. Segments with unknown speaker ids are reported by `Subtitle.validate()` (`SubtitleValidation.unknown_speaker_segments`).

## Example

**GDScript**
```gdscript
var speakers = SubtitleServer.speakers
if speakers.has_speaker(&"anna"):
    print(speakers.get_speaker(&"anna").get_translated_name())
for problem in speakers.validate():
    push_warning(problem)
```

**C#**
```csharp
DialogueSpeakers speakers = SubtitleServer.Speakers;
if (speakers.HasSpeaker("anna"))
{
    GD.Print(speakers.GetSpeaker("anna").GetTranslatedName());
}
foreach (string problem in speakers.Validate())
{
    GD.PushWarning(problem);
}
```

**C++ (GDExtension)**
```cpp
Ref<DialogueSpeakers> speakers = SubtitleServer::get_singleton()->get_speakers();
if (speakers->has_speaker("anna")) {
    UtilityFunctions::print(speakers->get_speaker("anna")->get_translated_name());
}
for (const String &problem : speakers->validate()) {
    UtilityFunctions::push_warning(problem);
}
```

## Guides

- [Dialogue speakers](Dialogue-Speakers)
