# TtsPersona

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A text to speech voice with its settings, used by [TtsServer](Class-TtsServer).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [interrupt](#interrupt)<br>
&emsp;5.2\. [language](#language)<br>
&emsp;5.3\. [name](#name)<br>
&emsp;5.4\. [pitch](#pitch)<br>
&emsp;5.5\. [rate](#rate)<br>
&emsp;5.6\. [voice](#voice)<br>
&emsp;5.7\. [volume](#volume)
<!-- /toc -->

## Description

A `TtsPersona` describes how `TtsServer` speaks: which voice, which language, and at which volume, pitch and rate. Like any `Resource`, it can be created in the inspector, saved as `.tres` or `.res` and loaded again, so a character sounds the same everywhere it is used. All properties are stored (`PROPERTY_USAGE_STORAGE`); their names are the keys in other formats as well.

Voice IDs differ between operating systems and machines. If `voice` does not exist on the current machine, `TtsServer` picks a voice for `language` instead (see `TtsServer.resolve_voice()`).

**GDScript**
```gdscript
var narrator = TtsPersona.new()
narrator.name = "narrator"
narrator.language = "en"
narrator.rate = 0.9
ResourceSaver.save(narrator, "user://narrator.tres")

TtsServer.add_persona(narrator)
TtsServer.speak("Once upon a time...", narrator)
```

**C#**
```csharp
var narrator = new TtsPersona();
narrator.Name = "narrator";
narrator.Language = "en";
narrator.Rate = 0.9f;
ResourceSaver.Save(narrator, "user://narrator.tres");

TtsServer.AddPersona(narrator);
TtsServer.Speak("Once upon a time...", narrator);
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/resource_saver.hpp>
#include <godot_cpp/classes/tts_persona.hpp>
#include <godot_cpp/classes/tts_server.hpp>

Ref<TtsPersona> narrator;
narrator.instantiate();
narrator->set_persona_name("narrator");
narrator->set_language("en");
narrator->set_rate(0.9);
ResourceSaver::get_singleton()->save(narrator, "user://narrator.tres");

TtsServer::get_singleton()->add_persona(narrator);
TtsServer::get_singleton()->speak("Once upon a time...", narrator);
```

## Tutorials

- [Guide: 12-feature-tts-server](12-feature-tts-server)

## Properties

| Type | Name | Default |
|---|---|---|
| `bool` | [interrupt](#interrupt) | `false` |
| `String` | [language](#language) | `""` |
| `String` | [name](#name) | `""` |
| `float` | [pitch](#pitch) | `1.0` |
| `float` | [rate](#rate) | `1.0` |
| `String` | [voice](#voice) | `""` |
| `int` | [volume](#volume) | `50` |

## Methods

None besides the property accessors.

## Property Descriptions

### interrupt
`bool` **interrupt** = `false`
- `void set_interrupt(value: bool)`
- `bool is_interrupt()`

If `true`, speaking with this persona stops the current utterance and clears the queue first. If `false`, the text is added to the end of the queue.

### language
`String` **language** = `""`
- `void set_language(value: String)`
- `String get_language()`

The language of the persona, such as `"en"` or `"en_US"`. Used to find a voice when `voice` is empty or does not exist on this machine. `"en"` matches every English voice, `"en_US"` prefers American English. Hyphens and underscores are treated the same. If empty, the language of the system (`OS.get_locale()`) is used.

### name
`String` **name** = `""`
- `void set_persona_name(value: String)`
- `String get_persona_name()`

The name of the persona. `TtsServer` uses it as the key in its persona list (`add_persona()`, `get_persona()`). It is separate from `resource_name`. The persona list keeps the name the persona had when it was added; after renaming a persona, add it again.

### pitch
`float` **pitch** = `1.0`
- `void set_pitch(value: float)`
- `float get_pitch()`

The voice pitch, from `0.0` (lowest) to `2.0` (highest). `1.0` is the default pitch of the voice. Values outside this range are clamped.

### rate
`float` **rate** = `1.0`
- `void set_rate(value: float)`
- `float get_rate()`

The speech rate, from `0.1` (slowest) to `10.0` (fastest). `1.0` is the normal rate of the voice. Values outside this range are clamped. Some platforms limit the range further (Linux maps it to about `0.5` to `2.5`).

### voice
`String` **voice** = `""`
- `void set_voice(value: String)`
- `String get_voice()`

The voice to speak with: an `"id"` or a `"name"` from `TtsServer.get_voices()`. Names are usually more stable across machines than IDs. If empty or not found, a voice for `language` is used.

### volume
`int` **volume** = `50`
- `void set_volume(value: int)`
- `int get_volume()`

The volume, from `0` (silent) to `100` (loudest). Values outside this range are clamped.
