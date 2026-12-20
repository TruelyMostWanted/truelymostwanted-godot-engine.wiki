# TTSPersona

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#99](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/99)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A text to speech voice with its settings, used by [TTSServer](Class-TTSServer).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Property Descriptions](#property-descriptions)<br>
&emsp;3.1\. [interrupt](#interrupt)<br>
&emsp;3.2\. [language](#language)<br>
&emsp;3.3\. [persona_name](#persona_name)<br>
&emsp;3.4\. [pitch](#pitch)<br>
&emsp;3.5\. [rate](#rate)<br>
&emsp;3.6\. [voice](#voice)<br>
&emsp;3.7\. [volume](#volume)<br>
4\. [Guides](#guides)
<!-- /toc -->

## Description

A `TTSPersona` describes how [TTSServer](Class-TTSServer) speaks: which voice, which language, and at which volume, pitch and rate. Like any [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html), it can be created in the inspector, saved as `.tres` or `.res` and loaded again, so a character sounds the same everywhere it is used.

Voice IDs differ between operating systems and machines. If `voice` does not exist on the current machine, [TTSServer](Class-TTSServer) picks a voice for `language` instead (see [`TTSServer.resolve_voice_id()`](Class-TTSServer#resolve_voice_id)).

**GDScript**
```gdscript
var narrator = TTSPersona.new()
narrator.persona_name = "narrator"
narrator.language = "en"
narrator.rate = 0.9
ResourceSaver.save(narrator, "user://narrator.tres")

TTSServer.add_persona(narrator)
TTSServer.speak("Once upon a time...", narrator)
```

**C#**
```csharp
var narrator = new TtsPersona();
narrator.PersonaName = "narrator";
narrator.Language = "en";
narrator.Rate = 0.9f;
ResourceSaver.Save(narrator, "user://narrator.tres");

TtsServer.AddPersona(narrator);
TtsServer.Speak("Once upon a time...", narrator);
```


## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `bool` | [interrupt](#interrupt) | `false` |
| 0.1.0 | `String` | [language](#language) | `""` |
| 0.1.0 | `StringName` | [persona_name](#persona_name) | `&""` |
| 0.1.0 | `float` | [pitch](#pitch) | `1.0` |
| 0.1.0 | `float` | [rate](#rate) | `1.0` |
| 0.1.0 | `String` | [voice](#voice) | `""` |
| 0.1.0 | `int` | [volume](#volume) | `50` |


## Property Descriptions

### interrupt
`bool` **interrupt** = `false`
- `void set_interrupt(value: bool)`
- `bool is_interrupt()`

If `true`, speaking with this persona stops the current utterance and clears the queue first. If `false`, the text is added to the end of the queue.

### language
`String` **language** = `""`
- `void set_language(value: String)`
- `String get_language()`

The language of the persona, such as `"en"` or `"en_US"`. Used to find a voice when `voice` is empty or does not exist on this machine. `"en"` matches every English voice, `"en_US"` prefers American English. Hyphens and underscores are treated the same. If empty, the language of the system ([`OS.get_locale()`](https://docs.godotengine.org/en/latest/classes/class_os.html#class-os-method-get-locale)) is used.

### persona_name
`StringName` **persona_name** = `&""`
- `void set_persona_name(value: StringName)`
- `StringName get_persona_name()`

The name of the persona. [TTSServer](Class-TTSServer) uses it as the key in its persona list ([`TTSServer.add_persona()`](Class-TTSServer#add_persona), [`TTSServer.get_persona()`](Class-TTSServer#get_persona)). It is separate from `Resource.resource_name`.

**Note:** The persona list keeps the name the persona had when it was added. After renaming a persona, add it again.

### pitch
`float` **pitch** = `1.0`
- `void set_pitch(value: float)`
- `float get_pitch()`

The voice pitch, from `0.0` (lowest) to `2.0` (highest). `1.0` is the default pitch of the voice. Values outside this range are clamped.

### rate
`float` **rate** = `1.0`
- `void set_rate(value: float)`
- `float get_rate()`

The speech rate, from `0.1` (slowest) to `10.0` (fastest). `1.0` is the normal rate of the voice. Values outside this range are clamped. Some platforms limit the range further (for example, Linux maps it to about `0.5` to `2.5`).

### voice
`String` **voice** = `""`
- `void set_voice(value: String)`
- `String get_voice()`

The voice to speak with: an `"id"` or a `"name"` from [`TTSServer.get_voices()`](Class-TTSServer#get_voices). Names are usually more stable across machines than IDs. If empty or not found, a voice for `language` is used.

### volume
`int` **volume** = `50`
- `void set_volume(value: int)`
- `int get_volume()`

The volume, from `0` (silent) to `100` (loudest). Values outside this range are clamped.


## Guides

- [Dialogue speakers](Dialogue-Speakers)
- [Text to speech](Text-to-Speech)
- [TTS Persona Settings](TTS-Persona-Settings)

