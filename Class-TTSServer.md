# TTSServer

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#99](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/99)

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Server for text to speech with voice personas.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Signals](#signals)<br>
&emsp;3.1\. [utterance_boundary(id: `int`, char_pos: `int`)](#utterance_boundaryid-int-char_pos-int)<br>
&emsp;3.2\. [utterance_canceled(id: `int`)](#utterance_canceledid-int)<br>
&emsp;3.3\. [utterance_ended(id: `int`)](#utterance_endedid-int)<br>
&emsp;3.4\. [utterance_started(id: `int`)](#utterance_startedid-int)<br>
4\. [Method Descriptions](#method-descriptions)<br>
&emsp;4.1\. [add_persona](#add_persona)<br>
&emsp;4.2\. [clear_persona_overrides](#clear_persona_overrides)<br>
&emsp;4.3\. [clear_personas](#clear_personas)<br>
&emsp;4.4\. [get_base_persona](#get_base_persona)<br>
&emsp;4.5\. [get_default_persona](#get_default_persona)<br>
&emsp;4.6\. [get_default_persona_name](#get_default_persona_name)<br>
&emsp;4.7\. [get_default_persona_override](#get_default_persona_override)<br>
&emsp;4.8\. [get_pending_utterances](#get_pending_utterances)<br>
&emsp;4.9\. [get_persona](#get_persona)<br>
&emsp;4.10\. [get_persona_names](#get_persona_names)<br>
&emsp;4.11\. [get_persona_override](#get_persona_override)<br>
&emsp;4.12\. [get_persona_overrides](#get_persona_overrides)<br>
&emsp;4.13\. [get_personas](#get_personas)<br>
&emsp;4.14\. [get_voices](#get_voices)<br>
&emsp;4.15\. [has_persona](#has_persona)<br>
&emsp;4.16\. [has_persona_override](#has_persona_override)<br>
&emsp;4.17\. [is_available](#is_available)<br>
&emsp;4.18\. [is_paused](#is_paused)<br>
&emsp;4.19\. [is_speaking](#is_speaking)<br>
&emsp;4.20\. [pause](#pause)<br>
&emsp;4.21\. [remove_persona](#remove_persona)<br>
&emsp;4.22\. [remove_persona_override](#remove_persona_override)<br>
&emsp;4.23\. [resolve_voice_id](#resolve_voice_id)<br>
&emsp;4.24\. [resume](#resume)<br>
&emsp;4.25\. [set_default_persona](#set_default_persona)<br>
&emsp;4.26\. [set_default_persona_override](#set_default_persona_override)<br>
&emsp;4.27\. [set_persona_override](#set_persona_override)<br>
&emsp;4.28\. [speak](#speak)<br>
&emsp;4.29\. [speak_with_persona](#speak_with_persona)<br>
&emsp;4.30\. [stop](#stop)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description

`TTSServer` speaks text with a [TTSPersona](Class-TTSPersona), keeps a list of named personas and emits one signal per utterance event. The speech itself is done by the platform through [DisplayServer](https://docs.godotengine.org/en/stable/classes/class_displayserver.html) (`DisplayServer.tts_speak()` and the other `tts_*` methods), which stay available as before.

If the voice of a persona does not exist on the current machine, `TTSServer` picks a voice for the persona's language instead (see `resolve_voice_id()`), so a saved persona works on every platform.

The personas have two layers: the personas of the game (`add_persona()`, `set_default_persona()`) and the player's overrides (`set_persona_override()`, `set_default_persona_override()`), which [TTSPersonaSettingsServer](Class-TTSPersonaSettingsServer) stores and applies. `get_persona()`, `get_personas()`, `get_default_persona()` and `speak_with_persona()` see the player's override first, so the game can add its personas at any time without hiding the player's choice.

**GDScript**
```gdscript
func _ready():
	TTSServer.utterance_ended.connect(_on_utterance_ended)

	var guard = TTSPersona.new()
	guard.persona_name = "guard"
	guard.language = "en"
	guard.pitch = 0.8
	TTSServer.add_persona(guard)

	var id = TTSServer.speak("Halt! Who goes there?", TTSServer.get_persona("guard"))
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

	var guard = new TtsPersona();
	guard.PersonaName = "guard";
	guard.Language = "en";
	guard.Pitch = 0.8f;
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

**Note:** Text to speech must be enabled with the project setting `ProjectSettings.audio/general/text_to_speech`. Otherwise, and with the headless display server, `is_available()` returns `false`, `speak()` reports an error and returns `-1`, and the other methods do nothing.

**Note:** Signals are always emitted on the main thread, even if the platform reports the events from another thread. They are emitted for all utterances, also for those started directly with `DisplayServer.tts_speak()`.

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/tts_persona.hpp>
#include <godot_cpp/classes/tts_server.hpp>

TTSServer *tts = TTSServer::get_singleton();
tts->connect("utterance_ended", callable_mp(this, &Guard::_on_utterance_ended));

Ref<TTSPersona> guard;
guard.instantiate();
guard->set_persona_name("guard");
guard->set_language("en");
guard->set_pitch(0.8);
tts->add_persona(guard);

int64_t id = tts->speak("Halt! Who goes there?", tts->get_persona("guard"));
```


## Methods

| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `void` | [add_persona](#add_persona)(persona: `TTSPersona`) |
| 0.1.0 | `void` | [clear_persona_overrides](#clear_persona_overrides)() |
| 0.1.0 | `void` | [clear_personas](#clear_personas)() |
| 0.1.0 | `TTSPersona` | [get_base_persona](#get_base_persona)(name: `StringName`) const |
| 0.1.0 | `TTSPersona` | [get_default_persona](#get_default_persona)() const |
| 0.1.0 | `StringName` | [get_default_persona_name](#get_default_persona_name)() const |
| 0.1.0 | `StringName` | [get_default_persona_override](#get_default_persona_override)() const |
| 0.1.0 | `PackedInt64Array` | [get_pending_utterances](#get_pending_utterances)() const |
| 0.1.0 | `TTSPersona` | [get_persona](#get_persona)(name: `StringName`) const |
| 0.1.0 | `PackedStringArray` | [get_persona_names](#get_persona_names)() const |
| 0.1.0 | `TTSPersona` | [get_persona_override](#get_persona_override)(name: `StringName`) const |
| 0.1.0 | `TTSPersona[]` | [get_persona_overrides](#get_persona_overrides)() const |
| 0.1.0 | `TTSPersona[]` | [get_personas](#get_personas)() const |
| 0.1.0 | `Dictionary[]` | [get_voices](#get_voices)(language: `String` = `""`) const |
| 0.1.0 | `bool` | [has_persona](#has_persona)(name: `StringName`) const |
| 0.1.0 | `bool` | [has_persona_override](#has_persona_override)(name: `StringName`) const |
| 0.1.0 | `bool` | [is_available](#is_available)() const |
| 0.1.0 | `bool` | [is_paused](#is_paused)() const |
| 0.1.0 | `bool` | [is_speaking](#is_speaking)() const |
| 0.1.0 | `void` | [pause](#pause)() |
| 0.1.0 | `void` | [remove_persona](#remove_persona)(name: `StringName`) |
| 0.1.0 | `void` | [remove_persona_override](#remove_persona_override)(name: `StringName`) |
| 0.1.0 | `String` | [resolve_voice_id](#resolve_voice_id)(persona: `TTSPersona` = `null`) const |
| 0.1.0 | `void` | [resume](#resume)() |
| 0.1.0 | `void` | [set_default_persona](#set_default_persona)(name: `StringName`) |
| 0.1.0 | `void` | [set_default_persona_override](#set_default_persona_override)(name: `StringName`) |
| 0.1.0 | `void` | [set_persona_override](#set_persona_override)(persona: `TTSPersona`) |
| 0.1.0 | `int` | [speak](#speak)(text: `String`, persona: `TTSPersona` = `null`) |
| 0.1.0 | `int` | [speak_with_persona](#speak_with_persona)(text: `String`, persona_name: `StringName`) |
| 0.1.0 | `void` | [stop](#stop)() |


## Signals

### utterance_boundary(id: `int`, char_pos: `int`)

Emitted when the synthesizer reaches a word boundary in utterance `id`. `char_pos` is the position of the character in the text.

**Note:** Not every platform and voice reports word boundaries.

### utterance_canceled(id: `int`)

Emitted when utterance `id` is canceled, by `stop()`, by a persona with [`TTSPersona.interrupt`](Class-TTSPersona#interrupt), or by the system.

### utterance_ended(id: `int`)

Emitted when utterance `id` has been spoken completely.

### utterance_started(id: `int`)

Emitted when the synthesizer starts to speak utterance `id`.


## Method Descriptions

### add_persona
`void` **add_persona**(persona: `TTSPersona`)

Adds `persona` to the persona list under its [`TTSPersona.persona_name`](Class-TTSPersona#persona_name). A persona with the same name is replaced. Reports an error if `persona` is `null` or has no name.

### clear_persona_overrides
`void` **clear_persona_overrides**()

Removes all of the player's persona overrides and the player's default persona (see `set_default_persona_override()`). The personas of the game are used again.

### clear_personas
`void` **clear_personas**()

Removes all personas of the game from the list and resets the game's default persona to the built-in one. The player's overrides are kept (see `clear_persona_overrides()`).

### get_base_persona
`TTSPersona` **get_base_persona**(name: `StringName`) const

Returns the persona of the game called `name`, without the player's override, or `null` if the game has no such persona. Use it to show the original values or to start an override from them.

### get_default_persona
`TTSPersona` **get_default_persona**() const

Returns the persona used by `speak()` when no persona is given. This is the persona named by `set_default_persona_override()` if it exists, otherwise the persona set with `set_default_persona()`, otherwise a built-in persona with default values (system language, volume `50`, pitch and rate `1.0`). The player's override of that persona is returned if there is one.

### get_default_persona_name
`StringName` **get_default_persona_name**() const

Returns the name of the persona returned by `get_default_persona()`: the player's default persona if it exists, otherwise the name set with `set_default_persona()`, or an empty [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html) if the built-in persona is used.

### get_default_persona_override
`StringName` **get_default_persona_override**() const

Returns the name set with `set_default_persona_override()`, or an empty [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html) if the player has not chosen a default persona.

### get_pending_utterances
`PackedInt64Array` **get_pending_utterances**() const

Returns the IDs of the utterances started with `speak()` that have not ended or been canceled yet, sorted in ascending order. This includes the utterance being spoken and the ones waiting in the queue.

### get_persona
`TTSPersona` **get_persona**(name: `StringName`) const

Returns the persona called `name`: the player's override if there is one (see `set_persona_override()`), otherwise the persona of the game. Returns `null` if there is none.

### get_persona_names
`PackedStringArray` **get_persona_names**() const

Returns the names of all personas: the personas of the game in the order they were added, then the personas only the player has.

### get_persona_override
`TTSPersona` **get_persona_override**(name: `StringName`) const

Returns the player's override called `name`, or `null` if the player has not changed or created this persona.

### get_persona_overrides
`TTSPersona[]` **get_persona_overrides**() const

Returns all of the player's persona overrides, in the order they were set.

### get_personas
`TTSPersona[]` **get_personas**() const

Returns all personas as `get_persona()` returns them: the personas of the game in the order they were added (each replaced by the player's override if there is one), then the personas only the player has.

### get_voices
`Dictionary[]` **get_voices**(language: `String` = `""`) const

Returns the voices of the system, like `DisplayServer.tts_get_voices()`. Each [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) has the keys `"name"`, `"id"` and `"language"`. If `language` is not empty, only voices of that language are returned: `"en"` matches every English voice, `"en_US"` only American English. Hyphens and underscores are treated the same.

Returns an empty array if text to speech is not available.

**Note:** On the Web, the browser loads its voice list asynchronously. The first call may return an empty array.

### has_persona
`bool` **has_persona**(name: `StringName`) const

Returns `true` if there is a persona called `name`, of the game or of the player.

### has_persona_override
`bool` **has_persona_override**(name: `StringName`) const

Returns `true` if the player has an override called `name`.

### is_available
`bool` **is_available**() const

Returns `true` if text to speech can be used: `ProjectSettings.audio/general/text_to_speech` is enabled and the current [DisplayServer](https://docs.godotengine.org/en/stable/classes/class_displayserver.html) supports `DisplayServer.FEATURE_TEXT_TO_SPEECH`.

### is_paused
`bool` **is_paused**() const

Returns `true` if the synthesizer is paused. Returns `false` if text to speech is not available.

### is_speaking
`bool` **is_speaking**() const

Returns `true` if the synthesizer is generating speech or has utterances in its queue. Returns `false` if text to speech is not available.

### pause
`void` **pause**()

Pauses the synthesizer. Does nothing if text to speech is not available.

**Note:** On Android, pausing stops the utterance, and `resume()` speaks it again from the last word boundary.

### remove_persona
`void` **remove_persona**(name: `StringName`)

Removes the persona called `name`. If it was the default persona, the built-in persona becomes the default again. Does nothing if there is no such persona.

### remove_persona_override
`void` **remove_persona_override**(name: `StringName`)

Removes the player's override called `name`. If the game has a persona with this name, it is used again. Does nothing if there is no such override.

### resolve_voice_id
`String` **resolve_voice_id**(persona: `TTSPersona` = `null`) const

Returns the voice ID that `speak()` would use for `persona` (or the default persona if `null`) on this machine:

1. [`TTSPersona.voice`](Class-TTSPersona#voice), if a voice with this ID or name exists.

2. Otherwise the first voice for [`TTSPersona.language`](Class-TTSPersona#language), first with the same region, then with any region.

3. Otherwise the first voice for the language of the system ([`OS.get_locale()`](https://docs.godotengine.org/en/latest/classes/class_os.html#class-os-method-get-locale)).

4. Otherwise the first voice of the system.

If the system reports no voices at all (text to speech not available, or the Web voice list is still loading), [`TTSPersona.voice`](Class-TTSPersona#voice) is returned unchanged and the platform decides.

### resume
`void` **resume**()

Resumes a paused synthesizer. Does nothing if text to speech is not available.

### set_default_persona
`void` **set_default_persona**(name: `StringName`)

Makes the persona called `name` the default persona of the game for `speak()`. The persona must exist (added with `add_persona()` or `set_persona_override()`). An empty `name` resets the default to the built-in persona. The player's default persona (`set_default_persona_override()`) still comes first.

### set_default_persona_override
`void` **set_default_persona_override**(name: `StringName`)

Sets the player's default persona. It comes before the default persona of the game as long as a persona with this name exists; the name is not checked, so it may name a persona the game adds later. An empty `name` removes the player's choice.

**Note:** [TTSPersonaSettingsServer](Class-TTSPersonaSettingsServer) calls this method; games usually change [`TTSPersonaSettingsServer.set_default_persona()`](Class-TTSPersonaSettingsServer#set_default_persona) instead, which is saved.

### set_persona_override
`void` **set_persona_override**(persona: `TTSPersona`)

Sets the player's version of the persona called [`TTSPersona.persona_name`](Class-TTSPersona#persona_name). It replaces the persona of the game with the same name for `get_persona()`, `speak_with_persona()` and the default persona, without removing it (see `get_base_persona()`). A persona only the player has is added this way too. An override with the same name is replaced. Reports an error if `persona` is `null` or has no name.

**Note:** [TTSPersonaSettingsServer](Class-TTSPersonaSettingsServer) calls this method; games usually change [TTSPersonaSettingsServer](Class-TTSPersonaSettingsServer) instead, which is saved.

### speak
`int` **speak**(text: `String`, persona: `TTSPersona` = `null`)

Adds `text` to the queue of the synthesizer, spoken with `persona`, or with `get_default_persona()` if `null`. The voice is chosen with `resolve_voice_id()`. If [`TTSPersona.interrupt`](Class-TTSPersona#interrupt) is `true`, the current utterance and the queue are canceled first.

Returns the ID of the utterance, a positive number that is used by the `utterance_*` signals. Returns `-1` and reports an error if `text` is empty or text to speech is not available (see `is_available()`).

### speak_with_persona
`int` **speak_with_persona**(text: `String`, persona_name: `StringName`)

Speaks `text` like `speak()` with the persona called `persona_name` (the player's override if there is one, see `get_persona()`). If there is no such persona, a warning is printed and the default persona is used; an empty `persona_name` uses the default persona without a warning.

Returns the ID of the utterance, or `-1` like `speak()`.

### stop
`void` **stop**()

Stops the current utterance and clears the queue. The platform emits `utterance_canceled` for each canceled utterance. Does nothing if text to speech is not available.


## Guides

- [Guide: Text-to-Speech](Text-to-Speech)
- [Guide: TTS-Persona-Settings](TTS-Persona-Settings)
- [Dialogue speakers](Dialogue-Speakers)

