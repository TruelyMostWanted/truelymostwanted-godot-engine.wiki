# Language settings

`LanguageSettingsServer` (domain `language`) is a ready-made settings domain on the base of [Settings-Servers](Settings-Servers). It is an engine singleton, started automatically. It loads `user://settings/language.ini` and applies it to `TranslationServer` and the root window before the autoloads and the main scene exist, so the first text the player sees is already in the chosen language. A change is applied at once and saved at the end of the frame (autosave).

| Setting | Engine target |
|---|---|
| `locale` (`""` = follow the OS) | `TranslationServer.set_locale()` |
| `pseudolocalization_enabled` | `TranslationServer.pseudolocalization_enabled` |
| `layout_direction` | `Window.layout_direction` of the root window |
| `root_auto_translate_mode` | `Node.auto_translate_mode` of the root window |

<!-- toc -->
**Contents**

1\. [Quick start](#quick-start)<br>
2\. [Which locale wins](#which-locale-wins)<br>
3\. [Pseudolocalization, layout direction](#pseudolocalization-layout-direction)<br>
4\. [Behavior](#behavior)<br>
&emsp;4.1\. [Storage](#storage)<br>
&emsp;4.2\. [Project settings](#project-settings)<br>
5\. [Platforms](#platforms)<br>
6\. [Limitations](#limitations)
<!-- /toc -->

## Quick start

`get_available_locales()` lists the locales of the loaded translations, sorted. An empty locale means "follow the system".

**GDScript**
```gdscript
extends OptionButton


func _ready():
	add_item("System language")
	set_item_metadata(0, "")
	for locale in LanguageSettingsServer.get_available_locales():
		add_item(TranslationServer.get_locale_name(locale))
		set_item_metadata(item_count - 1, locale)
		if locale == LanguageSettingsServer.get_locale():
			select(item_count - 1)
	item_selected.connect(func(index): LanguageSettingsServer.set_locale(get_item_metadata(index)))
```

**C#**
```csharp
using Godot;

public partial class LanguageMenu : OptionButton
{
    public override void _Ready()
    {
        AddItem("System language");
        SetItemMetadata(0, "");
        foreach (string locale in LanguageSettingsServer.GetAvailableLocales())
        {
            AddItem(TranslationServer.GetLocaleName(locale));
            SetItemMetadata(ItemCount - 1, locale);
            if (locale == LanguageSettingsServer.GetLocale())
            {
                Select(ItemCount - 1);
            }
        }
        ItemSelected += index => LanguageSettingsServer.SetLocale(GetItemMetadata((int)index).AsString());
    }
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/language_settings_server.hpp>
#include <godot_cpp/classes/translation_server.hpp>

using namespace godot;

void LanguageMenu::_ready() {
	PackedStringArray locales = LanguageSettingsServer::get_available_locales();
	for (const String &locale : locales) {
		add_item(TranslationServer::get_singleton()->get_locale_name(locale));
		set_item_metadata(get_item_count() - 1, locale);
	}
}

void LanguageMenu::on_item_selected(int p_index) {
	LanguageSettingsServer::get_singleton()->set_locale(get_item_metadata(p_index));
}
```

The locale is standardized when set (`"pt-BR"` is stored as `"pt_BR"`). Auto-translated nodes update themselves (`NOTIFICATION_TRANSLATION_CHANGED`); texts that a script translated with `tr()` and stored must be translated again.

Project translations must be binary (`.translation`, or `.po`/`.csv` imported to it). Text `.tres` translations cannot load at startup, before the scene types exist.

## Which locale wins

From the strongest to the weakest:

1. Command line `--language <locale>` (or `-l`), for example `godot --language de`.
2. Project setting `internationalization/locale/test`.
3. The stored locale of the player.
4. The locale of the operating system (empty stored locale).

The first two are session overrides (`SettingsServer.set_session_override()`): applied, **never saved**, so a file written during such a run keeps the player's own choice. `set_locale()` at runtime replaces the override. `get_command_line_locale()` returns the argument, `get_project_locale()` the locale used for an empty setting. `--language` is used as it is, also for a locale without translation.

A stored locale without a loaded translation (for example after a game update removed a language) is not an error: the project locale is used instead and only a verbose message is printed. The stored value stays in the file. `get_locale()` returns the stored value, `TranslationServer.get_locale()` the active one. A project without any translations sets the locale as it is.

## Pseudolocalization, layout direction

**GDScript**
```gdscript
LanguageSettingsServer.set_pseudolocalization_enabled(true)
LanguageSettingsServer.set_layout_direction(Window.LAYOUT_DIRECTION_RTL)
LanguageSettingsServer.set_root_auto_translate_mode(Node.AUTO_TRANSLATE_MODE_DISABLED)
```

**C#**
```csharp
LanguageSettingsServer.SetPseudolocalizationEnabled(true);
LanguageSettingsServer.SetLayoutDirection(Window.LayoutDirectionEnum.Rtl);
LanguageSettingsServer.SetRootAutoTranslateMode(Node.AutoTranslateModeEnum.Disabled);
```

**C++ (GDExtension)**
```cpp
LanguageSettingsServer *language = LanguageSettingsServer::get_singleton();
language->set_pseudolocalization_enabled(true);
language->set_layout_direction(Window::LAYOUT_DIRECTION_RTL);
language->set_root_auto_translate_mode(Node::AUTO_TRANSLATE_MODE_DISABLED);
```

The layout direction and auto-translate mode belong to the root window, which does not exist yet at startup: the server keeps them and pushes them before the main scene is loaded (`APPLY_PHASE_SCENE`). `LAYOUT_DIRECTION_INHERITED` (default) follows `internationalization/rendering/root_node_layout_direction`; `LAYOUT_DIRECTION_APPLICATION_LOCALE` follows the active locale.

## Behavior

- **When applied:** `APPLY_PHASE_SERVERS`, at the end of `Main::setup2()`, after the project translations are loaded and `--language` is read, before the main loop, autoloads and main scene. No node receives a notification at that point.
- In `APPLY_MODE_MANUAL` changes stay pending until `apply()`; `revert()` discards them. In C# call them through `LanguageSettingsServer.Singleton`.

### Storage

Single record, INI or JSON, never CSV. Only values that differ from the defaults are written. After `set_value(&"locale", "fr")`, `set_value(&"layout_direction", 2)` and `save()`, `user://settings/language.ini` contains exactly:

```ini
[root]
$type=LanguageSettings
$format_version=1
locale=fr
layout_direction=Left-to-Right
metadata/settings_version=1
```

### Project settings

| Setting | Default | Meaning |
|---|---|---|
| `internationalization/locale/test` | `""` | Test locale; session override, never saved. |
| `internationalization/locale/translations` | (none) | The translations; the locales of `get_available_locales()`. |
| `internationalization/rendering/root_node_layout_direction` | `0` | Layout direction while the root window inherits. |
| `settings/storage/format` | `FORMAT_INI` | `ResourceTextSerializer.Format` (INI, JSON, XML, TOML). |
| `settings/storage/autosave` | `true` | Save at the end of the frame after a change. |
| `settings/defaults/language` | (none) | A `.tres` with project defaults (`LanguageSettings`). |

All settings of the base: [Settings-Servers](Settings-Servers#project-settings).

## Platforms

| Platform | Locale of an empty setting | `--language` |
|---|---|---|
| Windows | system UI language | yes |
| Linux | `LANG`/`LC_*` | yes |
| macOS | system language | yes |
| Android, iOS | system language | only if the launcher passes arguments |
| Web | `navigator.language` (stored locale applied on the main thread, saved to IndexedDB) | no command line |

## Limitations

- No translations themselves (listed in `internationalization/locale/translations`), no number locale (`TranslationServer.format_number()` stays as is), no UI controls.
- Texts stored by scripts after `tr()` are not updated by a locale change.
- Main thread only, like every settings server.

Classes: [LanguageSettingsServer](Class-LanguageSettingsServer), [LanguageSettings](Class-LanguageSettings), [SettingsServer](Class-SettingsServer).
Issue: #17
