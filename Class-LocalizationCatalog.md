# LocalizationCatalog

> [!IMPORTANT]
> **CREATED IN:** [0.2.0](Whats-New-0.2.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#341](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/341)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Base class of catalogs that store localized strings per key and locale.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Signals](#signals)<br>
&emsp;4.1\. [locale_loaded(locale: `String`)](#locale_loadedlocale-string)<br>
5\. [Enumerations](#enumerations)<br>
6\. [What Applies When](#what-applies-when)<br>
7\. [Property Descriptions](#property-descriptions)<br>
&emsp;7.1\. [channel](#channel)<br>
&emsp;7.2\. [key_count](#key_count)<br>
&emsp;7.3\. [locales](#locales)<br>
&emsp;7.4\. [note_columns](#note_columns)<br>
8\. [Method Descriptions](#method-descriptions)<br>
&emsp;8.1\. [add_key](#add_key)<br>
&emsp;8.2\. [add_locale](#add_locale)<br>
&emsp;8.3\. [clear](#clear)<br>
&emsp;8.4\. [find_key](#find_key)<br>
&emsp;8.5\. [get_entry](#get_entry)<br>
&emsp;8.6\. [get_file_extensions](#get_file_extensions)<br>
&emsp;8.7\. [get_key](#get_key)<br>
&emsp;8.8\. [get_key_context](#get_key_context)<br>
&emsp;8.9\. [get_missing_rows](#get_missing_rows)<br>
&emsp;8.10\. [get_note](#get_note)<br>
&emsp;8.11\. [get_translated_count](#get_translated_count)<br>
&emsp;8.12\. [has_key](#has_key)<br>
&emsp;8.13\. [has_locale](#has_locale)<br>
&emsp;8.14\. [is_locale_loaded](#is_locale_loaded)<br>
&emsp;8.15\. [load_from_file](#load_from_file)<br>
&emsp;8.16\. [load_from_text](#load_from_text)<br>
&emsp;8.17\. [load_locale](#load_locale)<br>
&emsp;8.18\. [move_key](#move_key)<br>
&emsp;8.19\. [remove_key](#remove_key)<br>
&emsp;8.20\. [remove_locale](#remove_locale)<br>
&emsp;8.21\. [rename_key](#rename_key)<br>
&emsp;8.22\. [save_to_file](#save_to_file)<br>
&emsp;8.23\. [set_entry](#set_entry)<br>
&emsp;8.24\. [set_from_data_table](#set_from_data_table)<br>
&emsp;8.25\. [set_note](#set_note)<br>
&emsp;8.26\. [to_data_table](#to_data_table)<br>
&emsp;8.27\. [to_text](#to_text)<br>
&emsp;8.28\. [unload_locale](#unload_locale)<br>
&emsp;8.29\. [validate](#validate)<br>
9\. [Example](#example)<br>
10\. [Guides](#guides)
<!-- /toc -->

## Description

A `LocalizationCatalog` is a table: one row per key (a key and an optional context) and one column per locale. Rows are addressed by key and context, or by their row number (see `find_key()`).

- [TextLocalizationCatalog](Class-TextLocalizationCatalog) stores texts, [ResourceLocalizationCatalog](Class-ResourceLocalizationCatalog) stores localized resource paths.
- The data is stored compactly: every locale is one column of UTF-8 text with one 4-byte offset per row, so a message costs its text plus 4 bytes (instead of an interned [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html) per message like in [Translation](https://docs.godotengine.org/en/stable/classes/class_translation.html)).
- **Files:** `load_from_file()` and `save_to_file()` choose the format by the file extension.
- The layout of each format, translator notes, the editor and threads: [What Applies When](#what-applies-when).

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.2.0 | `StringName` | [channel](#channel) | `&"interface"` |
| 0.2.0 | `int` | [key_count](#key_count) | `0` |
| 0.2.0 | `PackedStringArray` | [locales](#locales) | `PackedStringArray()` |
| 0.2.0 | `PackedStringArray` | [note_columns](#note_columns) | `PackedStringArray()` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.2.0 | `int` | [add_key](#add_key)(key: `StringName`, context: `StringName` = `&""`) |
| 0.2.0 | `void` | [add_locale](#add_locale)(locale: `String`) |
| 0.2.0 | `void` | [clear](#clear)() |
| 0.2.0 | `int` | [find_key](#find_key)(key: `StringName`, context: `StringName` = `&""`) const |
| 0.2.0 | `Dictionary` | [get_entry](#get_entry)(key: `StringName`, context: `StringName` = `&""`) const |
| 0.2.0 | `PackedStringArray` | [get_file_extensions](#get_file_extensions)() static |
| 0.2.0 | `StringName` | [get_key](#get_key)(row: `int`) const |
| 0.2.0 | `StringName` | [get_key_context](#get_key_context)(row: `int`) const |
| 0.2.0 | `PackedInt32Array` | [get_missing_rows](#get_missing_rows)(locale: `String`) const |
| 0.2.0 | `String` | [get_note](#get_note)(key: `StringName`, context: `StringName` = `&""`, column: `StringName` = `&"notes"`) const |
| 0.2.0 | `int` | [get_translated_count](#get_translated_count)(locale: `String`) const |
| 0.2.0 | `bool` | [has_key](#has_key)(key: `StringName`, context: `StringName` = `&""`) const |
| 0.2.0 | `bool` | [has_locale](#has_locale)(locale: `String`) const |
| 0.2.0 | `bool` | [is_locale_loaded](#is_locale_loaded)(locale: `String`) const |
| 0.2.0 | `Error` | [load_from_file](#load_from_file)(path: `String`) |
| 0.2.0 | `Error` | [load_from_text](#load_from_text)(text: `String`, format: `LocalizationCatalog.TextFormat`) |
| 0.2.0 | `Error` | [load_locale](#load_locale)(locale: `String`) |
| 0.3.0 | `void` | [move_key](#move_key)(key: `StringName`, to_row: `int`, context: `StringName` = `&""`) |
| 0.2.0 | `void` | [remove_key](#remove_key)(key: `StringName`, context: `StringName` = `&""`) |
| 0.2.0 | `void` | [remove_locale](#remove_locale)(locale: `String`) |
| 0.2.1 | `void` | [rename_key](#rename_key)(key: `StringName`, new_key: `StringName`, context: `StringName` = `&""`, new_context: `StringName` = `&""`) |
| 0.2.0 | `Error` | [save_to_file](#save_to_file)(path: `String`) |
| 0.2.0 | `void` | [set_entry](#set_entry)(key: `StringName`, entry: `Dictionary`, context: `StringName` = `&""`) |
| 0.3.0 | `Error` | [set_from_data_table](#set_from_data_table)(table: `DataTable`) |
| 0.2.0 | `void` | [set_note](#set_note)(key: `StringName`, note: `String`, context: `StringName` = `&""`, column: `StringName` = `&"notes"`) |
| 0.3.0 | `DataTable` | [to_data_table](#to_data_table)() const |
| 0.2.0 | `String` | [to_text](#to_text)(format: `LocalizationCatalog.TextFormat`) const |
| 0.2.0 | `void` | [unload_locale](#unload_locale)(locale: `String`) |
| 0.2.0 | `DataResult` | [validate](#validate)(missing_translations: `bool` = `true`) const |

## Signals

### locale_loaded(locale: `String`)

Emitted on the main thread after the texts of `locale` were read from the `.lcat` file.

## Enumerations

- `enum TextFormat`: the text format of `load_from_text()` and `to_text()`.
  - `TEXT_FORMAT_JSON = 0`: an object of entries by key.
  - `TEXT_FORMAT_INI = 1`: one section per key.
  - `TEXT_FORMAT_CSV = 2`: the layout of Godot's CSV translation importer.
  - `TEXT_FORMAT_XML = 3`: a `<catalog>` element with `<message>` elements.
  - `TEXT_FORMAT_TOML = 4`: one entry per key.
  - `TEXT_FORMAT_YAML = 5`: one entry per key.

## What Applies When

| When | What applies |
|---|---|
| The binary `.lcat` format | It stores one block per locale: a catalog loaded from it (also with `load()`) reads only the keys and the locale table; the text of a locale is read when it is first used, or with `load_locale()`. This keeps unused locales out of memory and works from the PCK and `user://` on every platform, including the Web. |
| Saved as `.tres` or `.res` | A catalog stores all locales in one block (no loading per locale). |
| `TEXT_FORMAT_CSV` (`load_from_text()`, `to_text()`, `LocalizationCatalog.TextFormat`) | The layout of Godot's CSV translation importer. Column 0 holds the keys, every other column a locale. A `?context` column holds the context, a `?plural` column the plural key (text catalogs) and starts plural rows, a `?type` column holds the expected type (resource catalogs). Columns starting with `_` are translator notes (the importer ignores them), a row starting with `?pluralrule` holds the plural rule per locale. Translations are unescaped with `String.c_unescape()`, keys are not. The delimiter (`,`, `;` or tab) is the one found most often in the header row. Empty cells and empty locale columns are missing translations, not errors. |
| `TEXT_FORMAT_JSON`, `TEXT_FORMAT_YAML`, `TEXT_FORMAT_TOML`, `TEXT_FORMAT_INI` | One entry per key, `key: {locale: text}`; plural forms are an array. Fields starting with `_` are not locales: `_context`, `_key` (the key, when the entry name differs from it, as for `"BACK@menu"`), `_plural` (text catalogs) or `_type` (resource catalogs); other fields starting with `_` are translator notes. The entry `?catalog` holds `locales` (their order), `plural_rules` and `channel`. In INI, every key is a `[section]`. |
| `TEXT_FORMAT_XML` | `<catalog locales="en,de"><message key="HELLO" context="menu"><text locale="de">Hallo</text></message></catalog>`, one `<text>` per plural form, `<plural_rule locale="de">` elements for the plural rules, `<note name="notes">` elements in a message for translator notes. |
| Translator notes: columns or fields such as `_notes` or `_max_length` | They hold notes per key for translators and tools (see `get_note()`). They are kept by every text format and in `.tres`, but never written to `.lcat`. |
| A catalog is loaded through [ResourceLoader](Class-ResourceLoader) outside the editor (as the localization servers do) | It skips the translator notes, so they cost no memory in a game. `load_from_file()` and `load_from_text()` always keep them. |
| Editor: a catalog is opened in the inspector | It is edited in the Data Tables dock (one row per key, one column per locale and note column, the plural forms of a key in one cell, one per line, undo/redo); the inspector lists the missing keys per locale. |
| Editor: "Use as Text Localization Catalog" / "Use as Resource Localization Catalog" in the FileSystem dock | It adds data files to `ProjectSettings.internationalization/localization/catalog_manifests` and opens them. |
| Editor: Project > Tools > "Convert Project Translations to Catalogs..." | It moves the translations and translation remaps of the Localization tab to catalogs. |
| On export | Text catalogs of the manifests are converted to `.lcat` (see `ProjectSettings.internationalization/localization/export/convert_text_to_binary`). |
| A `.csv` file in a project | It is imported by the CSV translation importer. To read it at runtime with `load_from_file()`, set its import mode to "Keep File (exported as is)", or convert it to `.lcat`. |
| Several threads | Reading the same catalog from several threads is safe (loading a locale is guarded by a lock); changing it while other threads read it is not. |

## Property Descriptions

### channel
`StringName` **channel** = `&"interface"`
- `void set_channel(value: StringName)`
- `StringName get_channel()`

The locale channel the keys of this catalog follow (see [`TranslationServer.set_locale_for()`](Class-TranslationServer#set_locale_for)): `&"interface"`, `&"audio"`, `&"subtitles"` or a custom one. [TextLocalizationCatalog](Class-TextLocalizationCatalog)s use `&"interface"` by default; for [ResourceLocalizationCatalog](Class-ResourceLocalizationCatalog)s an empty channel means the channel of each key's type. Stored in `.tres`, `.lcat`, JSON, YAML, TOML and INI (not in CSV and XML).

### key_count
`int` **key_count** = `0`
- `int get_key_count()`

The number of rows (keys with their context).

### locales
`PackedStringArray` **locales** = `PackedStringArray()`
- `PackedStringArray get_locales()`

The locales of the catalog, in column order, loaded or not.

### note_columns
`PackedStringArray` **note_columns** = `PackedStringArray()`
- `PackedStringArray get_note_columns()`

The names of the translator note columns, without the leading `_`, in the order they were read or added, for example `["notes", "max_length"]`.

## Method Descriptions

### add_key
`int` **add_key**(key: `StringName`, context: `StringName` = `&""`)

Adds a row for `key` and `context` and returns its row number. If the row exists, returns its row number without a change.

### add_locale
`void` **add_locale**(locale: `String`)

Adds an empty column for `locale` (after the existing ones). Nothing happens if the locale exists. Setting a text of a new locale adds its column too.

### clear
`void` **clear**()

Removes all keys and locales.

### find_key
`int` **find_key**(key: `StringName`, context: `StringName` = `&""`) const

Returns the row number of `key` with `context`, or `-1` if the catalog has no such row.

### get_entry
`Dictionary` **get_entry**(key: `StringName`, context: `StringName` = `&""`) const

Returns the row of `key` with `context` as a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) in the shape of one entry of the JSON format: `_key` and `_context` (only for a key with a context), `_plural` or `_type`, one `_<name>` field per translator note, and per locale the text, or an [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) of plural forms. Empty texts and notes are left out. Returns an empty [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) if the key is missing. Loads all locales.

**GDScript**
```gdscript
print(catalog.get_entry("APPLE")) # { "_plural": "APPLES", "en": ["%d apple", "%d apples"], "_notes": "Inventory" }
```

**C#**
```csharp
GD.Print(catalog.GetEntry("APPLE")); // { "_plural": "APPLES", "en": ["%d apple", "%d apples"], "_notes": "Inventory" }
```

### get_file_extensions
`PackedStringArray` **get_file_extensions**() static

Returns the file extensions of catalogs: `lcat` and the text formats (`csv`, `json`, `yaml`, `yml`, `toml`, `ini`, `xml`). Text formats are loaded by [ResourceLoader](Class-ResourceLoader) only with a catalog type hint, for example `ResourceLoader.load("res://texts.json", "TextLocalizationCatalog")`, because they do not name their kind and other loaders own these extensions otherwise. A `.csv` file that Godot imports as [Translation](https://docs.godotengine.org/en/stable/classes/class_translation.html) is not a catalog: set its import to "Keep File".

### get_key
`StringName` **get_key**(row: `int`) const

Returns the key of the row `row` (between `0` and `key_count` - 1).

### get_key_context
`StringName` **get_key_context**(row: `int`) const

Returns the context of the row `row`, or an empty [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html) if the row has no context.

### get_missing_rows
`PackedInt32Array` **get_missing_rows**(locale: `String`) const

Returns the row numbers that have no text in `locale` (all rows if the catalog has no such locale). Loads the locale.

### get_note
`String` **get_note**(key: `StringName`, context: `StringName` = `&""`, column: `StringName` = `&"notes"`) const

Returns the translator note of `key` in the note `column` (the name without the leading `_`: `"notes"` for a `_notes` column), or an empty string. Notes are never used to look up texts.

### get_translated_count
`int` **get_translated_count**(locale: `String`) const

Returns the number of rows that have a text in `locale`. Known without loading the locale (it is stored in the locale table of a `.lcat` file).

### has_key
`bool` **has_key**(key: `StringName`, context: `StringName` = `&""`) const

Returns `true` if the catalog has a row for `key` with `context`.

### has_locale
`bool` **has_locale**(locale: `String`) const

Returns `true` if the catalog has a column for `locale`, loaded or not.

### is_locale_loaded
`bool` **is_locale_loaded**(locale: `String`) const

Returns `true` if the texts of `locale` are in memory. Only a catalog loaded from a `.lcat` file has locales that are not loaded.

### load_from_file
`Error` **load_from_file**(path: `String`)

Replaces the content of this catalog with the file at `path`. The extension selects the format: `lcat` (binary, locales are loaded on first use), `csv`, `json`, `yaml`/`yml`, `toml`, `ini` or `xml`. Returns `ERR_UNAVAILABLE` if the format's module is disabled, `ERR_INVALID_DATA` if a `.lcat` file holds another kind of catalog.

### load_from_text
`Error` **load_from_text**(text: `String`, format: `LocalizationCatalog.TextFormat`)

Replaces the content of this catalog with `text` in the text format `format`. See [What Applies When](#what-applies-when) for the layout of each format. CSV text uses the delimiter found in its header row; a catalog CSV always has a header row. The other text options are the Project Settings `filesystem/resources/text_formats/*`.

### load_locale
`Error` **load_locale**(locale: `String`)

Reads the texts of `locale` from the `.lcat` file the catalog was loaded from, if they are not in memory yet, and emits `locale_loaded`. Getters such as [`TextLocalizationCatalog.get_text()`](Class-TextLocalizationCatalog#get_text) do this automatically.

### move_key
`void` **move_key**(key: `StringName`, to_row: `int`, context: `StringName` = `&""`)

Moves the row of `key` with `context` to the row `to_row`, with its texts, plural forms and notes in all locales. The rows between the old and the new place move by one. Undoing a removal in the editor uses it to put a key back at its place.

### remove_key
`void` **remove_key**(key: `StringName`, context: `StringName` = `&""`)

Removes the row of `key` with `context` from all locales. The rows after it move up by one.

### remove_locale
`void` **remove_locale**(locale: `String`)

Removes the column of `locale`.

### rename_key
`void` **rename_key**(key: `StringName`, new_key: `StringName`, context: `StringName` = `&""`, new_context: `StringName` = `&""`)

Renames the row of `key` with `context` to `new_key` with `new_context`. The row keeps its position, texts, plural forms, plural key and notes. Fails if `key` is missing or `new_key` with `new_context` exists already.

### save_to_file
`Error` **save_to_file**(path: `String`)

Writes the catalog to `path` in the format of its extension (see `load_from_file()`). Loads all locales first.

### set_entry
`void` **set_entry**(key: `StringName`, entry: `Dictionary`, context: `StringName` = `&""`)

Replaces the plural key or expected type, the translator notes and the texts of `key` with `context` by those of `entry` (the shape of `get_entry()`). The key is added if missing, locales and note columns of `entry` are added too; fields the entry does not have are cleared. `_key` and `_context` of `entry` are ignored. The editor uses it for undo and redo: the entry from `get_entry()` before a change restores the key.

**GDScript**
```gdscript
var before = catalog.get_entry("HELLO")
catalog.set_entry("HELLO", { "en": "Hi", "de": "Hallo", "_notes": "Greeting" })
catalog.set_entry("HELLO", before) # Back to the old texts.
```

**C#**
```csharp
var before = catalog.GetEntry("HELLO");
catalog.SetEntry("HELLO", new Godot.Collections.Dictionary { { "en", "Hi" }, { "de", "Hallo" }, { "_notes", "Greeting" } });
catalog.SetEntry("HELLO", before); // Back to the old texts.
```

### set_from_data_table
`Error` **set_from_data_table**(table: `DataTable`)

Replaces the keys, texts and notes with the rows of `table`, the inverse of `to_data_table()`. The table needs a `key` column; `context` and `plural` (`type` in a `ResourceLocalizationCatalog`) are optional. A column named `notes` or starting with `_` is a note column, every other column is a locale. A locale that is not a column is removed, the plural rule of a locale that stays is kept. The table is the only source of the locales. A row without a key is skipped. A row with the key and context of the row above and a number in `plural` holds the further plural forms of that key. The extra column of the other kind of catalog (`type` in a text catalog) is ignored. Emits `Resource.changed`. Returns `ERR_INVALID_PARAMETER` if `table` is `null` and `ERR_INVALID_DATA` if it has no `key` column or has the same key and context twice. In both cases the catalog is not changed.

### set_note
`void` **set_note**(key: `StringName`, note: `String`, context: `StringName` = `&""`, column: `StringName` = `&"notes"`)

Sets the translator note of `key` in the note `column`, adding the key and the column if needed. An empty `note` removes it. `"key"`, `"context"` and the column of the kind (`"plural"` or `"type"`) are reserved.

**GDScript**
```gdscript
catalog.set_note("MENU_START", "Button on the title screen")
catalog.set_note("MENU_START", "12", &"", &"max_length")
catalog.save_to_file("res://translations/menu.csv") # keys,en,_notes,_max_length
```

**C#**
```csharp
catalog.SetNote("MENU_START", "Button on the title screen");
catalog.SetNote("MENU_START", "12", "", "max_length");
catalog.SaveToFile("res://translations/menu.csv"); // keys,en,_notes,_max_length
```

### to_data_table
`DataTable` **to_data_table**() const

Returns a new `DataTable` of the catalog, all columns `String`: `key`, `context`, `plural` (the plural key of a text catalog; `type`, the expected type, in a `ResourceLocalizationCatalog`), one column per locale, `notes` and one column `_name` for every other note column. An empty cell is absent. The further plural forms of a key are extra rows with the same `key` and `context` and `plural` set to `1`, `2` and so on. The table is a copy: changing it does not change the catalog until `set_from_data_table()` is called.

**GDScript**
```gdscript
var table = catalog.to_data_table()
table.set_cell(0, table.find_column("de"), "Hallo")
catalog.set_from_data_table(table)
```

**C#**
```csharp
DataTable table = catalog.ToDataTable();
table.SetCell(0, table.FindColumn("de"), "Hallo");
catalog.SetFromDataTable(table);
```

### to_text
`String` **to_text**(format: `LocalizationCatalog.TextFormat`) const

Returns the catalog as text in `format`, or an empty [String](https://docs.godotengine.org/en/stable/classes/class_string.html) on error (for example a disabled module). Loads all locales. The CSV delimiter is the Project Setting `filesystem/resources/text_formats/csv_delimiter`; JSON is indented with tabs.

### unload_locale
`void` **unload_locale**(locale: `String`)

Frees the texts of `locale`; they are read again from the `.lcat` file when needed. Fails if the locale was changed since loading, or the catalog was not loaded from a `.lcat` file.

### validate
`DataResult` **validate**(missing_translations: `bool` = `true`) const

Checks the catalog. The [DataResult](Class-DataResult) is ok when nothing is wrong. Otherwise its error is `ERR_INVALID_DATA`, its error message is the first problem and its warnings list every problem as a line of text:

- A key without text in a locale (only with `missing_translations`): `"hello" has no "de" translation.`
- A key defined more than once in the text it was last loaded from (CSV rows, or entries whose `_key` and `_context` repeat another entry): `"hello" is defined more than once; the definitions are merged.`
- A locale that is not a standard locale code of a known language.

After `load_from_file()` with a text file, the error line is the line of the first problem and every warning starts with its line, for example `Line 4: "hello" has no "de" translation.` Lines start at 1. Without a file (`load_from_text()`, a binary `.lcat`, keys added later) the error line is `0` and the warnings name no line. The name of an entry is `key` or `key@context`. `get_translated_count()` counts the missing texts.

**GDScript**
```gdscript
var result = catalog.validate()
for problem in result.get_warnings():
	print(problem)
```

**C#**
```csharp
DataResult result = catalog.Validate();
foreach (string problem in result.GetWarnings())
{
	GD.Print(problem);
}
```

## Example

**GDScript**
```gdscript
var catalog = TextLocalizationCatalog.new()
catalog.load_from_file("res://translations/ui.csv")
catalog.save_to_file("user://ui.lcat")

var lazy = load("user://ui.lcat") as TextLocalizationCatalog
print(lazy.is_locale_loaded("de")) # false
print(lazy.get_text("HELLO", "de")) # Loads "de" only.
```

**C#**
```csharp
var catalog = new TextLocalizationCatalog();
catalog.LoadFromFile("res://translations/ui.csv");
catalog.SaveToFile("user://ui.lcat");

var lazy = GD.Load<TextLocalizationCatalog>("user://ui.lcat");
GD.Print(lazy.IsLocaleLoaded("de")); // false
GD.Print(lazy.GetText("HELLO", "de")); // Loads "de" only.
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/resource_loader.hpp>
#include <godot_cpp/classes/text_localization_catalog.hpp>

Ref<TextLocalizationCatalog> catalog;
catalog.instantiate();
catalog->load_from_file("res://translations/ui.csv");
catalog->save_to_file("user://ui.lcat");

Ref<TextLocalizationCatalog> lazy = ResourceLoader::get_singleton()->load("user://ui.lcat");
UtilityFunctions::print(lazy->is_locale_loaded("de")); // false
UtilityFunctions::print(lazy->get_text("HELLO", "de")); // Loads "de" only.
```

## Guides

- [Guide: Localization catalogs](Localization-Catalogs)
- [Locale Channels](Locale-Channels)
- [Editing Catalogs](Localization-Editor)
- [Localization](Localization)
