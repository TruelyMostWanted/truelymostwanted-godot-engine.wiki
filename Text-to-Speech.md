# Text to speech

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#12](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/12) [!56](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/56)

Read dialog, menus and tutorials aloud, for accessibility or as narration, with a different voice per character. `TTSServer` speaks through the voices of the operating system, and a `TTSPersona` resource stores one character's voice, language, volume, pitch and rate.

A ready-made voice menu: `TTSVoiceOptionButton` in [Device Option Buttons](Device-Option-Buttons).

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Give characters their own voice](#give-characters-their-own-voice)<br>
3\. [Speak a line](#speak-a-line)<br>
4\. [Choose a voice](#choose-a-voice)<br>
5\. [Highlight the spoken word](#highlight-the-spoken-word)<br>
6\. [Lower the music while speaking](#lower-the-music-while-speaking)<br>
7\. [Let the player change the voices](#let-the-player-change-the-voices)<br>
8\. [Further](#further)
<!-- /toc -->

## How it works

`TTSServer` sits on top of `DisplayServer.tts_*()`, which keeps working. A persona names a voice by ID or name; when that voice is missing on a machine, the server picks one for the persona's language, so a persona made on Windows also speaks on Android. Events (start, end, cancel, word boundary) arrive on the main thread. Turn on **Audio > General > Text to Speech** in the Project Settings and restart; without it, and in headless runs, `is_available()` returns `false` and `speak()` returns `-1`.

## Give characters their own voice

Create a `TTSPersona` in the FileSystem dock (**New Resource > TTSPersona**), set its name, language, volume, pitch and rate in the Inspector, and add it to `TTSServer`. This page follows one narrator and one guard.

![Inspector of a TTSPersona resource](images/Text-to-Speech/insp-tts-persona.png)

**GDScript**
```gdscript
TTSServer.add_persona(load("res://voices/narrator.tres"))
TTSServer.add_persona(load("res://voices/guard.tres"))
TTSServer.set_default_persona("narrator")

TTSServer.speak("Welcome!")                               # narrator
TTSServer.speak("Halt!", TTSServer.get_persona("guard"))  # guard
print(TTSServer.get_persona_names())                      # ["narrator", "guard"]
```

**C#**
```csharp
TtsServer.AddPersona(GD.Load<TtsPersona>("res://voices/narrator.tres"));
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

## Speak a line

The same narrator, built in code. `speak()` returns an utterance ID, or `-1` when nothing was spoken.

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

The name is the property `persona_name`, not `resource_name`.

## Choose a voice

`get_voices("en")` lists all English voices, `"en_US"` only American English. Store a voice **name** in `voice` (IDs differ between machines) and always set `language`: if the voice is missing, `resolve_voice_id()` takes a voice for the language, then one for the system language, then the first voice.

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

## Highlight the spoken word

`utterance_boundary` reports the position of each word while it is spoken.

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

## Lower the music while speaking

Speech doesn't pass through a bus, so the [audio mixer](Audio-Mixer#lower-the-music-while-a-voice-speaks) follows the `TTSServer` events: a channel with `duck_on_tts` fades down while any text is spoken.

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

## Let the player change the voices

[TTS Persona Settings](TTS-Persona-Settings) stores the player's changes to your personas (voice, rate, pitch, volume) and puts them on top of the game's personas. `get_persona()` and `speak_with_persona()` see the player's version first; `get_base_persona()` returns yours.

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

## Further

**Platforms**

| Platform | Works | Voices | Pause/resume | Notes |
|---|---|---|---|---|
| Windows | ✔ | SAPI or OneCore | ✔ | IDs are registry paths (SAPI) or OneCore IDs; names are more portable. |
| Linux | ✔ | speech-dispatcher | ✔ | Needs `speech-dispatcher` at runtime and a build with `speechd=yes`; rate maps to about 0.5–2.5. |
| macOS, iOS | ✔ | AVSpeechSynthesizer | ✔ | |
| Android | ✔ | Android TextToSpeech | emulated | Pause stops the utterance, resume speaks it again from the last word boundary. |
| Web | ✔ | Web Speech API | ✔ | The voice list loads asynchronously (the first `get_voices()` may be empty); some browsers need a user gesture; works single-threaded. |
| Headless | ✘ | none | – | `is_available()` is `false`, `speak()` returns `-1`. |

All platforms emit start, end, cancel and boundary events. The events arrive on the main thread at most one frame after the OS sends them.

**Limits**

- No speech synthesis of its own and no queue on top of the OS queue.
- The game's persona list is not saved; save personas as `.tres` files. The player's changes are saved by [TTS Persona Settings](TTS-Persona-Settings).
- Utterance IDs count from `1`; don't mix them with IDs passed to `DisplayServer.tts_speak()`.
- After renaming a persona, add it again.

Class reference: [TTSServer](Class-TTSServer), [TTSPersona](Class-TTSPersona), [TTSPersonaSettingsServer](Class-TTSPersonaSettingsServer).

Issues: #12, #76, #29
