# Text to speech

`TTSServer` is a singleton that bundles text to speech in one place, on top of `DisplayServer` (no new speech backend; `DisplayServer.tts_*()` keeps working). A `TTSPersona` resource describes a voice with its settings (name, voice, language, volume, pitch, rate, interrupt) and is saved as `.tres`. If the voice of a persona is missing on a machine, the server picks a voice for its language.

Enable it in **Audio > General > Text to Speech** (`audio/general/text_to_speech`, restart required). Without it, and with the headless display server, `TTSServer.is_available()` returns `false`, `speak()` prints an error and returns `-1`, and the other methods do nothing.

<!-- toc -->
**Contents**

1\. [Quick start](#quick-start)<br>
2\. [Reference](#reference)<br>
&emsp;2.1\. [Personas](#personas)<br>
&emsp;2.2\. [Voices and fallback](#voices-and-fallback)<br>
&emsp;2.3\. [Events](#events)<br>
&emsp;2.4\. [Ducking while speaking](#ducking-while-speaking)<br>
&emsp;2.5\. [Player personas](#player-personas)<br>
3\. [Platforms](#platforms)<br>
4\. [Limitations](#limitations)
<!-- /toc -->

## Quick start

**GDScript**
```gdscript
if not TTSServer.is_available():
	push_warning("Text to speech is off or not supported here.")

var narrator := TTSPersona.new()
narrator.persona_name = "narrator"
narrator.language = "en"
narrator.volume = 70
narrator.rate = 0.9
ResourceSaver.save(narrator, "user://narrator.tres")

var id := TTSServer.speak("Once upon a time...", narrator)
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
    PersonaName = "narrator",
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

if (!TTSServer::get_singleton()->is_available()) {
	UtilityFunctions::push_warning("Text to speech is off or not supported here.");
}

Ref<TTSPersona> narrator;
narrator.instantiate();
narrator->set_persona_name("narrator");
narrator->set_language("en");
narrator->set_volume(70);
narrator->set_rate(0.9);
ResourceSaver::get_singleton()->save(narrator, "user://narrator.tres");

int64_t id = TTSServer::get_singleton()->speak("Once upon a time...", narrator);
```

The persona name is the property `persona_name` (C#: `PersonaName`, C++: `set_persona_name()`/`get_persona_name()`), separate from `resource_name`.

## Reference

| Member | Purpose |
|---|---|
| `TTSPersona`: `voice`, `language`, `volume` (0–100), `pitch` (0.0–2.0), `rate` (0.1–10.0), `interrupt` | `voice` is an `id` or `name` from `get_voices()`; empty picks by `language`. Out-of-range values are clamped. `interrupt = true` stops the current utterance and clears the queue first. |
| `speak(text, persona)` | Queues the text; returns the utterance ID (`-1` on failure). Without a persona the default persona is used. |
| `stop()`, `pause()`, `resume()`, `get_pending_utterances()` | Control the synthesizer; IDs not yet ended or canceled. |
| `add_persona()`, `get_persona(name)`, `get_persona_names()`, `set_default_persona(name)`, `clear_personas()` | Persona list of the game. Removing the default (or `clear_personas()`) falls back to a built-in persona. |
| `speak_with_persona(text, name)` | Speaks with the persona of that name (the player's version if there is one); an unknown name warns and uses the default persona. |
| `set_persona_override()`, `remove_persona_override()`, `has_persona_override()`, `get_persona_override()`, `get_persona_overrides()`, `clear_persona_overrides()`, `set_default_persona_override()`, `get_default_persona_override()`, `get_base_persona()` | The player's layer on top of the game's personas, set by [TTS Persona Settings](TTS-Persona-Settings); games rarely call them. |
| `get_voices(language)`, `resolve_voice_id(persona)` | System voices (`name`, `id`, `language`); the voice `speak()` would use. |
| Signals | `utterance_started(id)`, `utterance_ended(id)`, `utterance_canceled(id)`, `utterance_boundary(id, char_pos)`; always on the main thread, a frame after the OS reported them; also for `DisplayServer.tts_speak()`. |

### Personas

**GDScript**
```gdscript
TTSServer.add_persona(narrator)
TTSServer.add_persona(load("res://voices/guard.tres"))
TTSServer.set_default_persona("narrator")

TTSServer.speak("Welcome!")                               # narrator
TTSServer.speak("Halt!", TTSServer.get_persona("guard"))  # guard
print(TTSServer.get_persona_names())                      # ["narrator", "guard"]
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
TTSServer *tts = TTSServer::get_singleton();
tts->add_persona(narrator);
tts->set_default_persona("narrator");
tts->speak("Welcome!");
tts->speak("Halt!", tts->get_persona("guard"));
```

### Voices and fallback

`get_voices("en")` matches all English voices, `"en_US"` only American English (`-` and `_` are the same). `resolve_voice_id(persona)` uses, in order: the persona's `voice` (ID or name), the first voice for its `language` (same region first), the first voice for the system language (`OS.get_locale()`), the first voice of the system. Voice names are more stable across machines than IDs (on Windows an ID is a registry path): store a name in `voice` and always set `language`.

**GDScript**
```gdscript
for voice in TTSServer.get_voices("de"):
	print(voice["name"], " (", voice["language"], ")")

var guard := TTSPersona.new()
guard.voice = "Microsoft Hedda Desktop" # Missing on Linux ...
guard.language = "de"                   # ... so a German voice is used there.
print(TTSServer.resolve_voice_id(guard))
```

**C#**
```csharp
foreach (Godot.Collections.Dictionary voice in TtsServer.GetVoices("de"))
{
    GD.Print(voice["name"], " (", voice["language"], ")");
}

var guard = new TtsPersona { Voice = "Microsoft Hedda Desktop", Language = "de" };
GD.Print(TtsServer.ResolveVoiceId(guard));
```

**C++ (GDExtension)**
```cpp
TypedArray<Dictionary> voices = TTSServer::get_singleton()->get_voices("de");
for (int i = 0; i < voices.size(); i++) {
	Dictionary voice = voices[i];
	UtilityFunctions::print(voice["name"], " (", voice["language"], ")");
}
```

### Events

**GDScript**
```gdscript
func _ready() -> void:
	TTSServer.utterance_boundary.connect(_on_boundary)
	TTSServer.utterance_ended.connect(func(id: int): print("Done: ", id))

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
	TTSServer::get_singleton()->connect("utterance_ended", callable_mp(this, &Dialog::_on_utterance_ended));
}

void Dialog::_on_utterance_ended(int64_t p_id) {
	UtilityFunctions::print("Done: ", p_id);
}
```

### Ducking while speaking

OS speech does not pass through `AudioServer`, so music cannot be lowered with a bus effect. [`AudioMixerServer`](Audio-Mixer#ducking-while-speaking) follows the `TTSServer` events instead: channels with `AudioMixerChannel.duck_on_tts = true` fade down by `duck_volume_db` while any utterance is active and back up after the last one ended or was canceled (`stop()` included).

**GDScript**
```gdscript
var music: AudioMixerChannel = AudioMixerServer.get_channel(&"music")
music.duck_on_tts = true
music.duck_volume_db = -12.0
TTSServer.speak("The bridge is out. Take the north road.")
```

**C#**
```csharp
var music = AudioMixerServer.GetChannel("music");
music.DuckOnTts = true;
music.DuckVolumeDb = -12.0f;
TtsServer.Speak("The bridge is out. Take the north road.");
```

**C++ (GDExtension)**
```cpp
Ref<AudioMixerChannel> music = AudioMixerServer::get_singleton()->get_channel("music");
music->set_duck_on_tts(true);
music->set_duck_volume_db(-12.0f);
TTSServer::get_singleton()->speak("The bridge is out. Take the north road.");
```

`AudioMixerServer.set_ducking_enabled(false)` turns it off globally. Where text to speech is unavailable, ducking never triggers.

### Player personas

The player can change the personas of a game (voice, rate, pitch, volume) in an options menu: [TTS Persona Settings](TTS-Persona-Settings) stores these changes and applies them to `TTSServer` as *overrides* on top of the game's personas. `get_persona()`, `get_default_persona()` and `speak_with_persona()` see the override first, no matter in which order the game and the settings were set up. `get_base_persona(name)` returns the game's original persona.

**GDScript**
```gdscript
TTSServer.add_persona(narrator)                               # The game's persona.
TTSPersonaSettingsServer.set_persona_value(&"narrator", &"rate", 1.5)  # The player's choice.

TTSServer.speak_with_persona("Welcome!", &"narrator")         # Rate 1.5.
TTSServer.speak_with_persona("Halt!", &"unknown")             # Warning, default persona.
```

**C#**
```csharp
TtsServer.AddPersona(narrator);
TtsPersonaSettingsServer.SetPersonaValue("narrator", "rate", 1.5);

TtsServer.SpeakWithPersona("Welcome!", "narrator");
TtsServer.SpeakWithPersona("Halt!", "unknown");
```

**C++ (GDExtension)**
```cpp
TTSServer *tts = TTSServer::get_singleton();
tts->add_persona(narrator);
TTSPersonaSettingsServer::get_singleton()->set_persona_value("narrator", "rate", 1.5);

tts->speak_with_persona("Welcome!", "narrator");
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

All platforms emit start, end, cancel and boundary events. The events arrive on the main thread at most one frame after the OS sends them.

## Limitations

- No own speech synthesis, no message queues on top of the OS queue, the persona list of the game is not saved (save personas as resources); the player's changes are saved by [TTS Persona Settings](TTS-Persona-Settings).
- Utterance IDs are counted by `TTSServer` from `1`; do not mix them with own IDs passed to `DisplayServer.tts_speak()`.
- The persona list keeps the name a persona had when added; after renaming, add it again.

Classes: [TTSServer](Class-TTSServer), [TTSPersona](Class-TTSPersona), [TTSPersonaSettingsServer](Class-TTSPersonaSettingsServer).
Issues: #12, #76 (ducking), #29 (player personas)
