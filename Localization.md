# Localization

> [!IMPORTANT]
> **VERSION:** [0.2.0](Whats-New-0.2.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#341](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/341) [#343](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/343) [#344](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/344) [!350](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/350) [!351](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/351) [!355](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/355)

Localization in this engine is split into data and servers: catalogs hold the texts and files per locale, `TextLocalizationServer` picks the text for the player's language, and `TextInsertionServer` fills in values like the player's name. This page shows what each piece does and how to move an existing project over. The guides use one example throughout: a small game UI with `menu.play`, `menu.quit`, an NPC greeting `Greetings, {player_name}!`, a plural `enemy.count` and a mod that adds French.

<!-- toc -->
**Contents**

1\. [The pieces](#the-pieces)<br>
2\. [How they fit](#how-they-fit)<br>
3\. [Godot's TranslationServer](#godots-translationserver)<br>
4\. [Migrate from CSV and translation files](#migrate-from-csv-and-translation-files)<br>
5\. [Further](#further)
<!-- /toc -->

## The pieces

| Piece | What it does | Guide |
|---|---|---|
| `TextLocalizationCatalog`, `ResourceLocalizationCatalog` (listed in a `FilesManifest`) | The data: one table per key and locale, written as CSV, JSON, YAML, TOML, INI or XML, or as a binary `.lcat` that loads one locale at a time. | [Localization Catalogs](Localization-Catalogs) |
| `TextLocalizationServer` (base class `LocalizationServer`) | Texts for the current locale with fallback (`de_AT` → `de` → `en`), contexts and plurals; catalogs of the game, DLCs and mods as layers with priorities; keeps `tr()` working. | [Text Localization](Text-Localization) |
| `ResourceLocalizationServer` | Localized files such as voice lines and textures, replacing `translation_remaps`. | coming with #344 |
| `TextInsertionServer`, `TextInsertionValues` | Fills `{placeholders}` from call arguments, providers, values and resources, with modifiers such as `{gold:number}`. | [Text Insertion](Text-Insertion) |
| `LanguageSettingsServer` | Stores the player's language in `user://` and applies it at startup. | [Language Settings](Language-Settings) |

## How they fit

The game's `ui.csv` and a mod's French `ui.csv` are both catalogs. The server merges them by priority and resolves the current locale; the text it returns still has its placeholders, which the insertion server fills just before the label shows it.

```mermaid
flowchart LR
    game["res://localization/ui.csv<br>priority 0"] --> server[TextLocalizationServer]
    mod["user://mods/french/translations/ui.csv<br>priority 100"] --> server
    server -- "Greetings, {player_name}!" --> insertion[TextInsertionServer]
    insertion -- "Greetings, Mara!" --> label[Label]
    server -- "tr() adapter" --> controls["Button with the text menu.play"]
```

You set this up in two places in the editor: the catalog manifests under **Project Settings > Localization** and the default values under **Localization > Insertions**. Catalogs open as a table: [Localization Editor](Localization-Editor).

![Inspector of a FilesManifest with the folder user://mods/*/translations, listed in Catalog Manifests](images/Text-Localization/insp-catalog-manifest.png)

## Godot's TranslationServer

`TranslationServer` is deprecated for game code as a source of texts: use `TextLocalizationServer` for texts. The locale stays in `TranslationServer` (`set_locale()`, `get_locale()`, `locale_changed`). It stays functional, because the editor, `tr()`, auto-translated controls and resource remaps use it, and it stores the locale, so both sides always agree on it. While `TextLocalizationServer` has catalogs, it adds one adapter `Translation` to `TranslationServer`, and every `tr()` reads the same data as the server. You don't need to change your scenes: a `Button` with the text `menu.play` keeps working.

## Migrate from CSV and translation files

**A translation CSV** works as a catalog without changes; the catalog reads the same columns (`?context`, `?plural`, `_` notes, `?pluralrule`).

1. Select the CSV in the FileSystem dock and set **Import As** to **Keep File (exported as is)** in the Import dock.
2. Add it to **Project Settings > Localization > Catalogs**.
3. Remove its `.translation` files from `internationalization/locale/translations`. Remove them in the **Legacy Translations** section of the Localization tab, or use Project > Tools > "Convert Project Translations to Catalogs...".

**`.translation` and `.po` files** convert with `TextLocalizationCatalog.add_translation()`. This editor script takes every translation listed in the project settings and writes one `.lcat`; afterwards list `game.lcat` under **Catalogs** and empty `internationalization/locale/translations`. Translations imported from a CSV with **Compress** on are `OptimizedTranslation`s, which don't keep their keys: use the CSV itself instead.

**GDScript**
```gdscript
@tool
extends EditorScript

func _run() -> void:
	var catalog := TextLocalizationCatalog.new()
	for path in ProjectSettings.get_setting("internationalization/locale/translations"):
		catalog.add_translation(load(path))
	catalog.save_to_file("res://localization/game.lcat")
	print(catalog.key_count, " keys in ", catalog.locales)
```
**C#**
```csharp
using Godot;

[Tool]
public partial class ConvertTranslations : EditorScript
{
    public override void _Run()
    {
        var catalog = new TextLocalizationCatalog();
        foreach (string path in ProjectSettings.GetSetting("internationalization/locale/translations").AsStringArray())
        {
            catalog.AddTranslation(GD.Load<Translation>(path));
        }
        catalog.SaveToFile("res://localization/game.lcat");
        GD.Print(catalog.KeyCount, " keys in ", string.Join(", ", catalog.Locales));
    }
}
```
**C++ (GDExtension)**

godot-cpp only has classes for this engine's own types if you regenerate `extension_api.json` with it, so the example uses `call()`. Call it from your own editor plugin or tool.

```cpp
#include <godot_cpp/classes/class_db_singleton.hpp>
#include <godot_cpp/classes/project_settings.hpp>
#include <godot_cpp/classes/resource_loader.hpp>
#include <godot_cpp/variant/utility_functions.hpp>

using namespace godot;

void convert_translations() {
	Ref<RefCounted> catalog = ClassDBSingleton::get_singleton()->instantiate("TextLocalizationCatalog");
	PackedStringArray paths = ProjectSettings::get_singleton()->get_setting("internationalization/locale/translations");
	for (int i = 0; i < paths.size(); i++) {
		catalog->call("add_translation", ResourceLoader::get_singleton()->load(paths[i]));
	}
	catalog->call("save_to_file", "res://localization/game.lcat");
	UtilityFunctions::print(catalog->get("key_count"), " keys in ", catalog->get("locales"));
}
```

**`translation_remaps`** (localized files) keep working through `TranslationServer` until the resource server arrives with #344. `ResourceLocalizationCatalog.add_translation_remaps()` already converts the project setting into a catalog.

**Code** that calls `TranslationServer` directly: see the list in [Text Localization](Text-Localization#migrate-from-translationserver).

## Further

- Guides: [Locale Channels](Locale-Channels), [Localized Text](Localized-Text), [Localization Catalogs](Localization-Catalogs), [Localization Editor](Localization-Editor), [Text Localization](Text-Localization), [Text Insertion](Text-Insertion), [Language Settings](Language-Settings).
- Class reference: [LocalizationServer](Class-LocalizationServer), [TextLocalizationServer](Class-TextLocalizationServer), [LocalizationCatalog](Class-LocalizationCatalog), [TextLocalizationCatalog](Class-TextLocalizationCatalog), [ResourceLocalizationCatalog](Class-ResourceLocalizationCatalog), [TextInsertionServer](Class-TextInsertionServer), [TextInsertionValues](Class-TextInsertionValues), [TextInsertionTemplate](Class-TextInsertionTemplate).
- Platforms: all pieces work on Windows, Linux, macOS, Android, iOS and the Web; catalogs are read through `FileAccess` from the PCK or `user://`.
- Test project: [`localization`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/localization), with the example data of this page and runnable Example scenes in GDScript and C#.

Issues: #339 (decision), #341, #342, #343
