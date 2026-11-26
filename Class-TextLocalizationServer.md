# TextLocalizationServer

**Inherits:** [LocalizationServer](Class-LocalizationServer) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Texts with context, plurals and placeholders from [TextLocalizationCatalog](Class-TextLocalizationCatalog) files.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Signals](#signals)<br>
&emsp;5.1\. [key_missing(key: `StringName`, locale: `String`)](#key_missingkey-stringname-locale-string)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [get_key_id](#get_key_id)<br>
&emsp;6.2\. [get_missing_keys](#get_missing_keys)<br>
&emsp;6.3\. [get_translation_key](#get_translation_key)<br>
&emsp;6.4\. [get_translation_key_for_locale](#get_translation_key_for_locale)<br>
&emsp;6.5\. [get_translation_keys](#get_translation_keys)<br>
&emsp;6.6\. [has_translation](#has_translation)<br>
&emsp;6.7\. [translate](#translate)<br>
&emsp;6.8\. [translate_for_locale](#translate_for_locale)<br>
&emsp;6.9\. [translate_id](#translate_id)<br>
7\. [Examples](#examples)
<!-- /toc -->

## Description

`TextLocalizationServer` returns texts for the current locale from the [TextLocalizationCatalog](Class-TextLocalizationCatalog) layers added to it. It replaces `TranslationServer` for game code. Catalogs, layer priorities, the locale API and the signals `locale_changed`, `locale_loaded` and `catalogs_changed` come from the base class [LocalizationServer](Class-LocalizationServer); the catalogs listed in the project settings `internationalization/localization/catalogs` and `external_catalogs` are loaded at startup.

A text is found by key and optional context. A text of a more specific locale wins (`de_DE` before `de` before the fallback locale), then the higher layer priority, then the catalog added later. If no text exists, `translate()` returns the key, so source texts work as keys. An empty text counts as missing.

**Placeholders:** `{name}` placeholders are filled through [TextInsertionServer](Class-TextInsertionServer) only when `args` is given. The parsed template of a text is cached. Without `args`, a translation is one hash lookup and one array read. For values that are the same in all texts, use `TextInsertionServer.insert(translate(key))`.

**Plurals:** with `count` of 0 or more, the plural form is chosen with the plural rule of the locale that provides the text. `count` of -1 returns the first form.

**tr() adapter:** while the server has catalogs, an adapter `Translation` in the main translation domain answers `tr()`, `atr()`, `TranslationServer.translate()`, auto translate of controls, pseudolocalization and POT generation from the same data. `TranslationServer` itself is deprecated for game code and remains functional.

**Note:** `translate()`, `translate_id()`, `translate_for_locale()`, the reverse lookup and `has_translation()` can be called from any thread. Catalog changes run on the main thread.

## Tutorials

- [Guide: Text localization](Text-Localization)
- [Guide: Text insertion](Text-Insertion)

## Properties

This class has no properties.

## Methods

| Return | Signature |
|---|---|
| `int` | [get_key_id](#get_key_id)(key: `StringName`, context: `StringName` = &"") const |
| `PackedStringArray` | [get_missing_keys](#get_missing_keys)(locale: `String` = "") const |
| `StringName` | [get_translation_key](#get_translation_key)(text: `String`) const |
| `StringName` | [get_translation_key_for_locale](#get_translation_key_for_locale)(locale: `String`, text: `String`) const |
| `PackedStringArray` | [get_translation_keys](#get_translation_keys)(text: `String`) const |
| `bool` | [has_translation](#has_translation)(key: `StringName`, context: `StringName` = &"") const |
| `String` | [translate](#translate)(key: `StringName`, context: `StringName` = &"", count: `int` = -1, args: `Dictionary` = {}) const |
| `String` | [translate_for_locale](#translate_for_locale)(locale: `String`, key: `StringName`, context: `StringName` = &"", count: `int` = -1, args: `Dictionary` = {}) const |
| `String` | [translate_id](#translate_id)(id: `int`, count: `int` = -1, args: `Dictionary` = {}) const |

The singleton is `TextLocalizationServer` (C++: `TextLocalizationServer::get_singleton()`). The inherited methods are listed in [LocalizationServer](Class-LocalizationServer); its static methods (`set_locale()`, `get_locale()`, `get_fallback_locale()`, `get_locale_chain()`) are also reachable through this class.

## Signals

### key_missing(key: `StringName`, locale: `String`)

Emitted in debug builds when `translate()` or `translate_id()` finds no text for `key` in the chain of `locale`. Once per key and locale. Not available in release builds.

## Method Descriptions

### get_key_id
`int` **get_key_id**(key: `StringName`, context: `StringName` = &"") const

Returns the id of a key, or `-1` if no catalog has it. Ids are row numbers and stay valid for the lifetime of the server: rows are only appended, never removed or reordered. Use the id with `translate_id()`.

### get_missing_keys
`PackedStringArray` **get_missing_keys**(locale: `String` = "") const

Returns the keys that have no text in `locale` or its parent locales (they show the fallback locale or the key). An empty `locale` uses the current locale.

### get_translation_key
`StringName` **get_translation_key**(text: `String`) const

Returns the key whose text in the current locale is `text`, or an empty `StringName` if there is none. If several keys have the text, the first is returned. The index is built on first use.

### get_translation_key_for_locale
`StringName` **get_translation_key_for_locale**(locale: `String`, text: `String`) const

Like `get_translation_key()`, for another locale. This scans the rows and is meant for tools, not for every frame.

### get_translation_keys
`PackedStringArray` **get_translation_keys**(text: `String`) const

Returns all keys whose text in the current locale is `text`, including texts that come from the fallback locale.

### has_translation
`bool` **has_translation**(key: `StringName`, context: `StringName` = &"") const

Returns `true` if the key has a text in the current locale chain.

### translate
`String` **translate**(key: `StringName`, context: `StringName` = &"", count: `int` = -1, args: `Dictionary` = {}) const

Returns the text for `key` and `context` in the current locale. With `count` of 0 or more, the plural form for that number is chosen. With a non-empty `args`, the `{name}` placeholders are filled with [TextInsertionServer](Class-TextInsertionServer) (the values of `args` win). If there is no text, the key is returned, with its placeholders filled if `args` is given, and `key_missing` is emitted in debug builds.

### translate_for_locale
`String` **translate_for_locale**(locale: `String`, key: `StringName`, context: `StringName` = &"", count: `int` = -1, args: `Dictionary` = {}) const

Like `translate()`, for another locale and without changing the current one. Columns of `.lcat` catalogs are read on demand. This is meant for tools and previews, not for every frame.

### translate_id
`String` **translate_id**(id: `int`, count: `int` = -1, args: `Dictionary` = {}) const

Like `translate()` for an id from `get_key_id()`: one array read, no hashing. An invalid id returns an empty string. A key without a text returns the key.

## Examples

**GDScript**
```gdscript
TextLocalizationServer.add_catalog(load("res://translations/ui.lcat"))
LocalizationServer.set_locale("de")

print(TextLocalizationServer.translate("HELLO"))                          # Hallo
print(TextLocalizationServer.translate("HELLO", "menu"))                  # Hallo (Menü)
print(TextLocalizationServer.translate("APPLE", "", 3, { "n": 3 }))       # 3 Äpfel
print(TextLocalizationServer.translate("GREET", "", -1, { "name": "Ann" })) # Hallo Ann

var id := TextLocalizationServer.get_key_id("HELLO")
print(TextLocalizationServer.translate_id(id))                            # Hallo
print(TextLocalizationServer.get_translation_key("Hallo"))                # HELLO
print(TextLocalizationServer.get_missing_keys("de"))
```

**C#**
```csharp
TextLocalizationServer.Singleton.AddCatalog(GD.Load<TextLocalizationCatalog>("res://translations/ui.lcat"));
LocalizationServer.SetLocale("de");

GD.Print(TextLocalizationServer.Translate("HELLO"));
GD.Print(TextLocalizationServer.Translate("HELLO", "menu"));
GD.Print(TextLocalizationServer.Translate("APPLE", "", 3, new Godot.Collections.Dictionary { { "n", 3 } }));

int id = TextLocalizationServer.GetKeyId("HELLO");
GD.Print(TextLocalizationServer.TranslateId(id));
GD.Print(TextLocalizationServer.GetTranslationKey("Hallo"));
GD.Print(TextLocalizationServer.GetMissingKeys("de"));
```

**C++ (GDExtension)**
```cpp
TextLocalizationServer *texts = TextLocalizationServer::get_singleton();
texts->add_catalog(ResourceLoader::get_singleton()->load("res://translations/ui.lcat"));
LocalizationServer::set_locale("de");

String hello = texts->translate("HELLO");
String menu = texts->translate("HELLO", "menu");
Dictionary args;
args["n"] = 3;
String apples = texts->translate("APPLE", "", 3, args);

int id = texts->get_key_id("HELLO");
String again = texts->translate_id(id);
StringName key = texts->get_translation_key("Hallo");
PackedStringArray missing = texts->get_missing_keys("de");
```
