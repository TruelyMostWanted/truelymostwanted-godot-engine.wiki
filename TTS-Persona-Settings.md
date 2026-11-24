# TTS persona settings

Games that speak (narration, spoken menus) should let the player choose a voice, a speed and a volume they understand. `TTSPersonaSettingsServer` is a ready-made [settings server](Settings-Servers) that stores the player's changes to the [text-to-speech](Text-to-Speech) personas of your game and the player's default persona.

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Let the player change a persona](#let-the-player-change-a-persona)<br>
3\. [Add a persona only the player has](#add-a-persona-only-the-player-has)<br>
4\. [Add Apply and Cancel buttons](#add-apply-and-cancel-buttons)<br>
5\. [Show a hint for missing voices](#show-a-hint-for-missing-voices)<br>
6\. [The stored file](#the-stored-file)<br>
7\. [Make spoken menus use the player's voice](#make-spoken-menus-use-the-players-voice)<br>
8\. [Platforms](#platforms)<br>
9\. [Limitations](#limitations)
<!-- /toc -->

## How it works

Your game adds its personas to `TTSServer` as usual. The player's changes are stored as a second layer on top of them: `TTSServer` uses the player's version of a persona first, so the game's code doesn't change and the order of calls doesn't matter. `TTSPersonaSettingsServer` (domain `tts_personas`) is an engine singleton and a list domain with one entry per changed persona; it loads `user://settings/tts_personas.ini` before the game can speak. Removing the player's entry brings the game's persona back.

Full API: [TTSPersonaSettingsServer](Class-TTSPersonaSettingsServer), [TTSPersonaListSettings](Class-TTSPersonaListSettings), [TTSPersonaSettings](Class-TTSPersonaSettings), [TTSServer](Class-TTSServer).

## Let the player change a persona

The game adds its personas to `TTSServer` as before. The player changes a value of one of them with `set_persona_value()` (the property is a property of `TTSPersonaSettings`: `voice`, `language`, `volume`, `pitch`, `rate`, `interrupt`) and chooses the default persona with `set_default_persona()`. The game speaks with `TTSServer.speak_with_persona()`, which uses the player's version of the persona.

**GDScript**
```gdscript
func _ready():
	var narrator := TTSPersona.new()
	narrator.persona_name = &"narrator"
	narrator.language = "en"
	TTSServer.add_persona(narrator)

# Options menu: the narrator speaks faster, and is the default persona.
func _on_rate_slider_value_changed(value: float):
	TTSPersonaSettingsServer.set_persona_value(&"narrator", &"rate", value)

func _on_default_toggled(on: bool):
	TTSPersonaSettingsServer.set_default_persona(&"narrator" if on else &"")

func speak_line(text: String):
	TTSServer.speak_with_persona(text, &"narrator")
```

**C#**
```csharp
public override void _Ready()
{
    var narrator = new TtsPersona { PersonaName = "narrator", Language = "en" };
    TtsServer.AddPersona(narrator);
}

// Options menu: the narrator speaks faster, and is the default persona.
private void OnRateSliderValueChanged(double value)
{
    TtsPersonaSettingsServer.SetPersonaValue("narrator", "rate", value);
}

private void OnDefaultToggled(bool on)
{
    TtsPersonaSettingsServer.SetDefaultPersona(on ? "narrator" : "");
}

private void SpeakLine(string text)
{
    TtsServer.SpeakWithPersona(text, "narrator");
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/tts_persona_settings_server.hpp>
#include <godot_cpp/classes/tts_server.hpp>
using namespace godot;

TTSPersonaSettingsServer *personas = TTSPersonaSettingsServer::get_singleton();
personas->set_persona_value("narrator", "rate", 1.5);
personas->set_default_persona("narrator");

TTSServer::get_singleton()->speak_with_persona("Welcome back!", "narrator");
```

Values are clamped to the range of the property (`volume` 0 to 100, `pitch` 0.0 to 2.0, `rate` 0.1 to 10.0). `get_persona_value(name, property)` returns the value the player would hear: the player's value, otherwise the value of the game's persona. `get_default_persona()` returns the name of the player's default persona, or an empty name if the player has not chosen one.

## Add a persona only the player has

`add_persona()` stores a copy of a `TTSPersona` that only this player has, for example a voice they built in the options menu. `remove_persona()` drops the player's entry; for a persona of the game, the game's version is used again.

**GDScript**
```gdscript
# A persona only the player has.
var scout := TTSPersona.new()
scout.persona_name = &"scout"
scout.language = "en"
scout.rate = 1.4
TTSPersonaSettingsServer.add_persona(scout)

print(TTSPersonaSettingsServer.get_persona_names())   # Player's personas only.
print(TTSServer.get_persona_names())                  # Game and player.
print(TTSServer.get_base_persona(&"narrator").rate)   # The game's value.

TTSPersonaSettingsServer.remove_persona(&"narrator")  # The game's narrator is used again.
TTSPersonaSettingsServer.reset_to_defaults()          # Back to the game's personas.
```

**C#**
```csharp
var scout = new TtsPersona { PersonaName = "scout", Language = "en", Rate = 1.4f };
TtsPersonaSettingsServer.AddPersona(scout);

GD.Print(string.Join(", ", TtsPersonaSettingsServer.GetPersonaNames()));  // Player's personas only.
GD.Print(string.Join(", ", TtsServer.GetPersonaNames()));                 // Game and player.
GD.Print(TtsServer.GetBasePersona("narrator").Rate);                      // The game's value.

TtsPersonaSettingsServer.RemovePersona("narrator");                       // The game's narrator is used again.
TtsPersonaSettingsServer.Singleton.ResetToDefaults();                     // Back to the game's personas.
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/tts_persona.hpp>

TTSPersonaSettingsServer *personas = TTSPersonaSettingsServer::get_singleton();

Ref<TTSPersona> scout;
scout.instantiate();
scout->set_persona_name("scout");
scout->set_language("en");
scout->set_rate(1.4);
personas->add_persona(scout);

personas->remove_persona("narrator"); // The game's narrator is used again.
personas->reset_to_defaults();
```

## Add Apply and Cancel buttons

In `APPLY_MODE_MANUAL`, changes stay pending until `apply()`; `revert()` throws them away. These are base-class methods: in C#, call them through `Singleton` (the generated static class only has the methods of `TtsPersonaSettingsServer` itself). `SettingsServerManager.apply_all()` and `revert_all()` do the same for every domain.

**GDScript**
```gdscript
func _on_options_opened():
	TTSPersonaSettingsServer.apply_mode = SettingsServer.APPLY_MODE_MANUAL

func _on_apply_pressed():
	TTSPersonaSettingsServer.apply()

func _on_cancel_pressed():
	TTSPersonaSettingsServer.revert()

func _on_defaults_pressed():
	TTSPersonaSettingsServer.reset_to_defaults() # The personas of the game.
```

**C#**
```csharp
private void OnOptionsOpened()
{
    TtsPersonaSettingsServer.Singleton.ApplyMode = SettingsServer.ApplyModeEnum.Manual;
}

private void OnApplyPressed() => TtsPersonaSettingsServer.Singleton.Apply();

private void OnCancelPressed() => TtsPersonaSettingsServer.Singleton.Revert();

private void OnDefaultsPressed() => TtsPersonaSettingsServer.Singleton.ResetToDefaults();
```

**C++ (GDExtension)**
```cpp
TTSPersonaSettingsServer *personas = TTSPersonaSettingsServer::get_singleton();
personas->set_apply_mode(SettingsServer::APPLY_MODE_MANUAL);
// ...
personas->apply(); // or personas->revert();
```

## Show a hint for missing voices

A stored voice may not exist on the current device (a settings file from another machine, another Android device, a different browser). The stored persona is kept unchanged, because the voice may exist on the player's other device. `TTSServer.resolve_voice_id()` picks another voice: the voice by ID or name, otherwise a voice for the persona's `language`, the system language, or the first voice. When the persona is applied, one warning is printed per persona and voice. `get_missing_voice_personas()` returns the names of these personas, so the options menu can show a hint next to them.

**GDScript**
```gdscript
func _on_options_opened():
	for persona_name in TTSPersonaSettingsServer.get_missing_voice_personas():
		print(persona_name, ": voice not found, using ", TTSServer.resolve_voice_id(TTSServer.get_persona(persona_name)))
```

**C#**
```csharp
private void OnOptionsOpened()
{
    foreach (string personaName in TtsPersonaSettingsServer.GetMissingVoicePersonas())
    {
        GD.Print(personaName, ": voice not found, using ",
            TtsServer.ResolveVoiceId(TtsServer.GetPersona(personaName)));
    }
}
```

**C++ (GDExtension)**
```cpp
PackedStringArray missing = TTSPersonaSettingsServer::get_singleton()->get_missing_voice_personas();
for (int i = 0; i < missing.size(); i++) {
	TTSServer *tts = TTSServer::get_singleton();
	UtilityFunctions::print(missing[i], ": voice not found, using ", tts->resolve_voice_id(tts->get_persona(missing[i])));
}
```

The array is empty while the device reports no voices at all (text to speech is off or not available, or on the Web the voice list is still loading).

## The stored file

After `set_persona_value("narrator", "rate", 1.5)`, `set_default_persona("narrator")` and `save()`, `user://settings/tts_personas.ini` contains one entry (the values of the game's narrator plus the changed rate):

```ini
[root]
$type=TTSPersonaListSettings
$format_version=1
metadata/settings_version=1

[root/personas/0]
persona_name=narrator
voice=
language=en
volume=50
pitch=1.0
rate=1.5
interrupt=false
default=true
```

Stored as CSV (**Settings > Paths > Tts Personas Settings Path** ending in `.csv`), the file has one row per persona; the default persona is the row with `default` set. The same calls plus `set_persona_value("guard", "volume", 80)` for a second game persona `guard` (pitch 0.8) give:

```csv
persona_name,voice,language,volume,pitch,rate,interrupt,default
narrator,,en,50,1.0,1.5,false,true
guard,,en,80,0.800000011920929,1.0,false,false
```

For a hand-edited file, values are clamped to their ranges and, if several rows have `default` set, the first one wins. The defaults of the domain are empty: only personas the player created or changed are stored. Format, path and autosave: [Settings Servers](Settings-Servers#choose-where-and-in-which-format-settings-are-stored).

## Make spoken menus use the player's voice

The accessibility setting `speech_persona` (#27) of [Accessibility Settings](Accessibility-Settings) names a persona that speaks the focused controls (`AccessibilitySettingsServer.set_speak_focused_controls()`). That persona is looked up with `TTSServer.get_persona()`, so it gets the player's override automatically: if the player makes `"ui_voice"` slower here, the spoken focus is slower too, without any change in the accessibility code.

**GDScript**
```gdscript
AccessibilitySettingsServer.set_speech_persona("ui_voice")
AccessibilitySettingsServer.set_speak_focused_controls(true)
TTSPersonaSettingsServer.set_persona_value(&"ui_voice", &"rate", 1.3)
```

**C#**
```csharp
AccessibilitySettingsServer.SetSpeechPersona("ui_voice");
AccessibilitySettingsServer.SetSpeakFocusedControls(true);
TtsPersonaSettingsServer.SetPersonaValue("ui_voice", "rate", 1.3);
```

**C++ (GDExtension)**
```cpp
AccessibilitySettingsServer *access = AccessibilitySettingsServer::get_singleton();
access->set_speech_persona("ui_voice");
access->set_speak_focused_controls(true);
TTSPersonaSettingsServer::get_singleton()->set_persona_value("ui_voice", "rate", 1.3);
```

## Platforms

All platforms. Linux needs Speech Dispatcher; without it nothing is spoken, but the personas are still stored. Voice IDs differ per device (Android, iOS, browsers), so a missing voice falls back as described above. On the Web the browser loads its voice list late: call `get_missing_voice_personas()` when the options menu opens, not at startup.

## Limitations

- The domain stores values of personas, not their creation: the game still adds its personas with `TTSServer.add_persona()`. A persona the player created with `add_persona()` stays in the file even when the game does not know it.
- The name of a persona can't be changed, only its other values.
- A copy stored as default persona (or after `set_persona_value()`) does not follow later changes of the game's persona until the player resets it.
- No UI controls, no voice picker: list voices with `TTSServer.get_voices()`.
- Main thread only, like every settings server.

Issue: #29
