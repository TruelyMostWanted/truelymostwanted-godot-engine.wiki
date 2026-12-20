# LocaleOptionButton

> [!IMPORTANT]
> **CREATED IN:** [0.2.2](Whats-New-0.2.2)<br>
> **LAST UPDATED IN:** [0.2.2](Whats-New-0.2.2)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#414](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/414)

**Inherits:** [OptionButton](https://docs.godotengine.org/en/stable/classes/class_optionbutton.html) < [Button](https://docs.godotengine.org/en/stable/classes/class_button.html) < [BaseButton](https://docs.godotengine.org/en/stable/classes/class_basebutton.html) < [Control](https://docs.godotengine.org/en/stable/classes/class_control.html) < [CanvasItem](https://docs.godotengine.org/en/stable/classes/class_canvasitem.html) < [Node](Class-Node) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A language menu that lists the locales of the project under their native names.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Signals](#signals)<br>
&emsp;4.1\. [locale_selected(locale: `String`)](#locale_selectedlocale-string)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [auto_translate_mode](#auto_translate_mode)<br>
&emsp;5.2\. [include_fallback](#include_fallback)<br>
&emsp;5.3\. [show_native_names](#show_native_names)<br>
&emsp;5.4\. [show_region](#show_region)<br>
&emsp;5.5\. [target](#target)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [get_locales](#get_locales)<br>
&emsp;6.2\. [get_native_name](#get_native_name)<br>
&emsp;6.3\. [get_selected_locale](#get_selected_locale)<br>
&emsp;6.4\. [refresh](#refresh)<br>
&emsp;6.5\. [select_locale](#select_locale)<br>
7\. [Example](#example)<br>
8\. [Guides](#guides)
<!-- /toc -->

## Description

`LocaleOptionButton` is an [OptionButton](https://docs.godotengine.org/en/stable/classes/class_optionbutton.html) that fills itself with the locales a player can choose: the locales of the localization catalogs and of the loaded translations ([`LanguageSettingsServer.get_available_locales_for()`](Class-LanguageSettingsServer#get_available_locales_for) for the `target` channel). It is built from what is loaded, not from the file system, so it works the same on every platform including the Web.

Selecting an entry sets the locale of the `target` locale channel (see `TranslationServer.set_locale_for()`): an empty target is the language of the game, `interface`, `audio` and `subtitles` are stored by [LanguageSettingsServer](Class-LanguageSettingsServer) (the choice is saved and applied again on the next start), a custom channel is set directly with `TranslationServer.set_locale_for()`. The selected entry follows `TranslationServer.locale_changed`, also when the locale is changed from code or by another `LocaleOptionButton`.

Names are shown in their own language (`Deutsch`, `Français`, `日本語`); languages without an entry use the English name of the engine. Locales of the same language, for example `de_DE` and `de_AT`, get their country added.

**Note:** In the editor the list stays empty, because its items would be saved into the scene and a selection must not change the language of the editor.

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.2.2 | `Node.AutoTranslateMode` | [auto_translate_mode](#auto_translate_mode) | `2` |
| 0.2.2 | `bool` | [include_fallback](#include_fallback) | `false` |
| 0.2.2 | `bool` | [show_native_names](#show_native_names) | `true` |
| 0.2.2 | `bool` | [show_region](#show_region) | `false` |
| 0.2.2 | `StringName` | [target](#target) | `&""` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.2.2 | `PackedStringArray` | [get_locales](#get_locales)() const |
| 0.2.2 | `String` | [get_native_name](#get_native_name)(locale: `String`, include_region: `bool` = `false`) static |
| 0.2.2 | `String` | [get_selected_locale](#get_selected_locale)() const |
| 0.2.2 | `void` | [refresh](#refresh)() |
| 0.2.2 | `void` | [select_locale](#select_locale)(locale: `String`) |

## Signals

### locale_selected(locale: `String`)

Emitted when the player selects an entry, after the locale of the `target` was set. Not emitted if the settings refused the locale.

## Property Descriptions

### auto_translate_mode
`Node.AutoTranslateMode` **auto_translate_mode** = `2`
- `void set_auto_translate_mode(value: Node.AutoTranslateMode)`
- `Node.AutoTranslateMode get_auto_translate_mode()`

### include_fallback
`bool` **include_fallback** = `false`
- `void set_include_fallback(value: bool)`
- `bool is_including_fallback()`

If `true`, the fallback locale (`TranslationServer.get_fallback_locale()`) is listed even if no catalog or translation has it.

### show_native_names
`bool` **show_native_names** = `true`
- `void set_show_native_names(value: bool)`
- `bool is_showing_native_names()`

If `true`, entries show the name of the locale in its own language (see `get_native_name()`). If `false`, they show the English name of the engine (`TranslationServer.get_locale_name()`).

### show_region
`bool` **show_region** = `false`
- `void set_show_region(value: bool)`
- `bool is_showing_region()`

If `true`, the country is added to every name. Locales of the same language always get it.

### target
`StringName` **target** = `&""`
- `void set_target(value: StringName)`
- `StringName get_target()`

The locale channel this menu sets: empty for the language of the game, `interface`, `audio`, `subtitles` or a custom channel (see `TranslationServer.set_locale_for()`). The list contains the locales that have texts of the channel (see [`LanguageSettingsServer.get_available_locales_for()`](Class-LanguageSettingsServer#get_available_locales_for)).

## Method Descriptions

### get_locales
`PackedStringArray` **get_locales**() const

Returns the locales of the entries, in the order of the list.

### get_native_name
`String` **get_native_name**(locale: `String`, include_region: `bool` = `false`) static

Returns the name of `locale` in its own language, for example `Deutsch` for `de_AT` or `Português (Brasil)` for `pt_BR`. If the language is not known, returns `TranslationServer.get_locale_name()`. With `include_region`, the English name of the country is added (`Deutsch (Austria)`), except for names that contain it already.

### get_selected_locale
`String` **get_selected_locale**() const

Returns the locale of the selected entry, or an empty string if no entry is selected.

### refresh
`void` **refresh**()

Builds the list again from the current locales of the project and selects the entry of the active locale. Call it after adding catalogs or translations while the button is in the scene tree; it runs by itself when the button enters the tree and when a property that changes the list is set. Does nothing in the editor.

### select_locale
`void` **select_locale**(locale: `String`)

Selects the entry of `locale`, or of the closest locale in the list, without changing the language. Selects nothing if no entry matches.

## Example

**GDScript**
```gdscript
var menu = LocaleOptionButton.new()
menu.target = &"subtitles"
menu.locale_selected.connect(func(locale): print("Subtitles: ", locale))
add_child(menu)
```

**C#**
```csharp
var menu = new LocaleOptionButton();
menu.Target = "subtitles";
menu.LocaleSelected += (locale) => GD.Print("Subtitles: ", locale);
AddChild(menu);
```

## Guides

- [Locale Option Button](Locale-Option-Button)
