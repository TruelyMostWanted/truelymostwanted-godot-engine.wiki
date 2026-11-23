# TtsServer

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Server for text to speech with voice personas.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Signals](#signals)<br>
&emsp;5.1\. [utterance_boundary(id: `int`, char_pos: `int`)](#utterance_boundaryid-int-char_pos-int)<br>
&emsp;5.2\. [utterance_canceled(id: `int`)](#utterance_canceledid-int)<br>
&emsp;5.3\. [utterance_ended(id: `int`)](#utterance_endedid-int)<br>
&emsp;5.4\. [utterance_started(id: `int`)](#utterance_startedid-int)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [add_persona](#add_persona)<br>
&emsp;6.2\. [clear_personas](#clear_personas)<br>
&emsp;6.3\. [get_default_persona](#get_default_persona)<br>
&emsp;6.4\. [get_default_persona_name](#get_default_persona_name)<br>
&emsp;6.5\. [get_pending_utterances](#get_pending_utterances)<br>
&emsp;6.6\. [get_persona](#get_persona)<br>
&emsp;6.7\. [get_persona_names](#get_persona_names)<br>
&emsp;6.8\. [get_personas](#get_personas)<br>
&emsp;6.9\. [get_voices](#get_voices)<br>
&emsp;6.10\. [has_persona](#has_persona)<br>
&emsp;6.11\. [is_available](#is_available)<br>
&emsp;6.12\. [is_paused](#is_paused)<br>
&emsp;6.13\. [is_speaking](#is_speaking)<br>
&emsp;6.14\. [pause](#pause)<br>
&emsp;6.15\. [remove_persona](#remove_persona)<br>
&emsp;6.16\. [resolve_voice](#resolve_voice)<br>
&emsp;6.17\. [resume](#resume)<br>
&emsp;6.18\. [set_default_persona](#set_default_persona)<br>
&emsp;6.19\. [speak](#speak)<br>
&emsp;6.20\. [stop](#stop)
<!-- /toc -->

## Description

`TtsServer` speaks text with a [TtsPersona](Class-TtsPersona), keeps a list of named personas and emits one signal per utterance event. The speech itself is done by the platform through [DisplayServer](https://docs.godotengine.org/en/stable/classes/class_displayserver.html) (`tts_speak()` and the other `tts_*` methods), which stay available as before.

If the voice of a persona does not exist on the current machine, `TtsServer` picks a voice for the persona's language instead (see `resolve_voice()`), so a saved persona works on every platform.

Text to speech must be enabled with the project setting `audio/general/text_to_speech`. Otherwise, and with the headless display server, `is_available()` returns `false`, `speak()` reports an error and returns `-1`, and the other methods do nothing. Signals are always emitted on the main thread, even if the platform reports the events from another thread; they are emitted for all utterances, also for those started directly with `DisplayServer.tts_speak()`.

The singleton is `TtsServer` in GDScript, the static class `TtsServer` in C# (instance type `TtsServerInstance`) and `TtsServer::get_singleton()` in GDExtension.

**GDScript**
```gdscript
func _ready():
	TtsServer.utterance_ended.connect(_on_utterance_ended)

	var guard = TtsPersona.new()
	guard.name = "guard"
	guard.language = "en"
	guard.pitch = 0.8
	TtsServer.add_persona(guard)

	var id = TtsServer.speak("Halt! Who goes there?", TtsServer.get_persona("guard"))
	if id == -1:
		print("Text to speech is not available.")

func _on_utterance_ended(id):
	print("Utterance %d finished." % id)
```

**C#**
```csharp
public override void _Ready()
{
    TtsServer.UtteranceEnded += OnUtteranceEnded;

    var guard = new TtsPersona { Name = "guard", Language = "en", Pitch = 0.8f };
    TtsServer.AddPersona(guard);

    long id = TtsServer.Speak("Halt! Who goes there?", TtsServer.GetPersona("guard"));
    if (id == -1)
    {
        GD.Print("Text to speech is not available.");
    }
}

private void OnUtteranceEnded(long id)
{
    GD.Print($"Utterance {id} finished.");
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/tts_persona.hpp>
#include <godot_cpp/classes/tts_server.hpp>

Ref<TtsPersona> guard;
guard.instantiate();
guard->set_persona_name("guard");
guard->set_language("en");
guard->set_pitch(0.8);

TtsServer *tts = TtsServer::get_singleton();
tts->add_persona(guard);
int64_t id = tts->speak("Halt! Who goes there?", tts->get_persona("guard"));
```

## Tutorials

- [Guide: 12-feature-tts-server](12-feature-tts-server)

## Properties

None.

## Methods

| Return | Signature |
|---|---|
| `void` | [add_persona](#add_persona)(persona: `TtsPersona`) |
| `void` | [clear_personas](#clear_personas)() |
| `TtsPersona` | [get_default_persona](#get_default_persona)() const |
| `String` | [get_default_persona_name](#get_default_persona_name)() const |
| `PackedInt64Array` | [get_pending_utterances](#get_pending_utterances)() const |
| `TtsPersona` | [get_persona](#get_persona)(name: `String`) const |
| `PackedStringArray` | [get_persona_names](#get_persona_names)() const |
| `Array[TtsPersona]` | [get_personas](#get_personas)() const |
| `Array[Dictionary]` | [get_voices](#get_voices)(language: `String` = `""`) const |
| `bool` | [has_persona](#has_persona)(name: `String`) const |
| `bool` | [is_available](#is_available)() const |
| `bool` | [is_paused](#is_paused)() const |
| `bool` | [is_speaking](#is_speaking)() const |
| `void` | [pause](#pause)() |
| `void` | [remove_persona](#remove_persona)(name: `String`) |
| `String` | [resolve_voice](#resolve_voice)(persona: `TtsPersona` = `null`) const |
| `void` | [resume](#resume)() |
| `void` | [set_default_persona](#set_default_persona)(name: `String`) |
| `int` | [speak](#speak)(text: `String`, persona: `TtsPersona` = `null`) |
| `void` | [stop](#stop)() |

## Signals

### utterance_boundary(id: `int`, char_pos: `int`)

Emitted when the synthesizer reaches a word boundary in utterance `id`. `char_pos` is the position of the character in the text. Not every platform and voice reports word boundaries.

### utterance_canceled(id: `int`)

Emitted when utterance `id` is canceled, by `stop()`, by a persona with `interrupt`, or by the system.

### utterance_ended(id: `int`)

Emitted when utterance `id` has been spoken completely.

### utterance_started(id: `int`)

Emitted when the synthesizer starts to speak utterance `id`.

## Method Descriptions

### add_persona
`void` **add_persona**(persona: `TtsPersona`)

Adds `persona` to the persona list under its `name`. A persona with the same name is replaced. Reports an error if `persona` is `null` or has no name.

### clear_personas
`void` **clear_personas**()

Removes all personas from the list and resets the default persona to the built-in one.

### get_default_persona
`TtsPersona` **get_default_persona**() const

Returns the persona used by `speak()` when no persona is given: the persona set with `set_default_persona()`, or a built-in persona with default values (system language, volume `50`, pitch and rate `1.0`).

### get_default_persona_name
`String` **get_default_persona_name**() const

Returns the name set with `set_default_persona()`, or an empty `String` if the built-in persona is used.

### get_pending_utterances
`PackedInt64Array` **get_pending_utterances**() const

Returns the IDs of the utterances started with `speak()` that have not ended or been canceled yet, sorted in ascending order: the utterance being spoken and the ones waiting in the queue.

### get_persona
`TtsPersona` **get_persona**(name: `String`) const

Returns the persona called `name`, or `null` if there is none.

### get_persona_names
`PackedStringArray` **get_persona_names**() const

Returns the names of all personas, in the order they were added.

### get_personas
`Array[TtsPersona]` **get_personas**() const

Returns all personas, in the order they were added.

### get_voices
`Array[Dictionary]` **get_voices**(language: `String` = `""`) const

Returns the voices of the system, like `DisplayServer.tts_get_voices()`. Each `Dictionary` has the keys `"name"`, `"id"` and `"language"`. If `language` is not empty, only voices of that language are returned: `"en"` matches every English voice, `"en_US"` only American English. Hyphens and underscores are treated the same. Returns an empty array if text to speech is not available.

Web: the browser loads its voice list asynchronously. The first call may return an empty array.

### has_persona
`bool` **has_persona**(name: `String`) const

Returns `true` if there is a persona called `name`.

### is_available
`bool` **is_available**() const

Returns `true` if text to speech can be used: `audio/general/text_to_speech` is enabled and the current `DisplayServer` supports `FEATURE_TEXT_TO_SPEECH`.

### is_paused
`bool` **is_paused**() const

Returns `true` if the synthesizer is paused. Returns `false` if text to speech is not available.

### is_speaking
`bool` **is_speaking**() const

Returns `true` if the synthesizer is generating speech or has utterances in its queue. Returns `false` if text to speech is not available.

### pause
`void` **pause**()

Pauses the synthesizer. Does nothing if text to speech is not available. Android: pausing stops the utterance, and `resume()` speaks it again from the last word boundary.

### remove_persona
`void` **remove_persona**(name: `String`)

Removes the persona called `name`. If it was the default persona, the built-in persona becomes the default again. Does nothing if there is no such persona.

### resolve_voice
`String` **resolve_voice**(persona: `TtsPersona` = `null`) const

Returns the voice ID that `speak()` would use for `persona` (or the default persona if `null`) on this machine:

1. the persona's `voice`, if a voice with this ID or name exists;
2. otherwise the first voice for the persona's `language`, first with the same region, then with any region;
3. otherwise the first voice for the language of the system (`OS.get_locale()`);
4. otherwise the first voice of the system.

If the system reports no voices at all (text to speech not available, or the Web voice list is still loading), the persona's `voice` is returned unchanged and the platform decides.

### resume
`void` **resume**()

Resumes a paused synthesizer. Does nothing if text to speech is not available.

### set_default_persona
`void` **set_default_persona**(name: `String`)

Makes the persona called `name` the default persona for `speak()`. The persona must have been added with `add_persona()`. An empty `name` resets the default to the built-in persona.

### speak
`int` **speak**(text: `String`, persona: `TtsPersona` = `null`)

Adds `text` to the queue of the synthesizer, spoken with `persona`, or with `get_default_persona()` if `null`. The voice is chosen with `resolve_voice()`. If the persona's `interrupt` is `true`, the current utterance and the queue are canceled first.

Returns the ID of the utterance, a positive number used by the `utterance_*` signals. Returns `-1` and reports an error if `text` is empty or text to speech is not available (see `is_available()`).

### stop
`void` **stop**()

Stops the current utterance and clears the queue. The platform emits `utterance_canceled` for each canceled utterance. Does nothing if text to speech is not available.
