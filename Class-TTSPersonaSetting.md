# TTSPersonaSetting

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#499](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/499) [!635](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/635)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

One stored text-to-speech persona of [TTSPersonaSettingsServer](Class-TTSPersonaSettingsServer).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [default](#default)<br>
&emsp;5.2\. [interrupt](#interrupt)<br>
&emsp;5.3\. [language](#language)<br>
&emsp;5.4\. [persona_name](#persona_name)<br>
&emsp;5.5\. [pitch](#pitch)<br>
&emsp;5.6\. [rate](#rate)<br>
&emsp;5.7\. [voice](#voice)<br>
&emsp;5.8\. [volume](#volume)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [copy_from_persona](#copy_from_persona)<br>
&emsp;6.2\. [to_persona](#to_persona)
<!-- /toc -->

## Description

A record of [TTSPersonaSettings](Class-TTSPersonaSettings): the values of a [TTSPersona](Class-TTSPersona) that the player created or changed, and whether it is the player's default persona. In a CSV file it is one row. [TTSPersonaSettingsServer](Class-TTSPersonaSettingsServer) applies it to [TTSServer](Class-TTSServer) as a persona override (see [`TTSServer.set_persona_override()`](Class-TTSServer#set_persona_override)); `to_persona()` creates that [TTSPersona](Class-TTSPersona).

The value ranges are the same as those of [TTSPersona](Class-TTSPersona).

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/tts_persona_settings.hpp>
#include <godot_cpp/classes/tts_persona_settings_server.hpp>

Ref<TTSPersonaSetting> scout;
scout.instantiate();
scout->set_persona_name("scout");
scout->set_language("en");
scout->set_rate(1.4);
TTSPersonaSettingsServer::get_singleton()->add_record(scout);
```

## Tutorials

- [Guide: TTS-Persona-Settings](TTS-Persona-Settings)

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.3.0 | `bool` | [default](#default) | `false` |
| 0.3.0 | `bool` | [interrupt](#interrupt) | `false` |
| 0.3.0 | `String` | [language](#language) | `""` |
| 0.3.0 | `StringName` | [persona_name](#persona_name) | `&""` |
| 0.3.0 | `float` | [pitch](#pitch) | `1.0` |
| 0.3.0 | `float` | [rate](#rate) | `1.0` |
| 0.3.0 | `String` | [voice](#voice) | `""` |
| 0.3.0 | `int` | [volume](#volume) | `50` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.3.0 | `void` | [copy_from_persona](#copy_from_persona)(persona: `TTSPersona`) |
| 0.3.0 | `TTSPersona` | [to_persona](#to_persona)() const |

## Property Descriptions

### default
`bool` **default** = `false`
- `void set_default(value: bool)`
- `bool is_default()`

If `true`, this persona is the player's default persona (see [`TTSServer.set_default_persona_override()`](Class-TTSServer#set_default_persona_override)). At most one record should have it set; [`TTSPersonaSettingsServer.set_default_persona()`](Class-TTSPersonaSettingsServer#set_default_persona) keeps it that way. If a hand-edited file marks several entries, the first one is used.

### interrupt
`bool` **interrupt** = `false`
- `void set_interrupt(value: bool)`
- `bool is_interrupt()`

See [`TTSPersona.interrupt`](Class-TTSPersona#interrupt).

### language
`String` **language** = `""`
- `void set_language(value: String)`
- `String get_language()`

See [`TTSPersona.language`](Class-TTSPersona#language).

### persona_name
`StringName` **persona_name** = `&""`
- `void set_persona_name(value: StringName)`
- `StringName get_persona_name()`

The name of the persona, the key of the record. If the game has a persona with this name, this record replaces it for the player.

### pitch
`float` **pitch** = `1.0`
- `void set_pitch(value: float)`
- `float get_pitch()`

See [`TTSPersona.pitch`](Class-TTSPersona#pitch). From `0.0` to `2.0`.

### rate
`float` **rate** = `1.0`
- `void set_rate(value: float)`
- `float get_rate()`

See [`TTSPersona.rate`](Class-TTSPersona#rate). From `0.1` to `10.0`.

### voice
`String` **voice** = `""`
- `void set_voice(value: String)`
- `String get_voice()`

See [`TTSPersona.voice`](Class-TTSPersona#voice). A voice that does not exist on the current device is kept; [`TTSServer.resolve_voice_id()`](Class-TTSServer#resolve_voice_id) picks another voice then.

### volume
`int` **volume** = `50`
- `void set_volume(value: int)`
- `int get_volume()`

See [`TTSPersona.volume`](Class-TTSPersona#volume). From `0` to `100`.

## Method Descriptions

### copy_from_persona
`void` **copy_from_persona**(persona: `TTSPersona`)

Takes all values of `persona`. `default` is not changed.

### to_persona
`TTSPersona` **to_persona**() const

Returns a new [TTSPersona](Class-TTSPersona) with the values of this record. Changing it does not change the record.
