# TextLocalizationServer

> [!IMPORTANT]
> **CREATED IN:** [0.2.0](Whats-New-0.2.0)<br>
> **LAST UPDATED IN:** [0.2.0](Whats-New-0.2.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#343](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/343)

**Inherits:** [LocalizationServer](Class-LocalizationServer) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Texts with context, plurals and placeholders from [TextLocalizationCatalog](Class-TextLocalizationCatalog) files.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Signals](#signals)<br>
&emsp;4.1\. [key_missing(key: `StringName`, locale: `String`)](#key_missingkey-stringname-locale-string)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [get_key_id](#get_key_id)<br>
&emsp;5.2\. [get_missing_keys](#get_missing_keys)<br>
&emsp;5.3\. [get_translation_keys](#get_translation_keys)<br>
&emsp;5.4\. [has_translation](#has_translation)<br>
&emsp;5.5\. [translate](#translate)<br>
&emsp;5.6\. [translate_for_locale](#translate_for_locale)<br>
&emsp;5.7\. [translate_id](#translate_id)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Description

[TextLocalizationServer](Class-TextLocalizationServer) is the text server of the localization system and replaces [TranslationServer](Class-TranslationServer) for game code. It reads [TextLocalizationCatalog](Class-TextLocalizationCatalog)s (see [LocalizationServer](Class-LocalizationServer) for layers, priorities and the locale chain).

On a locale or catalog change it builds one resolved column for the active locale chain: one text per key. `translate()` is then one hash lookup and one array read, `translate_id()` one array read. Texts are [String](https://docs.godotengine.org/en/stable/classes/class_string.html)s, not [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html)s.

**tr() keeps working:** while the server has catalogs, one adapter [Translation](https://docs.godotengine.org/en/stable/classes/class_translation.html) per channel domain answers `Object.tr()`, [`Node.atr()`](https://docs.godotengine.org/en/latest/classes/class_node.html#class-node-method-atr), [`Node.auto_translate_mode`](https://docs.godotengine.org/en/latest/classes/class_node.html#class-node-property-auto-translate-mode), [`TranslationServer.translate()`](Class-TranslationServer#translate) and their plural forms from the same column, for the keys of that channel: the catalogs of the `interface` channel in the main [TranslationDomain](https://docs.godotengine.org/en/stable/classes/class_translationdomain.html), those of `subtitles` in the domain `"subtitles"` (nodes with `Object.set_translation_domain()` `"subtitles"`), and so on. Pseudolocalization and POT generation work as before.

**Channels:** every key is translated in the locale of its channel ([`TranslationServer.get_locale_for()`](Class-TranslationServer#get_locale_for)); a change of one channel rebuilds only its keys.

**Missing texts:** a key without a text in the chain returns the key itself. In debug builds `key_missing` is emitted once per key and locale.

**Placeholders:** when `args` is not empty, `{name}` placeholders are filled with [`TextInsertionServer.insert_template()`](Class-TextInsertionServer#insert_template); the parsed template is cached per key. Without `args` the text is returned as it is (use [`TextInsertionServer.insert()`](Class-TextInsertionServer#insert) to fill global values).

**GDScript**
```gdscript
var title = TextLocalizationServer.translate(&"MENU_TITLE")
var open = TextLocalizationServer.translate(&"OPEN", &"door")
var apples = TextLocalizationServer.translate(&"APPLES", &"", count, { "n": count })

# Hot code: look the key up once, then translate by id.
var gold_id = TextLocalizationServer.get_key_id(&"HUD_GOLD")
label.text = TextLocalizationServer.translate_id(gold_id, -1, { "gold": gold })
```

**C#**
```csharp
string title = TextLocalizationServer.Translate("MENU_TITLE");
string open = TextLocalizationServer.Translate("OPEN", "door");
string apples = TextLocalizationServer.Translate("APPLES", "", count, new Godot.Collections.Dictionary { { "n", count } });

// Hot code: look the key up once, then translate by id (no StringName conversion per call).
int goldId = TextLocalizationServer.GetKeyId("HUD_GOLD");
label.Text = TextLocalizationServer.TranslateId(goldId, -1, new Godot.Collections.Dictionary { { "gold", gold } });
```


## Properties

This class has no properties.


## Methods

| Version | Return | Signature |
|---|---|---|
| 0.2.0 | `int` | [get_key_id](#get_key_id)(key: `StringName`, context: `StringName` = &"") const |
| 0.2.0 | `PackedStringArray` | [get_missing_keys](#get_missing_keys)(locale: `String` = "") const |
| 0.2.0 | `PackedStringArray` | [get_translation_keys](#get_translation_keys)(text: `String`) const |
| 0.2.0 | `bool` | [has_translation](#has_translation)(key: `StringName`, context: `StringName` = &"") const |
| 0.2.0 | `String` | [translate](#translate)(key: `StringName`, context: `StringName` = &"", count: `int` = -1, args: `Dictionary` = {}) const |
| 0.2.0 | `String` | [translate_for_locale](#translate_for_locale)(locale: `String`, key: `StringName`, context: `StringName` = &"", count: `int` = -1, args: `Dictionary` = {}) const |
| 0.2.0 | `String` | [translate_id](#translate_id)(id: `int`, count: `int` = -1, args: `Dictionary` = {}) const |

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


## Example

**GDScript**
```gdscript
TextLocalizationServer.add_catalog(load("res://translations/ui.lcat"))
TranslationServer.set_locale("de")

print(TextLocalizationServer.translate("HELLO"))                          # Hallo
print(TextLocalizationServer.translate("HELLO", "menu"))                  # Hallo (Menü)
print(TextLocalizationServer.translate("APPLE", "", 3, { "n": 3 }))       # 3 Äpfel
print(TextLocalizationServer.translate("GREET", "", -1, { "name": "Ann" })) # Hallo Ann

var id := TextLocalizationServer.get_key_id("HELLO")
print(TextLocalizationServer.translate_id(id))                            # Hallo
print(TextLocalizationServer.get_translation_keys("Hallo"))               # ["HELLO"]
print(TextLocalizationServer.get_missing_keys("de"))
```

**C#**
```csharp
TextLocalizationServer.Singleton.AddCatalog(GD.Load<TextLocalizationCatalog>("res://translations/ui.lcat"));
TranslationServer.SetLocale("de");

GD.Print(TextLocalizationServer.Translate("HELLO"));
GD.Print(TextLocalizationServer.Translate("HELLO", "menu"));
GD.Print(TextLocalizationServer.Translate("APPLE", "", 3, new Godot.Collections.Dictionary { { "n", 3 } }));

int id = TextLocalizationServer.GetKeyId("HELLO");
GD.Print(TextLocalizationServer.TranslateId(id));
GD.Print(TextLocalizationServer.GetTranslationKeys("Hallo"));
GD.Print(TextLocalizationServer.GetMissingKeys("de"));
```

**C++ (GDExtension)**
```cpp
TextLocalizationServer *texts = TextLocalizationServer::get_singleton();
texts->add_catalog(ResourceLoader::get_singleton()->load("res://translations/ui.lcat"));
TranslationServer::get_singleton()->set_locale("de");

String hello = texts->translate("HELLO");
String menu = texts->translate("HELLO", "menu");
Dictionary args;
args["n"] = 3;
String apples = texts->translate("APPLE", "", 3, args);

int id = texts->get_key_id("HELLO");
String again = texts->translate_id(id);
PackedStringArray keys = texts->get_translation_keys("Hallo");
PackedStringArray missing = texts->get_missing_keys("de");
```


## Guides

- [Guide: Text localization](Text-Localization)
- [Guide: Text insertion](Text-Insertion)
- [Localization](Localization)
- [Localized Text](Localized-Text)

