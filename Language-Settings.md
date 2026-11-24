# Language settings

`LanguageSettingsServer` (domain `language`) is a ready-made settings domain on the base of [Settings-Servers](Settings-Servers). It covers the language of the game: the locale (or "follow the operating system"), pseudolocalization, the layout direction and the auto-translate mode of the root window. It applies to `TranslationServer` and the root window in `APPLY_PHASE_SERVERS`, after the project translations are loaded and `--language` is read, before the autoloads and the main scene exist.

<!-- toc -->
**Contents**

1\. [Quick start](#quick-start)<br>
2\. [Values](#values)<br>
3\. [Methods worth knowing](#methods-worth-knowing)<br>
4\. [Signals](#signals)<br>
5\. [Storage](#storage)<br>
6\. [Notes](#notes)<br>
7\. [UI binding](#ui-binding)
<!-- /toc -->

## Quick start

Read, change, apply and save through the server. In C#, the methods of `SettingsServer` (`apply()`, `save()`, `apply_mode`) go through `Singleton`.

**GDScript**
```gdscript
LanguageSettingsServer.apply_mode = SettingsServer.APPLY_MODE_MANUAL  # optional, default applies at once
print(LanguageSettingsServer.get_available_locales())                 # read
print(LanguageSettingsServer.get_locale())                            # "" = follow the OS
LanguageSettingsServer.set_locale("fr")                               # change (pending)
LanguageSettingsServer.set_pseudolocalization_enabled(false)
LanguageSettingsServer.apply()                                        # push to TranslationServer
LanguageSettingsServer.save()                                         # write now (autosave does it too)
```

**C#**
```csharp
LanguageSettingsServer.Singleton.ApplyMode = SettingsServer.ApplyModeEnum.Manual;
GD.Print(string.Join(", ", LanguageSettingsServer.GetAvailableLocales()));
GD.Print(LanguageSettingsServer.GetLocale());
LanguageSettingsServer.SetLocale("fr");
LanguageSettingsServer.SetPseudolocalizationEnabled(false);
LanguageSettingsServer.Singleton.Apply();
LanguageSettingsServer.Singleton.Save();
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/language_settings_server.hpp>
using namespace godot;

LanguageSettingsServer *language = LanguageSettingsServer::get_singleton();
language->set_apply_mode(SettingsServer::APPLY_MODE_MANUAL);
PackedStringArray locales = language->get_available_locales();
language->set_locale("fr");
language->set_pseudolocalization_enabled(false);
language->apply();
language->save();
```

## Values

One record, `LanguageSettings`.

| Name | Type | Default | Applied to | Restart | Unsupported on |
|---|---|---|---|---|---|
| `locale` | `String` | `""` (follow the OS) | `TranslationServer.set_locale()` | no | - |
| `pseudolocalization_enabled` | `bool` | `false` | `TranslationServer.pseudolocalization_enabled` | no | - |
| `layout_direction` | `Window.LayoutDirection` | `0` (inherited) | `Window.layout_direction` of the root window | no | - |
| `root_auto_translate_mode` | `Node.AutoTranslateMode` | `1` (always) | `Node.auto_translate_mode` of the root window | no | - |

Strongest first: `--language` / `-l`, `internationalization/locale/test`, the stored locale, the operating system (empty locale). The first two are session overrides: applied, never saved. A stored locale without a loaded translation is not an error: `get_project_locale()` is used and the stored value stays.

## Methods worth knowing

| Method | Use |
|---|---|
| `get_locale()`, `set_locale()` | the player's locale (`"fr"`, `"pt-BR"`); empty follows the OS |
| `get_available_locales()` | locales of the loaded translations, sorted |
| `get_project_locale()`, `get_command_line_locale()` | what an empty locale resolves to, and the `--language` value |
| `is_pseudolocalization_enabled()`, `set_pseudolocalization_enabled()` | pseudolocalization for testing |
| `get/set_layout_direction()`, `get/set_root_auto_translate_mode()` | root window layout and translation mode |
| `is_value_supported(name)`, `apply()`, `revert()`, `reset_to_defaults()`, `reset_value()`, `save()` | from `SettingsServer`; in C# through `Singleton` |


## Signals

The signals of `SettingsServer`; the domain adds none.

| Signal | When it fires | Typical use |
|---|---|---|
| `value_changed(name, value)` | a pending value changed (in manual mode before it is applied) | update the control of that value |
| `applied(names)` | values were pushed to the engine, also when a canceled confirmation restores the old ones | refresh dependent UI |
| `reset()` | after `reset_to_defaults()` | reload all controls |
| `loaded()` | `load()` finished, also without a file | fill the menu at startup |
| `saved()` | `save()` wrote the file | show a "saved" hint |
| `read_from_engine_finished()` | `read_from_engine()` finished | resync the menu with the engine |
| `restart_required(names)` | a restart-flagged value differs from the one the engine started with | show a restart hint |
| `confirmation_requested(timeout_sec)`, `confirmation_finished(kept)` | `apply_with_confirmation()` started or ended | countdown dialog with keep and revert |


## Storage

| | |
|---|---|
| File | `user://settings/language.ini` |
| Format | one record: INI (default), JSON, XML or TOML, never CSV |
| Project defaults | `settings/defaults/language` (`LanguageSettings` `.tres`) |
| Related project settings | `internationalization/locale/test` (session override), `internationalization/locale/translations`, `internationalization/rendering/root_node_layout_direction` |

Only values that differ from the defaults are written. After `set_locale("fr")`, `set_layout_direction(Window.LAYOUT_DIRECTION_LTR)` and `save()`, `language.ini` contains exactly:

```ini
[root]
$type=LanguageSettings
$format_version=1
locale=fr
layout_direction=Left-to-Right
metadata/settings_version=1
```

<!-- storage: per-domain path pending #15 -->

Other project settings: `settings/storage/format` (INI by default), `settings/storage/autosave` (default `true`, saves at the end of the frame after a change). All settings of the base: [Settings-Servers](Settings-Servers#project-settings).

## Notes

- Platforms: the empty locale follows the system UI language on Windows, macOS, Android and iOS, `LANG`/`LC_*` on Linux and `navigator.language` on the Web (saved to IndexedDB). `--language` needs a command line: not on the Web, on Android and iOS only if the launcher passes arguments.
- Not covered: the translations themselves, the number locale (`TranslationServer.format_number()`), UI controls. Texts that scripts stored after `tr()` are not updated by a locale change.

## UI binding

A locale menu is an `OptionButton` filled from `get_available_locales()` that calls `set_locale()`. Menus with Apply and Cancel, confirmation dialogs and option lists: [Settings-Servers](Settings-Servers#apply-modes-and-the-options-menu).

Classes: [LanguageSettingsServer](Class-LanguageSettingsServer), [LanguageSettings](Class-LanguageSettings), [SettingsServer](Class-SettingsServer).
Issue: #17
