# TTSPersonaListSettings

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Settings resource of [TTSPersonaSettingsServer](Class-TTSPersonaSettingsServer): the player's text-to-speech personas.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [personas](#personas)
<!-- /toc -->

## Description

The data of the settings domain `"tts_personas"`: one [TTSPersonaSettings](Class-TTSPersonaSettings) per persona the player created or changed. The player's default persona is the entry with `TTSPersonaSettings.default` set, so the resource holds nothing but the list and [TTSPersonaSettingsServer](Class-TTSPersonaSettingsServer) can store it as CSV with one row per persona. [TTSPersonaSettingsServer](Class-TTSPersonaSettingsServer) keeps three copies of it (defaults, applied and pending values, see `SettingsServer.get_settings()`); use the methods of [TTSPersonaSettingsServer](Class-TTSPersonaSettingsServer) and [ListSettingsServer](Class-ListSettingsServer) to change the entries.

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/tts_persona_list_settings.hpp>
#include <godot_cpp/classes/tts_persona_settings.hpp>
#include <godot_cpp/classes/tts_persona_settings_server.hpp>

Ref<TTSPersonaListSettings> applied = TTSPersonaSettingsServer::get_singleton()->get_applied_settings();
TypedArray<TTSPersonaSettings> personas = applied->get_personas();
for (int i = 0; i < personas.size(); i++) {
	Ref<TTSPersonaSettings> persona = personas[i];
	UtilityFunctions::print(persona->get_persona_name(), ": rate ", persona->get_rate());
}
```

## Tutorials

- [Guide: TTS-Persona-Settings](TTS-Persona-Settings)

## Properties

| Type | Name | Default |
|---|---|---|
| `Array[TTSPersonaSettings]` | [personas](#personas) | `[]` |

## Methods

None.

## Property Descriptions

### personas
`Array[TTSPersonaSettings]` **personas** = `[]`
- `void set_personas(value: Array[TTSPersonaSettings])`
- `Array[TTSPersonaSettings] get_personas()`

The entries, one per persona, identified by `TTSPersonaSettings.persona_name`.
