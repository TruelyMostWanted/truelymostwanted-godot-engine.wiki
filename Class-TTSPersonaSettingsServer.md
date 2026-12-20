# TTSPersonaSettingsServer

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#29](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/29)

**Inherits:** [RecordSettingsServer](Class-RecordSettingsServer) < [SettingsServer](Class-SettingsServer) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Settings server for the player's text-to-speech personas and the player's default persona.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Methods](#methods)<br>
4\. [Method Descriptions](#method-descriptions)<br>
&emsp;4.1\. [add_persona](#add_persona)<br>
&emsp;4.2\. [get_default_persona](#get_default_persona)<br>
&emsp;4.3\. [get_missing_voice_personas](#get_missing_voice_personas)<br>
&emsp;4.4\. [get_persona](#get_persona)<br>
&emsp;4.5\. [get_persona_names](#get_persona_names)<br>
&emsp;4.6\. [get_persona_value](#get_persona_value)<br>
&emsp;4.7\. [has_persona](#has_persona)<br>
&emsp;4.8\. [remove_persona](#remove_persona)<br>
&emsp;4.9\. [set_default_persona](#set_default_persona)<br>
&emsp;4.10\. [set_persona_value](#set_persona_value)
<!-- /toc -->

## Description

`TTSPersonaSettingsServer` is the settings domain `"tts_personas"`: it stores the [TTSPersona](Class-TTSPersona)s the player created or changed (voice, language, volume, pitch, rate, interrupt) and the player's default persona, loads them when the game starts and applies them to [TTSServer](Class-TTSServer) (in `SettingsServer.APPLY_PHASE_SERVERS`).

The personas of the game stay unchanged. The player's personas are applied as *persona overrides* ([`TTSServer.set_persona_override()`](Class-TTSServer#set_persona_override), [`TTSServer.set_default_persona_override()`](Class-TTSServer#set_default_persona_override)): [`TTSServer.get_persona()`](Class-TTSServer#get_persona), [`TTSServer.speak_with_persona()`](Class-TTSServer#speak_with_persona) and the default persona see the player's version first, even if the game adds its personas later (for example in [`Node._ready()`](https://docs.godotengine.org/en/latest/classes/class_node.html#class-node-private-method-ready)). Removing the player's version (`remove_persona()`, [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults)) brings the game's persona back. The defaults of this domain are empty: only what the player created or changed is stored.

The settings resource is a [TTSPersonaSettings](Class-TTSPersonaSettings) with one [TTSPersonaSetting](Class-TTSPersonaSetting) record per persona, identified by [`TTSPersonaSetting.persona_name`](Class-TTSPersonaSetting#persona_name). The default persona is the record with [`TTSPersonaSetting.default`](Class-TTSPersonaSetting#default) set, so the resource holds nothing but the list: with `ProjectSettings.settings/general/default_format`, or the format of the domain group `settings/<domain>/`, set to `ResourceTextSerializer.FORMAT_CSV`, the file `user://settings/tts_personas.csv` has one row per persona. The default file is `user://settings/tts_personas.ini`.

A stored voice that does not exist on the current device is kept (it may exist on the player's other device). [TTSServer](Class-TTSServer) picks another voice then (see [`TTSServer.resolve_voice_id()`](Class-TTSServer#resolve_voice_id)), a warning is printed once per persona and voice, and `get_missing_voice_personas()` returns the persona, so an options menu can show it.

The typed methods below go through [`RecordSettingsServer.set_record_value()`](Class-RecordSettingsServer#set_record_value) or [`RecordSettingsServer.add_record()`](Class-RecordSettingsServer#add_record): in `SettingsServer.APPLY_MODE_IMMEDIATE` a change reaches [TTSServer](Class-TTSServer) at once and is saved at the end of the frame; in `SettingsServer.APPLY_MODE_MANUAL` it waits for [`SettingsServer.apply()`](Class-SettingsServer#apply).

**GDScript**
```gdscript
func _ready():
	# The game's persona, shipped with the game.
	var narrator = TTSPersona.new()
	narrator.persona_name = &"narrator"
	narrator.language = "en"
	TTSServer.add_persona(narrator)

# Options menu: the player makes the narrator faster and chooses it as default.
func _on_rate_slider_value_changed(value):
	TTSPersonaSettingsServer.set_persona_value(&"narrator", &"rate", value)
	TTSPersonaSettingsServer.set_default_persona(&"narrator")

func speak_line(text):
	TTSServer.speak_with_persona(text, &"narrator") # Uses the player's narrator.
```

**C#**
```csharp
public override void _Ready()
{
    // The game's persona, shipped with the game.
    var narrator = new TtsPersona();
    narrator.PersonaName = "narrator";
    narrator.Language = "en";
    TtsServer.AddPersona(narrator);
}

// Options menu: the player makes the narrator faster and chooses it as default.
private void OnRateSliderValueChanged(double value)
{
    TtsPersonaSettingsServer.SetPersonaValue("narrator", "rate", value);
    TtsPersonaSettingsServer.SetDefaultPersona("narrator");
}

private void SpeakLine(string text)
{
    TtsServer.SpeakWithPersona(text, "narrator"); // Uses the player's narrator.
}
```

**Note:** On the Web, the browser loads its voice list asynchronously. When the settings are applied at startup, the list is usually still empty: no voice is reported missing then and the browser chooses the voice. Call `get_missing_voice_personas()` again later, for example when the options menu opens.

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/tts_persona_settings_server.hpp>
#include <godot_cpp/classes/tts_server.hpp>

TTSPersonaSettingsServer *personas = TTSPersonaSettingsServer::get_singleton();
personas->set_persona_value("narrator", "rate", 1.5);
personas->set_default_persona("narrator");
TTSServer::get_singleton()->speak_with_persona("Welcome!", "narrator");
```

## Tutorials

- [Guide: TTS-Persona-Settings](TTS-Persona-Settings)
- [Guide: Text-to-Speech](Text-to-Speech)
- [Guide: Settings-Servers](Settings-Servers)

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `void` | [add_persona](#add_persona)(persona: `TTSPersona`) |
| 0.1.0 | `StringName` | [get_default_persona](#get_default_persona)() const |
| 0.1.0 | `PackedStringArray` | [get_missing_voice_personas](#get_missing_voice_personas)() const |
| 0.1.0 | `TTSPersona` | [get_persona](#get_persona)(name: `StringName`) const |
| 0.1.0 | `PackedStringArray` | [get_persona_names](#get_persona_names)() const |
| 0.1.0 | `Variant` | [get_persona_value](#get_persona_value)(name: `StringName`, property: `StringName`) const |
| 0.1.0 | `bool` | [has_persona](#has_persona)(name: `StringName`) const |
| 0.1.0 | `void` | [remove_persona](#remove_persona)(name: `StringName`) |
| 0.1.0 | `void` | [set_default_persona](#set_default_persona)(name: `StringName`) |
| 0.1.0 | `void` | [set_persona_value](#set_persona_value)(name: `StringName`, property: `StringName`, value: `Variant`) |

## Method Descriptions

### add_persona
`void` **add_persona**(persona: `TTSPersona`)

Stores a copy of `persona` as the player's persona under its [`TTSPersona.persona_name`](Class-TTSPersona#persona_name). A record with the same name is replaced (its position and its [`TTSPersonaSetting.default`](Class-TTSPersonaSetting#default) flag stay). If the game has a persona with this name, the player's version replaces it in [TTSServer](Class-TTSServer). Reports an error if `persona` is `null` or has no name.

Changing `persona` later does not change the stored record; call `add_persona()` again or use `set_persona_value()`.

### get_default_persona
`StringName` **get_default_persona**() const

Returns the name of the player's default persona, or an empty [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html) if the player has not chosen one (then the default persona of the game is used, see [`TTSServer.set_default_persona()`](Class-TTSServer#set_default_persona)).

### get_missing_voice_personas
`PackedStringArray` **get_missing_voice_personas**() const

Returns the names of the stored personas whose [`TTSPersonaSetting.voice`](Class-TTSPersonaSetting#voice) is set but does not exist on the current device (by voice ID or voice name). [TTSServer](Class-TTSServer) uses another voice for them (see [`TTSServer.resolve_voice_id()`](Class-TTSServer#resolve_voice_id)).

Returns an empty array while the device reports no voices at all: text to speech is not available, or on the Web the voice list is still loading.

### get_persona
`TTSPersona` **get_persona**(name: `StringName`) const

Returns a new [TTSPersona](Class-TTSPersona) with the stored values of the player's persona called `name` (pending values, see [`SettingsServer.get_settings()`](Class-SettingsServer#get_settings)), or `null` if the player has no such persona. Changing the returned persona does not change the settings.

### get_persona_names
`PackedStringArray` **get_persona_names**() const

Returns the names of the player's personas, in the order of the list. The personas of the game that the player has not changed are not included; see [`TTSServer.get_persona_names()`](Class-TTSServer#get_persona_names) for all personas.

### get_persona_value
`Variant` **get_persona_value**(name: `StringName`, property: `StringName`) const

Returns the value `property` of the persona called `name` (a property of [TTSPersonaSetting](Class-TTSPersonaSetting), for example `"rate"`): the player's value if the player has this persona, otherwise the value of the game's persona in [TTSServer](Class-TTSServer). Reports an error and returns `null` if there is no such persona.

### has_persona
`bool` **has_persona**(name: `StringName`) const

Returns `true` if the player has a stored persona called `name` (created or changed by the player).

### remove_persona
`void` **remove_persona**(name: `StringName`)

Removes the player's persona called `name`. If the game has a persona with this name, it is used again. If it was the player's default persona, the default persona of the game is used again. Does nothing if the player has no such persona.

### set_default_persona
`void` **set_default_persona**(name: `StringName`)

Makes the persona called `name` the player's default persona: [`TTSServer.speak()`](Class-TTSServer#speak) without a persona uses it. If the player has no persona with this name yet, the record is created from the game's persona in [TTSServer](Class-TTSServer) (a copy of its current values). Reports an error if there is no such persona. An empty `name` removes the player's choice, so the default persona of the game is used again.

### set_persona_value
`void` **set_persona_value**(name: `StringName`, property: `StringName`, value: `Variant`)

Sets the value `property` of the player's persona called `name` (a property of [TTSPersonaSetting](Class-TTSPersonaSetting), for example `"voice"`, `"volume"` or `"rate"`). The value is clamped to the range of the property. If the player has no persona with this name yet but the game has one, the player's entry is created from the values of the game first. Setting `"default"` calls `set_default_persona()`. The name itself can't be changed. Reports an error if there is no such persona or property.
