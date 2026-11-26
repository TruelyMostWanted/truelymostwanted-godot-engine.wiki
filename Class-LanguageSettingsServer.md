# LanguageSettingsServer

**Inherits:** [SettingsServer](Class-SettingsServer) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Settings server for the language: locale, pseudolocalization, layout direction and auto-translate mode.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Methods](#methods)<br>
4\. [Signals](#signals)<br>
&emsp;4.1\. [layout_direction_changed(direction: `Window.LayoutDirection`)](#layout_direction_changeddirection-windowlayoutdirection)<br>
&emsp;4.2\. [locale_changed(locale: `String`)](#locale_changedlocale-string)<br>
&emsp;4.3\. [pseudolocalization_enabled_changed(enabled: `bool`)](#pseudolocalization_enabled_changedenabled-bool)<br>
&emsp;4.4\. [root_auto_translate_mode_changed(mode: `Node.AutoTranslateMode`)](#root_auto_translate_mode_changedmode-nodeautotranslatemode)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [get_available_locales](#get_available_locales)<br>
&emsp;5.2\. [get_command_line_locale](#get_command_line_locale)<br>
&emsp;5.3\. [get_layout_direction](#get_layout_direction)<br>
&emsp;5.4\. [get_locale](#get_locale)<br>
&emsp;5.5\. [get_project_locale](#get_project_locale)<br>
&emsp;5.6\. [get_root_auto_translate_mode](#get_root_auto_translate_mode)<br>
&emsp;5.7\. [is_pseudolocalization_enabled](#is_pseudolocalization_enabled)<br>
&emsp;5.8\. [set_layout_direction](#set_layout_direction)<br>
&emsp;5.9\. [set_locale](#set_locale)<br>
&emsp;5.10\. [set_pseudolocalization_enabled](#set_pseudolocalization_enabled)<br>
&emsp;5.11\. [set_root_auto_translate_mode](#set_root_auto_translate_mode)
<!-- /toc -->

## Description

`LanguageSettingsServer` is the settings domain `"language"`: it stores the locale chosen by the player and related options, loads them when the game starts and applies them to [TranslationServer](https://docs.godotengine.org/en/stable/classes/class_translationserver.html) and the root window. The settings resource is a [LanguageSettings](Class-LanguageSettings). The file is `user://settings/language.ini` by default; as a single record it is never stored as CSV.

The domain is applied in `SettingsServer.APPLY_PHASE_SERVERS`, after the project translations are loaded and before the main loop, the autoloads and the main scene exist, so the first text the player sees is already in the stored language. The layout direction and the auto-translate mode of the root window are pushed as soon as the root window exists, at the latest in `SettingsServer.APPLY_PHASE_SCENE`, before the main scene is loaded.

The locale is chosen in this order: the command line argument `--language` (or `-l`), then `ProjectSettings.internationalization/locale/test`, then the stored locale, then the locale of the operating system. The first two are set as a session override (see [`SettingsServer.set_session_override()`](Class-SettingsServer#set_session_override)) when the game starts: they are applied but never saved, and a call to `set_locale()` replaces them.

An empty locale follows the operating system. A stored locale for which no translation is loaded (for example a language removed in a game update) is replaced by `get_project_locale()` when it is applied, with a verbose message only and no error; the stored value stays, so it is used again once the translation exists. If the project has no translations at all, the locale is set as it is.

A change of the locale or of pseudolocalization sends `MainLoop.NOTIFICATION_TRANSLATION_CHANGED`, so auto-translated nodes update themselves. Texts that a script translated with `Object.tr()` and stored must be translated again.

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

**Note:** In C#, the static class `LanguageSettingsServer` only has the methods of this class. The methods of [SettingsServer](Class-SettingsServer) are called through `LanguageSettingsServer.Singleton`.

**Note:** The Web export has no command line, so `--language` has no effect there. The locale of the operating system is the browser language.

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/language_settings_server.hpp>

LanguageSettingsServer *language = LanguageSettingsServer::get_singleton();
PackedStringArray locales = LanguageSettingsServer::get_available_locales();
if (locales.has("fr")) {
	language->set_locale("fr");
}
```

## Tutorials

- [Guide: Language-Settings](Language-Settings)
- [Guide: Settings-Servers](Settings-Servers)

## Methods

| Return | Signature |
|---|---|
| `PackedStringArray` | [get_available_locales](#get_available_locales)() static |
| `String` | [get_command_line_locale](#get_command_line_locale)() static |
| `Window.LayoutDirection` | [get_layout_direction](#get_layout_direction)() const |
| `String` | [get_locale](#get_locale)() const |
| `String` | [get_project_locale](#get_project_locale)() static |
| `Node.AutoTranslateMode` | [get_root_auto_translate_mode](#get_root_auto_translate_mode)() const |
| `bool` | [is_pseudolocalization_enabled](#is_pseudolocalization_enabled)() const |
| `void` | [set_layout_direction](#set_layout_direction)(direction: `Window.LayoutDirection`) |
| `void` | [set_locale](#set_locale)(locale: `String`) |
| `void` | [set_pseudolocalization_enabled](#set_pseudolocalization_enabled)(enabled: `bool`) |
| `void` | [set_root_auto_translate_mode](#set_root_auto_translate_mode)(mode: `Node.AutoTranslateMode`) |

## Signals

### layout_direction_changed(direction: `Window.LayoutDirection`)

Emitted once when a changed [`LanguageSettings.layout_direction`](Class-LanguageSettings#layout_direction) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changed) reports those.

Use it for layouts that are not under the root window.

### locale_changed(locale: `String`)

Emitted once when a changed [`LanguageSettings.locale`](Class-LanguageSettings#locale) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changed) reports those.

An empty `locale` means the locale of the system. Use it for text that is not translated automatically, for example cached strings or a font for the language. `TranslationServer.get_locale()` returns the locale in use.

### pseudolocalization_enabled_changed(enabled: `bool`)

Emitted once when a changed [`LanguageSettings.pseudolocalization_enabled`](Class-LanguageSettings#pseudolocalization_enabled) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changed) reports those.

### root_auto_translate_mode_changed(mode: `Node.AutoTranslateMode`)

Emitted once when a changed [`LanguageSettings.root_auto_translate_mode`](Class-LanguageSettings#root_auto_translate_mode) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changed) reports those.

## Method Descriptions

### get_available_locales
`PackedStringArray` **get_available_locales**() static

Returns the locales of the loaded translations (see `TranslationServer.get_loaded_locales()`), sorted and without duplicates. Use `TranslationServer.get_locale_name()` for the names shown in a menu.

### get_command_line_locale
`String` **get_command_line_locale**() static

Returns the locale passed with the command line argument `--language` or `-l`, or an empty string.

### get_layout_direction
`Window.LayoutDirection` **get_layout_direction**() const

Returns the pending layout direction of the root window.

### get_locale
`String` **get_locale**() const

Returns the pending locale chosen by the player, or an empty string if the game follows the operating system. The locale that is active now is `TranslationServer.get_locale()`; it differs while a session override is set or when no translation is loaded for the stored locale.

### get_project_locale
`String` **get_project_locale**() static

Returns the locale used for an empty [`LanguageSettings.locale`](Class-LanguageSettings#locale): `ProjectSettings.internationalization/locale/test` if it is set, otherwise the locale of the operating system ([`OS.get_locale()`](Class-OS#get_locale)).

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

### set_pseudolocalization_enabled
`void` **set_pseudolocalization_enabled**(enabled: `bool`)

Enables or disables pseudolocalization (`TranslationServer.pseudolocalization_enabled`).

### set_root_auto_translate_mode
`void` **set_root_auto_translate_mode**(mode: `Node.AutoTranslateMode`)

Sets the auto-translate mode of the root window ([`Node.auto_translate_mode`](Class-Node#auto_translate_mode)). With `Node.AUTO_TRANSLATE_MODE_DISABLED`, nodes that inherit the mode show their texts untranslated.
