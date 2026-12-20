# LocalizationServer

> [!IMPORTANT]
> **CREATED IN:** [0.2.0](Whats-New-0.2.0)<br>
> **LAST UPDATED IN:** [0.2.0](Whats-New-0.2.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#343](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/343)

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Base class of the localization servers: catalog layers, locale chains per channel and catalog manifests.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Signals](#signals)<br>
&emsp;3.1\. [catalogs_changed()](#catalogs_changed)<br>
&emsp;3.2\. [locale_loaded(locale: `String`)](#locale_loadedlocale-string)<br>
4\. [Method Descriptions](#method-descriptions)<br>
&emsp;4.1\. [add_catalog](#add_catalog)<br>
&emsp;4.2\. [add_catalog_manifest](#add_catalog_manifest)<br>
&emsp;4.3\. [clear_catalogs](#clear_catalogs)<br>
&emsp;4.4\. [get_available_locales](#get_available_locales)<br>
&emsp;4.5\. [get_available_locales_for](#get_available_locales_for)<br>
&emsp;4.6\. [get_catalogs](#get_catalogs)<br>
&emsp;4.7\. [get_key_count](#get_key_count)<br>
&emsp;4.8\. [get_locale_chain](#get_locale_chain)<br>
&emsp;4.9\. [has_catalog](#has_catalog)<br>
&emsp;4.10\. [load_project_catalogs](#load_project_catalogs)<br>
&emsp;4.11\. [remove_catalog](#remove_catalog)<br>
5\. [Project Settings](#project-settings)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Description

`LocalizationServer` is the abstract base of [TextLocalizationServer](Class-TextLocalizationServer) (texts) and [ResourceLocalizationServer](https://docs.godotengine.org/en/stable/classes/class_resourcelocalizationserver.html) (localized resource paths). It holds [LocalizationCatalog](Class-LocalizationCatalog)s as layers with a priority, one key index over all layers and the data of the active locale chains.

**Locale:** the locale is stored in [TranslationServer](Class-TranslationServer), per channel: [`TranslationServer.set_locale()`](Class-TranslationServer#set_locale) sets the general locale, [`TranslationServer.set_locale_for()`](Class-TranslationServer#set_locale_for) the locale of a channel (`interface`, `audio`, `subtitles` or a custom one). Every key follows the [`LocalizationCatalog.channel`](Class-LocalizationCatalog#channel) of the highest-priority catalog that has it. The servers listen to [`TranslationServer.locale_changed`](Class-TranslationServer#locale_changedchannel-stringname-locale-string-previous_locale-string): a change of one channel rebuilds only the keys of that channel, before the nodes re-translate.

**Locale chain:** a key is looked up for the locale, its parent locales, the closest other locale of the catalogs and then the fallback locale, for example `de_DE` → `de` → `de_AT` → `en` (see `get_locale_chain()`). Texts, resources and [LanguageSettingsServer](Class-LanguageSettingsServer) use the same rule.

**Priority:** the chain comes first (a text for `de_DE` beats a text for `de`), then the layers: the catalog with the higher priority wins; with equal priority, the catalog added later wins (the same rule as [`TextInsertionValues.priority`](Class-TextInsertionValues#priority)).

**On-demand locales:** catalogs loaded from `.lcat` files read a locale only when it is needed. The server reads the locales of the active chains and unloads the other locales of file-backed catalogs on a locale change.

**Project catalogs:** `ProjectSettings.internationalization/localization/catalog_manifests` lists [FilesManifest](Class-FilesManifest)s; the list order is the priority, the [`FilesManifest.type_hint`](Class-FilesManifest#type_hint) names the catalog kind. They are loaded at startup (see `load_project_catalogs()`) and again when a watched manifest reports a new or removed file or a pack is mounted or unmounted.

**Threads:** reading is lock-free. Changes of catalogs and locales are applied on the main thread; calls from other threads are deferred. Signals are emitted on the main thread.

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.2.0 | `void` | [add_catalog](#add_catalog)(catalog: `LocalizationCatalog`, priority: `int` = `0`) |
| 0.2.0 | `int` | [add_catalog_manifest](#add_catalog_manifest)(manifest: `FilesManifest`, priority: `int` = `0`) |
| 0.2.0 | `void` | [clear_catalogs](#clear_catalogs)() |
| 0.2.0 | `PackedStringArray` | [get_available_locales](#get_available_locales)() const |
| 0.2.0 | `PackedStringArray` | [get_available_locales_for](#get_available_locales_for)(channel: `StringName`) const |
| 0.2.0 | `LocalizationCatalog[]` | [get_catalogs](#get_catalogs)() const |
| 0.2.0 | `int` | [get_key_count](#get_key_count)() const |
| 0.2.0 | `PackedStringArray` | [get_locale_chain](#get_locale_chain)(locale: `String`) const |
| 0.2.0 | `bool` | [has_catalog](#has_catalog)(catalog: `LocalizationCatalog`) const |
| 0.2.0 | `int` | [load_project_catalogs](#load_project_catalogs)() |
| 0.2.0 | `void` | [remove_catalog](#remove_catalog)(catalog: `LocalizationCatalog`) |

## Signals

### catalogs_changed()

Emitted after catalogs were added or removed, or after the content of a catalog changed, once the server's data was rebuilt.

### locale_loaded(locale: `String`)

Emitted when the texts of `locale` became available: when it joins the active locale chain and a catalog has it.

## Method Descriptions

### add_catalog
`void` **add_catalog**(catalog: `LocalizationCatalog`, priority: `int` = `0`)

Adds `catalog` as a layer with `priority`. A catalog that was already added moves to the new priority. The catalog must be of the class this server takes ([TextLocalizationCatalog](Class-TextLocalizationCatalog) for [TextLocalizationServer](Class-TextLocalizationServer)). Changes of the catalog's content are picked up on the next idle frame. Emits `catalogs_changed`.

### add_catalog_manifest
`int` **add_catalog_manifest**(manifest: `FilesManifest`, priority: `int` = `0`)

Loads the catalog files of `manifest` in its load order and adds them with `priority`; returns the number of catalogs added. The [`FilesManifest.type_hint`](Class-FilesManifest#type_hint) names the catalog kind (`TextLocalizationCatalog` when empty, or `ResourceLocalizationCatalog`) and must be this server's; it is not used as a file filter. Without [`FilesManifest.extensions`](Class-FilesManifest#extensions), the catalog formats are listed ([`LocalizationCatalog.get_file_extensions()`](Class-LocalizationCatalog#get_file_extensions), `.tres`, `.res`). Folders may hold wildcards, for example `user://mods/*/translations`. Files are loaded with [ResourceLoader](Class-ResourceLoader) (cached under their path). Main thread only.

### clear_catalogs
`void` **clear_catalogs**()

Removes all catalogs. Key ids returned by [`TextLocalizationServer.get_key_id()`](Class-TextLocalizationServer#get_key_id) stay valid. Emits `catalogs_changed`.

### get_available_locales
`PackedStringArray` **get_available_locales**() const

Returns the locales of all catalogs, each once, for example to fill a language menu.

### get_available_locales_for
`PackedStringArray` **get_available_locales_for**(channel: `StringName`) const

Returns the locales of the catalogs that give keys of the locale `channel` (see [`LocalizationCatalog.channel`](Class-LocalizationCatalog#channel) and [`TranslationServer.set_locale_for()`](Class-TranslationServer#set_locale_for)), each once, in the order of the catalogs. A key counts for the channel of the highest-priority catalog that has it, and every catalog with that key serves the channel. Returns an empty array if no catalog has keys of `channel`, for example `"audio"` in [TextLocalizationServer](Class-TextLocalizationServer). [`LanguageSettingsServer.get_available_locales_for()`](Class-LanguageSettingsServer#get_available_locales_for) combines the locales of all localization servers.

### get_catalogs
`LocalizationCatalog[]` **get_catalogs**() const

Returns the catalogs, the lowest priority first.

### get_key_count
`int` **get_key_count**() const

Returns the number of keys (rows) the server knows. Rows are never removed while the server runs, so this also counts keys of removed catalogs.

### get_locale_chain
`PackedStringArray` **get_locale_chain**(locale: `String`) const

Returns the locales a key is looked up in, in order: the standardized `locale`, its parent locales, the closest other locale of this server's catalogs by [`TranslationServer.compare_locales()`](Class-TranslationServer#compare_locales), then the fallback locale and its parents, each once. For example `"de_DE"` gives `["de_DE", "de", "de_AT", "en"]` with catalogs for `de_AT` and the fallback locale `en`.

### has_catalog
`bool` **has_catalog**(catalog: `LocalizationCatalog`) const

Returns `true` if `catalog` was added.

### load_project_catalogs
`int` **load_project_catalogs**()

Loads the catalogs of the manifests in `ProjectSettings.internationalization/localization/catalog_manifests` whose kind is this server's, with priority 0 in list order (a later manifest wins), and returns the number of catalogs. The catalogs of the previous call are replaced, so calling it again does not add layers twice. [ResourceLocalizationServer](https://docs.godotengine.org/en/stable/classes/class_resourcelocalizationserver.html) adds the project's `internationalization/locale/translation_remaps` as the first layer. Each manifest is registered in [FilesManifestServer](Class-FilesManifestServer) as `localization_catalogs_<index>`: when it is watched ([`FilesManifestServer.set_watching()`](Class-FilesManifestServer#set_watching)), new or removed files reload the catalogs, as do packs mounted or unmounted by [PCKPackageServer](Class-PCKPackageServer). The engine calls it at startup.

### remove_catalog
`void` **remove_catalog**(catalog: `LocalizationCatalog`)

Removes `catalog`. Its keys keep their ids but have no text from it anymore. Emits `catalogs_changed`.

## Project Settings

| Setting | Default | Description |
|---|---|---|
| `internationalization/localization/catalog_manifests` | `[]` | `FilesManifest`s with the catalog files of the game, DLCs and mods, loaded at startup; the list order is the priority. |
| `internationalization/localization/export/convert_text_to_binary` | `true` | Exports the text catalogs of the manifests as binary `.lcat` files. |

## Example

**GDScript**
```gdscript
TranslationServer.set_locale("de_DE")
print(TextLocalizationServer.get_locale_chain("de_DE")) # ["de_DE", "de", "en"]

var mods = FilesManifest.new()
mods.folder_paths = ["user://mods/*/translations"]
TextLocalizationServer.add_catalog_manifest(mods, 100)
```

**C#**
```csharp
TranslationServer.SetLocale("de_DE");
// Methods of this base class are reached through the singleton instance in C#.
GD.Print(TextLocalizationServer.Singleton.GetLocaleChain("de_DE")); // ["de_DE", "de", "en"]

var mods = new FilesManifest();
mods.FolderPaths = ["user://mods/*/translations"];
TextLocalizationServer.Singleton.AddCatalogManifest(mods, 100);
```

**GDScript**
```gdscript
TranslationServer.set_locale("de_DE")
print(TextLocalizationServer.get_locale_chain("de_DE")) # ["de_DE", "de", "en"]

TextLocalizationServer.add_catalog(load("res://translations/ui.lcat"))
TextLocalizationServer.add_catalog(load("user://mods/pirates/pirates.lcat"), 100)
TranslationServer.locale_changed.connect(func(channel, locale, previous): print(previous, " -> ", locale))
```

**C#**
```csharp
TranslationServer.SetLocale("de_DE");
GD.Print(TextLocalizationServer.Singleton.GetLocaleChain("de_DE")); // ["de_DE", "de", "en"]

TextLocalizationServer.Singleton.AddCatalog(GD.Load<TextLocalizationCatalog>("res://translations/ui.lcat"));
TextLocalizationServer.Singleton.AddCatalog(GD.Load<TextLocalizationCatalog>("user://mods/pirates/pirates.lcat"), 100);
TranslationServer.LocaleChanged += (channel, locale, previous) => GD.Print($"{previous} -> {locale}");
```

**C++ (GDExtension)**
```cpp
TranslationServer::get_singleton()->set_locale("de_DE");
TextLocalizationServer *texts = TextLocalizationServer::get_singleton();
PackedStringArray chain = texts->get_locale_chain("de_DE");

texts->add_catalog(ResourceLoader::get_singleton()->load("res://translations/ui.lcat"));
texts->add_catalog(ResourceLoader::get_singleton()->load("user://mods/pirates/pirates.lcat"), 100);
TranslationServer::get_singleton()->connect("locale_changed", callable_mp(this, &MyNode::_on_locale_changed));
```

## Guides

- [Guide: Text localization](Text-Localization)
- [Guide: Localization catalogs](Localization-Catalogs)
- [Localization](Localization)
