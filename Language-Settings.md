# Language Settings

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#17](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/17) [!107](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/107)

The player's language, stored in `user://` and applied to `TranslationServer` before the first frame is drawn. `LanguageSettingsServer` is the [settings server](Settings-Servers) for it.

To follow along, open the folder `language-settings/` of the [test project](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/language-settings): `scenes/example_gd.tscn` (and `example_cs.tscn`) runs the snippets of this page in order, and `resources/` holds the example data (`german_settings.tres`, `hello_de.translation`, `hello_fr.translation`).

<!-- toc -->
**Contents**

1\. [The translations](#the-translations)<br>
2\. [Project settings](#project-settings)<br>
3\. [The settings resource](#the-settings-resource)<br>
4\. [The file](#the-file)<br>
5\. [Using the API](#using-the-api)<br>
6\. [A language button](#a-language-button)<br>
7\. [Further](#further)
<!-- /toc -->

## The translations

Add your translations as catalogs under **Project Settings > Localization > Catalogs** (see [Localization Catalogs](Localization-Catalogs)). Their locales are the languages the player can choose from.

![Project Settings, Localization tab: Catalogs, Resource Remaps, POT Generation, Insertions and, folded at the bottom, Legacy Translations with two translations](images/Language-Settings/ps-localization-translations.png)

The locale is taken in this order: `--language` on the command line, **Internationalization > Locale > Test**, the player's choice, the operating system. The first two are used for the session only and never saved.

## Project settings

**Project Settings > Settings > General** sets the folder and the default format of all settings files (see [Settings Servers](Settings-Servers)). Under **Language**, **File Name** and **Override Format** give the language its own file name or format.

![Project Settings, Settings > Language](images/Language-Settings/ps-settings-language.png)

## The settings resource

A `LanguageSettings` holds the locale, pseudolocalization, the layout direction and the auto-translate mode of the root window. An empty locale follows the operating system. The server keeps it at runtime and saves it to `user://`.

![Inspector of a LanguageSettings resource with the locale fr](images/Language-Settings/insp-language-settings.png)

A locale whose translation is gone after an update falls back to the project locale; the stored value stays.

## The file

After the [API example](#using-the-api) below, `user://settings/language.ini` holds the player's choice:

```ini
[root]
$type=LanguageSettings
$format_version=1
locale=fr
metadata/settings_version=1
```

## Using the API

`set_locale()` reaches `TranslationServer` at once and is saved at the end of the frame; with `apply_mode = APPLY_MODE_MANUAL`, changes wait for `apply()`. In C#, `Apply()`, `Save()` and `Load()` of the base class go through `Singleton`. The C++ examples use `call()`, because godot-cpp only has classes for this engine's own types if you regenerate `extension_api.json` with it; they are not compiled for this page.

**GDScript**
```gdscript
extends Node

func _ready() -> void:
	var language := LanguageSettingsServer

	# The locales of the loaded translations, for a language menu.
	print(language.get_available_locales())  # ["de", "en", "fr"]

	# Set: applied to the TranslationServer at once (APPLY_MODE_IMMEDIATE, the default).
	language.set_locale("fr")

	# Get: the player's choice, and the locale in use. An empty locale follows the system.
	print(language.get_locale())  # fr
	print(TranslationServer.get_locale())  # fr

	# In APPLY_MODE_MANUAL, changes wait for apply().
	language.apply()
	# Autosave writes the file at the end of the frame; save() writes it now.
	language.save()
	# load() reads the file into the pending values; apply() pushes them to the TranslationServer.
	language.load()
	language.apply()
```
**C#**
```csharp
using Godot;

public partial class LanguageOptions : Node
{
    public override void _Ready()
    {
        // The locales of the loaded translations, for a language menu.
        GD.Print(string.Join(", ", LanguageSettingsServer.GetAvailableLocales())); // de, en, fr

        // Set: applied to the TranslationServer at once (APPLY_MODE_IMMEDIATE, the default).
        LanguageSettingsServer.SetLocale("fr");

        // Get: the player's choice, and the locale in use. An empty locale follows the system.
        GD.Print(LanguageSettingsServer.GetLocale()); // fr
        GD.Print(TranslationServer.GetLocale()); // fr

        // Methods of the base class SettingsServer go through Singleton.
        // In APPLY_MODE_MANUAL, changes wait for Apply().
        LanguageSettingsServer.Singleton.Apply();
        // Autosave writes the file at the end of the frame; Save() writes it now.
        LanguageSettingsServer.Singleton.Save();
        // Load() reads the file into the pending values; Apply() pushes them to the TranslationServer.
        LanguageSettingsServer.Singleton.Load();
        LanguageSettingsServer.Singleton.Apply();
    }
}
```
**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/engine.hpp>
#include <godot_cpp/classes/node.hpp>
#include <godot_cpp/classes/translation_server.hpp>
#include <godot_cpp/variant/utility_functions.hpp>

using namespace godot;

class LanguageOptions : public Node {
	GDCLASS(LanguageOptions, Node)

protected:
	static void _bind_methods() {}

public:
	void _ready() override {
		Object *language = Engine::get_singleton()->get_singleton("LanguageSettingsServer");

		// The locales of the loaded translations, for a language menu.
		PackedStringArray locales = language->call("get_available_locales");
		UtilityFunctions::print(locales); // ["de", "en", "fr"]

		// Set: applied to the TranslationServer at once (APPLY_MODE_IMMEDIATE, the default).
		language->call("set_locale", "fr");

		// Get: the player's choice, and the locale in use. An empty locale follows the system.
		String locale = language->call("get_locale");
		UtilityFunctions::print(locale, " ", TranslationServer::get_singleton()->get_locale()); // fr fr

		// In APPLY_MODE_MANUAL, changes wait for apply().
		language->call("apply");
		// Autosave writes the file at the end of the frame; save() writes it now.
		language->call("save");
		// load() reads the file into the pending values; apply() pushes them to the TranslationServer.
		language->call("load");
		language->call("apply");
	}
};
```
Output (C# prints the locales as `de, en, fr`):

```text
["de", "en", "fr"]
fr
fr
```

## A language button

The button lists "System" and the languages of the translations, saves the player's pick and follows `TranslationServer.locale_changed`, so it stays right after a reset or a second menu.

1. Add an `OptionButton` to your options menu.
2. Attach the script below.

**GDScript**
```gdscript
class_name LanguageButton
extends OptionButton

func _ready() -> void:
	add_item("System")  # The empty locale follows the operating system.
	set_item_metadata(0, "")
	for locale in LanguageSettingsServer.get_available_locales():
		add_item(TranslationServer.get_locale_name(locale))
		set_item_metadata(item_count - 1, locale)
	_select_locale(LanguageSettingsServer.get_locale())
	item_selected.connect(_on_item_selected)
	TranslationServer.locale_changed.connect(_on_locale_changed)

func _on_item_selected(index: int) -> void:
	LanguageSettingsServer.set_locale(get_item_metadata(index))
	LanguageSettingsServer.save()

func _on_locale_changed(channel: StringName, _locale: String, _previous_locale: String) -> void:
	if channel == &"":  # The general locale, not a channel.
		_select_locale(LanguageSettingsServer.get_locale())

func _select_locale(locale: String) -> void:
	# Also called when a reset or a loaded file changed the locale.
	for i in item_count:
		if get_item_metadata(i) == locale:
			select(i)  # select() doesn't emit item_selected: no loop
			return
```
**C#**
```csharp
using Godot;

[GlobalClass]
public partial class LanguageButton : OptionButton
{
    public override void _Ready()
    {
        AddItem("System"); // The empty locale follows the operating system.
        SetItemMetadata(0, "");
        foreach (string locale in LanguageSettingsServer.GetAvailableLocales())
        {
            AddItem(TranslationServer.GetLocaleName(locale));
            SetItemMetadata(ItemCount - 1, locale);
        }
        SelectLocale(LanguageSettingsServer.GetLocale());
        ItemSelected += OnItemSelected;
        TranslationServer.LocaleChanged += OnLocaleChanged;
    }

    private void OnItemSelected(long index)
    {
        LanguageSettingsServer.SetLocale(GetItemMetadata((int)index).AsString());
        LanguageSettingsServer.Singleton.Save();
    }

    private void OnLocaleChanged(StringName channel, string locale, string previousLocale)
    {
        if (channel == "") // The general locale, not a channel.
        {
            SelectLocale(LanguageSettingsServer.GetLocale());
        }
    }

    private void SelectLocale(string locale)
    {
        // Also called when a reset or a loaded file changed the locale.
        for (int i = 0; i < ItemCount; i++)
        {
            if (GetItemMetadata(i).AsString() == locale)
            {
                Select(i); // Select() doesn't emit ItemSelected: no loop
                return;
            }
        }
    }
}
```
**C++ (GDExtension)**

Register it with `GDREGISTER_RUNTIME_CLASS(LanguageButton);`, so that it runs in the game and not in the editor.

```cpp
#include <godot_cpp/classes/engine.hpp>
#include <godot_cpp/classes/option_button.hpp>
#include <godot_cpp/classes/translation_server.hpp>
#include <godot_cpp/variant/callable_method_pointer.hpp>

using namespace godot;

class LanguageButton : public OptionButton {
	GDCLASS(LanguageButton, OptionButton)

	Object *language = nullptr;

protected:
	static void _bind_methods() {}

public:
	void _ready() override {
		language = Engine::get_singleton()->get_singleton("LanguageSettingsServer");
		add_item("System"); // The empty locale follows the operating system.
		set_item_metadata(0, "");
		PackedStringArray locales = language->call("get_available_locales");
		for (const String &locale : locales) {
			add_item(TranslationServer::get_singleton()->get_locale_name(locale));
			set_item_metadata(get_item_count() - 1, locale);
		}
		select_locale(language->call("get_locale"));
		connect("item_selected", callable_mp(this, &LanguageButton::on_item_selected));
		TranslationServer::get_singleton()->connect("locale_changed", callable_mp(this, &LanguageButton::on_locale_changed));
	}

	void on_item_selected(int64_t p_index) {
		language->call("set_locale", get_item_metadata(p_index));
		language->call("save");
	}

	void on_locale_changed(const StringName &p_channel, const String &p_locale, const String &p_previous_locale) {
		if (p_channel == StringName()) { // The general locale, not a channel.
			select_locale(language->call("get_locale"));
		}
	}

	void select_locale(const String &p_locale) {
		// Also called when a reset or a loaded file changed the locale.
		for (int i = 0; i < get_item_count(); i++) {
			if (String(get_item_metadata(i)) == p_locale) {
				select(i); // select() doesn't emit item_selected: no loop
				return;
			}
		}
	}
};
```

Controls translate their texts by themselves; texts your code built with `tr()` must be built again on `TranslationServer.locale_changed`.

## Further

- [Settings Servers](Settings-Servers): [Apply and Cancel buttons](Settings-Servers#add-apply-and-cancel-buttons), [other file formats](Settings-Servers#choose-where-and-in-which-format-settings-are-stored), [failed loads](Settings-Servers#react-when-a-file-cant-be-loaded-or-saved).
- Class reference: [LanguageSettingsServer](Class-LanguageSettingsServer), [LanguageSettings](Class-LanguageSettings), [SettingsServer](Class-SettingsServer).
- [Locale Channels](Locale-Channels): separate locales for the interface, audio and subtitles next to the language.
- Pseudolocalization and right-to-left layouts for testing: `set_pseudolocalization_enabled()`, `set_layout_direction()`.
- Platforms: all. On the Web the system locale is the browser language, and `--language` has no effect.

Issues: #17, #173
