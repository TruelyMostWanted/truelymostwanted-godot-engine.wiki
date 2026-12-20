# TTSVoiceOptionButton

> [!IMPORTANT]
> **CREATED IN:** [0.3.1](Whats-New-0.3.1)<br>
> **LAST UPDATED IN:** [0.3.1](Whats-New-0.3.1)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#500](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/500) [!672](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/672) [!564](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/564)

Inherits: `OptionButton`

A menu that lists the text-to-speech voices of the system. Guide: [Device Option Buttons](Device-Option-Buttons).

<!-- toc -->
**Contents**

1\. [Properties](#properties)<br>
2\. [Methods](#methods)<br>
3\. [Signals](#signals)<br>
4\. [Descriptions](#descriptions)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.3.1 | String | `voice` | `""` |
| 0.3.1 | String | `voice_language` | `""` |


## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.1 | bool | `is_tts_available()` static |
| 0.3.1 | void | `refresh()` |


## Signals

- `voice_selected(voice: String)`: the player selected an entry; the voice id.


## Descriptions

- `voice`: the selected voice id; empty is "Default"; a voice this system does not have stays listed.
- `voice_language`: lists voices whose language starts with it (`"en"` matches `en_US`); empty lists all.
- `is_tts_available()`: `audio/general/text_to_speech` is on and the display server supports text-to-speech; otherwise only "Default" is listed and the button is disabled.
- `refresh()`: rebuilds the list; does nothing in the editor.

C++ header: `scene/gui/tts_voice_option_button.h`. C#: `TtsVoiceOptionButton`.


## Guides

- [Device Option Buttons](Device-Option-Buttons)

