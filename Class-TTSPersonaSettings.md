# TTSPersonaSettings

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#29](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/29)

**Inherits:** [Settings](Class-Settings) < [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Settings resource of [TTSPersonaSettingsServer](Class-TTSPersonaSettingsServer): the player's text-to-speech personas.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [personas](#personas)
<!-- /toc -->

## Description

The data of the settings domain `"tts_personas"`: one [TTSPersonaSetting](Class-TTSPersonaSetting) per persona the player created or changed. The player's default persona is the entry with [`TTSPersonaSetting.default`](Class-TTSPersonaSetting#default) set, so the resource holds nothing but the list and [TTSPersonaSettingsServer](Class-TTSPersonaSettingsServer) can store it as CSV with one row per persona. [TTSPersonaSettingsServer](Class-TTSPersonaSettingsServer) keeps three copies of it (defaults, applied and pending values, see [`SettingsServer.get_settings()`](Class-SettingsServer#get_settings)); use the methods of [TTSPersonaSettingsServer](Class-TTSPersonaSettingsServer) and [RecordSettingsServer](Class-RecordSettingsServer) to change the entries.

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/tts_persona_list_settings.hpp>
#include <godot_cpp/classes/tts_persona_settings.hpp>
#include <godot_cpp/classes/tts_persona_settings_server.hpp>

Ref<TTSPersonaSettings> applied = TTSPersonaSettingsServer::get_singleton()->get_applied_settings();
TypedArray<TTSPersonaSetting> personas = applied->get_personas();
for (int i = 0; i < personas.size(); i++) {
	Ref<TTSPersonaSetting> persona = personas[i];
	UtilityFunctions::print(persona->get_persona_name(), ": rate ", persona->get_rate());
}
```

## Tutorials

- [Guide: TTS-Persona-Settings](TTS-Persona-Settings)

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `TTSPersonaSetting[]` | [personas](#personas) | `[]` |

## Property Descriptions

### personas
`TTSPersonaSetting[]` **personas** = `[]`
- `void set_personas(value: TTSPersonaSetting[])`
- `TTSPersonaSetting[] get_personas()`

The entries, one per persona, identified by [`TTSPersonaSetting.persona_name`](Class-TTSPersonaSetting#persona_name).
