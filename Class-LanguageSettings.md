# LanguageSettings

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#17](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/17)

**Inherits:** [Settings](Class-Settings) < [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

Settings resource of [LanguageSettingsServer](https://docs.godotengine.org/en/stable/classes/class_languagesettingsserver.html): locale, locale channels, pseudolocalization, layout direction and auto-translate mode.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Property Descriptions](#property-descriptions)<br>
&emsp;3.1\. [audio_locale](#audio_locale)<br>
&emsp;3.2\. [interface_locale](#interface_locale)<br>
&emsp;3.3\. [layout_direction](#layout_direction)<br>
&emsp;3.4\. [locale](#locale)<br>
&emsp;3.5\. [pseudolocalization_enabled](#pseudolocalization_enabled)<br>
&emsp;3.6\. [root_auto_translate_mode](#root_auto_translate_mode)<br>
&emsp;3.7\. [subtitles_locale](#subtitles_locale)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description

The data of the settings domain `"language"`. [LanguageSettingsServer](https://docs.godotengine.org/en/stable/classes/class_languagesettingsserver.html) keeps three copies of it (defaults, applied and pending values, see `SettingsServer.get_settings()`) and stores it in `user://settings/language.ini`. Change the values through `LanguageSettingsServer.set_locale()` or `SettingsServer.set_value()`, not on the resource, so that they are validated and applied.

It can also be used as the project defaults of the domain: save a `LanguageSettings` as a `.tres` file and name it in the project setting `settings/language/defaults`.

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `String` | [audio_locale](#audio_locale) | `""` |
| 0.1.0 | `String` | [interface_locale](#interface_locale) | `""` |
| 0.1.0 | `int` | [layout_direction](#layout_direction) | `0` |
| 0.1.0 | `String` | [locale](#locale) | `""` |
| 0.1.0 | `bool` | [pseudolocalization_enabled](#pseudolocalization_enabled) | `false` |
| 0.1.0 | `int` | [root_auto_translate_mode](#root_auto_translate_mode) | `1` |
| 0.1.0 | `String` | [subtitles_locale](#subtitles_locale) | `""` |

## Property Descriptions

### audio_locale
`String` **audio_locale** = `""`
- `void set_audio_locale(value: String)`
- `String get_audio_locale()`

The locale of the `"audio"` channel (voice resources, see [ResourceLocalizationServer](https://docs.godotengine.org/en/stable/classes/class_resourcelocalizationserver.html)). An empty string is the same as `locale`. Leading and trailing spaces are removed.

### interface_locale
`String` **interface_locale** = `""`
- `void set_interface_locale(value: String)`
- `String get_interface_locale()`

The locale of the `"interface"` channel (menus, `Object.tr()`, auto-translated controls). An empty string is the same as `locale`. Leading and trailing spaces are removed.

### layout_direction
`int` **layout_direction** = `0`
- `void set_layout_direction(value: int)`
- `int get_layout_direction()`

The layout direction of the root window, one of the values of `Window.LayoutDirection`. `Window.LAYOUT_DIRECTION_INHERITED` follows `ProjectSettings.internationalization/rendering/root_node_layout_direction`.

### locale
`String` **locale** = `""`
- `void set_locale(value: String)`
- `String get_locale()`

The locale chosen by the player, for example `"fr"` or `"pt_BR"`. An empty string follows the locale of the operating system (see `OS.get_locale()`), or `ProjectSettings.internationalization/locale/test` if it is set. Leading and trailing spaces are removed.

### pseudolocalization_enabled
`bool` **pseudolocalization_enabled** = `false`
- `void set_pseudolocalization_enabled(value: bool)`
- `bool is_pseudolocalization_enabled()`

If `true`, [TranslationServer](https://docs.godotengine.org/en/stable/classes/class_translationserver.html) pseudolocalizes the texts (see `TranslationServer.pseudolocalization_enabled`). Useful for testing and for players who help with translations.

### root_auto_translate_mode
`int` **root_auto_translate_mode** = `1`
- `void set_root_auto_translate_mode(value: int)`
- `int get_root_auto_translate_mode()`

The auto-translate mode of the root window, one of the values of `Node.AutoTranslateMode`. Its default comes from `ProjectSettings.internationalization/rendering/root_node_auto_translate`.

### subtitles_locale
`String` **subtitles_locale** = `""`
- `void set_subtitles_locale(value: String)`
- `String get_subtitles_locale()`

The locale of the `"subtitles"` channel (subtitle texts and subtitle files). An empty string is the same as `locale`. Leading and trailing spaces are removed.

## Example
**GDScript**

```gdscript
var applied: LanguageSettings = LanguageSettingsServer.get_applied_settings()
print("Locale: '", applied.locale, "', pseudolocalization: ", applied.pseudolocalization_enabled)
```

**C#**

```csharp
var applied = (LanguageSettings)LanguageSettingsServer.Singleton.GetAppliedSettings();
GD.Print("Locale: '", applied.Locale, "', pseudolocalization: ", applied.PseudolocalizationEnabled);
```

**C++ (GDExtension)**

```cpp
#include <godot_cpp/classes/language_settings.hpp>
#include <godot_cpp/classes/language_settings_server.hpp>

Ref<LanguageSettings> applied = LanguageSettingsServer::get_singleton()->get_applied_settings();
UtilityFunctions::print("Locale: '", applied->get_locale(), "', pseudolocalization: ", applied->is_pseudolocalization_enabled());
```

## Guides

- [Guide: Language-Settings](Language-Settings)
- [Locale Channels](Locale-Channels)
- [Subtitles](Subtitles)

