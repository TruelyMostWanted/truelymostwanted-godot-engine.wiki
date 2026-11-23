# Text to speech with TtsServer and personas

<!-- toc -->
**Contents**

1\. [Introduction](#introduction)<br>
2\. [References](#references)<br>
3\. [What is not covered](#what-is-not-covered)<br>
4\. [Enabling text to speech](#enabling-text-to-speech)<br>
5\. [Creating a persona](#creating-a-persona)<br>
6\. [Speaking text](#speaking-text)<br>
7\. [Managing personas](#managing-personas)<br>
8\. [Choosing voices and the fallback](#choosing-voices-and-the-fallback)<br>
9\. [Reacting to utterance events](#reacting-to-utterance-events)<br>
10\. [Limitations](#limitations)
<!-- /toc -->

## Introduction

Godot can speak text through the operating system, but the API is part of `DisplayServer` (`tts_speak()`, `tts_get_voices()`, `tts_stop()`, one callback per event) and takes loose parameters: voice ID, volume, pitch, rate. There is no type for "a voice with its settings", so every project passes the same values around. Voice IDs also differ between machines and operating systems, so a hard-coded voice works on one PC and fails on the next.

`TtsServer` is a singleton that bundles text to speech in one place. A `TtsPersona` resource describes a voice with its settings (name, voice, language, volume, pitch, rate, interrupt). Personas are saved as `.tres` like any other resource and sound the same wherever they are used: if the voice of a persona is missing on a machine, the server picks a voice for its language.

- **Personas as resources**: create them in the inspector or in code, save and load them.
- **Persona list**: register personas by name, choose a default persona.
- **Voice fallback**: persona voice (by ID or name), then a voice of the persona's language, then of the system language, then the first voice.
- **Signals**: `utterance_started`, `utterance_ended`, `utterance_canceled`, `utterance_boundary`, always on the main thread.
- **Wraps `DisplayServer`**: no new speech backend; the old `DisplayServer.tts_*()` API keeps working.

## References

- [Class-TtsServer](Class-TtsServer)
- [Class-TtsPersona](Class-TtsPersona)
- Issue: [#12](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/12)
- Checks: [`12-feature-tts-server/`](https://github.com/TruelyMostWanted/godot-custom-build-project/tree/main/godot-project/12-feature-tts-server) in godot-custom-build-project

## What is not covered

- No own speech synthesis and no new platform backends. The speech comes from `DisplayServer` and the OS.
- No message queues or text commands on top of TTS (the OS queue is used as it is).
- The persona list is not saved as user settings. Save personas as resources yourself.

## Enabling text to speech

Text to speech must be enabled in the project settings: **Audio > General > Text to Speech** (`audio/general/text_to_speech`). The setting needs a restart. Without it, `TtsServer.is_available()` returns `false`, `speak()` prints a clear error and returns `-1`, and the other methods do nothing. The same happens with the headless display server (`--headless`, dedicated servers, CI).

**GDScript**
```gdscript
if not TtsServer.is_available():
	push_warning("Text to speech is off or not supported here.")
```

**C#**
```csharp
if (!TtsServer.IsAvailable())
{
    GD.PushWarning("Text to speech is off or not supported here.");
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/tts_server.hpp>

if (!TtsServer::get_singleton()->is_available()) {
	UtilityFunctions::push_warning("Text to speech is off or not supported here.");
}
```

## Creating a persona

A `TtsPersona` holds the voice settings. `voice` is an `id` or a `name` from `get_voices()`; leave it empty to pick a voice by `language`. Volume is `0` to `100`, pitch `0.0` to `2.0`, rate `0.1` to `10.0` (values outside are clamped). With `interrupt = true`, speaking stops the current utterance and clears the queue first.

**GDScript**
```gdscript
var narrator := TtsPersona.new()
narrator.name = "narrator"
narrator.language = "en"
narrator.volume = 70
narrator.rate = 0.9
ResourceSaver.save(narrator, "user://narrator.tres")

var loaded := load("user://narrator.tres") as TtsPersona
```

**C#**
```csharp
var narrator = new TtsPersona
{
    Name = "narrator",
    Language = "en",
    Volume = 70,
    Rate = 0.9f,
};
ResourceSaver.Save(narrator, "user://narrator.tres");

var loaded = GD.Load<TtsPersona>("user://narrator.tres");
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/resource_saver.hpp>
#include <godot_cpp/classes/tts_persona.hpp>

Ref<TtsPersona> narrator;
narrator.instantiate();
narrator->set_persona_name("narrator");
narrator->set_language("en");
narrator->set_volume(70);
narrator->set_rate(0.9);
ResourceSaver::get_singleton()->save(narrator, "user://narrator.tres");
```

The persona name is the property `name` (C#: `Name`, C++: `set_persona_name()`/`get_persona_name()`). It is separate from `resource_name`.

## Speaking text

`speak(text, persona)` adds the text to the queue of the OS synthesizer and returns the utterance ID. Without a persona, the default persona is used. `stop()`, `pause()` and `resume()` control the synthesizer; `get_pending_utterances()` lists the IDs that have not ended or been canceled yet.

**GDScript**
```gdscript
var id := TtsServer.speak("Once upon a time...", narrator)
if id == -1:
	print("Not spoken.")
```

**C#**
```csharp
long id = TtsServer.Speak("Once upon a time...", narrator);
if (id == -1)
{
    GD.Print("Not spoken.");
}
```

**C++ (GDExtension)**
```cpp
int64_t id = TtsServer::get_singleton()->speak("Once upon a time...", narrator);
```

## Managing personas

Register personas by name to use them from anywhere. `set_default_persona(name)` chooses the persona for `speak(text)` without a persona. Removing the default persona (or `clear_personas()`) falls back to a built-in persona with default values.

**GDScript**
```gdscript
TtsServer.add_persona(narrator)
TtsServer.add_persona(load("res://voices/guard.tres"))
TtsServer.set_default_persona("narrator")

TtsServer.speak("Welcome!")                               # narrator
TtsServer.speak("Halt!", TtsServer.get_persona("guard"))  # guard
print(TtsServer.get_persona_names())                      # ["narrator", "guard"]
```

**C#**
```csharp
TtsServer.AddPersona(narrator);
TtsServer.AddPersona(GD.Load<TtsPersona>("res://voices/guard.tres"));
TtsServer.SetDefaultPersona("narrator");

TtsServer.Speak("Welcome!");                              // narrator
TtsServer.Speak("Halt!", TtsServer.GetPersona("guard"));  // guard
GD.Print(string.Join(", ", TtsServer.GetPersonaNames()));
```

**C++ (GDExtension)**
```cpp
TtsServer *tts = TtsServer::get_singleton();
tts->add_persona(narrator);
tts->set_default_persona("narrator");
tts->speak("Welcome!");
tts->speak("Halt!", tts->get_persona("guard"));
```

## Choosing voices and the fallback

`get_voices(language)` lists the voices of the system (dictionaries with `name`, `id`, `language`), optionally only for one language: `"en"` matches all English voices, `"en_US"` only American English; `-` and `_` are treated the same. `resolve_voice(persona)` returns the voice ID `speak()` would use:

1. the persona's `voice`, if a voice with this ID or name exists;
2. else the first voice for the persona's `language` (same region first, then any region);
3. else the first voice for the system language (`OS.get_locale()`);
4. else the first voice of the system.

If the system reports no voices at all, the persona's `voice` is passed on unchanged.

**GDScript**
```gdscript
for voice in TtsServer.get_voices("de"):
	print(voice["name"], " (", voice["language"], ")")

var guard := TtsPersona.new()
guard.voice = "Microsoft Hedda Desktop" # Missing on Linux ...
guard.language = "de"                   # ... so a German voice is used there.
print(TtsServer.resolve_voice(guard))
```

**C#**
```csharp
foreach (Godot.Collections.Dictionary voice in TtsServer.GetVoices("de"))
{
    GD.Print(voice["name"], " (", voice["language"], ")");
}

var guard = new TtsPersona { Voice = "Microsoft Hedda Desktop", Language = "de" };
GD.Print(TtsServer.ResolveVoice(guard));
```

**C++ (GDExtension)**
```cpp
TypedArray<Dictionary> voices = TtsServer::get_singleton()->get_voices("de");
for (int i = 0; i < voices.size(); i++) {
	Dictionary voice = voices[i];
	UtilityFunctions::print(voice["name"], " (", voice["language"], ")");
}
```

Voice names are usually more stable across machines than IDs (on Windows, an ID is a registry path). Store a name in `voice` and always set `language`, so the fallback has something to work with.

## Reacting to utterance events

The signals arrive for every utterance: `utterance_started(id)`, `utterance_ended(id)`, `utterance_canceled(id)` and `utterance_boundary(id, char_pos)` at word boundaries. They are always emitted on the main thread, a frame after the OS reported them (the OS callbacks may come from other threads). They are also emitted for utterances started directly with `DisplayServer.tts_speak()`.

**GDScript**
```gdscript
func _ready() -> void:
	TtsServer.utterance_boundary.connect(_on_boundary)
	TtsServer.utterance_ended.connect(func(id: int): print("Done: ", id))

func _on_boundary(id: int, char_pos: int) -> void:
	$Subtitle.visible_characters = char_pos
```

**C#**
```csharp
public override void _Ready()
{
    TtsServer.UtteranceBoundary += (id, charPos) => GetNode<Label>("Subtitle").VisibleCharacters = (int)charPos;
    TtsServer.UtteranceEnded += id => GD.Print("Done: ", id);
}
```

**C++ (GDExtension)**
```cpp
void Dialog::_ready() {
	TtsServer::get_singleton()->connect("utterance_ended", callable_mp(this, &Dialog::_on_utterance_ended));
}

void Dialog::_on_utterance_ended(int64_t p_id) {
	UtilityFunctions::print("Done: ", p_id);
}
```

## Limitations

| Platform | Works | Voices | Pause/resume | Events | Notes |
|---|---|---|---|---|---|
| Windows | ✔ | SAPI or OneCore voices | ✔ | start, end, cancel, boundary | IDs are registry paths (SAPI) or OneCore IDs; names are more portable |
| Linux | ✔ | speech-dispatcher | ✔ | start, end, cancel, boundary | needs `speech-dispatcher` at runtime and a build with `speechd=yes`; rate is mapped to about 0.5–2.5 |
| macOS | ✔ | AVSpeechSynthesizer | ✔ | start, end, cancel, boundary | |
| Android | ✔ | Android TextToSpeech | emulated | start, end, cancel, boundary | pause stops the utterance, resume speaks it again from the last word boundary; the engine initializes in a thread |
| iOS | ✔ | AVSpeechSynthesizer | ✔ | start, end, cancel, boundary | |
| Web | ✔ | Web Speech API of the browser | ✔ | start, end, cancel, boundary | the voice list loads asynchronously: the first `get_voices()` may be empty; some browsers need a user gesture before speaking; works in the single-threaded export |
| Headless | ✘ | none | – | – | `is_available()` is `false`, `speak()` returns `-1` with an error |

- `audio/general/text_to_speech` must be enabled (restart required). Some platforms would start TTS lazily anyway; `TtsServer` checks the setting so the behavior is the same everywhere.
- Utterance IDs are counted by `TtsServer` from `1`. Do not mix them with own IDs passed to `DisplayServer.tts_speak()`.
- The persona list keeps the name a persona had when it was added. After renaming, add it again.
- `DisplayServer.tts_set_utterance_callback()` keeps working; `TtsServer` signals are sent in addition.
