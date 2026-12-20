# Locale Channels

> [!IMPORTANT]
> **VERSION:** [0.2.0](Whats-New-0.2.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#342](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/342) [#345](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/345) [!358](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/358) [!359](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/359) [!349](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/349) and 1 more

A game can speak more than one language at a time: German menus, Japanese voices and French subtitles. A locale channel is a part of the game with its own locale. `TranslationServer` keeps the general locale and one optional locale per channel; a channel without its own locale follows the general one. The player's choice is stored by [Language Settings](Language-Settings); texts and voice files follow it through [Text Localization](Text-Localization), [Localized Text](Localized-Text) and [localized resources](Class-ResourceLocalizationServer).

<!-- toc -->
**Contents**

1\. [The channels](#the-channels)<br>
2\. [Project settings](#project-settings)<br>
3\. [The settings resource](#the-settings-resource)<br>
4\. [The file](#the-file)<br>
5\. [Using the API](#using-the-api)<br>
&emsp;5.1\. [Set a channel](#set-a-channel)<br>
&emsp;5.2\. [Choose the channel of a control](#choose-the-channel-of-a-control)<br>
&emsp;5.3\. [Store the player's choice](#store-the-players-choice)<br>
6\. [A complete example: a language menu](#a-complete-example-a-language-menu)<br>
7\. [Further](#further)<br>
&emsp;7.1\. [Platforms](#platforms)<br>
&emsp;7.2\. [Reference](#reference)<br>
8\. [Measurements](#measurements)
<!-- /toc -->

## The channels

| Channel | What follows it | How |
|---|---|---|
| `interface` | menus, `tr()`, auto-translated controls, the shaping language of controls | the main translation domain |
| `subtitles` | subtitle texts and files | the domain `subtitles`: nodes with `translation_domain = "subtitles"` |
| `audio` | localized voice files (`AudioStream` resources) | no domain: voice files are loaded again, controls are not re-translated |
| your own | nodes with `translation_domain` set to its name | the domain of that name |

Every catalog has a channel (`channel` of [LocalizationCatalog](Class-LocalizationCatalog)). A text catalog is `interface` by default; a resource catalog decides by key type: an `AudioStream` follows `audio`, a subtitle follows `subtitles`, everything else `interface`. A change of one channel rebuilds only that channel.

## Project settings

The general locale at start comes from the operating system, **Internationalization > Locale > Test** (for testing) or the player's saved choice. **Fallback** is the last locale of every locale chain.

![Project Settings, Internationalization > Locale with Test empty and Fallback en](images/Locale-Channels/ps-locale.png)

The command line `--language de` (or `-l de`) and the test locale make every channel follow that language for the session; they are never saved.

## The settings resource

A `LanguageSettings` holds four locales: **Locale** (the language), and under **Channels** the **Interface**, **Audio** and **Subtitles Locale**. An empty channel locale means "same as language". Here the language is English, the menus are German, the voices Japanese and the subtitles French.

![Inspector of a LanguageSettings: Locale en, Interface Locale de, Audio Locale ja, Subtitles Locale fr](images/Locale-Channels/insp-language-settings-channels.png)

A channel locale with no catalog of that channel (for example no voice catalog for `ja`) lets the channel follow the language; the stored value stays and is used again once the catalog exists.

## The file

With the resource above, `user://settings/language.ini` holds one line per locale:

```ini
[root]
$type=LanguageSettings
$format_version=1
locale=en
interface_locale=de
audio_locale=ja
subtitles_locale=fr
metadata/settings_version=1
```

Files written before the channels existed load as they are: all channels follow the language.

## Using the API

The C++ examples use `call()`, because godot-cpp only has classes for this engine's own types if you regenerate `extension_api.json` with it; they are not compiled for this page. In C#, the static class `LanguageSettingsServer` only has its own methods; `Apply()`, `Save()` and `Load()` go through `LanguageSettingsServer.Singleton`.

### Set a channel

`set_locale_for()` sets the locale of one channel and `clear_locale_for()` lets it follow the general locale again. `locale_changed` tells you which channel changed; the channel is empty for the general locale.

**GDScript**
```gdscript
TranslationServer.locale_changed.connect(func(channel, locale, previous):
	print("[", channel, "] ", previous, " -> ", locale))

TranslationServer.set_locale("en")
TranslationServer.set_locale_for(&"interface", "de")  # Menus German.
TranslationServer.set_locale_for(&"audio", "ja")  # Voices Japanese.
print(TranslationServer.get_locale_for(&"subtitles"))  # en: follows the general locale.
print(TranslationServer.get_locale_channels())  # ["interface", "audio", "subtitles"]

TranslationServer.clear_locale_for(&"audio")  # Voices English again.
```
**C#**
```csharp
TranslationServer.LocaleChanged += (channel, locale, previous) =>
    GD.Print($"[{channel}] {previous} -> {locale}");

TranslationServer.SetLocale("en");
TranslationServer.SetLocaleFor("interface", "de"); // Menus German.
TranslationServer.SetLocaleFor("audio", "ja"); // Voices Japanese.
GD.Print(TranslationServer.GetLocaleFor("subtitles")); // en: follows the general locale.
GD.Print(string.Join(", ", TranslationServer.GetLocaleChannels())); // interface, audio, subtitles

TranslationServer.ClearLocaleFor("audio"); // Voices English again.
```
**C++ (GDExtension)**
```cpp
TranslationServer *translation = TranslationServer::get_singleton();
translation->connect("locale_changed", callable_mp(this, &MyNode::_on_locale_changed));

translation->set_locale("en");
translation->call("set_locale_for", StringName("interface"), "de"); // Menus German.
translation->call("set_locale_for", StringName("audio"), "ja"); // Voices Japanese.
UtilityFunctions::print(translation->call("get_locale_for", StringName("subtitles"))); // en
UtilityFunctions::print(translation->call("get_locale_channels")); // ["interface", "audio", "subtitles"]

translation->call("clear_locale_for", StringName("audio")); // Voices English again.
```
The handler of `locale_changed` receives `channel: StringName`, `locale: String` and `previous_locale: String`.

### Choose the channel of a control

A control follows the channel named by its translation domain. The main domain is `interface`, so the labels of your menus need nothing; set the domain of subtitle labels, or of a custom channel, in code. Voice files need no node: `load()` of a voice path gives the file of the `audio` locale (see [localized resources](Class-ResourceLocalizationServer)).

**GDScript**
```gdscript
$SubtitleLabel.set_translation_domain(&"subtitles")  # Follows the subtitles locale.
$TutorialLabel.set_translation_domain(&"tutorial")  # A custom channel: the domain "tutorial".
TranslationServer.set_locale_for(&"tutorial", "fr")
```
**C#**
```csharp
GetNode<Label>("SubtitleLabel").SetTranslationDomain("subtitles"); // Follows the subtitles locale.
GetNode<Label>("TutorialLabel").SetTranslationDomain("tutorial"); // A custom channel: the domain "tutorial".
TranslationServer.SetLocaleFor("tutorial", "fr");
```
**C++ (GDExtension)**
```cpp
subtitle_label->set_translation_domain("subtitles"); // Follows the subtitles locale.
tutorial_label->set_translation_domain("tutorial"); // A custom channel: the domain "tutorial".
TranslationServer::get_singleton()->call("set_locale_for", StringName("tutorial"), "fr");
```

A [LocalizedText](Localized-Text) follows the domain of its node too, or the channel you give it with `channel`.

### Store the player's choice

`LanguageSettingsServer` stores the four locales and applies them with `set_locale_for()` and `clear_locale_for()`. Custom channels are not stored.

**GDScript**
```gdscript
LanguageSettingsServer.set_locale("en")
LanguageSettingsServer.set_locale_for(&"interface", "de")
LanguageSettingsServer.set_locale_for(&"audio", "ja")
LanguageSettingsServer.set_locale_for(&"subtitles", "fr")
print(LanguageSettingsServer.get_locale_for(&"audio"))  # ja: the stored value.
print(TranslationServer.get_locale_for(&"audio"))  # ja only if a voice catalog for ja exists, else the language.
LanguageSettingsServer.set_locale_for(&"audio", "")  # Same as language.
LanguageSettingsServer.save()
```
**C#**
```csharp
LanguageSettingsServer.SetLocale("en");
LanguageSettingsServer.SetLocaleFor("interface", "de");
LanguageSettingsServer.SetLocaleFor("audio", "ja");
LanguageSettingsServer.SetLocaleFor("subtitles", "fr");
GD.Print(LanguageSettingsServer.GetLocaleFor("audio")); // ja: the stored value.
GD.Print(TranslationServer.GetLocaleFor("audio")); // ja only if a voice catalog for ja exists, else the language.
LanguageSettingsServer.SetLocaleFor("audio", ""); // Same as language.
LanguageSettingsServer.Singleton.Save();
```
**C++ (GDExtension)**
```cpp
Object *language = Engine::get_singleton()->get_singleton("LanguageSettingsServer");
language->call("set_locale", "en");
language->call("set_locale_for", StringName("interface"), "de");
language->call("set_locale_for", StringName("audio"), "ja");
language->call("set_locale_for", StringName("subtitles"), "fr");
UtilityFunctions::print(language->call("get_locale_for", StringName("audio"))); // ja
language->call("set_locale_for", StringName("audio"), ""); // Same as language.
language->call("save");
```
## A complete example: a language menu

An options menu has one `OptionButton` per channel. The entry "Same as language" stores an empty locale; the other entries are the locales that have catalogs for that channel (`get_available_locales_for()`, which gives all locales when no catalog has keys of the channel).

1. Add four `OptionButton` nodes to your options menu: `LanguageList`, `InterfaceList`, `AudioList` and `SubtitlesList`.
2. Attach the script below to their parent.
3. Run the scene and pick a different locale per list; the first list is the language, the others override it.

**GDScript**
```gdscript
class_name LanguageMenu
extends Control

func _ready() -> void:
	_fill($LanguageList, &"")
	_fill($InterfaceList, &"interface")
	_fill($AudioList, &"audio")
	_fill($SubtitlesList, &"subtitles")

func _fill(list: OptionButton, channel: StringName) -> void:
	list.clear()
	list.add_item("System language" if channel == &"" else "Same as language")
	list.set_item_metadata(0, "")
	for locale in LanguageSettingsServer.get_available_locales_for(channel):
		list.add_item(TranslationServer.get_locale_name(locale))
		list.set_item_metadata(list.item_count - 1, locale)
		if locale == LanguageSettingsServer.get_locale_for(channel):
			list.select(list.item_count - 1)
	list.item_selected.connect(func(index: int) -> void:
		LanguageSettingsServer.set_locale_for(channel, list.get_item_metadata(index))
		LanguageSettingsServer.save())
```
**C#**
```csharp
using Godot;

[GlobalClass]
public partial class LanguageMenu : Control
{
    public override void _Ready()
    {
        Fill(GetNode<OptionButton>("LanguageList"), "");
        Fill(GetNode<OptionButton>("InterfaceList"), "interface");
        Fill(GetNode<OptionButton>("AudioList"), "audio");
        Fill(GetNode<OptionButton>("SubtitlesList"), "subtitles");
    }

    private static void Fill(OptionButton list, StringName channel)
    {
        list.Clear();
        list.AddItem(channel == "" ? "System language" : "Same as language");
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
        list.ItemSelected += index =>
        {
            LanguageSettingsServer.SetLocaleFor(channel, list.GetItemMetadata((int)index).AsString());
            LanguageSettingsServer.Singleton.Save();
        };
    }
}
```
**C++ (GDExtension)**

Register it with `GDREGISTER_RUNTIME_CLASS(LanguageMenu);`, so that it runs in the game and not in the editor. `on_item_selected()` is bound with the list and channel as extra arguments.

```cpp
#include <godot_cpp/classes/control.hpp>
#include <godot_cpp/classes/engine.hpp>
#include <godot_cpp/classes/option_button.hpp>
#include <godot_cpp/classes/translation_server.hpp>
#include <godot_cpp/variant/callable_method_pointer.hpp>

using namespace godot;

class LanguageMenu : public Control {
	GDCLASS(LanguageMenu, Control)

	Object *language = nullptr;

	void fill(OptionButton *list, const StringName &channel) {
		list->clear();
		list->add_item(channel == StringName() ? "System language" : "Same as language");
		list->set_item_metadata(0, "");
		PackedStringArray locales = language->call("get_available_locales_for", channel);
		for (const String &locale : locales) {
			list->add_item(TranslationServer::get_singleton()->get_locale_name(locale));
			list->set_item_metadata(list->get_item_count() - 1, locale);
			if (locale == String(language->call("get_locale_for", channel))) {
				list->select(list->get_item_count() - 1);
			}
		}
		list->connect("item_selected", callable_mp(this, &LanguageMenu::on_item_selected).bind(list, channel));
	}

	void on_item_selected(int index, OptionButton *list, const StringName &channel) {
		language->call("set_locale_for", channel, list->get_item_metadata(index));
		language->call("save");
	}

protected:
	static void _bind_methods() {}

public:
	void _ready() override {
		language = Engine::get_singleton()->get_singleton("LanguageSettingsServer");
		fill(get_node<OptionButton>("LanguageList"), StringName());
		fill(get_node<OptionButton>("InterfaceList"), "interface");
		fill(get_node<OptionButton>("AudioList"), "audio");
		fill(get_node<OptionButton>("SubtitlesList"), "subtitles");
	}
};
```

## Further

### Platforms

Windows, Linux, macOS, Android, iOS and Web. Channels are plain engine state: no threads, no files except the settings file in `user://`. `--language` has no effect in the Web export (no command line); there the operating system locale is the browser language.

### Reference

- Test project: [`locale-channels`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/locale-channels), with the example data of this page and runnable Example scenes in GDScript and C#.
- Class reference: [TranslationServer](Class-TranslationServer), [LanguageSettingsServer](Class-LanguageSettingsServer), [LanguageSettings](Class-LanguageSettings), [LocalizationCatalog](Class-LocalizationCatalog), [ResourceLocalizationServer](Class-ResourceLocalizationServer), [LocalizedText](Class-LocalizedText).
- Guides: [Language Settings](Language-Settings), [Localized Text](Localized-Text), [Text Localization](Text-Localization), [Localization](Localization).

Issue: #357

## Measurements

Editor build, Ryzen 9 9900X, Windows, headless; median of 5 after warm-up; GDScript unless noted. Columns: Godot baseline (#340/#343 "before") → after #343 → after #357 part 1.

| set | metric | Godot | #343 | #357 |
|---|---|---|---|---|
| 1k keys, 2 locales, 1 file | `tr()` hit ns | 310 | 215 | 278 |
| | `translate()` hit ns | – | 150 | 213 |
| | `translate_id()` ns | – | 119 | 122 |
| | miss ns | 429 | 292 | 303 |
| 5k, 12 locales, 1 file | `tr()` hit ns | 330 | 224 | 238 |
| | `translate()` hit ns | – | 162 | 170 |
| | load ms / MB | 665 / 19.0 | 4.4 / 2.4 | 5.5 / 2.5 |
| 20k, 12 locales, 8 files | `tr()` hit ns | 4 320 | 327 | 253 |
| | `translate()` hit ns | – | 250 | 232 |
| | `translate_id()` ns | – | 183 | 166 |
| | miss ns | 26 568 | 300 | 341 |
| | load ms / MB / bytes per message | 2 637 / 76.5 / 368 | 28.6 / 10.3 / 49.5 | 28.1 / 10.5 / 50.4 |
| 5k, 12, 8, context + plural | `tr()` hit ns | 4 220 | 297 | 233 |
| C# 20k, 12, 8 | `Tr()` / `Translate()` / `TranslateId()` ns | 4 824 / – / – | 438 / 528 / 438 | 396 / 522 / 406 |
| UI 1 000 controls | locale switch, synchronous ms | 122 | 120 | 116–118 |

Verdict: no regression on the large sets (several cases faster through the shared chain walk with cached column indices); on the smallest set a lookup costs ~60 ns more (per-channel adapter and locale lookup), still below Godot's baseline. Parity and mod-layer checks pass (0 mismatches).
