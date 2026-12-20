# Locale Picker

> [!IMPORTANT]
> **VERSION:** [0.3.2](Whats-New-0.3.2)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#789](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/789) [!796](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/796)

`LocalePicker` lets the player choose a language and a country: a filter field above a list of languages and a list of countries. `LocaleDialog` puts the same picker into a window. The picker only reports the choice; you decide what to do with it (see [Locale-Channels](Locale-Channels) and [Locale-Option-Button](Locale-Option-Button) for setting the language).

> Screenshot 1: `LocalePicker` in a game scene, with a language selected and the country list showing its countries.
> Screenshot 2: `LocaleDialog` opened over a game menu.
> Screenshot 3: the picker with `project_locales_only` on, next to the same picker with it off.

The pick is the language, or the language and the country: `de`, `de_AT`. Scripts and variants (`zh_Hans`) are not offered.

<!-- toc -->
**Contents**

1\. [Show the picker and read the choice](#show-the-picker-and-read-the-choice)<br>
2\. [Limit the picker to the locales of the project](#limit-the-picker-to-the-locales-of-the-project)<br>
3\. [Names](#names)<br>
4\. [Filter](#filter)<br>
5\. [Pick a locale in a dialog](#pick-a-locale-in-a-dialog)<br>
6\. [Keyboard and gamepad](#keyboard-and-gamepad)<br>
7\. [Theme](#theme)<br>
8\. [Platforms](#platforms)<br>
9\. [Related](#related)<br>
10\. [Measurements](#measurements)
<!-- /toc -->

## Show the picker and read the choice

<!-- tabs: GDScript / C# -->

GDScript:

```gdscript
var picker := LocalePicker.new()
picker.locale = "de_AT"
picker.locale_selected.connect(func(locale: String) -> void: print("Selected: ", locale))
picker.locale_activated.connect(func(locale: String) -> void: print("Activated: ", locale))
add_child(picker)
```

C#:

```csharp
var picker = new LocalePicker();
picker.Locale = "de_AT";
picker.LocaleSelected += locale => GD.Print("Selected: ", locale);
picker.LocaleActivated += locale => GD.Print("Activated: ", locale);
AddChild(picker);
```

GDExtension (C++):

```cpp
LocalePicker *picker = memnew(LocalePicker);
picker->set_locale("de_AT");
picker->connect("locale_activated", callable_mp(this, &MyMenu::_on_locale));
add_child(picker);
```

- `locale_selected(locale)`: every change the player makes in either list.
- `locale_activated(locale)`: double click or `ui_accept` on an entry. Use it to apply the choice at once.
- Setting `locale` from code selects the entries and emits nothing.
- The picker never changes the language of the game. Apply the choice with `TranslationServer.set_locale()` or `LanguageSettingsServer.set_locale()`.

![Game menu with the Language window open: Deutsch selected in the language list, Select and Cancel buttons](images/Locale-Picker/locale-picker.png)

## Limit the picker to the locales of the project

```gdscript
picker.project_locales_only = true
```

```csharp
picker.ProjectLocalesOnly = true;
```

With `project_locales_only` the lists hold only the locales the project has texts for (catalogs and loaded translations, `LanguageSettingsServer.get_available_locales_for()`): the languages of those locales and, for the selected language, the countries of its locales. The first entry of the country list, `[Default]`, means the language alone; it is missing when the project has the language only with a country (then the first country is picked). Without the limit every language and country of the engine is listed.

The locales come from what is loaded, not from the file system, so this works the same on every platform including the Web.

![Two locale lists side by side: project_locales_only false shows all languages and countries, true shows only the project's languages and Österreich](images/Locale-Picker/project-locales-only.png)

## Names

```gdscript
picker.show_native_names = false
```

```csharp
picker.ShowNativeNames = false;
```

With `show_native_names` (default `true`, as in `LocaleOptionButton`) the languages show their name in their own language (`LocaleOptionButton.get_native_name()`: Deutsch, Français) and are not translated. `LocaleDialog` forwards the property.

With `show_native_names` off, names are the English names of the engine (`TranslationServer.get_language_name()`), translated with the translations of your project, so they follow the current language of the game (`Node.atr()`). Add the English names to your catalog or translation to translate them; names without a translation stay English. Country names always work this way, as the engine has no native country names. The lists are built again when the language changes.

## Filter

```gdscript
picker.filter_text = "ger"
print(picker.get_language_codes())
```

```csharp
picker.FilterText = "ger";
GD.Print(string.Join(",", picker.GetLanguageCodes()));
```

The player types into the filter field; `filter_text` sets the same text from code. An entry is listed if its name, its English name or its code contains the text, ignoring case.

## Pick a locale in a dialog

```gdscript
var dialog := LocaleDialog.new()
dialog.project_locales_only = true
dialog.locale_selected.connect(func(locale: String) -> void: TranslationServer.set_locale(locale))
add_child(dialog)
dialog.locale = TranslationServer.get_locale()
dialog.popup_locale_dialog()
```

```csharp
var dialog = new LocaleDialog();
dialog.ProjectLocalesOnly = true;
dialog.LocaleSelected += locale => TranslationServer.SetLocale(locale);
AddChild(dialog);
dialog.Locale = TranslationServer.GetLocale();
dialog.PopupLocaleDialog();
```

OK is enabled once a language is picked. OK, or activating an entry, emits `locale_selected` and closes the dialog. `get_picker()` returns the picker inside, for example to set `filter_text`.

![Choose your language dialog with language and country lists, Deutsch and Österreich highlighted](images/Locale-Picker/locale-dialog.png)

## Keyboard and gamepad

- Up and Down move inside a list; Left and Right move between the language and the country list; Up on the first entry goes to the filter field; Down in the filter field goes to the languages.
- `ui_accept` (Enter, gamepad A) activates the focused entry and emits `locale_activated`.
- `focus_language_list()` gives the picker the focus; `LocaleDialog` does it when it opens.
- Everything works without a mouse. Typing in a list jumps to the entry with that start (`ItemList` search).

## Theme

| Theme item | Type | Default | Meaning |
|---|---|---|---|
| `list_separation` | constant | 8 | Space between the language and the country list |

The lists use the `ItemList` theme type, the filter the `LineEdit` type, the dialog the `ConfirmationDialog` type.

## Platforms

Windows, Linux, macOS, Android, iOS and Web: no files are read, no threads are used. On the Web the dialog is an embedded window.

## Related

- [Class-LocalePicker](Class-LocalePicker), [Class-LocaleDialog](Class-LocaleDialog)
- [Locale-Option-Button](Locale-Option-Button): a drop-down that sets the language itself
- Example and checks: test project folders `minimal-test-projects/locale-picker` and `unit-test-projects/locale-picker`

## Measurements

None: no performance claim is made. The lists have at most a few hundred entries.
