# TranslationServer

> [!IMPORTANT]
> **CREATED IN:** Godot<br>
> **LAST UPDATED IN:** [0.2.0](Whats-New-0.2.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#343](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/343)

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

The server responsible for language translations.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Signals](#signals)<br>
&emsp;4.1\. [fallback_locale_changed(locale: `String`)](#fallback_locale_changedlocale-string)<br>
&emsp;4.2\. [locale_changed(channel: `StringName`, locale: `String`, previous_locale: `String`)](#locale_changedchannel-stringname-locale-string-previous_locale-string)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [pseudolocalization_enabled](#pseudolocalization_enabled)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [add_translation](#add_translation)<br>
&emsp;6.2\. [clear](#clear)<br>
&emsp;6.3\. [clear_locale_for](#clear_locale_for)<br>
&emsp;6.4\. [compare_locales](#compare_locales)<br>
&emsp;6.5\. [find_translations](#find_translations)<br>
&emsp;6.6\. [format_number](#format_number)<br>
&emsp;6.7\. [get_all_countries](#get_all_countries)<br>
&emsp;6.8\. [get_all_languages](#get_all_languages)<br>
&emsp;6.9\. [get_all_scripts](#get_all_scripts)<br>
&emsp;6.10\. [get_country_name](#get_country_name)<br>
&emsp;6.11\. [get_fallback_locale](#get_fallback_locale)<br>
&emsp;6.12\. [get_language_name](#get_language_name)<br>
&emsp;6.13\. [get_loaded_locales](#get_loaded_locales)<br>
&emsp;6.14\. [get_locale](#get_locale)<br>
&emsp;6.15\. [get_locale_channels](#get_locale_channels)<br>
&emsp;6.16\. [get_locale_for](#get_locale_for)<br>
&emsp;6.17\. [get_locale_name](#get_locale_name)<br>
&emsp;6.18\. [get_or_add_domain](#get_or_add_domain)<br>
&emsp;6.19\. [get_percent_sign](#get_percent_sign)<br>
&emsp;6.20\. [get_plural_rules](#get_plural_rules)<br>
&emsp;6.21\. [get_script_name](#get_script_name)<br>
&emsp;6.22\. [get_tool_locale](#get_tool_locale)<br>
&emsp;6.23\. [get_translation_object](#get_translation_object)<br>
&emsp;6.24\. [get_translations](#get_translations)<br>
&emsp;6.25\. [has_domain](#has_domain)<br>
&emsp;6.26\. [has_translation](#has_translation)<br>
&emsp;6.27\. [has_translation_for_locale](#has_translation_for_locale)<br>
&emsp;6.28\. [parse_number](#parse_number)<br>
&emsp;6.29\. [pseudolocalize](#pseudolocalize)<br>
&emsp;6.30\. [reload_pseudolocalization](#reload_pseudolocalization)<br>
&emsp;6.31\. [remove_domain](#remove_domain)<br>
&emsp;6.32\. [remove_translation](#remove_translation)<br>
&emsp;6.33\. [set_fallback_locale](#set_fallback_locale)<br>
&emsp;6.34\. [set_locale](#set_locale)<br>
&emsp;6.35\. [set_locale_for](#set_locale_for)<br>
&emsp;6.36\. [standardize_locale](#standardize_locale)<br>
&emsp;6.37\. [translate](#translate)<br>
&emsp;6.38\. [translate_plural](#translate_plural)<br>
7\. [Example](#example)<br>
8\. [Guides](#guides)
<!-- /toc -->

## Description

The translation server is the API backend that manages all language translations.

**Note:** In this engine, the locale API of `TranslationServer` is the official one: `set_locale()` sets the general locale and `set_locale_for()` the locale of a *channel*. The text content methods (`add_translation()`, `translate()`, ...) are deprecated in favor of [TextLocalizationServer](https://docs.godotengine.org/en/stable/classes/class_textlocalizationserver.html) and [TextLocalizationCatalog](https://docs.godotengine.org/en/stable/classes/class_textlocalizationcatalog.html)s; they stay functional because the editor uses them, and `Object.tr()` keeps working through one adapter translation of [TextLocalizationServer](https://docs.godotengine.org/en/stable/classes/class_textlocalizationserver.html) per channel domain.

**Locale channels:** a channel is a part of the game with its own language, for example English menus with Japanese voices and German subtitles. A channel without its own locale follows the general locale. A channel is a [TranslationDomain](https://docs.godotengine.org/en/stable/classes/class_translationdomain.html): `interface` is the main domain (menus, `Object.tr()`, auto translation, the shaping language of controls), `subtitles` is the domain `"subtitles"`, and custom channels are the domains of their name. Nodes choose a channel with `Object.set_translation_domain()`. `audio` has no domain: it chooses the localized voice files of [ResourceLocalizationServer](https://docs.godotengine.org/en/stable/classes/class_resourcelocalizationserver.html). Every [LocalizationCatalog](https://docs.godotengine.org/en/stable/classes/class_localizationcatalog.html) has a `LocalizationCatalog.channel`.


Translations are stored in [TranslationDomain](https://docs.godotengine.org/en/stable/classes/class_translationdomain.html)s, which can be accessed by name. The most commonly used translation domain is the main translation domain. It always exists and can be accessed using an empty [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html). The translation server provides wrapper methods for accessing the main translation domain directly, without having to fetch the translation domain first. Custom translation domains are mainly for advanced usages like editor plugins. Names starting with `godot.` are reserved for engine internals.

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| Godot | `bool` | [pseudolocalization_enabled](#pseudolocalization_enabled) | `false` |

## Methods

| Version | Return | Signature |
|---|---|---|
| Godot | `void` | [add_translation](#add_translation)(translation: `Translation`) |
| Godot | `void` | [clear](#clear)() |
| 0.2.0 | `void` | [clear_locale_for](#clear_locale_for)(channel: `StringName`) |
| Godot | `int` | [compare_locales](#compare_locales)(locale_a: `String`, locale_b: `String`) const |
| Godot | `Translation[]` | [find_translations](#find_translations)(locale: `String`, exact: `bool`) const |
| Godot | `String` | [format_number](#format_number)(number: `String`, locale: `String`) const |
| Godot | `PackedStringArray` | [get_all_countries](#get_all_countries)() const |
| Godot | `PackedStringArray` | [get_all_languages](#get_all_languages)() const |
| Godot | `PackedStringArray` | [get_all_scripts](#get_all_scripts)() const |
| Godot | `String` | [get_country_name](#get_country_name)(country: `String`) const |
| 0.2.0 | `String` | [get_fallback_locale](#get_fallback_locale)() const |
| Godot | `String` | [get_language_name](#get_language_name)(language: `String`) const |
| Godot | `PackedStringArray` | [get_loaded_locales](#get_loaded_locales)() const |
| Godot | `String` | [get_locale](#get_locale)() const |
| 0.2.0 | `PackedStringArray` | [get_locale_channels](#get_locale_channels)() const |
| 0.2.0 | `String` | [get_locale_for](#get_locale_for)(channel: `StringName`) const |
| Godot | `String` | [get_locale_name](#get_locale_name)(locale: `String`) const |
| Godot | `TranslationDomain` | [get_or_add_domain](#get_or_add_domain)(domain: `StringName`) |
| Godot | `String` | [get_percent_sign](#get_percent_sign)(locale: `String`) const |
| Godot | `String` | [get_plural_rules](#get_plural_rules)(locale: `String`) const |
| Godot | `String` | [get_script_name](#get_script_name)(script: `String`) const |
| Godot | `String` | [get_tool_locale](#get_tool_locale)() |
| Godot | `Translation` | [get_translation_object](#get_translation_object)(locale: `String`) |
| Godot | `Translation[]` | [get_translations](#get_translations)() const |
| Godot | `bool` | [has_domain](#has_domain)(domain: `StringName`) const |
| Godot | `bool` | [has_translation](#has_translation)(translation: `Translation`) const |
| Godot | `bool` | [has_translation_for_locale](#has_translation_for_locale)(locale: `String`, exact: `bool`) const |
| Godot | `String` | [parse_number](#parse_number)(number: `String`, locale: `String`) const |
| Godot | `StringName` | [pseudolocalize](#pseudolocalize)(message: `StringName`) const |
| Godot | `void` | [reload_pseudolocalization](#reload_pseudolocalization)() |
| Godot | `void` | [remove_domain](#remove_domain)(domain: `StringName`) |
| Godot | `void` | [remove_translation](#remove_translation)(translation: `Translation`) |
| 0.2.0 | `void` | [set_fallback_locale](#set_fallback_locale)(locale: `String`) |
| Godot | `void` | [set_locale](#set_locale)(locale: `String`) |
| 0.2.0 | `void` | [set_locale_for](#set_locale_for)(channel: `StringName`, locale: `String`) |
| Godot | `String` | [standardize_locale](#standardize_locale)(locale: `String`, add_defaults: `bool` = `false`) const |
| Godot | `StringName` | [translate](#translate)(message: `StringName`, context: `StringName` = `&""`) const |
| Godot | `StringName` | [translate_plural](#translate_plural)(message: `StringName`, plural_message: `StringName`, n: `int`, context: `StringName` = `&""`) const |

## Signals

### fallback_locale_changed(locale: `String`)

Emitted when the fallback locale changed, the last part of every locale chain of the localization servers.

### locale_changed(channel: `StringName`, locale: `String`, previous_locale: `String`)

Emitted when the locale of `channel` changed: with an empty `channel` for the general locale (`set_locale()`), otherwise for a channel (`set_locale_for()`, `clear_locale_for()`). A general change also changes every channel without its own locale; `get_locale_for()` gives the new locale of each. The localization servers rebuild here, before the nodes re-translate.

## Property Descriptions

### pseudolocalization_enabled
`bool` **pseudolocalization_enabled** = `false`
- `void set_pseudolocalization_enabled(value: bool)`
- `bool is_pseudolocalization_enabled()`

If `true`, enables the use of pseudolocalization on the main translation domain. See `ProjectSettings.internationalization/pseudolocalization/use_pseudolocalization` for details.

## Method Descriptions

### add_translation
`void` **add_translation**(translation: `Translation`)

**Deprecated:** Use [TextLocalizationServer] and [TextLocalizationCatalog] for texts in game code..

Adds a translation to the main translation domain.

### clear
`void` **clear**()

**Deprecated:** Use [TextLocalizationServer] and [TextLocalizationCatalog] for texts in game code..

Removes all translations from the main translation domain.

### clear_locale_for
`void` **clear_locale_for**(channel: `StringName`)

Removes the own locale of `channel`: it follows the general locale again (see `set_locale_for()`). Emits `locale_changed` if the locale of the channel changes.

### compare_locales
`int` **compare_locales**(locale_a: `String`, locale_b: `String`) const

Compares two locales and returns a similarity score between `0` (no match) and `10` (full match).

### find_translations
`Translation[]` **find_translations**(locale: `String`, exact: `bool`) const

**Deprecated:** Use [TextLocalizationServer] and [TextLocalizationCatalog] for texts in game code..

Returns the [Translation](https://docs.godotengine.org/en/stable/classes/class_translation.html) instances in the main translation domain that match `locale` (see `compare_locales()`). If `exact` is `true`, only instances whose locale exactly equals `locale` will be returned.

### format_number
`String` **format_number**(number: `String`, locale: `String`) const

Converts a number from Western Arabic (0..9) to the numeral system used in the given `locale`.

### get_all_countries
`PackedStringArray` **get_all_countries**() const

Returns an array of known country codes.

### get_all_languages
`PackedStringArray` **get_all_languages**() const

Returns array of known language codes.

### get_all_scripts
`PackedStringArray` **get_all_scripts**() const

Returns an array of known script codes.

### get_country_name
`String` **get_country_name**(country: `String`) const

Returns a readable country name for the `country` code.

### get_fallback_locale
`String` **get_fallback_locale**() const

Returns the fallback locale: the locale used for a text when the current locale (and its parent locales) have none. Defaults to `ProjectSettings.internationalization/locale/fallback`. Changing it emits `fallback_locale_changed`.

### get_language_name
`String` **get_language_name**(language: `String`) const

Returns a readable language name for the `language` code.

### get_loaded_locales
`PackedStringArray` **get_loaded_locales**() const

Returns an array of all loaded locales of the project.

### get_locale
`String` **get_locale**() const

Returns the current locale of the project.

See also `OS.get_locale()` and `OS.get_locale_language()` to query the locale of the user system.

### get_locale_channels
`PackedStringArray` **get_locale_channels**() const

Returns the channels: the built-in `interface`, `audio` and `subtitles`, then the custom channels that have their own locale.

### get_locale_for
`String` **get_locale_for**(channel: `StringName`) const

Returns the locale of `channel`: its own locale set with `set_locale_for()`, otherwise the general locale (`get_locale()`). An empty `channel` returns the general locale.

### get_locale_name
`String` **get_locale_name**(locale: `String`) const

Returns a locale's language and its variant (e.g. `"en_US"` would return `"English (United States)"`).

### get_or_add_domain
`TranslationDomain` **get_or_add_domain**(domain: `StringName`)

Returns the translation domain with the specified name. An empty translation domain will be created and added if it does not exist.

### get_percent_sign
`String` **get_percent_sign**(locale: `String`) const

Returns the percent sign used in the given `locale`.

### get_plural_rules
`String` **get_plural_rules**(locale: `String`) const

Returns the default plural rules for the `locale`.

### get_script_name
`String` **get_script_name**(script: `String`) const

Returns a readable script name for the `script` code.

### get_tool_locale
`String` **get_tool_locale**()

Returns the current locale of the editor.

**Note:** When called from an exported project returns the same value as `get_locale()`.

### get_translation_object
`Translation` **get_translation_object**(locale: `String`)

**Deprecated:** Use [method find_translations] instead..

Returns the [Translation](https://docs.godotengine.org/en/stable/classes/class_translation.html) instance that best matches `locale` in the main translation domain. Returns `null` if there are no matches.

### get_translations
`Translation[]` **get_translations**() const

**Deprecated:** Use [TextLocalizationServer] and [TextLocalizationCatalog] for texts in game code..

Returns all available [Translation](https://docs.godotengine.org/en/stable/classes/class_translation.html) instances in the main translation domain as added by `add_translation()`.

### has_domain
`bool` **has_domain**(domain: `StringName`) const

Returns `true` if a translation domain with the specified name exists.

### has_translation
`bool` **has_translation**(translation: `Translation`) const

**Deprecated:** Use [TextLocalizationServer] and [TextLocalizationCatalog] for texts in game code..

Returns `true` if the main translation domain contains the given `translation`.

### has_translation_for_locale
`bool` **has_translation_for_locale**(locale: `String`, exact: `bool`) const

**Deprecated:** Use [TextLocalizationServer] and [TextLocalizationCatalog] for texts in game code..

Returns `true` if there are any [Translation](https://docs.godotengine.org/en/stable/classes/class_translation.html) instances in the main translation domain that match `locale` (see `compare_locales()`). If `exact` is `true`, only instances whose locale exactly equals `locale` are considered.

### parse_number
`String` **parse_number**(number: `String`, locale: `String`) const

Converts `number` from the numeral system used in the given `locale` to Western Arabic (0..9).

### pseudolocalize
`StringName` **pseudolocalize**(message: `StringName`) const

Returns the pseudolocalized string based on the `message` passed in.

**Note:** This method always uses the main translation domain.

### reload_pseudolocalization
`void` **reload_pseudolocalization**()

Reparses the pseudolocalization options and reloads the translation for the main translation domain.

### remove_domain
`void` **remove_domain**(domain: `StringName`)

Removes the translation domain with the specified name.

**Note:** Trying to remove the main translation domain is an error.

### remove_translation
`void` **remove_translation**(translation: `Translation`)

**Deprecated:** Use [TextLocalizationServer] and [TextLocalizationCatalog] for texts in game code..

Removes the given translation from the main translation domain.

### set_fallback_locale
`void` **set_fallback_locale**(locale: `String`)

Sets the fallback locale (see `get_fallback_locale()`) and emits `fallback_locale_changed` if it changed. The project setting `ProjectSettings.internationalization/locale/fallback` is not changed.

### set_locale
`void` **set_locale**(locale: `String`)

Sets the locale of the project. The `locale` string will be standardized to match known locales (e.g. `en-US` would be matched to `en_US`).

If translations have been loaded beforehand for the new locale, they will be applied.

This is the general locale: every channel without its own locale follows it (see `set_locale_for()`). Emits `locale_changed` with an empty channel before the nodes re-translate.

### set_locale_for
`void` **set_locale_for**(channel: `StringName`, locale: `String`)

Sets the own locale of `channel`, standardized like `set_locale()`. An empty `channel` sets the general locale.

For a channel with a translation domain (`interface` = the main domain, `subtitles` and custom channels = the domain of their name), the locale becomes the domain's locale override (`TranslationDomain.set_locale_override()`), so `Object.tr()` and the controls of that domain follow it (also their shaping language), and the nodes re-translate. An `audio` change only reaches the localization servers: voice files are loaded again, controls are not re-translated.

Emits `locale_changed` when the locale of the channel changes.

### standardize_locale
`String` **standardize_locale**(locale: `String`, add_defaults: `bool` = `false`) const

Returns a `locale` string standardized to match known locales (e.g. `en-US` would be matched to `en_US`). If `add_defaults` is `true`, the locale may have a default script or country added.

### translate
`StringName` **translate**(message: `StringName`, context: `StringName` = `&""`) const

**Deprecated:** Use [TextLocalizationServer] and [TextLocalizationCatalog] for texts in game code..

Returns the current locale's translation for the given message and context.

**Note:** This method always uses the main translation domain.

### translate_plural
`StringName` **translate_plural**(message: `StringName`, plural_message: `StringName`, n: `int`, context: `StringName` = `&""`) const

**Deprecated:** Use [TextLocalizationServer] and [TextLocalizationCatalog] for texts in game code..

Returns the current locale's translation for the given message, plural message and context.

The number `n` is the number or quantity of the plural object. It will be used to guide the translation system to fetch the correct plural form for the selected language.

**Note:** This method always uses the main translation domain.

## Example
**GDScript**
```gdscript
TranslationServer.set_locale("en")
TranslationServer.set_locale_for(&"audio", "ja")
TranslationServer.set_locale_for(&"subtitles", "de")
$SubtitleBox.translation_domain = &"subtitles" # The labels below follow the subtitles channel.
print(TranslationServer.get_locale_for(&"interface")) # en
```

**C#**
```csharp
TranslationServer.SetLocale("en");
TranslationServer.SetLocaleFor("audio", "ja");
TranslationServer.SetLocaleFor("subtitles", "de");
GetNode<Control>("SubtitleBox").TranslationDomain = "subtitles"; // The labels below follow the subtitles channel.
GD.Print(TranslationServer.GetLocaleFor("interface")); // en
```

## Guides
- [Internationalizing games](https://docs.godotengine.org/en/stable/tutorials/i18n/internationalizing_games.html)
- [Locales](https://docs.godotengine.org/en/stable/tutorials/i18n/locales.html)
- [Locale Channels](Locale-Channels)
- [Localized Text](Localized-Text)
