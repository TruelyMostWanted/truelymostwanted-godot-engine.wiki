# Text to speech

`TtsServer` is a singleton that bundles text to speech in one place, on top of `DisplayServer` (no new speech backend; `DisplayServer.tts_*()` keeps working). A `TtsPersona` resource describes a voice with its settings (name, voice, language, volume, pitch, rate, interrupt) and is saved as `.tres`. If the voice of a persona is missing on a machine, the server picks a voice for its language.

Enable it in **Audio > General > Text to Speech** (`audio/general/text_to_speech`, restart required). Without it, and with the headless display server, `TtsServer.is_available()` returns `false`, `speak()` prints an error and returns `-1`, and the other methods do nothing.

<!-- toc -->
**Contents**

1\. [Quick start](#quick-start)<br>
2\. [Reference](#reference)<br>
&emsp;2.1\. [Personas](#personas)<br>
&emsp;2.2\. [Voices and fallback](#voices-and-fallback)<br>
&emsp;2.3\. [Events](#events)<br>
3\. [Platforms](#platforms)<br>
4\. [Limitations](#limitations)
<!-- /toc -->

## Quick start

**GDScript**
```gdscript
if not TtsServer.is_available():
	push_warning("Text to speech is off or not supported here.")

var narrator := TtsPersona.new()
narrator.name = "narrator"
narrator.language = "en"
narrator.volume = 70
narrator.rate = 0.9
ResourceSaver.save(narrator, "user://narrator.tres")

var id := TtsServer.speak("Once upon a time...", narrator)
if id == -1:
	print("Not spoken.")
```

**C#**
```csharp
if (!TtsServer.IsAvailable())
{
    GD.PushWarning("Text to speech is off or not supported here.");
}

var narrator = new TtsPersona
{
    Name = "narrator",
    Language = "en",
    Volume = 70,
    Rate = 0.9f,
};
ResourceSaver.Save(narrator, "user://narrator.tres");

long id = TtsServer.Speak("Once upon a time...", narrator);
if (id == -1)
{
    GD.Print("Not spoken.");
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/resource_saver.hpp>
#include <godot_cpp/classes/tts_persona.hpp>
#include <godot_cpp/classes/tts_server.hpp>

if (!TtsServer::get_singleton()->is_available()) {
	UtilityFunctions::push_warning("Text to speech is off or not supported here.");
}

Ref<TtsPersona> narrator;
narrator.instantiate();
narrator->set_persona_name("narrator");
narrator->set_language("en");
narrator->set_volume(70);
narrator->set_rate(0.9);
ResourceSaver::get_singleton()->save(narrator, "user://narrator.tres");

int64_t id = TtsServer::get_singleton()->speak("Once upon a time...", narrator);
```

The persona name is the property `name` (C#: `Name`, C++: `set_persona_name()`/`get_persona_name()`), separate from `resource_name`.

## Reference

| Member | Purpose |
|---|---|
| `TtsPersona`: `voice`, `language`, `volume` (0–100), `pitch` (0.0–2.0), `rate` (0.1–10.0), `interrupt` | `voice` is an `id` or `name` from `get_voices()`; empty picks by `language`. Out-of-range values are clamped. `interrupt = true` stops the current utterance and clears the queue first. |
| `speak(text, persona)` | Queues the text; returns the utterance ID (`-1` on failure). Without a persona the default persona is used. |
| `stop()`, `pause()`, `resume()`, `get_pending_utterances()` | Control the synthesizer; IDs not yet ended or canceled. |
| `add_persona()`, `get_persona(name)`, `get_persona_names()`, `set_default_persona(name)`, `clear_personas()` | Persona list. Removing the default (or `clear_personas()`) falls back to a built-in persona. |
| `get_voices(language)`, `resolve_voice(persona)` | System voices (`name`, `id`, `language`); the voice `speak()` would use. |
| Signals | `utterance_started(id)`, `utterance_ended(id)`, `utterance_canceled(id)`, `utterance_boundary(id, char_pos)`; always on the main thread, a frame after the OS reported them; also for `DisplayServer.tts_speak()`. |

### Personas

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

### Voices and fallback

`get_voices("en")` matches all English voices, `"en_US"` only American English (`-` and `_` are the same). `resolve_voice(persona)` uses, in order: the persona's `voice` (ID or name), the first voice for its `language` (same region first), the first voice for the system language (`OS.get_locale()`), the first voice of the system. Voice names are more stable across machines than IDs (on Windows an ID is a registry path): store a name in `voice` and always set `language`.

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

### Events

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

## Platforms

| Platform | Works | Voices | Pause/resume | Notes |
|---|---|---|---|---|
| Windows | ✔ | SAPI or OneCore | ✔ | IDs are registry paths (SAPI) or OneCore IDs; names are more portable. |
| Linux | ✔ | speech-dispatcher | ✔ | Needs `speech-dispatcher` at runtime and a build with `speechd=yes`; rate maps to about 0.5–2.5. |
| macOS, iOS | ✔ | AVSpeechSynthesizer | ✔ | |
| Android | ✔ | Android TextToSpeech | emulated | Pause stops the utterance, resume speaks it again from the last word boundary. |
| Web | ✔ | Web Speech API | ✔ | The voice list loads asynchronously (the first `get_voices()` may be empty); some browsers need a user gesture; works single-threaded. |
| Headless | ✘ | none | – | `is_available()` is `false`, `speak()` returns `-1`. |

All platforms emit start, end, cancel and boundary events.

## Limitations

- No own speech synthesis, no message queues on top of the OS queue, the persona list is not saved as user settings (save personas as resources).
- Utterance IDs are counted by `TtsServer` from `1`; do not mix them with own IDs passed to `DisplayServer.tts_speak()`.
- The persona list keeps the name a persona had when added; after renaming, add it again.

Classes: [TtsServer](Class-TtsServer), [TtsPersona](Class-TtsPersona).
Issue: #12
