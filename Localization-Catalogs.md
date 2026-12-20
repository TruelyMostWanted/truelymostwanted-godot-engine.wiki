# Localization Catalogs

> [!IMPORTANT]
> **VERSION:** [0.2.0](Whats-New-0.2.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#341](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/341) [#343](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/343) [#344](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/344) [!350](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/350) [!351](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/351) [!355](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/355)

A catalog is the table behind your translations: one row per key, one column per locale. A `TextLocalizationCatalog` holds texts (with plural forms and contexts), a `ResourceLocalizationCatalog` holds localized file paths. You write a catalog as CSV, JSON, YAML, TOML, INI or XML, and the [Text Localization](Text-Localization) server reads it; a binary `.lcat` loads one locale at a time. How the pieces fit: [Localization](Localization).

<!-- toc -->
**Contents**

1\. [The source file](#the-source-file)<br>
2\. [The catalog resource](#the-catalog-resource)<br>
&emsp;2.1\. [As a table](#as-a-table)<br>
3\. [Catalog manifests](#catalog-manifests)<br>
4\. [The file formats](#the-file-formats)<br>
5\. [Using the API](#using-the-api)<br>
6\. [A translation report](#a-translation-report)<br>
7\. [Further](#further)<br>
&emsp;7.1\. [Binary format and lazy loading](#binary-format-and-lazy-loading)<br>
&emsp;7.2\. [From Translation and translation_remaps](#from-translation-and-translation_remaps)<br>
&emsp;7.3\. [Localized files](#localized-files)<br>
&emsp;7.4\. [Memory](#memory)<br>
&emsp;7.5\. [Platforms](#platforms)<br>
&emsp;7.6\. [Reference](#reference)<br>
8\. [Measurements](#measurements)
<!-- /toc -->

## The source file

This page follows one small game UI: a main menu with **Play** and **Quit**, an NPC who greets the player by name and an enemy counter with a plural. All of it lives in `res://localization/ui.csv`. Open it in the script editor: keys in column 0, one column per locale, `?plural` for the plural key and `_notes` for comments that are not loaded.

![Script editor with ui.csv: the header keys,?plural,_notes,en,de and the rows menu.play, menu.quit, npc.greeting and enemy.count with its second plural form](images/Localization-Catalogs/text-ui-csv.png)

The same file in the **CSV Table** dock ([CSV](CSV)) is easier to fill for translators. Row 5 has no key: it is the second plural form of `enemy.count`.

![Data Tables dock with ui.csv: columns keys, ?plural, _notes, en and de; row 5 holds "{count} enemies" and "{count} Gegner"](images/Localization-Catalogs/csv-table-dock-ui.png)

Godot imports every `.csv` as a translation by default. Select `ui.csv` in the FileSystem dock and set **Import As** to **Keep File (exported as is)** in the Import dock, so the catalog reads the file itself, also in the exported game. The FileSystem context menu entry **Use as Text Localization Catalog** does this for you and adds the file to a catalog manifest ([Localization Editor](Localization-Editor#use-a-data-file-as-a-catalog)).

![Import dock for ui.csv with Import As set to Keep File (exported as is)](images/Localization-Catalogs/import-ui-csv.png)

`{player_name}` and `{count}` are placeholders; the [Text Insertion](Text-Insertion) server fills them.

## The catalog resource

Loaded, the CSV becomes a `TextLocalizationCatalog`. Saved as `ui.lcat` (see [the report below](#a-translation-report)) and selected in the FileSystem dock, the Inspector shows its size and how complete each locale is. The numbers come from the file's locale table, so no locale is loaded for them.

![Inspector of ui.lcat: Key Count 4, Locales en and de, Summary "4 of 4 translated, 0 missing" for En and De](images/Localization-Catalogs/insp-ui-lcat.png)

The Inspector only summarises the catalog. You edit its rows in the Data Tables dock, see [Localization Editor](Localization-Editor).

### As a table

`to_data_table()` returns the catalog as a [DataTable](Data-Tables) and `set_from_data_table()` writes an edited table back. The Data Tables dock edits a catalog with these two methods, the same way it edits any resource that has them. Drag a node from the Scene dock or a file from the FileSystem dock onto the table, below the rows, to add a row with its path (a node adds its path relative to the scene root); dropped onto a cell, the value goes into that cell, and a cell that does not take the data adds nothing.

- All columns are `String`: `key`, `context`, `plural` (`type` in a resource catalog), one column per locale, `notes`, and `_<name>` for every other note column.
- A key with plural forms continues in extra rows with the same `key` and `context` and `plural` = `1`, `2`, and so on. The first row of the key holds the plural key.
- An empty cell is an absent cell. A row without a key is skipped. The same key and context twice is an error (`ERR_INVALID_DATA`): the catalog is not changed and the dock shows a message.
- `set_from_data_table()` makes the locale columns of the table the locales of the catalog. The plural rule of a locale that stays is kept; the channel and the file path are not touched.

| key | context | plural | en | de | notes |
|---|---|---|---|---|---|
| `enemy.count` | | `{count} enemies` | `{count} enemy` | `{count} Gegner` | |
| `enemy.count` | | `1` | `{count} enemies` | `{count} Gegner` | |
| `menu.play` | | | `Play` | `Spielen` | Title screen |

**GDScript**
```gdscript
var table := catalog.to_data_table()
table.set_cell(0, table.find_column(&"de"), "Hallo")
catalog.set_from_data_table(table)
```
**C#**
```csharp
DataTable table = catalog.ToDataTable();
table.SetCell(0, table.FindColumn("de"), "Hallo");
catalog.SetFromDataTable(table);
```
**C++ (GDExtension)**
```cpp
Ref<RefCounted> table = catalog->call("to_data_table");
table->call("set_cell", 0, table->call("find_column", "de"), "Hallo");
catalog->call("set_from_data_table", table);
```

The table is a copy: the catalog changes when `set_from_data_table()` runs. It replaces all keys, so a large catalog costs one pass over its cells in each direction.

![A ResourceLocalizationCatalog as a table in the Data Tables dock](images/Localization-Catalogs/data-tables-resource-catalog.png)

![A node dragged from the Scene dock onto the table below the rows adds a row with its path: the new row "Hud/Score" with empty locale cells](images/Localization-Catalogs/data-tables-nodepath-drop.png)

## Catalog manifests

Catalog files are listed in a [FilesManifest](File-Manifests): files and folders (wildcards `*` and `?` work in folder names), with the `type_hint` `TextLocalizationCatalog` or `ResourceLocalizationCatalog`. The manifests go into **Project Settings > Localization > Catalogs**; the list order is the priority, so a later manifest, such as the one for mods, wins for the same key ([Text Localization](Text-Localization#project-settings)). A manifest is also useful for a DLC that brings its own catalogs.

![Inspector of a FilesManifest: type hint TextLocalizationCatalog, extensions .csv and .lcat, folder user://mods/*/translations](images/Text-Localization/insp-catalog-manifest.png)

## The file formats

`load_from_file()` and `save_to_file()` pick the format by extension: `csv`, `json`, `yaml`/`yml`, `toml`, `ini`, `xml` and the binary `lcat`. Saving keeps the row order, so text files round-trip.

**CSV** follows Godot's CSV translation importer: `?context` and `?plural` columns, a `?pluralrule` row with the plural rule per locale, `_` columns are ignored, translations are unescaped (`\n` is a line break).

**JSON, YAML, TOML, INI** use one entry per key with one field per locale; a plural is an array of forms. Fields starting with `_` are not locales: `_context`, `_plural`, `_key` (when the entry name differs from the key, for a second context) and `_type` (resource catalogs). The entry `?catalog` holds the locale order and the plural rules. `ui.csv` as JSON:

```json
{
	"?catalog": { "locales": ["en", "de"] },
	"menu.play": { "en": "Play", "de": "Spielen" },
	"menu.quit": { "en": "Quit", "de": "Beenden" },
	"npc.greeting": { "en": "Greetings, {player_name}!", "de": "Sei gegrüßt, {player_name}!" },
	"enemy.count": { "_plural": "enemy.count.plural", "en": ["{count} enemy", "{count} enemies"], "de": ["{count} Gegner", "{count} Gegner"] }
}
```

**XML** has one `<message>` per key (`key`, `context` and `plural` attributes) and one `<text locale="…">` per locale and plural form.

YAML and TOML return `ERR_UNAVAILABLE` if their module is disabled.

## Using the API

Load the CSV, read a text, add a key and save the binary file.

**GDScript**
```gdscript
var catalog := TextLocalizationCatalog.new()
catalog.load_from_file("res://localization/ui.csv")
print(catalog.key_count, " ", catalog.locales)  # 4 ["en", "de"]
print(catalog.get_text(&"menu.play", "de"))  # Spielen
print(catalog.get_plural_text(&"enemy.count", "en", 3))  # {count} enemies

# A new key, so far only in English: German is now 4 of 5.
catalog.set_text(&"menu.options", "en", "Options")
print(catalog.get_translated_count("de"))  # 4
catalog.save_to_file("res://localization/ui.lcat")
```
**C#**
```csharp
var catalog = new TextLocalizationCatalog();
catalog.LoadFromFile("res://localization/ui.csv");
GD.Print(catalog.KeyCount, " ", string.Join(", ", catalog.Locales)); // 4 en, de
GD.Print(catalog.GetText("menu.play", "de")); // Spielen
GD.Print(catalog.GetPluralText("enemy.count", "en", 3)); // {count} enemies

// A new key, so far only in English: German is now 4 of 5.
catalog.SetText("menu.options", "en", "Options");
GD.Print(catalog.GetTranslatedCount("de")); // 4
catalog.SaveToFile("res://localization/ui.lcat");
```
**C++ (GDExtension)**

godot-cpp only has classes for this engine's own types if you regenerate `extension_api.json` with it, so the C++ examples use `call()`.

```cpp
#include <godot_cpp/classes/class_db_singleton.hpp>
#include <godot_cpp/classes/ref_counted.hpp>
#include <godot_cpp/variant/utility_functions.hpp>

using namespace godot;

void catalog_example() {
	Ref<RefCounted> catalog = ClassDBSingleton::get_singleton()->instantiate("TextLocalizationCatalog");
	catalog->call("load_from_file", "res://localization/ui.csv");
	UtilityFunctions::print(catalog->get("key_count"), " ", catalog->get("locales")); // 4 ["en", "de"]
	UtilityFunctions::print(catalog->call("get_text", StringName("menu.play"), "de")); // Spielen
	UtilityFunctions::print(catalog->call("get_plural_text", StringName("enemy.count"), "en", 3)); // {count} enemies

	// A new key, so far only in English: German is now 4 of 5.
	catalog->call("set_text", StringName("menu.options"), "en", "Options");
	UtilityFunctions::print(catalog->call("get_translated_count", "de")); // 4
	catalog->call("save_to_file", "res://localization/ui.lcat");
}
```

A catalog does not resolve locales: `"de_DE"` does not fall back to `"de"` here. That is the server's job.

## A translation report

Before a release you want to know which texts are missing. This editor script prints every locale of `ui.csv` with its missing keys and writes `ui.lcat` next to it. Run it with **File > Run** in the script editor.

**GDScript**
```gdscript
@tool
extends EditorScript

func _run() -> void:
	var catalog := TextLocalizationCatalog.new()
	catalog.load_from_file("res://localization/ui.csv")
	for locale in catalog.locales:
		var missing := PackedStringArray()
		for row in catalog.get_missing_rows(locale):
			missing.append(catalog.get_key(row))
		print("%s: %d of %d translated, missing %s" % [locale, catalog.get_translated_count(locale), catalog.key_count, missing])
	catalog.save_to_file("res://localization/ui.lcat")
```
**C#**
```csharp
using System.Collections.Generic;
using Godot;

[Tool]
public partial class TranslationReport : EditorScript
{
    public override void _Run()
    {
        var catalog = new TextLocalizationCatalog();
        catalog.LoadFromFile("res://localization/ui.csv");
        foreach (string locale in catalog.Locales)
        {
            var missing = new List<string>();
            foreach (int row in catalog.GetMissingRows(locale))
            {
                missing.Add(catalog.GetKey(row));
            }
            GD.Print($"{locale}: {catalog.GetTranslatedCount(locale)} of {catalog.KeyCount} translated, missing [{string.Join(", ", missing)}]");
        }
        catalog.SaveToFile("res://localization/ui.lcat");
    }
}
```
**C++ (GDExtension)**

Call it from your own editor plugin or tool.

```cpp
#include <godot_cpp/classes/class_db_singleton.hpp>
#include <godot_cpp/classes/ref_counted.hpp>
#include <godot_cpp/variant/utility_functions.hpp>

using namespace godot;

void translation_report() {
	Ref<RefCounted> catalog = ClassDBSingleton::get_singleton()->instantiate("TextLocalizationCatalog");
	catalog->call("load_from_file", "res://localization/ui.csv");
	PackedStringArray locales = catalog->get("locales");
	for (int i = 0; i < locales.size(); i++) {
		PackedInt32Array rows = catalog->call("get_missing_rows", locales[i]);
		PackedStringArray missing;
		for (int j = 0; j < rows.size(); j++) {
			missing.push_back(String(catalog->call("get_key", rows[j])));
		}
		UtilityFunctions::print(locales[i], ": ", catalog->call("get_translated_count", locales[i]), " of ", catalog->get("key_count"), " translated, missing ", missing);
	}
	catalog->call("save_to_file", "res://localization/ui.lcat");
}
```
Output, after `menu.options` was added in English only:

```text
en: 5 of 5 translated, missing []
de: 4 of 5 translated, missing ["menu.options"]
```

When you switch to `ui.lcat`, list it instead of `ui.csv` in the project settings, so the game loads only one of them.

## Further

### Binary format and lazy loading

An `.lcat` file holds a header, the keys, a locale table (locale, plural rule, translated count, offset) and one block per locale. `load()` and `load_from_file()` read only the keys and the table; the texts of a locale are read with one `seek()` when it is first used, or with `load_locale()`. No file stays open. `unload_locale()` frees a locale again, and `locale_loaded(locale)` is emitted on the main thread. A `.tres` or `.res` catalog keeps all locales in memory. Reading one catalog from several threads is safe; changing it while others read is not.

### From Translation and translation_remaps

`TextLocalizationCatalog.add_translation()` takes all messages of a `Translation` (contexts, plural forms, plural rule) into the column of its locale; `to_translations()` returns one `Translation` per locale. An `OptimizedTranslation` does not store its keys and can't be converted. Migration steps: [Localization](Localization#migrate-from-csv-and-translation-files).

### Localized files

A `ResourceLocalizationCatalog` stores, per key (the original path), the path in each locale and the expected type, for example `res://voice/intro.ogg` → `res://voice/de/intro.ogg` for `de`. `add_translation_remaps()` and `to_translation_remaps()` convert from and to the project setting `internationalization/locale/translation_remaps`. In CSV the type goes into a `?type` column. The server for localized files follows with #344.

### Memory

A message costs its UTF-8 bytes, 4 bytes for its offset and its share of the key. With 5000 keys in 12 locales (about 57 bytes of text per message), a `Translation` needs about 380 bytes per message, a catalog 63 to 75. Measured in a game setup: [Text Localization](Text-Localization#performance).

### Platforms

Windows, Linux, macOS, Android, iOS and Web. Only `FileAccess` and `DirAccess` are used: `.lcat` locales are read with `seek()` from the PCK or `user://`, wildcards list folders with `DirAccess`. Loading works single-threaded (Web). In an exported game a `.csv` needs the import mode **Keep File**, or convert it to `.lcat`.

### Reference

- Test project: [`localization-catalogs`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/localization-catalogs), with the example data of this page and runnable Example scenes in GDScript and C#.
- Class reference: [LocalizationCatalog](Class-LocalizationCatalog), [TextLocalizationCatalog](Class-TextLocalizationCatalog), [ResourceLocalizationCatalog](Class-ResourceLocalizationCatalog), [FilesManifest](Class-FilesManifest).
- Formats: [CSV](CSV), [JSON](JSON), [YAML](YAML), [TOML](TOML), [INI](INI), [XML](XML).
- Next: [Text Localization](Text-Localization) reads the catalogs; [Text Insertion](Text-Insertion) fills `{player_name}`.

Issue: #341

## Measurements

Editor build (optimized, debug checks on), Ryzen 9 9900X, Windows. Data: 20 000 keys × 12 locales, ~57 bytes of text per message. Godot numbers from the baseline in issue #340.

| | Godot `Translation` | `OptimizedTranslation` | `LocalizationCatalog` |
|---|---|---|---|
| Bytes per message (all locales loaded) | ~380 | ~72 | **63.9** |
| Load all 12 locales | 2 484 ms / 80 MB | – | **8 ms / 14.6 MB** |
| Load only `en` + `de` | 424 ms / 13.9 MB | – | **3 ms / 2.9 MB** |
| `.lcat` file size | – | – | 14.37 MB (62.8 bytes per message) |
| Generate + save the catalog | – | – | 304 ms + 5 ms |

Keys only: 149 040 bytes for 20 000 keys. Lookup numbers through the server: see [Text Localization](Text-Localization#measurements).
