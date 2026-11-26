# LocalizationServer

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

**Inherited By:** [TextLocalizationServer](Class-TextLocalizationServer)

Abstract base of the localization servers: catalog layers, the locale and its fallback chain.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Signals](#signals)<br>
&emsp;5.1\. [catalogs_changed()](#catalogs_changed)<br>
&emsp;5.2\. [locale_changed(locale: `String`, previous_locale: `String`)](#locale_changedlocale-string-previous_locale-string)<br>
&emsp;5.3\. [locale_loaded(locale: `String`)](#locale_loadedlocale-string)<br>
6\. [Project Settings](#project-settings)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [add_catalog](#add_catalog)<br>
&emsp;7.2\. [add_catalog_list](#add_catalog_list)<br>
&emsp;7.3\. [clear_catalogs](#clear_catalogs)<br>
&emsp;7.4\. [get_available_locales](#get_available_locales)<br>
&emsp;7.5\. [get_catalogs](#get_catalogs)<br>
&emsp;7.6\. [get_fallback_locale](#get_fallback_locale)<br>
&emsp;7.7\. [get_key_count](#get_key_count)<br>
&emsp;7.8\. [get_locale](#get_locale)<br>
&emsp;7.9\. [get_locale_chain](#get_locale_chain)<br>
&emsp;7.10\. [has_catalog](#has_catalog)<br>
&emsp;7.11\. [load_project_catalogs](#load_project_catalogs)<br>
&emsp;7.12\. [remove_catalog](#remove_catalog)<br>
&emsp;7.13\. [set_locale](#set_locale)<br>
8\. [Examples](#examples)
<!-- /toc -->

## Description

`LocalizationServer` is the abstract base of the localization servers. It cannot be instantiated; use a subclass such as [TextLocalizationServer](Class-TextLocalizationServer). A `ResourceLocalizationServer` for localized files is planned (#344).

A server holds [LocalizationCatalog](Class-LocalizationCatalog) layers, each with a priority, and one key index over all layers. Each server only takes catalogs of its own class. Which text or resource is used for a key is decided by two rules:

1. The locale chain first: `get_locale_chain("de_DE")` is `de_DE`, `de` and then the fallback locale. A text of the exact locale beats a text of the language.
2. Then the layer priority: higher wins; with equal priority, the catalog added later wins.

The locale lives in `TranslationServer` (the single source), so the static methods `set_locale()` and `get_locale()` forward to it, and a call of `TranslationServer.set_locale()` (or the editor, or `--language`) reaches the servers as well. `locale_changed` is emitted once per change.

`.lcat` catalogs are read on demand: the server only keeps the columns of the active locale chain loaded and unloads the columns of other locales on a locale change.

**Note:** Readers of a server are lock-free (they read an immutable snapshot). Catalog and locale changes run on the main thread; calls from other threads are deferred. Signals are emitted on the main thread.

## Tutorials

- [Guide: Text localization](Text-Localization)
- [Guide: Localization catalogs](Localization-Catalogs)

## Properties

This class has no properties.

## Methods

| Return | Signature |
|---|---|
| `void` | [add_catalog](#add_catalog)(catalog: `LocalizationCatalog`, priority: `int` = 0) |
| `int` | [add_catalog_list](#add_catalog_list)(list: `LocalizationCatalogList`) |
| `void` | [clear_catalogs](#clear_catalogs)() |
| `PackedStringArray` | [get_available_locales](#get_available_locales)() const |
| `Array[LocalizationCatalog]` | [get_catalogs](#get_catalogs)() const |
| `String` | [get_fallback_locale](#get_fallback_locale)() static |
| `int` | [get_key_count](#get_key_count)() const |
| `String` | [get_locale](#get_locale)() static |
| `PackedStringArray` | [get_locale_chain](#get_locale_chain)(locale: `String`) static |
| `bool` | [has_catalog](#has_catalog)(catalog: `LocalizationCatalog`) const |
| `int` | [load_project_catalogs](#load_project_catalogs)() |
| `void` | [remove_catalog](#remove_catalog)(catalog: `LocalizationCatalog`) |
| `void` | [set_locale](#set_locale)(locale: `String`) static |

## Signals

### catalogs_changed()

Emitted after a catalog was added or removed, or the content of a catalog changed. The texts are already resolved.

### locale_changed(locale: `String`, previous_locale: `String`)

Emitted when the locale changed, from any source. The server has already resolved the data of the new locale when this is emitted. It is not emitted if the locale stays the same.

### locale_loaded(locale: `String`)

Emitted on the main thread when a locale of the active chain was read from a catalog file (`.lcat`), after a catalog was added or the locale changed.

## Project Settings

| Setting | Default | Description |
|---|---|---|
| `internationalization/localization/catalogs` | `[]` | Catalog files loaded at startup, priority 0. The file name may contain the wildcards `*` and `?`. |
| `internationalization/localization/external_catalogs` | `[]` | Catalog files of mods and DLC, for example `user://mods/*/translations/*.lcat`. Wildcards work in folder names too. A missing folder gives no files. |
| `internationalization/localization/external_catalogs_priority` | `100` | Priority of the external catalogs, so mods override the game. |

## Method Descriptions

### add_catalog
`void` **add_catalog**(catalog: `LocalizationCatalog`, priority: `int` = 0)

Adds a catalog as a layer with `priority`. The catalog must be of the class this server takes (`TextLocalizationCatalog` for `TextLocalizationServer`), otherwise an error is printed. If the catalog is already added, it moves to the new priority. Emits `catalogs_changed`. Changes to the catalog later are applied on the next idle frame.

### add_catalog_list
`int` **add_catalog_list**(list: `LocalizationCatalogList`)

Loads all catalog files of `list` (wildcards expanded, entry priorities used) and adds the catalogs of this server's class. Files of other catalog classes are skipped. Returns the number of added catalogs. Main thread only.

### clear_catalogs
`void` **clear_catalogs**()

Removes all catalogs and emits `catalogs_changed`.

### get_available_locales
`PackedStringArray` **get_available_locales**() const

Returns the locales found in all added catalogs, without duplicates.

### get_catalogs
`Array[LocalizationCatalog]` **get_catalogs**() const

Returns the added catalogs, lowest priority first.

### get_fallback_locale
`String` **get_fallback_locale**() static

Returns the fallback locale of `TranslationServer`.

### get_key_count
`int` **get_key_count**() const

Returns the number of keys (key and context) over all catalogs. Keys of removed catalogs stay counted, so key ids stay valid.

### get_locale
`String` **get_locale**() static

Returns the current locale of `TranslationServer`.

### get_locale_chain
`PackedStringArray` **get_locale_chain**(locale: `String`) static

Returns the locales used for `locale`, most specific first: `locale`, its parent locales and the fallback locale with its parents. Locales are standardized. `get_locale_chain("de_DE")` returns `["de_DE", "de", "en"]` with the fallback locale `en`.

### has_catalog
`bool` **has_catalog**(catalog: `LocalizationCatalog`) const

Returns `true` if `catalog` is added to this server.

### load_project_catalogs
`int` **load_project_catalogs**()

Loads the catalogs of the project settings `catalogs` (priority 0) and `external_catalogs` (priority `external_catalogs_priority`). This is done once at startup; call it again to reload. Returns the number of added catalogs.

### remove_catalog
`void` **remove_catalog**(catalog: `LocalizationCatalog`)

Removes a catalog and emits `catalogs_changed`. Its keys stay in the key index without a text.

### set_locale
`void` **set_locale**(locale: `String`) static

Sets the locale of `TranslationServer`. The localization servers are updated before the scene tree is notified, so controls re-translate with the new texts. Emits `locale_changed`.

## Examples

**GDScript**
```gdscript
LocalizationServer.set_locale("de_DE")
print(LocalizationServer.get_locale_chain("de_DE")) # ["de_DE", "de", "en"]

TextLocalizationServer.add_catalog(load("res://translations/ui.lcat"))
TextLocalizationServer.add_catalog(load("user://mods/pirates/pirates.lcat"), 100)
TextLocalizationServer.locale_changed.connect(func(locale, previous): print(previous, " -> ", locale))
```

**C#**
```csharp
LocalizationServer.SetLocale("de_DE");
GD.Print(LocalizationServer.GetLocaleChain("de_DE")); // ["de_DE", "de", "en"]

TextLocalizationServer.Singleton.AddCatalog(GD.Load<TextLocalizationCatalog>("res://translations/ui.lcat"));
TextLocalizationServer.Singleton.AddCatalog(GD.Load<TextLocalizationCatalog>("user://mods/pirates/pirates.lcat"), 100);
TextLocalizationServer.Singleton.LocaleChanged += (locale, previous) => GD.Print($"{previous} -> {locale}");
```

**C++ (GDExtension)**
```cpp
LocalizationServer::set_locale("de_DE");
PackedStringArray chain = LocalizationServer::get_locale_chain("de_DE");

TextLocalizationServer *texts = TextLocalizationServer::get_singleton();
texts->add_catalog(ResourceLoader::get_singleton()->load("res://translations/ui.lcat"));
texts->add_catalog(ResourceLoader::get_singleton()->load("user://mods/pirates/pirates.lcat"), 100);
texts->connect("locale_changed", callable_mp(this, &MyNode::_on_locale_changed));
```
