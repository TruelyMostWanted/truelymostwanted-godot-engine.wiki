# Language settings

A language menu needs to know which languages the game has, switch to the player's choice and remember it for the next start, or follow the operating system until the player picks one. `LanguageSettingsServer` is a ready-made [settings server](Settings-Servers) for this: locale, pseudolocalization, layout direction and the auto-translate mode of the root window.

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Build a language menu](#build-a-language-menu)<br>
3\. [React when the language changes](#react-when-the-language-changes)<br>
4\. [Test translations](#test-translations)<br>
5\. [The stored file](#the-stored-file)<br>
6\. [Platforms](#platforms)<br>
7\. [Limitations](#limitations)
<!-- /toc -->

## How it works

`LanguageSettingsServer` (domain `language`) is an engine singleton. It applies the stored locale to `TranslationServer` after the project translations are loaded and before the autoloads and the main scene exist, so the first frame is already in the player's language. An empty locale (the default) follows the operating system. The order, strongest first: the command line argument `--language`, the project setting `internationalization/locale/test`, the stored locale, the operating system. The first two are used for the session only and never saved.

Full API: [LanguageSettingsServer](Class-LanguageSettingsServer), [LanguageSettings](Class-LanguageSettings).

## Build a language menu

`get_available_locales()` lists the locales of the loaded translations. Offer "System" for the empty locale.

**GDScript**
```gdscript
@onready var locales := LanguageSettingsServer.get_available_locales()

func _ready() -> void:
	$Language.add_item(tr("System"))
	for locale in locales:
		$Language.add_item(TranslationServer.get_locale_name(locale))
	$Language.selected = locales.find(LanguageSettingsServer.get_locale()) + 1

func _on_language_item_selected(index: int) -> void:
	LanguageSettingsServer.set_locale("" if index == 0 else locales[index - 1])
```

**C#**
```csharp
private string[] _locales;

public override void _Ready()
{
    var language = GetNode<OptionButton>("Language");
    _locales = LanguageSettingsServer.GetAvailableLocales();
    language.AddItem(Tr("System"));
    foreach (string locale in _locales)
    {
        language.AddItem(TranslationServer.GetLocaleName(locale));
    }
    language.Selected = Array.IndexOf(_locales, LanguageSettingsServer.GetLocale()) + 1;
    language.ItemSelected += i => LanguageSettingsServer.SetLocale(i == 0 ? "" : _locales[i - 1]);
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/language_settings_server.hpp>

void LanguageMenu::on_language_item_selected(int64_t p_index) {
	PackedStringArray locales = LanguageSettingsServer::get_singleton()->get_available_locales();
	LanguageSettingsServer::get_singleton()->set_locale(p_index == 0 ? String() : locales[p_index - 1]);
}
```

The change is applied at once and saved at the end of the frame. A stored locale without a translation is not an error: the project locale is used and the stored value stays.

## React when the language changes

`locale_changed(locale)` is emitted when a new locale reached `TranslationServer`, also at startup. Controls translate themselves; texts that your code built with `tr()` need to be built again.

**GDScript**
```gdscript
func _ready() -> void:
	LanguageSettingsServer.locale_changed.connect(func(_locale): _update_texts())
```

**C#**
```csharp
public override void _Ready()
{
    LanguageSettingsServer.Singleton.LocaleChanged += _ => UpdateTexts();
}
```

**C++ (GDExtension)**
```cpp
LanguageSettingsServer::get_singleton()->connect("locale_changed",
		callable_mp(this, &Hud::on_locale_changed));
```

An empty `locale` means the game follows the operating system again.

## Test translations

Pseudolocalization makes untranslated and too long texts visible. Switch it on from a debug menu; the layout direction can be forced the same way to test right-to-left languages.

**GDScript**
```gdscript
LanguageSettingsServer.set_pseudolocalization_enabled(true)
LanguageSettingsServer.set_layout_direction(Window.LAYOUT_DIRECTION_RTL)
```

**C#**
```csharp
LanguageSettingsServer.SetPseudolocalizationEnabled(true);
LanguageSettingsServer.SetLayoutDirection(Window.LayoutDirection.Rtl);
```

**C++ (GDExtension)**
```cpp
LanguageSettingsServer::get_singleton()->set_pseudolocalization_enabled(true);
LanguageSettingsServer::get_singleton()->set_layout_direction(Window::LAYOUT_DIRECTION_RTL);
```

To start the game in one language without storing it, pass `--language fr` on the command line.

## The stored file

`user://settings/language.ini` holds only the values the player changed:

```ini
[root]
$type=LanguageSettings
$format_version=1
locale=fr
metadata/settings_version=1
```

Other file names and formats: **Project Settings > Settings > Paths > Language Settings Path** (see [Settings Servers](Settings-Servers#choose-where-and-in-which-format-settings-are-stored)).

## Platforms

All platforms. The empty locale follows the system language on Windows, macOS, Android and iOS, `LANG` on Linux and `navigator.language` on the Web. `--language` needs a command line, so it is not available on the Web.

## Limitations

- Does not load translations and has no number or date formats.
- Texts that scripts stored after `tr()` are not updated by a locale change.

Issues: #17, #173
