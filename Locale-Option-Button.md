# Locale Option Button

> [!IMPORTANT]
> **VERSION:** [0.2.2](Whats-New-0.2.2)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#414](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/414) [!429](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/429)

`LocaleOptionButton` is a ready-made language menu: an `OptionButton` that lists the locales of your project under their own names (`Deutsch`, `Français`, `日本語`) and sets the language when the player picks one.

To follow along, open the folder `locale-option-button/` of the [test project](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/locale-option-button): `scenes/example_gd.tscn` (and `example_cs.tscn`) runs the snippets of this page in order.

<!-- toc -->
**Contents**

1\. [Where the list comes from](#where-the-list-comes-from)<br>
2\. [Adding the menu](#adding-the-menu)<br>
3\. [Channels](#channels)<br>
4\. [Names](#names)<br>
5\. [Platforms](#platforms)
<!-- /toc -->

## Where the list comes from

The menu does not scan files. It uses `LanguageSettingsServer.get_available_locales_for(channel)`: the locales of all [localization catalogs](Localization-Catalogs) (from `catalog_manifests`) and of the loaded `Translation`s. Add a catalog or a translation, call `refresh()`, and the menu has the new language. The same list is available to your own code:

**GDScript**
```gdscript
var locales := LanguageSettingsServer.get_available_locales_for(&"subtitles")
```

**C#**
```csharp
string[] locales = LanguageSettingsServer.GetAvailableLocalesFor("subtitles");
```

**C++ (GDExtension)**
```cpp
PackedStringArray locales = LanguageSettingsServer::get_singleton()->call("get_available_locales_for", StringName("subtitles"));
```

## Adding the menu

Add a `LocaleOptionButton` in the scene editor, or in code. The selected entry always shows the active language, also when it is changed from somewhere else.

![A LocaleOptionButton in a running game with its menu open: Deutsch, English, Español, Français and 日本語, each under its own name, Deutsch selected](images/Locale-Option-Button/locale-option-button-popup.png)

**GDScript**
```gdscript
var menu := LocaleOptionButton.new()
menu.locale_selected.connect(func(locale): print("Language: ", locale))
add_child(menu)
```

**C#**
```csharp
var menu = new LocaleOptionButton();
menu.LocaleSelected += locale => GD.Print("Language: ", locale);
AddChild(menu);
```

**C++ (GDExtension)**
```cpp
LocaleOptionButton *menu = memnew(LocaleOptionButton);
menu->connect("locale_selected", callable_mp(this, &MyNode::_on_locale_selected));
add_child(menu);
```

The choice is stored by `LanguageSettingsServer` and applied again on the next start (see [Language Settings](Language-Settings)).

In the editor the list stays empty: its items would be saved into the scene, and a selection must not change the editor's language. Run the scene to see the list.

## Channels

`target` selects the [locale channel](Language-Settings) the menu sets: empty (the language of the game), `interface`, `audio`, `subtitles`, or a custom channel. A channel menu lists the locales that have texts of that channel and shows the language while the channel has no locale of its own.

**GDScript**
```gdscript
var subtitles := LocaleOptionButton.new()
subtitles.target = &"subtitles"
add_child(subtitles)
```

**C#**
```csharp
var subtitles = new LocaleOptionButton { Target = "subtitles" };
AddChild(subtitles);
```

**C++ (GDExtension)**
```cpp
LocaleOptionButton *subtitles = memnew(LocaleOptionButton);
subtitles->set_target("subtitles");
add_child(subtitles);
```

## Names

- `show_native_names` (default on): the name in the language itself. Languages that are not in the engine's table show the English name.
- `show_region`: adds the country. Locales of one language (`de_DE`, `de_AT`) always get it.
- `include_fallback`: lists the fallback locale even if no catalog has it.
- `LocaleOptionButton.get_native_name(locale)` gives the same names for your own UI.

Flags are not shown: they do not render on every platform. Make sure the font of the theme has the glyphs of the languages you list (CJK, Arabic, ...), for example with a fallback font.

## Platforms

Windows, Linux, macOS, Android, iOS and Web work the same: the list comes from loaded data, nothing is read from disk.

Class reference: [LocaleOptionButton](Class-LocaleOptionButton), [LanguageSettingsServer](Class-LanguageSettingsServer). Guides: [Language Settings](Language-Settings), [Locale Channels](Locale-Channels).

Issue: #414
