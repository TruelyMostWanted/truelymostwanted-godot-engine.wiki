# LanguageSettings

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Settings resource of [LanguageSettingsServer](Class-LanguageSettingsServer): locale, pseudolocalization, layout direction and auto-translate mode.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [layout_direction](#layout_direction)<br>
&emsp;5.2\. [locale](#locale)<br>
&emsp;5.3\. [pseudolocalization_enabled](#pseudolocalization_enabled)<br>
&emsp;5.4\. [root_auto_translate_mode](#root_auto_translate_mode)
<!-- /toc -->

## Description

The data of the settings domain `"language"`. `LanguageSettingsServer` keeps three copies of it (defaults, applied and pending values, see `SettingsServer.get_settings()`) and stores it in `user://settings/language.ini`. Change the values through `LanguageSettingsServer.set_locale()` or `SettingsServer.set_value()`, not on the resource, so that they are validated and applied.

It can also be used as the project defaults of the domain: save a `LanguageSettings` as a `.tres` file and name it in the project setting `settings/defaults/language`.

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

## Tutorials

- [Guide: Language-Settings](Language-Settings)

## Properties

| Type | Name | Default |
|---|---|---|
| `int` (`Window.LayoutDirection`) | [layout_direction](#layout_direction) | `0` |
| `String` | [locale](#locale) | `""` |
| `bool` | [pseudolocalization_enabled](#pseudolocalization_enabled) | `false` |
| `int` (`Node.AutoTranslateMode`) | [root_auto_translate_mode](#root_auto_translate_mode) | `1` |

## Methods

None besides the property accessors.

## Property Descriptions

### layout_direction
`int` **layout_direction** = `0`
- `void set_layout_direction(value: int)`
- `int get_layout_direction()`

The layout direction of the root window, one of the values of `Window.LayoutDirection`. `Window.LAYOUT_DIRECTION_INHERITED` follows the project setting `internationalization/rendering/root_node_layout_direction`.

### locale
`String` **locale** = `""`
- `void set_locale(value: String)`
- `String get_locale()`

The locale chosen by the player, for example `"fr"` or `"pt_BR"`. An empty string follows the locale of the operating system (see `OS.get_locale()`), or `internationalization/locale/test` if it is set. Leading and trailing spaces are removed.

### pseudolocalization_enabled
`bool` **pseudolocalization_enabled** = `false`
- `void set_pseudolocalization_enabled(value: bool)`
- `bool is_pseudolocalization_enabled()`

If `true`, `TranslationServer` pseudolocalizes the texts (see `TranslationServer.pseudolocalization_enabled`). Useful for testing and for players who help with translations.

### root_auto_translate_mode
`int` **root_auto_translate_mode** = `1`
- `void set_root_auto_translate_mode(value: int)`
- `int get_root_auto_translate_mode()`

The auto-translate mode of the root window, one of the values of `Node.AutoTranslateMode`. Its default comes from the project setting `internationalization/rendering/root_node_auto_translate`.
