# Editing Catalogs

A localization catalog is a table, and you edit it like one. Open a `TextLocalizationCatalog` or `ResourceLocalizationCatalog` and the **CSV Table** dock shows one row per key and one column per locale; the Inspector tells you what is still missing. The same data is available from scripts: `get_entry()`, `set_entry()`, `get_note()`, `set_note()`, `validate()` and `to_po()`. The catalogs themselves: [Localization Catalogs](Localization-Catalogs); the files they come from are listed in a [FilesManifest](File-Manifests) in the project settings.

<!-- toc -->
**Contents**

1\. [Open a catalog](#open-a-catalog)<br>
2\. [Edit in the table](#edit-in-the-table)<br>
3\. [Validation](#validation)<br>
4\. [The Inspector summary](#the-inspector-summary)<br>
5\. [Use a data file as a catalog](#use-a-data-file-as-a-catalog)<br>
6\. [Convert project translations](#convert-project-translations)<br>
7\. [Export as .lcat](#export-as-lcat)<br>
8\. [POT and PO files](#pot-and-po-files)<br>
9\. [Using the API](#using-the-api)<br>
10\. [A complete example: fill the missing French texts](#a-complete-example-fill-the-missing-french-texts)<br>
11\. [Further](#further)<br>
&emsp;11.1\. [Platforms](#platforms)<br>
&emsp;11.2\. [Reference](#reference)<br>
12\. [Measurements](#measurements)
<!-- /toc -->

## Open a catalog

Take this UI table, `ui_missing.csv`: one row per key, one column per locale, the French column not finished yet. The test project has it in its `localization-editor/resources/` folder, so you can follow along click by click.

```text
keys,?plural,_notes,en,de,fr
menu.play,,button,Play,Spielen,Jouer
menu.quit,,button,Quit,Beenden,
npc.greeting,,provider,"Greetings, {player_name}!","Sei gegrüßt, {player_name}!",
enemy.count,enemy.count.plural,plural,{count} enemy,{count} Gegner,{count} ennemi
,,,{count} enemies,{count} Gegner,{count} ennemis
```

1. Right-click `ui_missing.csv` in the FileSystem dock and choose **Use as Text Localization Catalog** (see [below](#use-a-data-file-as-a-catalog) for what this does). An `.lcat` or `.tres` catalog needs no such step.
2. Double-click the file. The **CSV Table** dock opens the table in *catalog mode*, and the Inspector shows the catalog. The red cells are the missing `fr` texts; `enemy.count` has a second row for its plural form.

The table has a column for the key, the context and the plural key (in a resource catalog: the expected resource type), one column per locale and one per translator note column such as `_notes`. A key with plural forms has child rows: the row of the key holds the first form, the child rows `form 1`, `form 2`, ... the others. Which forms a locale needs follows its plural rule.

![CSV Table dock in catalog mode: columns key, context, plural key, en, de, fr and a notes column; the row enemy.count has a child row for the second plural form, two fr cells are red](images/Localization-Editor/csv-table-catalog.png)

## Edit in the table

- **Edit a cell:** double-click it, type, press Enter. One edit is one undo step.
- **Add a key:** **Add Key** adds an empty row at the end; type the key (and a context if you need one).
- **Remove keys:** select cells of the keys, press Delete or click **Remove Keys**.
- **Add a locale:** **Add Locale...** opens a dialog where you pick a language and, if you need them, a script and a country (`fr`, `pt_BR`); the locale becomes a column. **Remove Locale Column** (or the context menu of a locale header) removes the locale of the selected column.
- **Add a note column:** type a name into the **Note column** field, for example `max_length`, and click **Add Note Column**; it is stored as `_max_length`.
- **Resource paths:** in a resource catalog, drag a file from the FileSystem dock onto a locale cell to fill in its path.
- **Paste:** copy cells from a spreadsheet and paste them into the table; tab-separated cells fill a block starting at the selected cell. The paste is one undo step.
- **Undo / redo:** `Ctrl+Z` / `Ctrl+Y`. Every change is one or more `set_entry()` calls in the undo history of the catalog: the global history for a catalog saved as its own file, the scene's history for a new catalog that is not saved yet.
- **Save:** **Save** or `Ctrl+S` writes the catalog in the format of its file (`csv`, `json`, `yaml`, `toml`, `ini`, `xml`, `lcat`, `tres`). A CSV you marked as a catalog is saved in place, as CSV.

The table stays open while you click other files in the FileSystem dock, so you can look something up and come back; it is replaced only when you open another table, and closed when its file is deleted or moved. The status line at the bottom shows the result of your last action; the next change clears it.

Renaming a key, and undoing the removal of a key, put the key at the end of the catalog: `set_entry()` does not store the row order. If the order matters, sort in the source file.

## Validation

The table validates the catalog a moment after you stop typing (the same check as `validate()`):

- a **missing translation** colors the cell; the tooltip names the key and the locale,
- a **duplicate key** (a key defined twice in the file you loaded) colors the key cell; the definitions were merged,
- an **invalid locale** colors the header of a column whose code is not a known language.

The red cells above are the missing `fr` texts. The status line at the bottom lists the missing translations per locale, for example `Missing translations: de: 3, fr: 12`. Issues carry the line of their key in the source file when the catalog was loaded from a text file, so you can jump to it in the script editor.

## The Inspector summary

The Inspector of a catalog shows `key_count`, `locales` and `note_columns`, and one read-only property per locale, `summary/<locale>`:

```
summary/de   18 of 20 translated (90%), 2 missing
```

The numbers come from the file's locale table, so no locale is loaded for them.

![Inspector of ui_missing.csv: 2 issues, fr: 2 missing, Key Count 4, Summary per locale](images/Localization-Editor/insp-catalog.png)

Click the catalog file once in the FileSystem dock to see this. The list above the properties follows your edits in the table a moment after you stop typing, and shows:

- the **missing keys per locale** (the first 100, with the number of the rest),
- the same issue and missing counts as the status line of the Data Tables dock.

**Save POT...** for text catalogs is in the **Table** menu of the Data Tables dock, see [POT and PO files](#pot-and-po-files).

The Inspector has no dock button: the **Data Tables** dock opens by itself with the catalog ([Data Docks](Data-Docks#translations)).

## Use a data file as a catalog

A CSV, JSON, YAML, TOML, INI or XML file in your project is not a catalog until you say so.

1. Right-click the file in the FileSystem dock and choose **Use as Text Localization Catalog** (texts) or **Use as Resource Localization Catalog** (resource paths per locale).
2. A `.csv` is reimported as **Keep File (exported as is)**, so Godot no longer turns it into a `Translation`. Other formats are not imported anyway.
3. The file is added to a `FilesManifest` listed in **Project Settings > Internationalization > Localization > Catalog Manifests**. There is one manifest per kind (text, resource); it is created on first use. A file can be in only one of them: a file already used as a text catalog can't also be used as a resource catalog.

   ![Project Settings, Internationalization > Localization: Catalog Manifests, an empty array of FilesManifest, and Export > Convert Text to Binary on](images/Localization-Editor/ps-localization-catalogs.png)

4. The catalog opens in the Inspector and the table.

No importer is involved: your file stays the source you edit, and the export converts it ([next but one section](#export-as-lcat)).

## Convert project translations

Open **Project > Tools > Convert Project Translations to Catalogs...** to move what the **Localization** tab of the Project Settings holds into catalogs:

- *Translations* (`internationalization/locale/translations`): the CSV that an imported `.translation` came from is used directly (switched to **Keep File**, contexts, plural forms and notes kept). Other translations (`.po`, `.mo`, `.translation`) are merged into `res://localization/translations.csv` with `add_translation()`.
- *Translation Remaps* (`translation_remaps`): merged into `res://localization/resource_remaps.csv` with `add_translation_remaps()`. Running the conversion again adds to this file instead of replacing it.
- Both CSV files are added to the catalog manifests; the converted entries are removed from the two project settings, and the project settings are saved.

You see one confirmation dialog with the list of files first. The conversion writes files and changes the project settings, and it has **no undo**: commit your project before you run it.

## Export as .lcat

With **Project Settings > Internationalization > Localization > Export > Convert Text To Binary** (`internationalization/localization/export/convert_text_to_binary`, on by default), the text catalogs of the manifests are exported as binary `.lcat` files: the text is parsed once in the editor, and the game reads only the keys and one locale at a time. The original path keeps working through a remap, so manifests and `load()` need no change. Catalogs that are already `.lcat`, `.tres` or `.res` are exported unchanged. Switch the setting off to export the text files as they are.

## POT and PO files

`TextLocalizationCatalog.to_po(locale = "")` writes the gettext format:

- an empty `locale` gives a **template** (POT): every `msgid` with an empty `msgstr` (and `msgstr[N]` per plural form),
- a locale gives a **PO** file with its texts, its plural rule as `Plural-Forms` and a `Language` header.

Contexts become `msgctxt`, plural keys `msgid_plural`, notes `#.` comments. Godot loads the PO file as a `Translation`, so you can hand the template to a translation tool and use its result. **Table > Save POT...** in the Data Tables dock writes the template.

## Using the API

Read a key, change it, undo the change, check the catalog, write the template.

**GDScript**
```gdscript
var catalog := TextLocalizationCatalog.new()
catalog.load_from_file("res://localization/ui.csv")

var before := catalog.get_entry(&"menu.play")
print(before)  # { "_notes": "Main menu button", "en": "Play", "de": "Spielen" }
catalog.set_entry(&"menu.play", { "en": "Start", "de": "Starten" })
catalog.set_entry(&"menu.play", before)  # Undo: the old entry restores the key.

# A plural key: the forms are an Array.
catalog.set_entry(&"enemy.count", { "_plural": "enemy.count.plural", "en": ["{count} enemy", "{count} enemies"] })

# Rename: remove + set (the key moves to the end).
var entry := catalog.get_entry(&"menu.quit")
catalog.remove_key(&"menu.quit")
catalog.set_entry(&"menu.exit", entry)

# Translator notes: the default column is `_notes`, another one is named by the last argument.
catalog.set_note(&"menu.play", "Main menu button")
catalog.set_note(&"menu.play", "12", &"", &"max_length")  # column _max_length
print(catalog.get_note(&"menu.play"))  # Main menu button

# Validate. Options limit the issues.
var options := DataTableValidationOptions.new()
options.max_issues = -1  # All issues (the default is 1000).
var result := catalog.validate(options)
for i in result.get_issue_count():
	print(result.get_issue_path(i), " ", result.get_issue_field(i), " line ", result.get_issue_line(i))

# CSV with ; as delimiter, and the POT.
var csv := CSV.new()
csv.delimiter = ";"
print(catalog.to_text(ResourceTextSerializer.FORMAT_CSV, csv))
FileAccess.open("res://localization/ui.pot", FileAccess.WRITE).store_string(catalog.to_po())
```

**C#**
```csharp
var catalog = new TextLocalizationCatalog();
catalog.LoadFromFile("res://localization/ui.csv");

var before = catalog.GetEntry("menu.play");
GD.Print(before);
catalog.SetEntry("menu.play", new Godot.Collections.Dictionary { { "en", "Start" }, { "de", "Starten" } });
catalog.SetEntry("menu.play", before); // Undo.

var entry = catalog.GetEntry("menu.quit");
catalog.RemoveKey("menu.quit");
catalog.SetEntry("menu.exit", entry);

catalog.SetNote("menu.play", "Main menu button", "", "notes");
catalog.SetNote("menu.play", "12", "", "max_length"); // Column _max_length.
GD.Print(catalog.GetNote("menu.play", "", "notes"));

var options = new DataTableValidationOptions { MaxIssues = -1 };
DataTableValidation result = catalog.Validate(options);
for (int i = 0; i < result.GetIssueCount(); i++)
{
	GD.Print($"{result.GetIssuePath(i)} {result.GetIssueField(i)} line {result.GetIssueLine(i)}");
}

var csvOptions = new SerializerOptions { CsvDelimiter = ";" };
GD.Print(catalog.ToText(ResourceTextSerializer.Format.Csv, csvOptions));
using var file = FileAccess.Open("res://localization/ui.pot", FileAccess.ModeFlags.Write);
file.StoreString(catalog.ToPo());
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/data_table_validation.hpp>
#include <godot_cpp/classes/data_validation_options.hpp>
#include <godot_cpp/classes/file_access.hpp>
#include <godot_cpp/classes/text_localization_catalog.hpp>

Ref<TextLocalizationCatalog> catalog;
catalog.instantiate();
catalog->load_from_file("res://localization/ui.csv");

Dictionary before = catalog->get_entry("menu.play");
Dictionary changed;
changed["en"] = "Start";
changed["de"] = "Starten";
catalog->set_entry("menu.play", changed);
catalog->set_entry("menu.play", before); // Undo.

catalog->set_note("menu.play", "Main menu button");
catalog->set_note("menu.play", "12", "", "max_length"); // Column _max_length.

Ref<DataTableValidationOptions> options;
options.instantiate();
options->set_max_issues(-1);
Ref<DataTableValidation> result = catalog->validate(options);
for (int i = 0; i < result->get_issue_count(); i++) {
	UtilityFunctions::print(result->get_issue_path(i), " line ", result->get_issue_line(i));
}

Ref<FileAccess> file = FileAccess::open("res://localization/ui.pot", FileAccess::WRITE);
file->store_string(catalog->to_po());
```

A note is a text for translators in a column such as `_notes` or `_max_length`; it is never used to look up a text, and an empty note removes it. `set_note()` adds the key and the column when needed; the names `key`, `context`, `plural` and `type` are reserved. `get_entry()` returns an empty `Dictionary` for a missing key; `_key` and `_context` appear only for keys with a context, and empty texts and notes are left out. `set_entry()` clears every field the entry does not have. Lines in `validate()` need a catalog that was loaded from a text file through `ResourceLoader` (`load()`); a catalog from `load_from_text()` has no file and gives no lines.

## A complete example: fill the missing French texts

Load `ui_missing.csv`, fill every missing French text with a marked copy of the English one, save the catalog and the POT template. The same keys and the same file as in the table above.

**GDScript**
```gdscript
extends Node

func _ready() -> void:
	var catalog := TextLocalizationCatalog.new()
	catalog.load_from_file("res://localization/ui_missing.csv")
	print("fr before: %d of %d translated" % [catalog.get_translated_count("fr"), catalog.key_count])

	# Fill every missing French text with a marked copy of the English one.
	for row in catalog.get_missing_rows("fr"):
		var key := catalog.get_key(row)
		var english := catalog.get_text(key, "en")
		catalog.set_text(key, "fr", "[TODO] " + english)
		print("filled ", key)

	print("fr after: %d of %d translated" % [catalog.get_translated_count("fr"), catalog.key_count])
	catalog.save_to_file("user://ui_filled.csv")
	FileAccess.open("user://ui.pot", FileAccess.WRITE).store_string(catalog.to_po())
```

**C#**
```csharp
using Godot;

public partial class FillMissing : Node
{
    public override void _Ready()
    {
        var catalog = new TextLocalizationCatalog();
        catalog.LoadFromFile("res://localization/ui_missing.csv");
        GD.Print($"fr before: {catalog.GetTranslatedCount("fr")} of {catalog.KeyCount} translated");

        foreach (int row in catalog.GetMissingRows("fr"))
        {
            StringName key = catalog.GetKey(row);
            string english = catalog.GetText(key, "en", "");
            catalog.SetText(key, "fr", "[TODO] " + english, "");
            GD.Print("filled ", key);
        }

        GD.Print($"fr after: {catalog.GetTranslatedCount("fr")} of {catalog.KeyCount} translated");
        catalog.SaveToFile("user://ui_filled.csv");
        using var file = FileAccess.Open("user://ui.pot", FileAccess.ModeFlags.Write);
        file.StoreString(catalog.ToPo());
    }
}
```

**C++ (GDExtension)**
```cpp
Ref<TextLocalizationCatalog> catalog;
catalog.instantiate();
catalog->load_from_file("res://localization/ui_missing.csv");
UtilityFunctions::print("fr before: ", catalog->get_translated_count("fr"), " of ", catalog->get_key_count());

PackedInt32Array missing = catalog->get_missing_rows("fr");
for (int i = 0; i < missing.size(); i++) {
	StringName key = catalog->get_key(missing[i]);
	catalog->set_text(key, "fr", "[TODO] " + String(catalog->get_text(key, "en")));
	UtilityFunctions::print("filled ", key);
}

UtilityFunctions::print("fr after: ", catalog->get_translated_count("fr"), " of ", catalog->get_key_count());
catalog->save_to_file("user://ui_filled.csv");
Ref<FileAccess> file = FileAccess::open("user://ui.pot", FileAccess::WRITE);
file->store_string(catalog->to_po());
```

Output:

```text
fr before: 2 of 4 translated
filled menu.quit
filled npc.greeting
fr after: 4 of 4 translated
```

`user://ui_filled.csv` now has `[TODO] Quit` and `[TODO] Greetings, {player_name}!` in the `fr` column; open it in the table to translate them for real.

## Further

### Platforms

The runtime parts (`get_entry()`, `set_entry()`, `validate()`, `to_po()`, CSV delimiters, `.lcat` from the export) are core code without threads or file watching: Windows, Linux, macOS, Android, iOS and Web. The table dock, the Inspector summary, the FileSystem menu, the conversion and the export plugin belong to the editor and run where the editor runs: desktop, and the Web editor (no threads used).

### Reference

- Test project: [`localization-editor`](https://github.com/TruelyMostWanted/godot-custom-build-project/tree/main/guides/localization-editor), with the example data of this page and runnable Example scenes in GDScript and C#.
- Class reference: [LocalizationCatalog](Class-LocalizationCatalog), [TextLocalizationCatalog](Class-TextLocalizationCatalog), [ResourceLocalizationCatalog](Class-ResourceLocalizationCatalog), [DataTableValidation](Class-DataTableValidation), [DataTableValidationOptions](Class-DataTableValidationOptions).
- Guides: [Localization Catalogs](Localization-Catalogs), [CSV](CSV) (the table dock), [Text Localization](Text-Localization).

Issue: #346

## Measurements

Benchmark: `godot-custom-build-project/unit-tests/localization-editor` (check scripts, BENCH lines).

| Metric | GDScript | C# |
|---|---|---|
| `validate()` default options (stops at 1,000 issues) | 0.9 ms | 1.1 ms |
| `validate()` without limit (22,000 issues) | 18.2 ms | 24.8 ms |
| One table page: 500 × `get_entry()` | 2.8 ms | 3.6 ms |
| Inspector missing list: `get_missing_rows()` × 12 locales | 0.4 ms | 1.0 ms |
| `to_po("de")` (1.18 MB) | 29.7 ms | 39.0 ms |

Windows 11, editor build, 2026-11-27. Data set: 20,000 keys × 12 locales, 90 % filled. The inspector and the table dock only touch one page and the missing counts, so opening them stays in the low milliseconds even for this catalog.
