# LanguageSettingsServer

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.2.0](Whats-New-0.2.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#17](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/17)

**Inherits:** [SettingsServer](https://docs.godotengine.org/en/stable/classes/class_settingsserver.html)

Settings server for the language: locale, locale channels, pseudolocalization, layout direction and auto-translate mode.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Signals](#signals)<br>
&emsp;3.1\. [layout_direction_changed(direction: `Window.LayoutDirection`)](#layout_direction_changeddirection-windowlayoutdirection)<br>
&emsp;3.2\. [locale_changed(locale: `String`)](#locale_changedlocale-string)<br>
&emsp;3.3\. [pseudolocalization_enabled_changed(enabled: `bool`)](#pseudolocalization_enabled_changedenabled-bool)<br>
&emsp;3.4\. [root_auto_translate_mode_changed(mode: `Node.AutoTranslateMode`)](#root_auto_translate_mode_changedmode-nodeautotranslatemode)<br>
4\. [Method Descriptions](#method-descriptions)<br>
&emsp;4.1\. [get_available_locales](#get_available_locales)<br>
&emsp;4.2\. [get_available_locales_for](#get_available_locales_for)<br>
&emsp;4.3\. [get_command_line_locale](#get_command_line_locale)<br>
&emsp;4.4\. [get_layout_direction](#get_layout_direction)<br>
&emsp;4.5\. [get_locale](#get_locale)<br>
&emsp;4.6\. [get_locale_for](#get_locale_for)<br>
&emsp;4.7\. [get_project_locale](#get_project_locale)<br>
&emsp;4.8\. [get_root_auto_translate_mode](#get_root_auto_translate_mode)<br>
&emsp;4.9\. [is_pseudolocalization_enabled](#is_pseudolocalization_enabled)<br>
&emsp;4.10\. [set_layout_direction](#set_layout_direction)<br>
&emsp;4.11\. [set_locale](#set_locale)<br>
&emsp;4.12\. [set_locale_for](#set_locale_for)<br>
&emsp;4.13\. [set_pseudolocalization_enabled](#set_pseudolocalization_enabled)<br>
&emsp;4.14\. [set_root_auto_translate_mode](#set_root_auto_translate_mode)<br>
5\. [Example](#example)<br>
6\. [Guides](#guides)
<!-- /toc -->

## Description

`LanguageSettingsServer` is the settings domain `"language"`: it stores the locale chosen by the player and related options, loads them when the game starts and applies them to [TranslationServer](https://docs.godotengine.org/en/stable/classes/class_translationserver.html) and the root window. The settings resource is a [LanguageSettings](https://docs.godotengine.org/en/stable/classes/class_languagesettings.html). The file is `user://settings/language.ini` by default; as a single record it is never stored as CSV.

The domain is applied in `SettingsServer.APPLY_PHASE_SERVERS`, after the project translations are loaded and before the main loop, the autoloads and the main scene exist, so the first text the player sees is already in the stored language. The layout direction and the auto-translate mode of the root window are pushed as soon as the root window exists, at the latest in `SettingsServer.APPLY_PHASE_SCENE`, before the main scene is loaded.

The locale is chosen in this order: the command line argument `--language` (or `-l`), then `ProjectSettings.internationalization/locale/test`, then the stored locale, then the locale of the operating system. The first two are set as a session override (see `SettingsServer.set_session_override()`) when the game starts: they are applied but never saved, and a call to `set_locale()` replaces them.

An empty locale follows the operating system. A stored locale for which no translation is loaded (for example a language removed in a game update) is replaced by `get_project_locale()` when it is applied, with a verbose message only and no error; the stored value stays, so it is used again once the translation exists. If the project has no translations at all, the locale is set as it is.

**Locale channels:** besides the language (`LanguageSettings.locale`) the player can choose a locale for the channels `"interface"`, `"audio"` and `"subtitles"` (see `TranslationServer.set_locale_for()`), for example English voices with German menus and subtitles. Each is stored as `<channel>_locale` in [LanguageSettings](https://docs.godotengine.org/en/stable/classes/class_languagesettings.html); an empty value ("same as language") follows the language. They are applied with `TranslationServer.set_locale_for()` and `TranslationServer.clear_locale_for()`. A channel locale for which no catalog of the channel is loaded (see `get_available_locales_for()`) lets the channel follow the language, with a verbose message only; the stored value stays. `--language` and the test locale make every channel follow the language for the session. Settings files written before the channels existed load as they are: the channels follow the language. Custom channels are not stored; set them with `TranslationServer.set_locale_for()`.

A change of the locale or of pseudolocalization sends `MainLoop.NOTIFICATION_TRANSLATION_CHANGED`, so auto-translated nodes update themselves. Texts that a script translated with `Object.tr()` and stored must be translated again.



**Note:** In C#, the static class `LanguageSettingsServer` only has the methods of this class. The methods of [SettingsServer](https://docs.godotengine.org/en/stable/classes/class_settingsserver.html) are called through `LanguageSettingsServer.Singleton`.

**Note:** The Web export has no command line, so `--language` has no effect there. The locale of the operating system is the browser language.

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `PackedStringArray` | [get_available_locales](#get_available_locales)() static |
| 0.2.0 | `PackedStringArray` | [get_available_locales_for](#get_available_locales_for)(channel: `StringName`) static |
| 0.1.0 | `String` | [get_command_line_locale](#get_command_line_locale)() static |
| 0.1.0 | `Window.LayoutDirection` | [get_layout_direction](#get_layout_direction)() const |
| 0.1.0 | `String` | [get_locale](#get_locale)() const |
| 0.2.0 | `String` | [get_locale_for](#get_locale_for)(channel: `StringName`) const |
| 0.1.0 | `String` | [get_project_locale](#get_project_locale)() static |
| 0.1.0 | `Node.AutoTranslateMode` | [get_root_auto_translate_mode](#get_root_auto_translate_mode)() const |
| 0.1.0 | `bool` | [is_pseudolocalization_enabled](#is_pseudolocalization_enabled)() const |
| 0.1.0 | `void` | [set_layout_direction](#set_layout_direction)(direction: `Window.LayoutDirection`) |
| 0.1.0 | `void` | [set_locale](#set_locale)(locale: `String`) |
| 0.2.0 | `void` | [set_locale_for](#set_locale_for)(channel: `StringName`, locale: `String`) |
| 0.1.0 | `void` | [set_pseudolocalization_enabled](#set_pseudolocalization_enabled)(enabled: `bool`) |
| 0.1.0 | `void` | [set_root_auto_translate_mode](#set_root_auto_translate_mode)(mode: `Node.AutoTranslateMode`) |

## Signals

### layout_direction_changed(direction: `Window.LayoutDirection`)

Emitted once when a changed `LanguageSettings.layout_direction` reached the engine: by `SettingsServer.apply()` (also at startup after the settings file is loaded, and after `SettingsServer.reset_to_defaults()` in `SettingsServer.APPLY_MODE_IMMEDIATE`), `SettingsServer.apply_with_confirmation()`, `SettingsServer.cancel_confirmation()` (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; `SettingsServer.value_changed` reports those.

Use it for layouts that are not under the root window.

### locale_changed(locale: `String`)

**Deprecated:** Use [signal TranslationServer.locale_changed], which reports the language (an empty [code]channel[/code]) and every locale channel with the locale in use..

Emitted once when a changed `LanguageSettings.locale` reached the engine: by `SettingsServer.apply()` (also at startup after the settings file is loaded, and after `SettingsServer.reset_to_defaults()` in `SettingsServer.APPLY_MODE_IMMEDIATE`), `SettingsServer.apply_with_confirmation()`, `SettingsServer.cancel_confirmation()` (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; `SettingsServer.value_changed` reports those.

An empty `locale` means the locale of the system. Use it for text that is not translated automatically, for example cached strings or a font for the language. `TranslationServer.get_locale()` returns the locale in use.

### pseudolocalization_enabled_changed(enabled: `bool`)

Emitted once when a changed `LanguageSettings.pseudolocalization_enabled` reached the engine: by `SettingsServer.apply()` (also at startup after the settings file is loaded, and after `SettingsServer.reset_to_defaults()` in `SettingsServer.APPLY_MODE_IMMEDIATE`), `SettingsServer.apply_with_confirmation()`, `SettingsServer.cancel_confirmation()` (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; `SettingsServer.value_changed` reports those.

### root_auto_translate_mode_changed(mode: `Node.AutoTranslateMode`)

Emitted once when a changed `LanguageSettings.root_auto_translate_mode` reached the engine: by `SettingsServer.apply()` (also at startup after the settings file is loaded, and after `SettingsServer.reset_to_defaults()` in `SettingsServer.APPLY_MODE_IMMEDIATE`), `SettingsServer.apply_with_confirmation()`, `SettingsServer.cancel_confirmation()` (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; `SettingsServer.value_changed` reports those.

## Method Descriptions

### get_available_locales
`PackedStringArray` **get_available_locales**() static

Returns the locales of the localization catalogs (see `LocalizationServer.get_available_locales()`) and of the loaded translations (see `TranslationServer.get_loaded_locales()`), sorted and without duplicates. Use `TranslationServer.get_locale_name()` for the names shown in a menu.

### get_available_locales_for
`PackedStringArray` **get_available_locales_for**(channel: `StringName`) static

Returns the locales a player can choose for the locale `channel`, sorted: the locales of the catalogs with keys of the channel (see `LocalizationServer.get_available_locales_for()`), for `"interface"` also those of the loaded translations. If no catalog has keys of the channel, for example no voice catalog for `"audio"`, returns `get_available_locales()`. An empty `channel` returns `get_available_locales()`.

**GDScript**
```gdscript
func fill_channel_list(list: OptionButton, channel: StringName):
	list.clear()
	list.add_item("Same as language")
	list.set_item_metadata(0, "")
	for locale in LanguageSettingsServer.get_available_locales_for(channel):
		list.add_item(TranslationServer.get_locale_name(locale))
		list.set_item_metadata(list.item_count - 1, locale)
		if locale == LanguageSettingsServer.get_locale_for(channel):
			list.select(list.item_count - 1)
	list.item_selected.connect(func(index): LanguageSettingsServer.set_locale_for(channel, list.get_item_metadata(index)))
```

**C#**
```csharp
private static void FillChannelList(OptionButton list, StringName channel)
{
    list.Clear();
    list.AddItem("Same as language");
    list.SetItemMetadata(0, "");
    foreach (string locale in LanguageSettingsServer.GetAvailableLocalesFor(channel))
    {
        list.AddItem(TranslationServer.GetLocaleName(locale));
        list.SetItemMetadata(list.ItemCount - 1, locale);
        if (locale == LanguageSettingsServer.GetLocaleFor(channel))
        {
            list.Select(list.ItemCount - 1);
        }
    }
    list.ItemSelected += index => LanguageSettingsServer.SetLocaleFor(channel, list.GetItemMetadata((int)index).AsString());
}
```

### get_command_line_locale
`String` **get_command_line_locale**() static

Returns the locale passed with the command line argument `--language` or `-l`, or an empty string.

### get_layout_direction
`Window.LayoutDirection` **get_layout_direction**() const

Returns the pending layout direction of the root window.

### get_locale
`String` **get_locale**() const

Returns the pending locale chosen by the player, or an empty string if the game follows the operating system. The locale that is active now is `TranslationServer.get_locale()`; it differs while a session override is set or when no translation is loaded for the stored locale.

### get_locale_for
`String` **get_locale_for**(channel: `StringName`) const

Returns the pending locale stored for the locale `channel` (`"interface"`, `"audio"` or `"subtitles"`), or an empty string if the channel is the same as the language. An empty `channel` returns `get_locale()`. The locale that is active now is `TranslationServer.get_locale_for()`.

### get_project_locale
`String` **get_project_locale**() static

Returns the locale used for an empty `LanguageSettings.locale`: `ProjectSettings.internationalization/locale/test` if it is set, otherwise the locale of the operating system (`OS.get_locale()`).

### get_root_auto_translate_mode
`Node.AutoTranslateMode` **get_root_auto_translate_mode**() const

Returns the pending auto-translate mode of the root window.

### is_pseudolocalization_enabled
`bool` **is_pseudolocalization_enabled**() const

Returns `true` if pseudolocalization is enabled in the pending settings.

### set_layout_direction
`void` **set_layout_direction**(direction: `Window.LayoutDirection`)

Sets the layout direction of the root window (see `Window.set_layout_direction()`). `Window.LAYOUT_DIRECTION_INHERITED` follows `ProjectSettings.internationalization/rendering/root_node_layout_direction`.

### set_locale
`void` **set_locale**(locale: `String`)

Sets the locale, for example `"fr"` or `"pt-BR"`. The locale is standardized (see `TranslationServer.standardize_locale()`), so `"pt-BR"` is stored as `"pt_BR"`. An empty string follows the operating system. Replaces a session override from the command line or the test locale.

### set_locale_for
`void` **set_locale_for**(channel: `StringName`, locale: `String`)

Sets the locale of the locale `channel`: `"interface"`, `"audio"` or `"subtitles"` (`LanguageSettings.interface_locale`, `LanguageSettings.audio_locale`, `LanguageSettings.subtitles_locale`). The locale is standardized; an empty string makes the channel the same as the language. An empty `channel` is the same as `set_locale()`. Other channels are refused with an error. `SettingsServer.value_changed` reports the stored value, `TranslationServer.locale_changed` the locale in use.

### set_pseudolocalization_enabled
`void` **set_pseudolocalization_enabled**(enabled: `bool`)

Enables or disables pseudolocalization (`TranslationServer.pseudolocalization_enabled`).

### set_root_auto_translate_mode
`void` **set_root_auto_translate_mode**(mode: `Node.AutoTranslateMode`)

Sets the auto-translate mode of the root window (`Node.auto_translate_mode`). With `Node.AUTO_TRANSLATE_MODE_DISABLED`, nodes that inherit the mode show their texts untranslated.

## Example
**GDScript**

```gdscript
func _ready():
	var language_list = $LanguageList
	language_list.add_item("System language")
	language_list.set_item_metadata(0, "")
	for locale in LanguageSettingsServer.get_available_locales():
		language_list.add_item(TranslationServer.get_locale_name(locale))
		language_list.set_item_metadata(language_list.item_count - 1, locale)
		if locale == LanguageSettingsServer.get_locale():
			language_list.select(language_list.item_count - 1)

func _on_language_list_item_selected(index):
	LanguageSettingsServer.set_locale($LanguageList.get_item_metadata(index))
```

**C#**

```csharp
public override void _Ready()
{
    var languageList = GetNode<OptionButton>("LanguageList");
    languageList.AddItem("System language");
    languageList.SetItemMetadata(0, "");
    foreach (string locale in LanguageSettingsServer.GetAvailableLocales())
    {
        languageList.AddItem(TranslationServer.GetLocaleName(locale));
        languageList.SetItemMetadata(languageList.ItemCount - 1, locale);
        if (locale == LanguageSettingsServer.GetLocale())
        {
            languageList.Select(languageList.ItemCount - 1);
        }
    }
}

private void OnLanguageListItemSelected(long index)
{
    var languageList = GetNode<OptionButton>("LanguageList");
    LanguageSettingsServer.SetLocale(languageList.GetItemMetadata((int)index).AsString());
}
```

**C++ (GDExtension)**

```cpp
#include <godot_cpp/classes/language_settings_server.hpp>

LanguageSettingsServer *language = LanguageSettingsServer::get_singleton();
PackedStringArray locales = LanguageSettingsServer::get_available_locales();
if (locales.has("fr")) {
	language->set_locale("fr");
}
```

## Guides

- [Guide: Language-Settings](Language-Settings)
- [Guide: Settings-Servers](Settings-Servers)
- [Locale Channels](Locale-Channels)
- [Locale Option Button](Locale-Option-Button)

