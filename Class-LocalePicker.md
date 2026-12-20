# LocalePicker

> [!IMPORTANT]
> **CREATED IN:** [0.3.2](Whats-New-0.3.2)<br>
> **LAST UPDATED IN:** [0.3.2](Whats-New-0.3.2)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#789](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/789) [!796](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/796)

**Inherits:** [BoxContainer](https://docs.godotengine.org/en/stable/classes/class_boxcontainer.html) < [Container](https://docs.godotengine.org/en/stable/classes/class_container.html) < [Control](https://docs.godotengine.org/en/stable/classes/class_control.html) < [CanvasItem](https://docs.godotengine.org/en/stable/classes/class_canvasitem.html) < [Node](Class-Node) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A list of languages and a list of countries with a filter, for the player to pick a locale.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Signals](#signals)<br>
&emsp;4.1\. [locale_activated(locale: `String`)](#locale_activatedlocale-string)<br>
&emsp;4.2\. [locale_selected(locale: `String`)](#locale_selectedlocale-string)<br>
5\. [Theme Items](#theme-items)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [filter_text](#filter_text)<br>
&emsp;6.2\. [locale](#locale)<br>
&emsp;6.3\. [project_locales_only](#project_locales_only)<br>
&emsp;6.4\. [show_native_names](#show_native_names)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [focus_language_list](#focus_language_list)<br>
&emsp;7.2\. [get_country](#get_country)<br>
&emsp;7.3\. [get_country_codes](#get_country_codes)<br>
&emsp;7.4\. [get_language](#get_language)<br>
&emsp;7.5\. [get_language_codes](#get_language_codes)<br>
&emsp;7.6\. [refresh](#refresh)<br>
8\. [Example](#example)<br>
9\. [Guides](#guides)
<!-- /toc -->

## Description

`LocalePicker` is the runtime version of the locale dialog of the editor: a filter field above a list of languages and a list of countries. The picked locale is the language, or the language and the country (`de`, `de_AT`); scripts and variants are not offered.

The picker never changes the language of the game. It tells you what the player picked with `locale_selected` (every change) and `locale_activated` (double click, `ui_accept`); set the language yourself, for example with `TranslationServer.set_locale()` or `LanguageSettingsServer.set_locale()`.

- Names are the English names of `TranslationServer`, translated with the translations of the project, so they follow the current language of the game (see `Node.atr()`). The lists are filled again when the language changes.
- With `project_locales_only` the lists hold only the locales the project has texts for (`LanguageSettingsServer.get_available_locales_for()`). Without it, every language and country of the engine is listed.
- The locales come from what is loaded, not from the file system, so the picker works the same on every platform including the Web.
- Focus: keyboard and gamepad work. `Up` and `Down` move inside a list, `Left` and `Right` move between the language and the country list, `Up` on the first entry goes to the filter, and `ui_accept` activates the focused entry. Use `focus_language_list()` to give the picker the focus.
- For a ready-made window, see [Class-LocaleDialog](Class-LocaleDialog). For a drop-down that sets the language directly, see [Class-LocaleOptionButton](Class-LocaleOptionButton).

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.3.2 | `String` | [filter_text](#filter_text) | `""` |
| 0.3.2 | `String` | [locale](#locale) | `""` |
| 0.3.2 | `bool` | [project_locales_only](#project_locales_only) | `false` |
| 0.3.2 | `bool` | [show_native_names](#show_native_names) | `true` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.3.2 | `void` | [focus_language_list](#focus_language_list)() |
| 0.3.2 | `String` | [get_country](#get_country)() const |
| 0.3.2 | `PackedStringArray` | [get_country_codes](#get_country_codes)() const |
| 0.3.2 | `String` | [get_language](#get_language)() const |
| 0.3.2 | `PackedStringArray` | [get_language_codes](#get_language_codes)() const |
| 0.3.2 | `void` | [refresh](#refresh)() |

## Signals

### locale_activated(locale: `String`)

Emitted when the player activates an entry with a double click or `ui_accept`. Not emitted while no language is picked.

### locale_selected(locale: `String`)

Emitted when the player selects an entry of either list. Not emitted when `locale` is set from code.

## Theme Items

| Version | Type | Name | Default |
|---|---|---|---|
| 0.3.2 | `int` | `list_minimum_size` | `160` |
| 0.3.2 | `int` | `list_separation` | `8` |

- `list_minimum_size`: the minimum width and height of each list.
- `list_separation`: the space between the language list and the country list.

## Property Descriptions

### filter_text
`String` **filter_text** = `""`
- `void set_filter_text(value: String)`
- `String get_filter_text()`

The text of the filter field. Entries are listed if their name or code contains it, ignoring case.

### locale
`String` **locale** = `""`
- `void set_locale(value: String)`
- `String get_locale()`

The picked locale: the language, or the language and the country (`de_AT`). An empty string means nothing is picked. Setting it selects the entries without emitting `locale_selected`; the locale is standardized with `TranslationServer.standardize_locale()` and a script or variant is dropped.

### project_locales_only
`bool` **project_locales_only** = `false`
- `void set_project_locales_only(value: bool)`
- `bool is_project_locales_only()`

If `true`, only the languages and countries of the locales the project has texts for (catalogs and loaded translations) are listed. In this mode the country list of a language that has no entry without a country starts on its first country.

### show_native_names
`bool` **show_native_names** = `true`

- `void set_show_native_names(value: bool)`
- `bool is_showing_native_names()`

If `true`, the languages show their name in their own language (see `LocaleOptionButton.get_native_name()`) and are not translated. If `false`, they show the English name of the engine (`TranslationServer.get_language_name()`), translated with the translations of the project. Countries use their own-language name where the engine knows one, else the translated English name. The filter finds a language by its native name, its English name and its code.

## Method Descriptions

### focus_language_list
`void` **focus_language_list**()

Gives the focus to the list of languages.

### get_country
`String` **get_country**() const

Returns the country code of the pick (`AT`), or an empty string if no country is picked.

### get_country_codes
`PackedStringArray` **get_country_codes**() const

Returns the codes of the entries of the country list in their order. The entry for the language alone (`Default`) has an empty code.

### get_language
`String` **get_language**() const

Returns the language code of the pick (`de`), or an empty string if no language is picked.

### get_language_codes
`PackedStringArray` **get_language_codes**() const

Returns the codes of the entries of the language list in their order. Only the entries that match `filter_text` are listed.

### refresh
`void` **refresh**()

Builds both lists again and selects the entries of `locale`. Call it after adding catalogs or translations while the picker is in the scene tree. It runs by itself when the picker enters the tree, when the language of the game changes and when a property that changes the lists is set.

## Example

**GDScript**
```gdscript
var picker := LocalePicker.new()
picker.project_locales_only = true
picker.locale = TranslationServer.get_locale()
picker.locale_activated.connect(func(locale: String) -> void: TranslationServer.set_locale(locale))
add_child(picker)
```

**C#**
```csharp
var picker = new LocalePicker();
picker.ProjectLocalesOnly = true;
picker.Locale = TranslationServer.GetLocale();
picker.LocaleActivated += (locale) => TranslationServer.SetLocale(locale);
AddChild(picker);
```

**GDExtension (C++)**
```cpp
LocalePicker *picker = memnew(LocalePicker);
picker->set_project_locales_only(true);
picker->set_locale(TranslationServer::get_singleton()->get_locale());
picker->connect("locale_activated", callable_mp(this, &MyMenu::_on_locale));
add_child(picker);
```

## Guides

- [Locale-Picker](Locale-Picker): the guide
- See also: [Class-LocaleDialog](Class-LocaleDialog)
- See also: [Class-LocaleOptionButton](Class-LocaleOptionButton)
