# LocalizationCatalog

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

**Inherited By:** [TextLocalizationCatalog](Class-TextLocalizationCatalog), [ResourceLocalizationCatalog](Class-ResourceLocalizationCatalog)

Base class of catalogs that store localized strings per key and locale.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Signals](#signals)<br>
&emsp;5.1\. [locale_loaded(locale: `String`)](#locale_loadedlocale-string)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [key_count](#key_count)<br>
&emsp;6.2\. [locales](#locales)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [add_key](#add_key)<br>
&emsp;7.2\. [add_locale](#add_locale)<br>
&emsp;7.3\. [clear](#clear)<br>
&emsp;7.4\. [find_key](#find_key)<br>
&emsp;7.5\. [get_key](#get_key)<br>
&emsp;7.6\. [get_key_context](#get_key_context)<br>
&emsp;7.7\. [get_missing_rows](#get_missing_rows)<br>
&emsp;7.8\. [get_translated_count](#get_translated_count)<br>
&emsp;7.9\. [has_key](#has_key)<br>
&emsp;7.10\. [has_locale](#has_locale)<br>
&emsp;7.11\. [is_locale_loaded](#is_locale_loaded)<br>
&emsp;7.12\. [load_from_file](#load_from_file)<br>
&emsp;7.13\. [load_from_text](#load_from_text)<br>
&emsp;7.14\. [load_locale](#load_locale)<br>
&emsp;7.15\. [remove_key](#remove_key)<br>
&emsp;7.16\. [remove_locale](#remove_locale)<br>
&emsp;7.17\. [save_to_file](#save_to_file)<br>
&emsp;7.18\. [to_text](#to_text)<br>
&emsp;7.19\. [unload_locale](#unload_locale)
<!-- /toc -->

## Description

A `LocalizationCatalog` is a table: one row per key (a key and an optional context) and one column per locale. [TextLocalizationCatalog](Class-TextLocalizationCatalog) stores texts, [ResourceLocalizationCatalog](Class-ResourceLocalizationCatalog) stores localized resource paths. Rows are addressed by key and context, or by their row number (see [`find_key()`](#find_key)).

The data is stored compactly: every locale is one column of UTF-8 text with one 4-byte offset per row, so a message costs its text plus 4 bytes (instead of an interned [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html) per message like in [Translation](https://docs.godotengine.org/en/stable/classes/class_translation.html)).

**Files.** `load_from_file()` and `save_to_file()` choose the format by the file extension. The binary `.lcat` format stores one block per locale: a catalog loaded from it (also with `load()`) reads only the keys and the locale table; the text of a locale is read when it is first used, or with `load_locale()`. This keeps unused locales out of memory and works from the PCK and `user://` on every platform, including the Web.

**Text formats** (`load_from_text()`, `to_text()`, [ResourceTextSerializer.Format](Class-ResourceTextSerializer)):

- CSV: the layout of Godot's CSV translation importer. Column 0 holds the keys, every other column a locale. A `?context` column holds the context, a `?plural` column the plural key (text catalogs) and starts plural rows, a `?type` column holds the expected type (resource catalogs). Columns starting with `_` are ignored, a row starting with `?pluralrule` holds the plural rule per locale. Translations are unescaped with `String.c_unescape()`, keys are not.
- JSON, YAML, TOML, INI: one entry per key, `key: {locale: text}`; plural forms are an array. Fields starting with `_` are not locales: `_context`, `_key` (the key, when the entry name differs from it, as for `"BACK@menu"`), `_plural` (text catalogs) or `_type` (resource catalogs). The entry `?catalog` holds `locales` (their order) and `plural_rules`. In INI, every key is a `[section]`.
- XML: `<catalog locales="en,de"><message key="HELLO" context="menu"><text locale="de">Hallo</text></message></catalog>`, one `<text>` per plural form, `<plural_rule locale="de">` elements for the plural rules.

Saved as `.tres` or `.res`, a catalog stores all locales in one block (no loading per locale).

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

**Note:** `.csv` files in a project are imported by the CSV translation importer. To read them at runtime with `load_from_file()`, set their import mode to "Keep File (exported as is)", or convert them to `.lcat`.

**Note:** Reading the same catalog from several threads is safe (loading a locale is guarded by a lock); changing it while other threads read it is not.

## Tutorials

- [Guide: 341-feature-localization-catalog](341-feature-localization-catalog)

## Properties

| Type | Name | Default |
|---|---|---|
| `int` | [key_count](#key_count) |  |
| `PackedStringArray` | [locales](#locales) |  |

## Methods

| Return | Signature |
|---|---|
| `int` | [add_key](#add_key)(key: `StringName`, context: `StringName` = `""`) |
| `void` | [add_locale](#add_locale)(locale: `String`) |
| `void` | [clear](#clear)() |
| `int` | [find_key](#find_key)(key: `StringName`, context: `StringName` = `""`) const |
| `StringName` | [get_key](#get_key)(row: `int`) const |
| `StringName` | [get_key_context](#get_key_context)(row: `int`) const |
| `PackedInt32Array` | [get_missing_rows](#get_missing_rows)(locale: `String`) const |
| `int` | [get_translated_count](#get_translated_count)(locale: `String`) const |
| `bool` | [has_key](#has_key)(key: `StringName`, context: `StringName` = `""`) const |
| `bool` | [has_locale](#has_locale)(locale: `String`) const |
| `bool` | [is_locale_loaded](#is_locale_loaded)(locale: `String`) const |
| `Error` | [load_from_file](#load_from_file)(path: `String`) |
| `Error` | [load_from_text](#load_from_text)(text: `String`, format: `ResourceTextSerializer.Format`) |
| `Error` | [load_locale](#load_locale)(locale: `String`) |
| `void` | [remove_key](#remove_key)(key: `StringName`, context: `StringName` = `""`) |
| `void` | [remove_locale](#remove_locale)(locale: `String`) |
| `Error` | [save_to_file](#save_to_file)(path: `String`) |
| `String` | [to_text](#to_text)(format: `ResourceTextSerializer.Format`) const |
| `void` | [unload_locale](#unload_locale)(locale: `String`) |

## Signals

### locale_loaded(locale: `String`)

Emitted on the main thread after the texts of `locale` were read from the `.lcat` file.

## Property Descriptions

### key_count
`int` **key_count**
- `int get_key_count()`

The number of rows (keys with their context). Read-only.

### locales
`PackedStringArray` **locales**
- `PackedStringArray get_locales()`

The locales of the catalog, in column order, loaded or not. Read-only.

## Method Descriptions

### add_key
`int` **add_key**(key: `StringName`, context: `StringName` = `""`)

Adds a row for `key` and `context` and returns its row number. If the row exists, returns its row number without a change.

### add_locale
`void` **add_locale**(locale: `String`)

Adds an empty column for `locale` (after the existing ones). Nothing happens if the locale exists. Setting a text of a new locale adds its column too.

### clear
`void` **clear**()

Removes all keys and locales.

### find_key
`int` **find_key**(key: `StringName`, context: `StringName` = `""`) const

Returns the row number of `key` with `context`, or `-1` if the catalog has no such row.

### get_key
`StringName` **get_key**(row: `int`) const

Returns the key of the row `row` (between `0` and `key_count` - 1).

### get_key_context
`StringName` **get_key_context**(row: `int`) const

Returns the context of the row `row`, or an empty [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html) if the row has no context.

### get_missing_rows
`PackedInt32Array` **get_missing_rows**(locale: `String`) const

Returns the row numbers that have no text in `locale` (all rows if the catalog has no such locale). Loads the locale.

### get_translated_count
`int` **get_translated_count**(locale: `String`) const

Returns the number of rows that have a text in `locale`. Known without loading the locale (it is stored in the locale table of a `.lcat` file).

### has_key
`bool` **has_key**(key: `StringName`, context: `StringName` = `""`) const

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
`Error` **load_from_text**(text: `String`, format: `ResourceTextSerializer.Format`)

Replaces the content of this catalog with `text` in the text format `format`. See the class description for the layout of each format.

### load_locale
`Error` **load_locale**(locale: `String`)

Reads the texts of `locale` from the `.lcat` file the catalog was loaded from, if they are not in memory yet, and emits `locale_loaded`. Getters such as [`TextLocalizationCatalog.get_text()`](Class-TextLocalizationCatalog#get_text) do this automatically.

### remove_key
`void` **remove_key**(key: `StringName`, context: `StringName` = `""`)

Removes the row of `key` with `context` from all locales. The rows after it move up by one.

### remove_locale
`void` **remove_locale**(locale: `String`)

Removes the column of `locale`.

### save_to_file
`Error` **save_to_file**(path: `String`)

Writes the catalog to `path` in the format of its extension (see [`load_from_file()`](#load_from_file)). Loads all locales first.

### to_text
`String` **to_text**(format: `ResourceTextSerializer.Format`) const

Returns the catalog as text in `format`, or an empty [String](https://docs.godotengine.org/en/stable/classes/class_string.html) on error (for example a disabled module). Loads all locales.

### unload_locale
`void` **unload_locale**(locale: `String`)

Frees the texts of `locale`; they are read again from the `.lcat` file when needed. Fails if the locale was changed since loading, or the catalog was not loaded from a `.lcat` file.
